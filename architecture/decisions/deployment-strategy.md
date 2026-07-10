# Deployment Strategy Architecture Decision

**Date**: June 28, 2026

**Status**: Accepted (implemented for OM service, in progress for Gateway)

---

## Problem

The platform needs a scalable, consistent deployment strategy that:
- Works across development, staging, and production environments
- Minimizes build times and infrastructure complexity
- Enables efficient containerization for cloud deployment
- Provides audit trails and artifact versioning
- Keeps secrets externalized from source code

Previous approaches varied per service, creating inconsistency and maintenance overhead.

---

## Decision

Adopt a **Gradle + Docker + Docker Compose + GitHub Actions** pipeline with the following principles:

1. **Separation of Concerns**
   - Gradle (GitHub Actions runner): Compiles code, runs tests, produces artifacts
   - Docker: Packages artifacts into runtime images
   - Docker Compose: Orchestrates containers on deployment targets
   - Rationale: Reduces Docker build complexity, improves caching, separates compile-time from runtime concerns

2. **Single-Stage Runtime Images**
   - Build with Docker: NO
   - Build on EC2: NO
   - **Build on GitHub Actions runner**: YES
   - **Package with Docker**: YES
   - Rationale: Multi-stage Docker builds repeat compilation, increasing build time. Gradle already produces optimized jars.

3. **Artifact Repository**
   - Use GitHub Container Registry (GHCR) for image storage
   - Implement versioning: `latest` tag + commit SHA for traceability
   - Rationale: Integrates with GitHub workflows, provides image scanning/analysis, supports both public and private registries

4. **Local Development**
   - Developers run `docker compose up --build -d` locally
   - Build context includes source code but excludes compiled artifacts (via .dockerignore)
   - Environment via `.env` file (not committed)
   - Rationale: Reproduces production environment locally, consistent developer experience

5. **Production Deployment**
   - Docker Compose pulls pre-built image from GHCR
   - Environment variables injected from `.env.prod` file on EC2 instance
   - Container restart policy ensures availability
   - Rationale: Fast deployments (no compilation on target), consistent with local dev, audit-friendly

6. **Secrets Management**
   - Environment files (`.env`, `.env.prod`) never committed to Git
   - Local: `.env` file in project (git-ignored)
   - Production: `.env.prod` file on EC2 instance (managed separately)
   - Future: AWS Secrets Manager / Parameter Store integration
   - Rationale: Prevents credential leakage, enables environment-specific configuration

---

## Implementation

### Reference Implementation: Order Management (OM)

| Component | Details |
|-----------|---------|
| **Gradle** | `bootJar` outputs `app.jar`, plain jar disabled |
| **Dockerfile** | Runtime-only: `eclipse-temurin:21-jre`, COPY `app.jar` from `build/libs/` |
| **.dockerignore** | Excludes build artifacts, preserves `build/libs/app.jar` |
| **Local Compose** | `docker-compose.yml` - builds image with `--build` |
| **Prod Compose** | `docker-compose.prod.yml` - uses GHCR image, external `.env.prod` |
| **GitHub Actions** | `docker-build.yml` - builds jar, creates image, pushes to GHCR, deploys to EC2 |

### Workflow Steps (GitHub Actions)

```
1. Checkout source code
   ↓
2. Set up Java 21
   ↓
3. Build with Gradle (./gradlew bootJar --build-cache)
   ↓
4. Set up Docker Buildx
   ↓
5. Login to GHCR
   ↓
6. Build and push Docker image
   ├─ Tags: latest, commit-sha
   └─ Uses GHA cache for layers
   ↓
7. SSH to EC2 instance
   ├─ docker compose pull
   ├─ docker compose up -d --remove-orphans
   ├─ docker image prune -f
   └─ Verify deployment
```

---

## Rationale

### Why Separate Gradle from Docker?

**Problem with Multi-Stage Builds**:
- Docker runs `./gradlew build` inside container
- Gradle must download all dependencies inside container
- Every build re-evaluates dependencies (slow without layer caching)
- JDK image is large (~500MB+)

