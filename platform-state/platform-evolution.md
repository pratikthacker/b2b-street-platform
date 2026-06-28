# Platform Evolution

## Current State

Current repositories:

- UI Landing Page
- UI Client
- API Gateway
- Order Management

Current architecture:

- Spring Boot
- React
- PostgreSQL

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

### Containerization (In Progress)

**Current (June 26, 2026):**
- Order Management (OM) service containerized
- Dockerfile: Multi-stage build (JDK build stage, JRE runtime)
- Docker Compose: Local development setup (OM service, external database)
- GitHub Actions: Image build validation on push/PR (non-blocking)
- Configuration: Externalized via .env (no secrets committed)

**Next Steps:**
1. Validate runtime behavior on EC2 (after Docker Desktop setup complete)
2. Containerize remaining services (Gateway, catalog, inventory, etc.)
3. Push validated images to container registry (GHCR/ECR)
4. Implement Docker-based EC2 deployment (Compose on target instances)
5. Optimize runtime images (evaluate Alpine/distroless after validating stability)

**Rationale:**
- Docker-first deployment enables consistency across development, staging, production
- Incremental CI/CD: existing JAR-based deployments remain functional during transition
- External database configuration supports both local dev and AWS RDS
