## Containerization Playbook

This playbook documents the containerization approach for the B2B Street platform and records decisions made while containerizing the Order Management (OM) service.

### Goals
- Provide a reliable, reproducible local development environment using Docker
- Produce a Docker image suitable for deployment to AWS EC2 using Docker Compose
- Keep secrets externalized and never committed to source control
- Separate build responsibilities: Gradle for compilation, Docker for packaging

### Architecture Decisions

#### Separation of Concerns
- **Gradle (via GitHub Actions)**: Compiles Java code and produces `app.jar` using `bootJar` task
- **Docker**: Packages the pre-built `app.jar` into a container image for deployment
- **Rationale**: This separation allows CI to handle compilation and validation independently from containerization, reducing Docker build times and enabling better caching strategies.

#### Dockerfile Design
- **Runtime-only image**: Uses `eclipse-temurin:21-jre` (not multi-stage)
- **JAR copying**: Copies pre-built `app.jar` from `build/libs/` directory
- **Minimal layers**: Single stage reduces image size and complexity
- **Entry point**: `java -jar /app/app.jar`

#### Gradle Configuration
- **Boot JAR**: `bootJar` task configured to output as `app.jar`
- **Plain JAR disabled**: `tasks.named("jar") { enabled = false }` to prevent ambiguity
- **Docker packaging**: Docker expects and copies only the executable boot jar

#### .dockerignore Strategy
- **Excludes**: Build artifacts (`.gradle`, `build/`, `target/`), IDE files, local configs
- **Preserves**: `build/libs/app.jar` is explicitly included via `!/build/libs/app.jar`
- **Purpose**: Reduces build context size while ensuring Docker can access the compiled jar

#### Local Development
- **No database container**: Local development uses an external MySQL instance (connect via `host.docker.internal` on Docker Desktop)
- **Environment files**: Local configuration in `.env` file (never committed)
- **Compose file purpose**: Orchestrates OM service with environment injection

### How to Build and Run (Local)

1. Copy `easylyf-om/.env.example` to `easylyf-om/.env` and fill in your values:
   ```bash
   cp easylyf-om/.env.example easylyf-om/.env
   ```

2. From `easylyf-om` directory, build and run:
   ```powershell
   docker compose up --build -d
   ```

3. Verify the service is running:
   ```bash
   docker compose ps
   docker compose logs om
   ```

### CI/CD Pipeline (Production)

The current GitHub Actions workflow (`docker-build.yml`) implements the production deployment pipeline:

1. **Gradle Build**: `./gradlew bootJar --build-cache`
   - Compiles Java code
   - Produces `build/libs/app.jar`
   - Caches dependencies and build outputs

2. **Docker Image Build**: Docker Buildx with `docker/build-push-action`
   - Builds runtime image from `app.jar`
   - Uses GitHub Actions cache for layer caching
   - Supports multi-platform builds (amd64, arm64)

3. **Image Push**: Pushes to GitHub Container Registry (GHCR)
   - Tags with commit SHA: `ghcr.io/pratikthacker/easylyf-om:sha`
   - Tags with `latest`
   - Images are private unless repository is public

4. **Deployment to EC2**: SSH into EC2 instance and execute:
   ```bash
   cd /thacker/docker
   docker compose pull
   docker compose up -d --remove-orphans
   docker image prune -f
   ```

5. **Production Compose File**: (`docker-compose.prod.yml`)
   - Uses pre-built image from GHCR
   - Injects environment variables from external `.env.prod` file
   - Container restart policy: `unless-stopped`
   - JSON logging with size limits for log rotation

### Production Environment Variables

Production environment variables are provided via `.env.prod` file (not committed to Git):
- Database credentials and endpoints
- AWS credentials (if needed)
- Third-party API keys
- Application-specific configuration

Future: Migrate to AWS Secrets Manager or Parameter Store for enterprise-grade secrets management.

### Security Best Practices

- **Secrets**: Do not commit `.env` files or secrets to repository
- **Production**: Use external `.env.prod` file on EC2 or AWS Secrets Manager
- **Image scanning**: Consider using container vulnerability scanning in CI/CD
- **Registry access**: Use GitHub Packages authentication for private registry access

### Legacy Deployment (Fallback)

Two legacy workflows exist for backward compatibility (not recommended for new deployments):
- `deploy-staging.yml`: SCPs JAR file to EC2 and executes deployment script
- `deploy-production.yml`: SCPs JAR file to EC2 and executes deployment script

These workflows represent the previous approach where Java compilation happened on EC2 directly. Docker Compose approach is now preferred.

### Future Improvements

- Evaluate smaller runtime images (Alpine or distroless) after validating runtime behavior
- Add health checks and readiness probes for orchestration integration
- Implement container vulnerability scanning in GitHub Actions
- Consider ECS migration for container orchestration
- Implement AWS Secrets Manager integration for secrets management


