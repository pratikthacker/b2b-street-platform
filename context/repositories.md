# Repositories

## Overview

The platform consists of multiple independent repositories.

Each repository owns a specific responsibility while sharing common engineering standards defined in this repository.

---

## UI Landing

### Purpose
Marketing website and landing pages.

### Technology
* React
* TypeScript
* Vite

### Deployment
* Static build (npm run build)
* AWS CloudFront / S3

### Status
Under development.

---

## UI Client

### Purpose
Primary user-facing B2B web application.

### Technology
* React
* TypeScript
* Vite

### Deployment
* Static build (npm run build)
* AWS CloudFront / S3

### Status
Under development.

---

## API Gateway

### Purpose
Single entry point for frontend applications.

### Responsibilities
* Authentication
* Request routing
* API aggregation
* Cross-cutting concerns

### Technology
* Java 21
* Spring Boot 3.5.3
* Spring Cloud Gateway
* Gradle
* R2DBC (MySQL)

### Deployment
* **Current**: Legacy SCP-based JAR deployment
  - Workflows: `deploy-staging.yml`, `deploy-production.yml`
  - Builds JAR with `./gradlew build`
  - SCP JAR to EC2
  - Executes deployment script on EC2
* **Planned**: Docker containerization (not yet implemented)

### Runtime
* Port: 8080 (default)

### External Dependencies
* MySQL
* Other backend services

### Status
Under development.

**Note**: Gateway deployment currently uses legacy JAR-based approach. Docker containerization is planned for standardization with OM service.

---

## Order Management (OM)

### Purpose
Core backend service responsible for order management.

### Technology
* Java 21
* Spring Boot 3.5
* Gradle
* MySQL
* Liquibase
* Apache Lucene
* Ehcache
* OpenFeign

### Deployment
* **Current**: Modern Docker + Docker Compose + GitHub Actions
  - Workflow: `docker-build.yml` (primary)
  - Builds JAR with `./gradlew bootJar --build-cache`
  - Docker image: Runtime-only (`eclipse-temurin:21-jre`)
  - Image registry: GHCR (`ghcr.io/pratikthacker/easylyf-om`)
  - Orchestration: Docker Compose on EC2
  - Local dev: `docker compose up --build -d`
  - Production: `docker compose pull && docker compose up -d`

### Runtime
* Port: 8082
* Context Path: /om

### External Dependencies
* MySQL
* AWS S3 (product images)
* Google reCAPTCHA
* IRP APIs (e-invoice)

### Status
Containerized and deployed to production.

**Note**: This is the reference implementation for containerization. Other services should follow this pattern.

---

## Future Repositories

* Catalog
* Inventory
* Pricing
* Payments
* Notifications
* AI Services

---

## Deployment Strategy

### Current Pattern (OM Service)

1. **Separation of Concerns**
   - Gradle (GitHub Actions): Compiles and builds executable JAR
   - Docker: Packages pre-built JAR into container image
   - Reduces Docker build time and improves caching

2. **Artifact Repository**
   - GitHub Container Registry (GHCR) for image storage
   - Versioning by commit SHA and `latest` tag

3. **Orchestration**
   - Docker Compose for EC2 deployment
   - Environment variables from external `.env` file

4. **Secrets Management**
   - Environment files (`.env.prod`) not committed to Git
   - Located on EC2 instance
   - Future: AWS Secrets Manager integration

### Legacy Pattern (Gateway - To Be Migrated)

- SCP JAR to EC2
- Execute deployment script on EC2
- Not recommended for new services
- Should be migrated to Docker pattern

---

## Standardization Goals

1. All backend services should use Docker + Docker Compose deployment
2. All services should push images to GHCR for artifact repository
3. GitHub Actions should manage build, push, and deployment
4. Environment variables should be externalized, not committed
5. Local development should use Docker Compose for consistency
