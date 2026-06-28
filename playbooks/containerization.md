## Containerization Playbook

This playbook documents the containerization approach for the B2B Street platform and records decisions made while containerizing the Order Management (OM) service.

Goals
- Provide a reliable, reproducible local development environment using Docker
- Produce a Docker image suitable for deployment to AWS EC2 using Docker Compose
- Keep secrets externalized and never committed to source control

Decisions (Order Management)
- Multi-stage Dockerfile: build with `eclipse-temurin:21-jdk`, run with `eclipse-temurin:21-jre`.
- Build inside Docker using the project's Gradle wrapper so Docker becomes the standard build artifact.
- Do NOT include a database container in local compose; local development uses an external MySQL instance.
- Compose file will only run the OM service and will consume environment variables from an external `.env` file.

How to build and run (local)

1. Copy `easylyf-om/.env.example` to `easylyf-om/.env` and fill values.
2. From `easylyf-om` run:

```powershell
docker compose up --build -d
```

Notes on CI/CD
- Initial CI should only build and validate the Docker image.
- Recommended future pipeline:
  1. Build Docker image in GitHub Actions
  2. Push to GitHub Container Registry (GHCR) or Amazon ECR
  3. Deploy to EC2 using Docker Compose (or an orchestration layer)

Security
- Do not commit `.env` files or secrets. Use environment variables or a secrets manager for production (AWS Secrets Manager or SSM Parameter Store).

Open questions / next steps
- Evaluate producing a smaller runtime image (Alpine or distroless) after validating runtime behavior.
- Introduce healthchecks and readiness probes once a stable runtime image is selected.


