# API Standards

## Design & Contracts

- **REST-first** under service context path (`/om/...` routed externally via `/api/om/...`).
- **DTOs over `@JsonView`**: Do **not** add `@JsonView` to new endpoints or enhancements. Use separate endpoints + Java `record` DTOs + explicit mappers (or MapStruct). Leave untouched legacy `@JsonView` code in place for gradual deprecation.
- **Validation**: Apply Jakarta Bean Validation (`@Valid`) on request bodies.
- **`PATCH` Partial Updates**: Omitted fields must preserve existing values; never silently overwrite omitted fields with DTO defaults (e.g., `0`).
- **Avoid N+1 API Fan-Out**: Prefer returning summary counts (via `GROUP BY`) and derived display metadata (e.g., `appliedPriceListId` / `appliedPriceListName`) directly from backend endpoints instead of requiring the UI to issue per-item or per-group follow-up requests.
- **Errors**: Return consistent HTTP status codes and safe messages (`server.error.include-stacktrace: never`, `include-message: never`). Use `403 Forbidden` for authenticated authorization failures.

## Authorization & Multi-Tenancy

- **Two-layer posture**:
  - `easylyf-gateway`: Coarse role gates (e.g., `SUPPLIER_ROLE` on `/om/pricelist/**`, `/om/dashboard/**`, `/om/batch/**`, `/om/inventory/**`).
  - `easylyf-om`: Fine-grained, company-scoped permissions via `PermissionService` (`Permission` enum: `INVENTORY_VIEW`, `INVENTORY_UPDATE`, `STOCK_ENTRY_CREATE`, `PRODUCT_UPDATE`, `PRICE_UPDATE`, `ORDER_UPDATE`, `COMPANY_SETTINGS_UPDATE`, `USER_MANAGEMENT`, `DASHBOARD_VIEW`, `PRICE_LIST_VIEW`, `PRICE_LIST_MANAGE`).
- Design OM authorization assuming future marketplace users will hold multiple roles simultaneously.
- **Tenant Header**: Managed by Nginx → `easylyf-gateway` → `easylyf-om`. Frontend clients must not set or manage tenant headers manually.

## OpenAPI / Swagger

- Springdoc OpenAPI serves docs at `/api/om/v3/api-docs` with configured proxy server URLs:
  - `https://b2bstreet.in/api/om`
  - `https://kharawalas.b2bstreet.in/api/om`
  - `http://localhost:8082/om`
- Document non-obvious payloads and fields clearly for frontend consumers.
