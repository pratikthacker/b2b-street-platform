# Integration Map

High-level runtime request and external dependency map derived from `application.yml`, `SecurityWebConfig`, and repository structure.

```mermaid
flowchart LR
    Browser["Browser (Client / Landing UI)"] --> CF["AWS CloudFront"]
    CF --> Nginx["Nginx (EC2 Reverse Proxy)"]
    Nginx -->|"Static / SPA"| ClientUI["b2b-street-client-ui / landing-ui"]
    Nginx -->|"/api/* + tenant header"| GW["easylyf-gateway (:8080)"]
    GW -->|"R2DBC MySQL"| MySQL["MySQL"]
    GW -->|"JWT + role gate (/om/**)"| OM["easylyf-om (:8082/om)"]
    OM --> MySQL
    OM --> Qdrant["Qdrant (:6333)"]
    OM --> Gemini["Gemini Embeddings API (OpenAI-compat)"]
    OM --> S3["AWS S3 (product & secure buckets)"]
    S3 --> ImgCDN["CloudFront Media CDN"]
    OM --> Firebase["Firebase Admin (Push Notifications)"]
    OM --> IRP["IRP E-Invoice API (Sandbox configured)"]
    OM --> Recaptcha["Google reCAPTCHA"]
```

## Key Integration Boundaries

- **Tenant Resolution**: Nginx determines and forwards the tenant header to `easylyf-gateway`, which forwards it to `easylyf-om` (`multitenancy.default-tenant-id: marketplace`). Frontend clients call the tenant domain/subdomain and must not manage tenant headers.
- **Authentication & Authorization**: `easylyf-gateway` validates JWTs and enforces coarse role gates (e.g., `SUPPLIER_ROLE`). `easylyf-om` enforces company-scoped permissions via `PermissionService`.
- **Media URLs**: Product images are stored in AWS S3 under `<company_id>/products/<category_slug>/<product_handle>/<filename>` and served via CloudFront CDN (`aws.s3.cdnHost`).
- **Search**: `easylyf-om` calls Gemini embeddings (`spring.ai.openai.*` configured with Gemini base URL) and queries Qdrant (`qdrant.base-url`, `qdrant.collection`) via `QdrantFeignClient`.
- **API Docs**: Springdoc OpenAPI is served behind `/api/om` (`https://b2bstreet.in/api/om`, `https://kharawalas.b2bstreet.in/api/om`, `http://localhost:8082/om`).
