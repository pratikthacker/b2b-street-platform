# Slice 1 — Implementation Design

This document records the coding plan and delivered implementation for [Slice 1](slice.md). Names below describe the implemented contracts; small naming changes may follow OM conventions without changing the behavior.

## Product decision superseding the delivered fee setting

The supplier-wide fee-responsibility field and UI described below were implemented and merged under an earlier decision. The current product decision supersedes that part: gateway-charge allocation is provider-account-managed, and B2B Street does not expose fee-bearer policy or calculate gateway fees. Slice 3 implementation planning must remove/deprecate the supplier-facing setting and its API/snapshot/capability references. Preserve the payment-policy terms and readiness behavior. If the provider API explicitly requires a fee-bearer input, keep the mapping inside that provider adapter and source it from server-only provider-connection configuration.

## 1. Scope and implementation gate

This slice implements supplier policy configuration, direct customer assignment, supplier-side policy discovery, and a provider-neutral gateway-readiness query. It does not change cart checkout or order lifecycle. Source implementation is complete; the local OpenAPI snapshot is refreshed and browser verification remains pending.

Implement in `easylyf-om`, add the supplier-role coarse gateway route, and add supplier UI. Refresh the OM OpenAPI snapshot from the running local OM instance after API changes. Slice 2 consumes the resolver during customer checkout and snapshots the effective terms on the order.

## 2. Domain language and terms

| Term | Meaning |
| --- | --- |
| Gateway readiness | Safe status showing whether B2B Street's system administrator configured and enabled usable gateway information for the supplier. It is checked first. |
| Payment policy | A named, reusable record containing payment terms. It can be assigned directly to multiple customers. It is not a group or membership container. |
| Direct policy assignment | The one policy selected on a supplier-customer relationship. Selecting another policy replaces the current assignment. |
| Supplier default | Broad terms that apply to customers with no direct policy assignment. This is stored separately from named policies. |
| System default | With a ready gateway and no explicit supplier default, `REQUIRED_UPFRONT` at 100%. With a non-ready gateway, `PAY_LATER` applies before saved policy settings are read. |

Phase 1 policy values:

- `PAY_LATER`: no gateway payment is required; place the order directly.
- `REQUIRED_UPFRONT`: a gateway payment is required. Store `requiredUpfrontPercentage` as a whole number from 1 through 100. The default is 100, meaning full order value. A lower number means the minimum amount due during checkout.

Do not represent optional payment as `PAY_LATER` with a boolean or null convention. A later phase can add a separate optional-full-payment term and customer choice flow.

## 3. Readiness-first resolution contract

The resolver checks gateway readiness before supplier settings, customer assignments, or payment terms:

1. If the supplier gateway is not ready, return effective `PAY_LATER` with source `GATEWAY_NOT_READY`. Do not apply a saved customer policy or broad supplier default. Checkout follows the existing direct order-placement path. Supplier payment-setting write actions are unavailable.
2. If the gateway is ready and the customer has a direct active policy, use that policy's terms.
3. Otherwise, if the supplier has explicitly configured broad default terms, use them.
4. Otherwise, use `REQUIRED_UPFRONT` at 100%, with source `READY_GATEWAY_SYSTEM_DEFAULT`.

Use one immutable application value, proposed name `ResolvedPaymentPolicy`, with policy terms, source, optional policy ID/name, and gateway readiness. Slice 2 should consume this result instead of duplicating precedence logic.

| Gateway ready? | Direct policy | Explicit supplier default | Effective policy |
| --- | --- | --- | --- |
| No | Any saved value | Any saved value | `PAY_LATER`; saved settings are dormant. |
| Yes | Active policy exists | Any value | Direct policy terms. |
| Yes | None | Set | Supplier-wide terms. |
| Yes | None | Unset | `REQUIRED_UPFRONT` at 100%. |

Saved supplier defaults and direct assignments remain dormant while the gateway is not ready. If readiness returns, saved values become applicable again for future checkouts. Readiness changes do not rewrite existing order snapshots.

## 4. Persistence model

Use payment-specific persistence, not new columns in `CompanySettings`.

### `payment_policy`

This is a reusable policy record, not a group table:

