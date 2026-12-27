# Supplier Direct Payment Gateway — Phase 1 Specification

## Status

Product and architecture decisions recorded so far are summarized below. Slice 1 policy management has been implemented and is ready for review. The UI OpenAPI snapshot has been refreshed from the local OM service, and the browser pass verified the gateway-not-configured flow. Ready-gateway policy editing remains unverified because the local capability adapter reports `NOT_CONFIGURED`. Slices 2–4 remain planned. The [integrated slices](phase-1-slices/README.md) are the delivery plan. This specification is canonical when a slice is unclear; update both together when a refinement changes an accepted decision.

## 1. Product Goal

Let a customer pay for a supplier's cart order through a payment provider when the supplier requires payment during checkout. If the supplier allows pay later, the customer can place the order without B2B Street requiring an online payment. Customer funds settle directly to the supplier.

## 2. Phase 1 Scope

### In scope

- Customer cart checkout only.
- Easebuzz is the phase-one payment provider. The provider adapter boundary remains open for additional providers in later phases.
- Named payment policies define reusable terms and are assigned directly to customers; each customer has at most one assigned policy. Other customers use the supplier-wide default policy. Phase 1 terms are pay later or required upfront payment (full amount or a configured minimum percentage); optional online payment is deferred to a future phase.
- For pay-later terms, B2B Street places the order through the existing direct checkout path without collecting or tracking subsequent payment.
- Supplier payment-attempt expiry after a configurable duration. Expiry of a required unpaid upfront attempt automatically cancels the order and shows the reason to customer and supplier.
- One supplier-wide payment gateway fee responsibility setting, subject to provider capability and applicable payment-method rules. It is not configured per customer or group.
- B2B Street system-admin management of supplier gateway credentials. Initial credential provisioning may use controlled database operations; no public credential-management API is required for the first rollout.
- Durable payment and order records, webhook processing, signature verification, retries, and operational reconciliation.
- Payment module boundaries that support additional providers and later extraction from the OM module monolith.

### Out of scope

- Payment collection for supplier-created orders (design for a later extension, but no phase-one UI or flow).
- Platform collection, escrow, or split settlement.
- Credit limits, credit periods, due-date calculation, accounts receivable, and automated or manual tracking of any amount paid outside B2B Street.
- Manual cancellation before capture, refund workflows, partial refunds, chargebacks, and supplier settlement payouts beyond recording provider status needed for reconciliation. These need separate stories/spec decisions before a later release if required.
- Multiple provider selection or automatic fallback in checkout. The model should allow more providers later; phase one integrates one provider only.

## 3. Actors

- Customer user: submits a cart order and pays the required upfront amount when policy requires it.
- Supplier owner: initially manages payment policy and fee responsibility; permission checks should allow later decomposition into supplier roles.
- B2B Street system administrator: provisions and manages supplier gateway configuration.
- Payment provider: creates payment orders, presents enabled payment methods, and reports results via signed callback/webhook.

## 4. Proposed Product Model

### 4.1 Supplier payment policy

Each supplier can configure one broad default payment policy for every customer without a direct policy assignment. A supplier can create named reusable payment policies and assign them directly to one or more customers who need terms different from that broad default. A customer can be assigned to at most one policy. Policies are term records, not customer groups.

Phase 1 policy terms are `PAY_LATER` and `REQUIRED_UPFRONT`. Required upfront payment uses a whole-number percentage from 1 through 100; its default is 100, meaning full order value, while a lower percentage means the minimum amount due at checkout. Phase 1 does not let a customer elect to pay online under `PAY_LATER`; checkout places that order directly using today's pay-later behavior. A later phase may add a separate optional-full-payment term without changing the meaning of either Phase 1 term.

Before supplier payment settings or checkout terms apply, check safe gateway readiness. Ready means B2B Street's system administrator configured and enabled a usable gateway for that supplier. When it is not ready, payment-related supplier configuration is unavailable and checkout uses `PAY_LATER` with today's direct order placement, regardless of saved policies or supplier defaults. Keep saved values dormant so they can apply again if gateway readiness returns.