**Solution - Separate Concerns**:
- GitHub Actions runner has better caching (Gradle cache action)
- Gradle runs once, produces optimized jar
- Docker just packages the jar (fast layer caching)
- Runtime image is smaller (~200MB for JRE)

**Time Comparison**:
- Multi-stage in Docker: ~5-10 minutes
- Gradle + Docker separate: ~3-5 minutes total

### Why GHCR?

- Native GitHub integration (automatic token, no extra secrets)
- Built-in image vulnerability scanning
- Supports image retention policies
- Free for public repositories
- Versioning by SHA enables rollback capability

### Why Docker Compose on EC2?

- Simple, declarative configuration
- Compatible with existing EC2 setup
- Can be evolved to Kubernetes/ECS later
- Easy local development parity
- No additional infrastructure required

### Why Not Kubernetes Now?

- Adds operational complexity for single-developer project
- EC2 + Compose adequate for current scale
- Can migrate to ECS/Kubernetes when workload justifies
- Decision can be revisited as team grows

---

## Consequences

### Positive

✅ **Faster Builds**: Docker images build in 2-3 minutes (dependency download happens once in Actions)

✅ **Better Caching**: GHA Gradle cache + Docker layer cache compound benefits

✅ **Smaller Images**: JRE-only images are ~300-400MB vs JDK+runtime at 700MB+

✅ **Clear Separation**: Developers understand what happens where (compile vs package)

✅ **Audit Trail**: GHCR provides image history, tags, scanning results

✅ **Environment Consistency**: Local dev, staging, production use same approach

✅ **Easy Rollbacks**: Tagged images in GHCR enable quick version selection

### Negative

❌ **GitHub Actions Storage**: Need to manage image retention (old images accumulate)

❌ **EC2 Complexity**: Requires Docker Compose installation on target

❌ **Manual Env Files**: `.env.prod` must be maintained separately on EC2

### Mitigations

- Implement image retention policy (auto-delete images older than 30 days)
- Document EC2 setup with Docker installation requirements
- Automate `.env.prod` management with IaC (Terraform)
- Use AWS Secrets Manager for production secrets (future)

---

## Alternatives Considered

### 1. Multi-Stage Docker Build (REJECTED)

**Pros**:
- Single configuration file
- Docker "owns" entire build process

**Cons**:
- Slower (Gradle runs every build)
- Larger images
- Hard to debug
- No dependency caching between builds

**Decision**: Rejected in favor of separation of concerns.

### 2. EC2 Direct Java Execution (LEGACY)

**Pros**:
- No Docker required on EC2
- Direct JAR execution

**Cons**:
- Development environment differs from production
- Difficult to scale
- Harder to manage dependencies
- No isolation between services

**Decision**: Deprecated in favor of Docker Compose.

### 3. Kubernetes (FUTURE)

**Pros**:
- Industry standard
- Better scaling
- Self-healing
- Declarative
- Advanced networking

**Cons**:
- Operational complexity
- Learning curve
- Overkill for current stage
- Higher costs

**Decision**: Deferred for future when workload requires it. Current Docker Compose sufficient. Migration path: Docker Compose → AWS ECS → Kubernetes as needed.

---

## Future Evolution

### Phase 1 (Current)
- ✅ OM service: Docker containerized with GHCR
- → Gateway: Migrate to Docker
- → UI services: Configure static build deployment

### Phase 2 (Next)
- AWS Secrets Manager for production secrets
- Container vulnerability scanning in CI/CD
- Health checks and readiness probes
- Multi-architecture image builds (amd64, arm64)

### Phase 3 (Future)
- AWS ECS for container orchestration
- Auto-scaling policies
- Load balancing
- Multi-region deployment

### Phase 4 (Long-term)
- Kubernetes migration if scaling demands warrant

---

## References

- [Containerization Playbook](../playbooks/containerization.md)
- [GitHub Actions Workflows](../../easylyf-om/.github/workflows/)
- [Order Management README](../../easylyf-om/README.md)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [GitHub Container Registry Docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