| Field | Rule |
| --- | --- |
| `id` | Generated primary key. |
| `tenant_id` | Required and annotated with `@TenantId`, consistent with OM entities. |
| `supplier_id` | Required owning company. |
| `name` | Trimmed, nonblank, at most 255 characters; unique per tenant and supplier. |
| `description` | Optional, at most 500 characters. |
| `policy_type` | `PAY_LATER` or `REQUIRED_UPFRONT`. |
| `required_upfront_percentage` | For `REQUIRED_UPFRONT`, normalize omitted value to 100 and persist an integer 1–100; null for `PAY_LATER`. |
| `active` | Required boolean; new policies are active. |
| `version` | Optimistic-lock version for concurrent edits. |

A policy may be assigned to multiple customer relationships. A customer does not become a member of a group; the relationship points directly to its one current policy.

### `company_supplier_customer.payment_policy_id`

Store the direct assignment on the existing supplier-customer relationship. That table already has a unique tenant/supplier/customer relationship and owns supplier-specific customer terms such as default freight term and transporter. The nullable policy reference structurally permits one direct policy per customer per supplier.

Always resolve the relationship by authenticated supplier ID and requested customer ID, then verify the target policy belongs to the same supplier before saving. Do not accept supplier ID from the request body. The DB foreign key protects policy existence; the service ownership check protects supplier scope.

### `supplier_payment_settings`

One row per supplier, created lazily when an explicit supplier default is saved:

| Field | Rule |
| --- | --- |
| `tenant_id` | Required tenant key and Hibernate tenant scope. |
| `supplier_id` | Primary key/one-to-one company foreign key. |
| `default_policy_type` | Nullable. Null means the ready-gateway system default applies. Explicit values are `PAY_LATER` or `REQUIRED_UPFRONT`. |
| `default_required_upfront_percentage` | Null for no explicit default and `PAY_LATER`. For explicit `REQUIRED_UPFRONT`, normalize omitted value to 100 and persist 1–100. |
| `version` | Optimistic-lock version for concurrent settings updates. |

If no row exists, GET settings returns effective defaults without inserting a row. Do not store the implicit `REQUIRED_UPFRONT 100%` system default as an explicit supplier choice; that preserves its source and lets the supplier choose an override later.

### Policy deactivation

- Do not hard-delete policies in Phase 1.
- Deactivation is allowed only when no supplier-customer relationship is directly assigned to the policy.
- Return a clear conflict response if assignments remain. The supplier must clear or replace them first.
- An inactive policy cannot be assigned, edited for terms, or resolved. It remains available for historical references if needed.
- Supplier default terms live in settings rather than a payment policy record, so deactivating a named policy cannot change the broad default.

### Indexes and migration

- Unique `(tenant_id, supplier_id, name)` for policy names.
- Index policies by `(tenant_id, supplier_id, active)` for supplier list queries.
- Index `company_supplier_customer.payment_policy_id` for count/filter and deactivation queries.
- Supplier settings primary/unique key on supplier within tenant.
- Add Liquibase SQL migration after the current latest numbered change. The relationship column is nullable and settings rows are not backfilled.
- Match JPA nullability, lengths, enum strings, and index/constraint names to the migration; `hibernate.ddl-auto: validate` must succeed.

## 5. Validation and transaction rules

- Normalize policy names with trim; reject blank names and names longer than 255 characters. Name uniqueness is per supplier and tenant. Report duplicate-name conflicts clearly.
- Reject unknown policy enum values.
- `PAY_LATER` requires a null percentage. For `REQUIRED_UPFRONT`, normalize an omitted percentage to 100; reject any provided value outside the integer range 1 through 100.
- Explicit supplier default follows the same paired validation and normalization. Persist a concrete 100 so policy and settings responses are unambiguous.
- Policy create/edit/deactivate, supplier-default changes, and direct assignment writes require ready gateway configuration. When not ready, deny supplier-side writes with stable safe error `GATEWAY_NOT_READY`; retain existing policy rows unchanged.
- Policy terms use `PUT` as a complete validated value; a null or blank description clears the optional description. The active flag uses a separate `PATCH`; inactive policies cannot be edited for terms or assigned.
- A direct assignment write resolves the supplier-customer relationship in supplier scope, verifies the target policy belongs to that supplier and is active, and replaces the current assignment in one transaction.
- Clearing a direct assignment makes the customer inherit the explicit supplier default or ready-gateway system default when the gateway is ready.
- Policy deactivation checks direct assignment count in the same transaction as the status update. Prevent races with a row lock or guarded update so a concurrent assignment cannot leave an inactive policy referenced.
- Use `@Version` on policy/settings records for lost-update protection.
- Use grouped count/filter queries for policy/customer lists; do not call customer APIs once per policy.

