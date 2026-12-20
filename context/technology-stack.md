# Technology Stack

Verified directly against repository build manifests (`build.gradle` and `package.json`).

## Backend

- **Language & Runtime**: Java 21
- **Core Service (`easylyf-om`)**: Spring Boot 3.5.0, Spring Cloud 2025.0.0, Spring Data JPA, Spring Validation, Spring Batch, Spring Retry, OpenFeign (`feign-hc5`), Springdoc OpenAPI 2.8.8, ModelMapper 3.2.3, Actuator, Gradle
- **API Gateway (`easylyf-gateway`)**: Spring Boot 3.5.3, Spring Cloud Gateway Server WebFlux (2025.0.0), Spring Security WebFlux, R2DBC MySQL (`io.asyncer:r2dbc-mysql`), JJWT 0.12.6, Passay 1.6.6, AWS SDK `socialmessaging`, Gradle

## Frontend

- **Client App (`b2b-street-client-ui`)**: SolidJS 2.0 RC, `@tanstack/solid-query` v6 RC, `@tanstack/solid-router` v2 RC, `@formisch/solid`, Valibot, Tailwind CSS v4, daisyUI 5, Axios, pdfmake, Vite 8, `vite-plugin-pwa`, TypeScript 5.9, `pnpm`
- **Landing Site (`b2b-street-landing-ui`)**: React 19, React Router 7, Jotai, Tailwind CSS v4, Vite 7, TypeScript 5.9

## Database & Migrations

- **Database**: MySQL
- **Migrations**: Liquibase (`easylyf-om`) with `spring.jpa.hibernate.ddl-auto: validate`

## Search & AI

- **Vector / Hybrid Search**: Qdrant (`io.qdrant:client:1.18.2`)
- **Embeddings**: Gemini embeddings via Spring AI (`spring-ai-starter-model-openai`, default model `gemini-embedding-2`, 768 dimensions)
- **Legacy Note**: Some `ProductService` method names still carry `Lucene` naming even though search is backed by Qdrant (`VectorSearchService`).

## Caching

- **Hibernate Second-Level Cache**: Ehcache 3.10.8 (JCache / JSR-107) in `easylyf-om`
- **Search Embedding Cache**: Configurable in-memory cache (`search.embedding.cache.max-entries`, default `5000`)

## Integrations

- **Storage / CDN**: AWS S3 SDK v2, CloudFront CDN
- **Push Notifications**: Firebase Admin SDK 9.4.3
- **E-Invoicing**: IRP APIs (configured with sandbox URL in `application.yml`)
- **Bot Protection**: Google reCAPTCHA

## Cloud, Containers & CI/CD

- **Cloud**: AWS EC2, AWS S3, AWS CloudFront
- **Containerization**: Docker + Docker Compose (`easylyf-om`; planned for `easylyf-gateway`)
- **CI/CD & Registry**: GitHub Actions, GitHub Container Registry (GHCR)
