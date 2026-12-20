# Current Understanding

## Platform State

B2B Street is an early-stage B2B commerce platform running on a single production AWS EC2 server (no separate dev/QA environment), evolving incrementally toward both dedicated supplier storefronts and a shared multi-supplier marketplace on a single codebase.

---

## Implemented Modules

### Frontend
- **`b2b-street-landing-ui`**: React 19 / Vite 7 marketing site.
- **`b2b-street-client-ui`**: SolidJS 2.0 RC / Vite 8 / Tailwind v4 / daisyUI 5 B2B web app (supplier admin & buyer storefront).

### API Layer
- **`easylyf-gateway`**: Spring Cloud Gateway Server WebFlux (`:8080`) handling JWT validation, tenant header forwarding, and coarse role checks.

### Core Backend (`easylyf-om`, `:8082/om`)
Existing domain packages verified in `src/main/java/com/easylyf/om`:
- Catalog & Products (`brand`, `catalog`, `category`, `product`, Excel batch import)
- Pricing & Promotions (`pricelist`, `pricing`, `offer`)
- Ordering & Fulfillment (`cart`, `order`, `invoice`, `irp` sandbox config, `transport`)
- Inventory (`inventory`)
- Company, Customer & Auth (`company`, `customer`, `authorization`, `admin`, `backoffice`)
- Analytics, Search & Notifications (`dashboard`, `search` via Qdrant + Gemini embeddings, `notification` via Firebase, `s3`, `upi`)

---

## Deployment Status

| Service | Deployment Pattern | Notes |
|---|---|---|
| `easylyf-om` | Docker + GHCR + Docker Compose on EC2 | Reference containerization pattern |
| `easylyf-gateway` | Legacy JAR deployment (`deploy-staging.yml`, `deploy-production.yml`) | Docker migration planned |
| `b2b-street-client-ui` | Static/SSR Vite build | Behind CloudFront / Nginx |
| `b2b-street-landing-ui` | Static Vite build | AWS S3 / CloudFront |

---

## Note

This document captures verified current state only — update it when major architecture, stack, or deployment changes land.