When the gateway is ready, resolve terms by direct customer policy, then explicit supplier-wide default, then the implicit system default of `REQUIRED_UPFRONT` at 100%. The supplier can explicitly choose `PAY_LATER` or `REQUIRED_UPFRONT` with a 1–100% amount as its broad default. A customer has one direct policy assignment and there is no priority-based resolution.

Easebuzz readiness is derived from B2B Street system-admin-managed gateway configuration and safe provider metadata; do not add a second supplier-editable gateway-enabled flag to `CompanySettings`.

### 4.2 Amount and lifecycle semantics

- Order value is calculated by existing OM pricing logic and is not changed by payment processing.
- When online payment is required, the provider charge is the full order amount or the supplier-configured upfront percentage, calculated from the persisted order total using a documented currency rounding rule.
- Gateway fee, if any, is a separately itemized payment amount and does not alter product, tax, freight, or order value fields.
- A payment-required checkout creates a durable order/payment obligation before redirecting to provider checkout. It must not be treated as supplier-fulfillable until the required upfront amount is confirmed.
- Gateway browser success is not authoritative. Server-side signature verification plus provider status/webhook reconciliation determines payment success.
- Payment attempt expiry prevents further payment against that attempt. Expiry of a required unpaid upfront attempt automatically cancels the order and persists a clear reason visible to customer and supplier. Late success after expiry must be reconciled explicitly and must not silently create duplicate orders or apply money twice.
- For pay later, checkout places the order without creating a payment attempt. Any COD, direct bank payment, or other collection arrangement is managed by the supplier outside B2B Street.
- If the supplier requests a partial upfront amount, B2B Street records the amount collected through the gateway but does not calculate or track the unpaid remainder as a receivable.

## 5. Functional Requirements

### FR-001 — Policies

When the supplier gateway is ready, supplier owner can create, edit, deactivate, and directly assign reusable named payment policies to customers, and separately set or clear broad supplier default terms. If no explicit default is set, ready gateway configuration implies `REQUIRED_UPFRONT` at 100%. When the gateway is not ready, these settings are not applicable and checkout uses `PAY_LATER`; stored settings are retained dormant. Changing a policy affects future checkouts; each order retains a snapshot of the effective payment terms used at checkout.

### FR-002 - Customer assignment

Supplier can assign each customer in the supplier company scope to one payment policy or clear the assignment so the customer inherits broad supplier default terms. Checkout checks gateway readiness first. When the gateway is ready, it resolves direct policy, explicit supplier default, then implicit `REQUIRED_UPFRONT 100%`. When it is not ready, checkout resolves `PAY_LATER` before consulting saved policy settings.

### FR-003 — Checkout decision

Checkout first checks gateway readiness. If the gateway is not ready, the payment flow is not applicable and cart checkout places the order directly without a gateway attempt, as it does today. If the gateway is ready, `PAY_LATER` also places the order directly; `REQUIRED_UPFRONT` requires the full or configured upfront amount before the order is fulfillable. Failed attempts follow the retry rules; expiry of a required unpaid attempt cancels the order and displays the reason to both parties. Customer-elected optional payment under pay-later terms is out of scope for Phase 1.

### FR-004 — Partial payment accounting

Persist order amount, required payment amount, amount received through the gateway, currency, and payment status as distinct values. Payment records must be immutable/auditable enough to explain provider callbacks and retries. Do not add receivable, credit-term, due-date, or offline-payment tracking in phase one.

### FR-005 — Gateway configuration

System admin can provision a supplier's selected provider's test or live configuration through a controlled operational process. Store secrets encrypted at rest using the deployment's approved secret protection. Never expose secret material through APIs, logs, UI, or exception messages. Keep environment/mode explicit to prevent test/live key mixing.

### FR-006 — Provider boundary

Provider-neutral application services own payment intent lifecycle and internal statuses. Provider-specific request/response mapping, signature verification, and webhook parsing stay behind a provider adapter. Provider IDs and raw webhook evidence are retained safely for support and reconciliation.

