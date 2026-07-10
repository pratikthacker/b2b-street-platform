# Current Understanding

## Current Platform State

The platform is in an early-stage evolution phase.

The objective is to gradually evolve toward a scalable B2B commerce platform.

---

## Existing Capabilities

### Customer Experience

- Landing Page
- Client Portal

### API Layer

- API Gateway

### Order Domain

- Order Management

---

## Missing or Incomplete Capabilities

- Catalog Management
- Inventory Management
- Pricing Engine
- Promotions
- Seller Onboarding
- Payments
- Logistics
- Analytics

---

## Current Constraints

### Infrastructure - Service Deployment Status

#### Order Management (OM) - Containerized ✓
- **Dockerfile**: Runtime image only (`eclipse-temurin:21-jre`)
- **COPY pre-built** `app.jar` from `build/libs/`
- **docker-compose.yml**: Local development
- **docker-compose.prod.yml**: Production deployment
- **GitHub Actions**: Primary `docker-build.yml` workflow
- **Image Registry**: GHCR (ghcr.io/pratikthacker/easylyf-om)
- **Status**: Deployed to production

#### API Gateway - Legacy Deployment (Not Containerized)
- **Deployment**: SCP-based JAR deployment (legacy approach)
- **Workflows**: `deploy-staging.yml`, `deploy-production.yml`
- **Status**: Under development
- **Note**: Should be migrated to Docker pattern for consistency

#### UI Services (Landing Page, Client Portal)
- **Technology**: React/Vite
- **Deployment**: Static build to AWS S3/CloudFront
- **Status**: Under development

### CI/CD Pipeline Strategy

- **Modern Approach (OM reference implementation)**:
  1. Gradle builds `app.jar` with `./gradlew bootJar --build-cache`
  2. GitHub Actions creates Docker image using Docker Buildx
  3. Image pushed to GHCR
  4. Deployed to EC2 via SSH using `docker compose pull && docker compose up -d`

- **Legacy Approach (Gateway - to be migrated)**:
  1. GitHub Actions builds JAR with `./gradlew build`
  2. SCP JAR to EC2
  3. Execute deployment script on EC2

### Platform Maturity

- Limited domain modelling completed
- Platform architecture still evolving
- Containerization started with OM service (reference implementation)
- Gateway and UI services need Docker standardization
- AI-assisted SDLC approach under exploration

---

## Current Priorities

1. Define platform vision
2. Define business domains
3. Establish architecture principles
4. **Containerize remaining services (OM complete, Gateway pending)**
5. Create reusable AI workflows
6. Incrementally build platform capabilities

---

## Notes

This document intentionally captures current understanding rather than absolute truth.

Update frequently.

### Recent Updates (June 28, 2026)

- Documentation audit completed - all deployment information synchronized with implementation
- Dockerfile confirmed as runtime-only (not multi-stage)
- GitHub Actions `docker-build.yml` confirmed as PRIMARY production deployment pipeline
- GHCR (GitHub Container Registry) confirmed as image repository
- Docker Compose confirmed as EC2 orchestration mechanism
- Legacy JAR-based deployment workflows documented as secondary fallback
- All containerization and CI/CD documentation updated