## 6. Supplier API contract

These endpoints are supplier-facing and permission-checked. They may expose policy configuration and safe readiness because they serve supplier management. Customer checkout must not call them.

| Operation | Request/response | Behavior |
| --- | --- | --- |
| `GET /payment-policies/settings` | `SupplierPaymentSettingsResponse` | Returns safe gateway readiness, explicit broad default if any, and count of linked customers without a direct policy. It does not insert a row. |
| `PUT /payment-policies/settings` | Full `SupplierPaymentSettingsRequest` -> response | Replaces broad default terms. Available only when the gateway is ready. Required upfront percentage defaults to 100. A null policy type clears the explicit default. |
| `GET /payment-policies` | `PaymentPolicyResponse[]` | Includes terms, active state, and grouped direct-customer count. |
| `POST /payment-policies` | `PaymentPolicyRequest` -> response | Creates one reusable named policy; available only when the gateway is ready. |
| `PUT /payment-policies/{policyId}` | Full `PaymentPolicyRequest` -> response | Replaces all policy terms as one validated value; omitted required-upfront percentage normalizes to 100. |
| `PATCH /payment-policies/{policyId}/active` | `{ "active": boolean }` -> response | Activates or deactivates the policy. Deactivation returns HTTP 409 while customers are assigned. |
| `GET /payment-policies/customers/{customerId}` | `CustomerPaymentPolicyResponse` | Returns only this supplier's direct assignment, or null assignment fields. |
| `PUT /payment-policies/customers/{customerId}` | `{ "policyId": long | null }` -> response | Assigns/replaces one direct policy or clears it when null. Requires a linked customer, same-supplier active policy, and gateway readiness. |

Record shapes:

```text
PaymentPolicyRequest(name, description, policyType, requiredUpfrontPercentage)
PaymentPolicyResponse(id, name, description, policyType, requiredUpfrontPercentage, active, directCustomerCount)
SupplierPaymentSettingsRequest(defaultPolicyType, defaultRequiredUpfrontPercentage)
SupplierPaymentSettingsResponse(gatewayReadiness, customersInheritingDefaultCount, defaultPolicyType, defaultRequiredUpfrontPercentage)
CustomerPaymentPolicyRequest(policyId)
CustomerPaymentPolicyResponse(customerId, assignedPolicyId, assignedPolicyName, assignedPolicyType, assignedRequiredUpfrontPercentage)
```

Use Java records and explicit mappers. Do not add `@JsonView`. Do not accept tenant ID, supplier ID, gateway credentials, or editable gateway readiness in supplier request DTOs. The current controller path is `/payment-policies`; the gateway forwards `/om/payment-policies/**` through its supplier-role coarse guard. OM enforces supplier company scope and `PAYMENT_POLICY_VIEW` / `PAYMENT_POLICY_MANAGE`.
## 7. Customer API boundary

Customer cart and checkout APIs expose only what a customer needs to complete the order. Slice 2 owns the actual customer response contract; use a small action/amount shape such as:

```text
CustomerCheckoutPaymentAction(checkoutAction, amountDueNow, currency)
checkoutAction = PLACE_ORDER | PAY_ONLINE
```

Do not return `gatewayReady`, supplier payment policy IDs or names, supplier default terms, whether a policy was directly assigned or inherited, fee configuration, or supplier settings. When gateway readiness is false, the customer gets the ordinary existing direct checkout path and no gateway configuration explanation. If payment is required and the gateway is ready, the response gives only the required checkout action and amount.

Supplier management routes remain separate, supplier-role-gated, and Owner-permission-checked in OM. The customer UI must not call `/payment-policies` supplier endpoints.

## 8. Supplier customer filtering and counts

Use the one supplier Payment Policies screen plus the existing supplier customer list/menu:

- Payment Policies screen: broad default panel and one table of named policies. Show each policy's directly assigned customer count. Selecting the count navigates to the existing customer page with the policy filter applied.
- Existing customer menu/detail: add “Assign payment policy” with a single-select control. Selecting a policy replaces the current direct assignment. “Use supplier default” clears it.
- Existing customer list (`GET /company/customer`): extend `SearchCompanyDto` with `paymentPolicyId` and a mutually exclusive `withoutAssignedPaymentPolicy` filter. The latter finds customers with no direct policy; they use the broad/system default while the gateway is ready and the pay-later path while it is not.
- Policy summary query returns counts grouped by policy ID. Supplier settings returns `customersInheritingDefaultCount` for relationships whose direct policy is null. Do not add N+1 calls.
- Policy counts are direct assignments. The default panel separately shows how many customers have no direct policy. When gateway is ready, they use the supplier/system default; when not ready, they use the pay-later checkout path. Do not merge these counts ambiguously.
- When gateway is not ready, the policy page shows safe gateway readiness first, disables policy/default changes, marks saved settings dormant, and explains that checkout currently follows pay later. Existing policy data is retained.
- When gateway is ready, show the automatic default `Require 100% upfront` if the supplier has not set an explicit default. Supplier may change it to pay later or a required percentage.
- Keep the filter and count interactions responsive on desktop and mobile.

## 9. Gateway readiness and provider-managed charges

Payment policy says what the supplier requires only while gateway collection is enabled. B2B Street system administration owns provider configuration. Do not add a duplicate payment-enabled boolean to `CompanySettings`.

Use a provider-neutral capability port, for example `SupplierPaymentCapabilityService`, with safe fields such as:

- readiness state (`READY`, `NOT_CONFIGURED`, `DISABLED`, or another small stable enum);

`READY` means admin credentials/configuration exist and are enabled for use. If readiness is not `READY`, checkout resolves `PAY_LATER`; supplier policy settings cannot be changed and saved policy values are dormant. If readiness returns, stored policy settings apply again. Gateway-charge allocation is provider-account-managed and does not belong in the supplier payment capability contract. Slice 3 confirms whether the provider API explicitly requires a fee-bearer input; if required, the adapter obtains it from server-only provider-connection configuration.

The safe readiness query is shared by supplier UI and checkout. Never let the client determine readiness or force the pay-later/required branch.

## 10. Authorization and tenant isolation

- Add `PAYMENT_POLICY_VIEW` and `PAYMENT_POLICY_MANAGE` permission values. Initial access remains owner-only under existing `PermissionServiceImpl`; distinct permissions let the model split to roles later.
- Every supplier operation gets supplier scope from `CompanyService.getCompanyOfUser()` and validates permission for that supplier ID.
- Read/update a policy by `(policyId, supplierId)`; never load by ID alone and trust request supplier data.
- Resolve customers through `SupplierCustomerRepository.findBySupplierIdAndCustomerId(authenticatedSupplierId, customerId)` before assignment or supplier-facing detail views.
- Keep `@TenantId` on new entities and use tenant-aware keys/indexes. Test cross-supplier access within a tenant and tenant isolation.
- Add a coarse `/om/payment-policies/**` supplier-role rule in `easylyf-gateway`. OM remains responsible for Owner permission and company-scoped checks.
- Do not expose gateway credentials or sensitive admin data. Supplier readiness response contains only safe status/reason codes; customer responses omit readiness entirely.

## 11. Code organization proposal

Add a dedicated domain package such as `com.easylyf.om.paymentpolicy` with:

- `entity`: payment policy and supplier settings; add the optional policy association on `CompanySupplierCustomer` if JPA ownership/query patterns support it cleanly.
- `repository`: supplier-scoped policy queries, relationship assignment updates, grouped counts, customer filters, and settings lookup.
- `dto`: supplier request/response records only; customer checkout DTOs remain owned by the cart/order slice.
- `mapper`: explicit supplier DTO and effective-policy mapping.
- `service`: policy management and `EffectivePaymentPolicyResolver` with readiness-first precedence.
- `controller`: supplier policy endpoints.
- New permission enum values; continue using existing `PermissionService`.

Keep provider adapters out of this package; consume a provider-neutral capability interface.

## 12. Focused verification plan for implementation

Add focused tests when coding; do not run or create tests as part of this documentation-only refinement.