### FR-007 — Fee responsibility

When the supplier gateway is ready, supplier can select supplier-paid or customer-paid gateway charges through one supplier-wide setting. While the gateway is not ready, fee responsibility is not applicable. Customer-paid mode must use a provider-supported fee-bearer capability and only applicable enabled payment methods. If unavailable for a supplier account or method, checkout must not invent a fee or silently add one; it falls back to supplier-paid or blocks that configuration with a clear reason.

### FR-008 — Idempotency and concurrency

Duplicate checkout requests, provider callbacks, webhooks, and retries must not create duplicate orders or apply a payment more than once. Concurrent attempts for one order must be controlled.

### FR-009 — Expiry and reconciliation

Expire attempts after the snapshotted duration. Expiry of a required unpaid upfront attempt automatically cancels the order with a persistent reason visible to customer and supplier. Reconcile asynchronous provider events and late success/failure against local state. Expiry and callback processing must be idempotent.

### FR-010 — Authorization and tenant isolation

Only authorized supplier users can manage policies for their supplier company. System-admin provisioning is separate from supplier permissions. Customer checkout can only use the authenticated customer's relationship and the supplier's effective policy. Customer-facing API responses expose only the action/amount needed to complete checkout, not gateway readiness, policy names/IDs, whether terms came from a supplier default or direct assignment, or other supplier configuration. Provider webhooks are authenticated by provider signature and correlated to an existing attempt.

## 6. Acceptance Criteria

- Given a customer assigned to a pay-later policy, when cart checkout succeeds, then the order is placed and no gateway payment attempt is created.
- Given a supplier has no explicit default and no ready gateway configuration, when checkout resolves terms for a customer without a direct policy assignment, then `PAY_LATER` applies and the order can be placed directly.
- Given a supplier has no explicit default and B2B Street has enabled a ready gateway configuration, when checkout resolves terms for any customer without a direct policy assignment, then `REQUIRED_UPFRONT` at 100% applies without requiring per-customer policy setup.
- Given the supplier has stored a required-payment setting but the gateway is not ready, when a customer checks out, then payment settings are not applicable, `PAY_LATER` applies, and the existing direct order-placement flow proceeds.
- Given the supplier gateway is ready and the supplier explicitly selects broad default terms, when checkout resolves terms for a customer with no direct policy assignment, then those supplier-selected terms apply.
- Given the supplier gateway is ready and a customer is directly assigned to a `PAY_LATER` policy while the broad supplier default is required 100% upfront, then the customer policy takes precedence.
- Given the supplier gateway is ready and a customer is assigned to a 25% upfront policy, when checkout begins, then the system creates one order snapshot and one payment attempt for the correct rounded 25% amount; the order is not fulfillable until payment is verified. B2B Street does not track the unpaid 75% as a balance due.
- Given a verified payment success, when the provider event is delivered more than once, then the payment is applied exactly once and the order is confirmed exactly once.
- Given a required upfront attempt expires unpaid, then the order is automatically cancelled, the reason is visible to customer and supplier, and the expired attempt cannot be reused.
- Given a delayed success arrives after local expiry, when reconciliation runs, then the event is recorded and handled without duplicate order/payment application or silent loss.
- Given supplier A tries to view or change supplier B's policies/configuration, then the operation is denied even when IDs are known.
- Given a customer-paid gateway fee is unsupported for an account or selected method, then checkout does not add an estimated or fabricated fee.
- Given the customer completes checkout in provider UI but the browser never returns, then a valid webhook/provider verification can still settle the local attempt.

## 7. Initial Epic and Story Map

### EP-PAY-01 — Supplier payment policies and customer assignment

- ST-PAY-01: As a supplier owner, I can set broad supplier-wide default terms and create named reusable payment policies for customer-specific terms (pay later or required upfront with a 1–100% amount). The supplier-wide fee responsibility is configured separately.
- ST-PAY-02: As a supplier owner, I can assign each customer directly to one payment policy; customers without an assignment inherit the supplier-wide default.
- ST-PAY-03: As a customer checkout, the effective supplier-customer policy is resolved deterministically and snapshotted on the order.

