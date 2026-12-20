# Repositories

Each repository owns a specific responsibility while sharing standards and domain rules defined in `b2b-street-platform`.

---

## `b2b-street-landing-ui` (UI Landing)

- **Purpose**: Marketing website and landing pages.
- **Stack**: React 19, React Router 7, Jotai, Tailwind CSS v4, Vite 7, TypeScript 5.9.
- **Build**: `npm run build` (`tsc -b && vite build --mode production`).
- **Deployment**: Static assets served via AWS S3 / CloudFront.

---

## `b2b-street-client-ui` (UI Client)

- **Purpose**: Primary B2B web application (supplier admin & buyer storefront).
- **Stack**: SolidJS 2.0 RC (`solid-js`, `@solidjs/web`), `@tanstack/solid-query` v6 RC, `@tanstack/solid-router` v2 RC, `@formisch/solid`, Valibot, Tailwind CSS v4, daisyUI 5, Axios, pdfmake, Vite 8, `vite-plugin-pwa`, TypeScript 5.9, `pnpm` (`packageManager: pnpm@12.16.1`).
- **Build & Checks**: `pnpm typecheck`, `pnpm build`, `pnpm format:check` (repo-level Solid 2.0 conventions live in `b2b-street-client-ui/AGENTS.md`).
- **Deployment**: Static/SSR build via Vite, served behind CloudFront / Nginx.

---

## `easylyf-gateway` (API Gateway)

- **Purpose**: Reactive single entry point for API traffic.
- **Responsibilities**: JWT validation, tenant header forwarding, coarse role-based route gating, request routing.
- **Stack**: Java 21, Spring Boot 3.5.3, Spring Cloud 2025.0.0 (`spring-cloud-starter-gateway-server-webflux`), Spring Security WebFlux, R2DBC MySQL (`io.asyncer:r2dbc-mysql`), JJWT `0.12.6`, AWS SDK `socialmessaging`, Passay `1.6.6`, Gradle.
- **Runtime**: Port `8080` (default).
- **Deployment**:
  - Current workflows: `deploy-staging.yml`, `deploy-production.yml` (JAR-based deployment).
  - Planned: standardize on Docker + GHCR + Docker Compose pattern used by `easylyf-om`.

---

## `easylyf-om` (Order Management)

- **Purpose**: Core backend monolith covering B2B commerce domains (`admin`, `authorization`, `backoffice`, `brand`, `cart`, `catalog`, `category`, `company`, `customer`, `dashboard`, `inventory`, `invoice`, `irp`, `notification`, `offer`, `order`, `pricelist`, `pricing`, `product`, `s3`, `search`, `transport`, `upi`).
- **Stack**: Java 21, Spring Boot 3.5.0, Spring Cloud 2025.0.0, Spring Data JPA, Spring Validation, Spring Batch + Apache POI / `spring-batch-excel` / `jxls-poi`, Spring Retry, OpenFeign (`feign-hc5`), Springdoc OpenAPI `2.8.8`, ModelMapper `3.2.3`, MySQL (`mysql-connector-j`), Liquibase, Hibernate JCache + Ehcache `3.10.8`, Qdrant (`io.qdrant:client:1.18.2`), Spring AI `1.1.0` (`spring-ai-starter-model-openai` configured for Gemini embeddings), AWS S3 SDK v2, Firebase Admin `9.4.3`, Actuator, Gradle.
- **Runtime**: Port `8082` (default), context path `/om`.
- **Packaging**: `bootJar` outputs `app.jar`.
- **Deployment**: Docker runtime image (`eclipse-temurin:21-jre`) built via GitHub Actions, pushed to GHCR (`ghcr.io/pratikthacker/easylyf-om`), orchestrated via Docker Compose on AWS EC2 with externalized `.env` config.

---

## `b2b-street-platform` (Knowledge Base & SDLC)

- **Purpose**: Spec-driven development knowledge base, architecture decisions, domain rules, engineering standards, agent specs, and workflow templates.
