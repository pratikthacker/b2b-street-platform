# Platform Evolution

## Current State

Current repositories:

- UI Landing Page
- UI Client
- API Gateway
- Order Management

Current architecture:

- Spring Boot 3.5
- React
- MySQL 8
- Docker
- Docker Compose

Current maturity:

Early stage

---

## Future Vision

Target business domains:

- Identity
- Catalog
- Inventory
- Pricing
- Orders
- Payments
- Notifications
- Analytics

Target architecture characteristics:

- Domain Driven Design
- Event Driven Architecture
- Microservices
- API First
- Cloud Native

---

## Capability Gaps

### Catalog

Current:
Missing

Target:
Dedicated domain capability

---

### Inventory

Current:
Missing

Target:
Dedicated domain capability

---

### Pricing

Current:
Missing

Target:
Dedicated domain capability

---

### Notifications

Current:
Missing

Target:
Dedicated domain capability

---

## Evolution Strategy

Phase 1

- Catalog
- Inventory

Phase 2

- Pricing
- Promotions

Phase 3

- Payments
- Notifications

Phase 4

- Analytics
- AI Capabilities

---

## Guiding Principle

Favor incremental evolution over large-scale redesign.

Continuously refine architecture, documentation and implementation based on learning.

---

## Infrastructure Evolution

### Containerization (Complete)

**Current (June 28, 2026):**
- Order Management (OM) service containerized and in production
- Dockerfile: Runtime-only image (`eclipse-temurin:21-jre`)
  - Copies pre-built `app.jar` from `build/libs/`
  - Single-stage, minimal image footprint
  - ENTRYPOINT: `java -jar /app/app.jar`
- Docker Compose:
  - Local development: `docker-compose.yml` (builds from source, uses .env)
  - Production: `docker-compose.prod.yml` (uses GHCR image, uses .env.prod)
- GitHub Actions: Production deployment pipeline (`docker-build.yml`)
  - Builds `app.jar` with `./gradlew bootJar --build-cache`
  - Creates Docker image with Docker Buildx
  - Pushes to GHCR (`ghcr.io/pratikthacker/easylyf-om:latest`)
  - Deploys to EC2 via SSH (docker compose pull && docker compose up -d)
- Configuration: Externalized via .env files (not committed to Git)
- Legacy workflows: JAR-based deployment via SCP (backup only, not primary)

**Rationale:**
- Separation of Concerns: Gradle compiles, Docker packages, GitHub Actions orchestrates
- Build efficiency: Docker only packages pre-built artifacts, reducing image build time
- Artifact repository: GHCR enables image versioning and caching
- Deployment orchestration: Docker Compose on EC2 provides consistent runtime environment
- Secrets management: Environment files externalized, not committed to version control

**Next Steps:**
1. Containerize remaining services (Gateway, catalog, inventory, etc.)
2. Implement AWS Secrets Manager integration for production secrets
3. Evaluate runtime image optimization (Alpine/distroless) after validating stability
4. Add health checks and readiness probes for advanced orchestration
5. Plan ECS migration for container orchestration (future growth)

**Reference**: See [Deployment Strategy Architecture Decision](../architecture/decisions/deployment-strategy.md) for detailed rationale and design decisions.