### EP-PAY-02 — Secure supplier gateway configuration

- ST-PAY-04: As a system administrator, I can provision and rotate supplier credentials for the selected provider through controlled operations.
- ST-PAY-05: As an operator, I can tell whether a supplier gateway configuration is ready without revealing secrets.
- ST-PAY-06: As a supplier checkout, I can only use credentials belonging to the order's supplier and correct environment.

### EP-PAY-03 — Customer upfront and partial payment checkout

- ST-PAY-07: As a customer, I can place a pay-later order without a gateway payment when the supplier policy does not require online payment.
- ST-PAY-08: As a customer, I can pay the required amount through the selected provider during cart checkout.
- ST-PAY-09: As a customer, I can retry a failed/cancelled attempt without creating duplicate orders or charges.
- ST-PAY-10: As a supplier, I can see whether the gateway-required amount for an order has been paid.

### EP-PAY-04 — Payment lifecycle, expiry, and reconciliation

- ST-PAY-11: As the system, I can verify browser-return signatures and authenticated provider webhooks before changing payment state.
- ST-PAY-12: As the system, I can expire unpaid payment attempts and handle late provider events safely.
- ST-PAY-13: As an operator, I can reconcile payment attempts with provider references and event history.
- ST-PAY-14: As the system, I can process duplicate and out-of-order events idempotently.

### EP-PAY-05 — Fee responsibility and provider-neutral module boundary

- ST-PAY-15: As a supplier owner, I can choose who bears gateway charges, with unsupported customer fee pass-through rejected safely.
- ST-PAY-16: As a customer, I can see the payable amount and any supported fee before confirming payment.
- ST-PAY-17: As a developer, I can integrate the selected provider behind provider-neutral payment contracts and add another provider without changing order policy logic.

## 8. Atomic Task Candidates

Tasks below are intentionally small, independently reviewable units. Their exact repository allocation and sequencing will be refined in the HLD/backlog pass.

### ST-PAY-01 tasks

- TASK-PAY-001: Define payment policy fields, enums, validation limits, and immutable order snapshot fields.
- TASK-PAY-002: Add Liquibase schema for policy records and order payment-term snapshot; align JPA entities and indexes.
- TASK-PAY-003: Add policy create/update/read/deactivate service operations with company-scoped `PermissionService` checks.
- TASK-PAY-004: Add explicit request/response records and mapper for supplier policy operations.
- TASK-PAY-005: Add focused service/repository tests for validation, tenant isolation, and historical snapshot immutability.

### ST-PAY-02 tasks

- TASK-PAY-006: Implement named payment policy lifecycle with safe deactivation rules; policies are assigned directly and have no group/priority semantics.
- TASK-PAY-007: Implement one direct policy assignment per supplier-customer relationship with database-enforced uniqueness.
- TASK-PAY-008: Add permission-checked operations to assign or clear a customer's policy and set or clear explicit supplier-wide default terms.
- TASK-PAY-009: Add effective-policy resolution in the order direct assignment, explicit supplier default, then gateway-readiness-based system default.
- TASK-PAY-010: Add focused tests for policy assignment, supplier-default inheritance, gateway-readiness fallback, deactivation safety, and cross-supplier access.

### ST-PAY-03 tasks

- TASK-PAY-011: Define the effective-policy snapshot mapper used when a cart order is persisted.
- TASK-PAY-012: Add payment obligation fields/state to the order model using a Liquibase migration compatible with `ddl-auto: validate`.
- TASK-PAY-013: Add tests proving policy edits do not change existing order payment terms.

### ST-PAY-04/ST-PAY-05 tasks

- TASK-PAY-014: Define the supplier gateway configuration schema with provider, mode, encrypted secret reference/material, status, and rotation metadata.
- TASK-PAY-015: Define and document the approved first-rollout secret encryption/provisioning procedure for database operations.
- TASK-PAY-016: Add configuration lookup that returns safe metadata only and rejects provider/mode mismatch.
- TASK-PAY-017: Add operational verification and secret-redaction tests; prohibit secret values from API DTOs and logs.

