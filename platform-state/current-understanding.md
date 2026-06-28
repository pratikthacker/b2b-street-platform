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

### Infrastructure

- Containerization: In progress (OM service)
  - Dockerfile (multi-stage build with JDK/JRE)
  - docker-compose.yml for local development
  - GitHub Actions CI workflow for image validation
  - External database configuration (no MySQL container in compose)
- CI/CD: Dual pipeline in progress
  - Existing JAR-based deployments to EC2 (unchanged)
  - New Docker image builds validated in CI (non-blocking)
  - Future: Docker image push to registry and EC2 deployment via Compose

### Platform Maturity

- Limited domain modelling completed
- Platform architecture still evolving
- AI-assisted SDLC approach under exploration

---

## Current Priorities

1. Define platform vision
2. Define business domains
3. Establish architecture principles
4. **Containerize services for Docker-based deployment (in progress)**
5. Create reusable AI workflows
6. Incrementally build platform capabilities

---

## Notes

This document intentionally captures current understanding rather than absolute truth.

Update frequently.

### Recent Updates (June 26, 2026)

- Order Management service containerized (Dockerfile, docker-compose, GitHub Actions CI)
- Docker and Docker Compose marked as current infrastructure (moved from planned)
- CI/CD enhanced with image build validation (non-destructive, existing JAR deployments unchanged)
- Containerization playbook created; knowledge base synchronized