1. Gateway not ready short-circuits policy resolution to `PAY_LATER`, even if a saved customer policy or supplier default requires payment.
2. Supplier policy writes and assignments are rejected safely while the gateway is not ready; existing settings remain unchanged.
3. With ready gateway and no explicit supplier default or customer assignment, every customer resolves to `REQUIRED_UPFRONT 100%`.
4. Explicit supplier default `PAY_LATER` or required percentage applies to all customers without a direct policy.
5. A direct customer policy overrides supplier default when ready; clearing it inherits supplier default/system default.
6. Assigning a second policy replaces the first; no customer can have two effective direct policies.
7. Policy validation checks name, type, and percentage; `PAY_LATER` rejects percentage, and required-upfront defaults missing percentage to 100 while rejecting out-of-range values.
8. Duplicate policy names are rejected per supplier while another supplier can use the same name.
9. A policy cannot be deactivated while directly assigned; after references are removed it can be deactivated and cannot be reassigned.
10. Supplier policy list returns accurate grouped direct-assignment counts; customer list filters by a specific policy and by unassigned/inheriting-default.
11. Customer-facing checkout DTO contains only checkout action/amount and never policy IDs/names/source or gateway readiness.
12. Cross-supplier policy/customer identifiers are denied/not found without leaking data.
13. No settings row returns the correct readiness-driven broad default without inserting a row.
14. No supplier/customer fee-bearer configuration or gateway-fee calculation is exposed by the policy contract.
15. Concurrent updates do not silently overwrite newer policy/settings state; assignment replacement is transactionally consistent.
16. Liquibase migration and JPA entities match with `ddl-auto: validate`.
17. Gateway coarse route allows supplier role and leaves company/Owner scope to OM.

## 13. Coding sequence

1. Add migration and JPA entities/repositories, including tenant and supplier-scoped constraints.
2. Add supplier settings/policy DTO records and explicit mappers.
3. Add readiness-first resolver, company-scoped permissions, policy lifecycle, direct assignment, and supplier default operations.
4. Add safe capability port integration for gateway readiness only.
5. Add supplier controller endpoints and OpenAPI descriptions.
6. Extend the existing supplier customer list filter/count query and add supplier customer-menu assignment API wiring.
7. Add gateway coarse supplier route.
8. Add one supplier Payment Policies screen, customer-menu assignment, customer policy filter, and count-to-filter navigation.
9. Add focused tests, update API snapshot from local OM, run applicable backend/UI checks, then review the diff.

## 14. Carry-forward to Slice 2

Slice 2 must use the shared readiness-first resolver. If the gateway is not ready, keep today's direct `PAY_LATER` order flow and do not create a payment attempt. If ready, resolve direct customer policy, explicit supplier default, or implicit `REQUIRED_UPFRONT 100%`, then snapshot effective terms/source inside checkout's transaction.

Customer-facing API responses must not reveal the readiness flag, policy name/ID, default-vs-assigned source, or supplier settings. Return only the checkout action and amount the customer needs. Order pricing/tax calculations remain unchanged.

The precise booking amount and currency rounding rule remain open in the parent specification; they do not block policy CRUD, readiness gating, counts, or filters.

## 15. Implementation status and repository map

Implementation has been approved and current source changes cover:

- `easylyf-om`: `paymentpolicy` entities, records, mapper, capability port, readiness-first `EffectivePaymentPolicyResolver`, service/controller, authorization permissions, customer search filter, relationship locking, and Liquibase change `040-supplier-payment-policies.sql`.
- `easylyf-gateway`: coarse supplier-role gate for `/om/payment-policies/**`.
- `b2b-street-client-ui`: supplier Payment Policies screen, existing customer list policy/count filter, and a Payment policy tab on supplier customer detail.

The authoritative gateway configuration service is not present in the current repositories. `PaymentCapabilityConfiguration` therefore supplies a conditional safe fallback that reports `NOT_CONFIGURED`. It blocks policy/default/assignment writes and makes checkout resolution `PAY_LATER` until the later admin gateway configuration slice provides a real supplier-scoped `SupplierPaymentCapabilityService` bean. Do not make this fallback report `READY` through a client flag or `CompanySettings`.

The UI type-check, targeted Oxlint, targeted Prettier checks, and production build passed using installed local package binaries. The prescribed `pnpm` command is unavailable in this shell; equivalent local TypeScript, Oxlint, and Prettier binaries were invoked directly. The current UI OpenAPI snapshot was downloaded from `http://localhost:8082/om/v3/api-docs` and parsed successfully. The supplier browser pass at `http://localhost:5000/app` verified the gateway-not-configured policy page, disabled policy controls, inherited-customer filter/count navigation, and customer policy tab at desktop and 390px viewport widths; no payment-page console errors appeared. Policy creation and direct assignment could not be tested because the capability adapter safely reports `NOT_CONFIGURED`. Backend Gradle verification was not completed: an initial compile could not start because Windows failed to load `native-platform.dll`, and the user then instructed us to skip Gradle compilation. No automated backend test suite was added or run in this slice.