### ST-PAY-06/ST-PAY-08 tasks

- TASK-PAY-018: Define provider-neutral payment attempt states, amount fields, expiry, correlation ID, and idempotency key.
- TASK-PAY-019: Implement the selected provider adapter's order creation and map provider responses to internal results.
- TASK-PAY-020: Add customer checkout initiation endpoint that uses authenticated supplier/customer relationship, persisted order total, and effective policy.
- TASK-PAY-021: Add client checkout launch and return handling for the selected provider using only public key ID and opaque attempt data.
- TASK-PAY-022: Verify the selected provider's browser-return signature server-side and transition the payment attempt atomically.
- TASK-PAY-023: Add tests for percentage calculation, rounding, amount tampering, credential scope, and duplicate initiation.

### ST-PAY-07/ST-PAY-09 tasks

- TASK-PAY-024: Preserve a no-payment checkout path for pay-later policy without creating credit, receivable, or due-date records.
- TASK-PAY-025: Implement safe retry semantics for failed/cancelled attempts against the same order obligation.
- TASK-PAY-026: Update cart checkout UI states for payment required, pay later, success, failure, and retry.
- TASK-PAY-027: Add focused tests for no-payment checkout and retry not creating duplicate orders.

### ST-PAY-10 tasks

- TASK-PAY-028: Add payment summary fields to supplier order detail response using a new response DTO contract.
- TASK-PAY-029: Display gateway payment status and collected amount in supplier order detail UI without presenting an accounts-receivable balance.
- TASK-PAY-030: Add API contract snapshot refresh after local OM is running and verify order detail response fields.

### ST-PAY-11/ST-PAY-14 tasks

- TASK-PAY-031: Implement the selected provider's webhook endpoint with raw-body signature verification and event allowlist.
- TASK-PAY-032: Persist provider event identity and processing outcome with uniqueness/idempotency constraints.
- TASK-PAY-033: Implement idempotent and out-of-order event transition rules for payment attempts and orders.
- TASK-PAY-034: Add webhook tests for invalid signatures, duplicate events, out-of-order events, and browser/webhook race.

### ST-PAY-12/ST-PAY-13 tasks

- TASK-PAY-035: Implement scheduled expiry for unpaid attempts based on the snapshotted policy duration.
- TASK-PAY-036: Define and implement late-success handling after local expiry, including manual review state if required.
- TASK-PAY-037: Add an admin/operator read-only payment reconciliation view or report with provider reference and event history.
- TASK-PAY-038: Add tests for expiry races, late success, and repeated expiry execution.

### ST-PAY-15/ST-PAY-16 tasks

- TASK-PAY-039: Verify the selected provider's customer fee-bearer prerequisites and allowed payment-method behavior for direct merchant checkout.
- TASK-PAY-040: Define fee capability response contract and safe behavior when customer fee bearing is unavailable.
- TASK-PAY-041: Display only provider-confirmed/configured fee amounts before payment confirmation.
- TASK-PAY-042: Record fee amount, tax component if supplied by provider, bearer, and provider reference separately from order value.
- TASK-PAY-043: Add tests preventing unsupported fee addition and protecting order pricing fields.

### ST-PAY-17 tasks

- TASK-PAY-044: Define extraction-ready payment module packages and provider-neutral ports without introducing network/service infrastructure.
- TASK-PAY-045: Add architecture decision record for module boundary, credential storage, and direct-to-supplier fund flow.
- TASK-PAY-046: Add provider contract tests that exercise the selected adapter through the provider-neutral port.

## 9. Security and Operational Requirements

- Gateway secret values must be encrypted at rest, access-restricted, redacted from logs, excluded from response DTOs, and rotated without exposing old or new secret values.
- System-admin access must be distinct from supplier-owner payment-policy permissions.
- Use company-scoped authorization for policy, gateway configuration, order, and payment record access; validate supplier/customer relationship at checkout.
- Verify gateway signatures using the exact provider-required payload and constant-time comparison where applicable.
- Webhook processing must use event-level idempotency and durable audit evidence; do not trust browser redirect parameters as payment proof.
- Use explicit timeout, retry, and provider error mapping. Do not retry non-idempotent provider requests without a stable idempotency strategy.
- Never log PAN, CVV, gateway secret, webhook secret, or full sensitive payment payload.

## 10. Dependencies and Risks

- Supplier provider account and applicable test/live configuration are external prerequisites. Easebuzz materials describe sandbox credentials provisioned through a merchant dashboard; a no-account universal test-key path has not been confirmed. [Easebuzz integration guidance](https://easebuzz.in/explainers/payments/payment-gateway-integration/)
- Customer fee bearing must be verified with Easebuzz for each account and enabled payment method before the customer-paid option is enabled.
- RBI's debit-card MDR direction advises that merchants not pass debit-card MDR to customers. Customer-paid fee support must be restricted and reviewed by payment method and current applicable rules before activation. [RBI debit-card MDR direction](https://www.rbi.org.in/commonman/Upload/English/Notification/PDFs/NT105ML061217.PDF)
- A gateway success and supplier bank settlement are separate events; B2B Street must not label a payment as settled to bank solely because the customer payment succeeded.
- Existing OM checkout creates a placed order synchronously. Introducing payment-pending state and preserving retry/expiry semantics requires a deliberate order lifecycle/API/UI contract update.
- Platform admin direct SQL provisioning reduces first-release API work but creates operational risks around encryption, audit, environment separation, and rotation. Define the runbook and database access safeguards before enabling live credentials.

## 11. Open Questions for the Next Refinement Pass

1. What exactly counts toward the booking amount, and what currency rounding rule applies?
2. What expiry duration and late-success recovery behavior should apply?
3. What order/payment states and customer/supplier views are needed while required payment is pending?
4. Which supplier-wide fee-bearer choices are supported for the supplier Easebuzz account and each enabled payment method?

## 12. Provider Research Notes

- Easebuzz is selected for phase one. It documents hosted checkout/redirect integration, backend transaction verification, webhooks, and sandbox testing. Its public guidance says merchant credentials are generated/provisioned through the merchant dashboard, so access to Kharawala's existing test credentials may determine how quickly development can begin. [Easebuzz integration guide](https://easebuzz.in/explainers/payments/payment-gateway-integration/)
- Initial development can proceed without merchant credentials for the provider-neutral payment model, Easebuzz request/response mapping, signature/hash code, and automated tests using a local fake provider. Public Easebuzz kits expose the expected Key/Salt configuration and test environment, but no official universal shared sandbox credentials were found. A real hosted checkout, provider callback, and end-to-end sandbox test require valid test Key and Salt from an Easebuzz merchant account. [Easebuzz Java kit and environment notes](https://github.com/easebuzz/paywitheasebuzz-java-lib), [Easebuzz official integration guidance](https://easebuzz.in/explainers/payments/payment-gateway-integration/)
- Easebuzz public guidance describes card, UPI, net banking, wallet, and EMI payment methods, subject to business/account approval. Actual methods and fees must be confirmed for Kharawala's account. [Easebuzz UPI and payment gateway overview](https://easebuzz.in/upi-payment-gateway/)
- Kharawala's live D2C site opens a GoKwik checkout. That identifies the checkout technology but not the underlying payment aggregator. GoKwik states it operates as a technology/software provider and that payment processing and settlement are performed by RBI-licensed payment aggregators/acquiring banks contracted with the merchant. [GoKwik grievance policy](https://www.gokwik.co/grievance-policy)
- The user observed an Easebuzz intermediate redirect after entering card details in Kharawala's GoKwik flow. Easebuzz is selected as the phase-one provider based on this evidence and the user's decision.
- GoKwik's public setup material names PayU as a payment partner in a generic setup path; this does not change the phase-one Easebuzz decision. [GoKwik public setup material](https://gokwik.atlassian.net/wiki/spaces/Public/pages/2319581303/Support%2BDoc%2BConnect%2BStore%2BScreen)

