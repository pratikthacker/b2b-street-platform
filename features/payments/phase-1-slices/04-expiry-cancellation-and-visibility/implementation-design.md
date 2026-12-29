# Slice 4 — Implementation Design

**Status:** Implementation handoff. Backend code is in progress under the accepted required supplier free-text reason contract. See `slice.md` for verification still pending.

## 1. Codebase facts from refinement

- `OrderManagementApplication` already enables Spring scheduling. `NotificationDispatcher` is the only current scheduled component found; there is no payment-expiry worker.
- Slice 3 persists `OrderPaymentSnapshot.paymentDeadlineAt` and `paymentWindowSeconds`. `PaymentAttempt.orderDeadlineAt` is copied from the deadline for that attempt. Retry preparation updates the snapshot deadline from the snapshotted duration.
- `PaymentAttemptWriter.prepareAttempt` locks the order and then the payment snapshot. Its status response already reports deadline, count, and retry eligibility. `finish...` (verified provider result path) changes the order from `PAYMENT_PENDING` to `PLACED` after verified success and records late success if the order/payment obligation is already cancelled/expired.
- `Orders` has no cancellation source, reason, actor, or timestamp fields. The current `PATCH /orders/{orderId}?status=...` path calls `OrderService.updateOrderStatus`; that service rejects every `PAYMENT_PENDING` transition before actor-specific rules and releases stock through `orderInventoryProcessor` when it performs a normal cancellation.
- Existing order cancellation notifications notify the other party's owner and say only that the order was cancelled. `OrderStatusChangedMetadata` currently carries acting-party data, not a reason.
- Existing `PaymentObligationStatus` includes `EXPIRED` and `CANCELLED`; `PaymentAttemptStatus` includes terminal outcomes and `RECONCILIATION_REQUIRED`. No migration or code should duplicate these states.
- There are customer/supplier order DTOs and views. Detail responses can carry cancellation metadata; list response impact needs to follow the actual projection and avoid N+1 lookups.

## 2. Domain state transition

Add one transactionally shared operation, owned by the order/payment domain boundary, conceptually:

`cancelUnpaidPaymentOrder(orderId, cancellationSource, reasonCode, supplierReason, actorUserId, expectedPaymentState)`.

It should:

1. Load and lock the `Orders` row first, then the `OrderPaymentSnapshot` row, matching Slice 3's order-then-snapshot lock order. Lock/modify relevant attempts only after those two rows if needed.
2. Return an idempotent already-terminal result if the order/obligation has already reached an allowed terminal state; never run stock release a second time.
3. Proceed only if order status is `PAYMENT_PENDING` and payment status is `AWAITING_PAYMENT`. Check the deadline or supplier-action authority at the call boundary.
4. Change order status to `CANCELLED`; set cancellation metadata once; set payment status to `EXPIRED` for payment-window expiry or `CANCELLED` for supplier action/attempt exhaustion.
5. Apply the current cancellation inventory operation within the transaction so stock reservation release and state transition commit or roll back together. Preserve existing `isInventoryEnabled` behavior.
6. Persist or enqueue one status-change notification/outbox record in the same transaction. Include reason display text only after sanitization and never include provider payload or credentials.
7. Leave attempt evidence intact. The caller that observes a late provider success records it using Slice 3's existing `LATE_SUCCESS_REVIEW` behavior.

All payment paths that can change `PAYMENT_PENDING` must use this lock order. The normal verified-success path must lock order before snapshot and only set `PLACED` if it still observes the pending/awaiting pair. This makes success-versus-cancel a single serialized race. Inspect/refactor the current result writer if it currently locks the snapshot before the order; the final implementation must not create an inverse lock order.

### Cancellation reason model (accepted)

Use machine-readable source/reason and human-readable metadata separately:

- `cancellationSource`: `SUPPLIER` or `SYSTEM`.
- `cancellationReasonCode`: `SUPPLIER_UNABLE_TO_FULFILL`, `PAYMENT_WINDOW_EXPIRED`, or `PAYMENT_ATTEMPTS_EXHAUSTED`.
- `cancellationReason`: nullable supplier-provided text, trimmed and validated to 10–500 characters; system messages derive from reason code and are localized/presented by API/UI.
- `cancelledAt` and `cancelledByUserId`: timestamp and nullable actor (system expiry has no user actor).

Persist on the order because every cancellation reason (including a normal placed-order cancellation in future) is order history and must be visible without joining a payment table. Add these fields with a Liquibase migration and map them explicitly into supported order response records/DTOs. Use enum/string values for stable machine logic, not English message matching. Do not overwrite metadata if the order was already cancelled.

If keeping legacy cancellation routes, ensure they populate source/actor consistently when they cancel a placed order; do not require a cancellation reason for unrelated existing placed-order cancellation unless product scope explicitly expands. Scope this slice's required reason to supplier cancellation from `PAYMENT_PENDING`.

## 3. Expiry worker

Implement one scheduled component in the OM process for all tenants and a tenant-scoped transactional processor rather than putting provider calls in a scheduled job. OM uses a shared-table tenant discriminator, and `NotificationDispatcher` already demonstrates the right pattern: discover tenant IDs with a small `JdbcTemplate` query, then call a processor under `TenantContext.runWithTenantId(...)`. Do not create one scheduled bean/job per tenant.

- Cross-tenant discovery query: use `JdbcTemplate` only to select distinct `tenant_id` values for rows where order status is `PAYMENT_PENDING`, obligation status is `AWAITING_PAYMENT`, and `paymentDeadlineAt <= now`. Join `order_payment_snapshot` to `orders` on both order ID and tenant ID. Return tenant IDs only; do not load or mutate order/payment entities through this global query.
- If discovery returns no tenant IDs, return immediately. This is the cheap idle guard when there are no active/due payment obligations. Do not check for an active provider connection as the guard: disabling/removing a connection after checkout must not stop an existing payment obligation from expiring.
- For each discovered tenant, set `TenantContext` and query at most a bounded batch of due order/payment IDs (suggest 100 per tenant per tick; configurable delay and batch size). Then process each candidate in its own short transaction. Isolate per-tenant/per-candidate failures so one tenant does not block others.
- Add/verify a composite index on the snapshot due scan, likely `(tenant_id, payment_status, payment_deadline_at)`. Confirm generated Liquibase and JPA index definitions and validate them with `ddl-auto: validate`.
- Process each candidate in its own short transaction (or bounded independent transaction scope). Recheck both states and the deadline while holding order then snapshot locks before invoking shared cancellation. A stale candidate is a no-op.
- Use application/server time consistently (`LocalDateTime` matches current entities); capture one `now` per item transaction for comparisons. Document timezone assumptions and avoid mixing system clock reads in one transition.
- Catch/report one item's failure without preventing the remaining batch from processing. Log IDs and safe failure category, not payment payloads or customer secrets. Metrics/logging can report scanned, expired, skipped, and failed counts.
- The initial production topology has one EC2 OM instance, so one scheduler instance will serve all tenants. Row locks and idempotent state checks remain required. If OM is later scaled to multiple application instances, decide whether a distributed scheduler lease is needed to reduce duplicate scanning; database state and lock-based transition safety must remain correct even when two instances inspect the same candidate.
- Do not mark an individual active provider attempt `EXPIRED` merely because an order expires unless the provider state is locally known terminal. The obligation/order cancellation prevents further retry/fulfillment; retain provider attempt state for reconciliation. Provider deadline processing belongs to Slice 3/provider reconciliation unless it is already represented by a verified terminal result.

The worker and supplier endpoint both call the same transition method. Database state is the source of truth; scheduling delay does not add a grace period, and retry initiation checks deadline synchronously as Slice 3 already does.

## 4. Attempt exhaustion integration

When a verified response definitively transitions attempt three to `FAILED` or `CANCELLED`, the payment result transaction must call the shared cancellation operation with `PAYMENT_ATTEMPTS_EXHAUSTED`. This preserves the accepted immediate cancellation behavior. Do not cancel on a network timeout, `INITIATION_UNKNOWN`, `AWAITING_CUSTOMER`, or `RECONCILIATION_REQUIRED`. A shorter provider deadline can create a terminal attempt while order time remains; attempts one or two can then be retried. Any transition has to remain in the order-then-snapshot lock order and must record the provider event outcome consistently with cancellation.

Avoid a second application transaction that exposes a committed terminal attempt while the order remains pending after third-attempt failure. Prefer an internal transition called from the existing verified-result transaction; if service boundaries require an orchestration facade, keep it in one transaction and verify repository lock ordering.

## 5. Supplier cancellation API and authorization

Proposed endpoint: `POST /orders/{orderId}/payment-cancellation`, with a small Java record request containing required `reason` text validated to 10–500 characters after trimming. Return the updated order/payment summary (or use the repository's standard no-content convention if the UI refreshes both order and payment state).

- Resolve the acting user/company from authentication, not request fields.
- Require supplier company scope and `Permission.ORDER_UPDATE` (or the existing canonical owner-only permission required for order mutation); verify membership via the existing permission/service path.
- Lock the target order before checking status. Reject/not-found safely if it is not a supplier-owned `PAYMENT_PENDING` order with `AWAITING_PAYMENT` obligation.
- Reject if payment has already been verified, obligation is terminal, or current order status is not pending. A racing success/cancellation is resolved by transaction lock order; do not try to undo a successful `PLACED` transition.
- Do not add customer cancellation or general cancellation reason changes to the existing status endpoint as an accidental side effect.
- Add explicit OpenAPI docs for eligibility, reason validation, authorization, and response. Gateway role gates are coarse only; OM owns company scope and permission checks.

## 6. API/read visibility and UI

### Order detail

Expose `cancelledAt`, safe `cancellationSource`, safe `cancellationReasonCode`, and customer-visible reason text. For system expiry, map code to a stable display message such as “The payment window expired before payment was confirmed.” For supplier cancellation, expose trimmed supplier reason. Do not expose actor IDs unless existing audit conventions require them; display actor identity through existing safe company/user projections.

Payment summary should continue to expose required amount, captured amount, currency, obligation status, deadline, attempt count, remaining attempts, and safe latest attempt status/failure code. On cancellation it should clearly stop offering retry and checkout launch. A late success should show a reconciliation-review status in the existing payment summary only if that is already safe for customer/supplier; keep internal reconciliation details admin-only.

### Order list

Keep the existing list contract unchanged. It uses legacy view-grouped DTOs; adding cancellation fields there would introduce a new `@JsonView` contract. Lists continue to show cancelled status, while order detail is the durable location for the full reason. Do not issue per-order payment status calls or change the list into a detail fan-out.

### Notifications

Reuse the committed order status-change outbox for exactly-once enqueue semantics. Extend metadata with safe cancellation source/reason if needed. Existing handler currently sends to the other party's owner; maintain its behavior and include concise display reason. The order detail remains the durable source of truth. Do not create a payment-specific notification system.

## 7. Platform-admin reconciliation visibility

FR-010/ST-PAY-13 requires a read-only operational reconciliation view/report. Before implementation, inspect whether Slice 3 already provides a permission-checked platform-admin attempt query that includes late success/event history. If it does, extend that response with order cancellation source/reason/deadline as a bounded summary. If it does not, add a narrowly scoped read-only admin endpoint/list with pagination and filters for `LATE_SUCCESS_REVIEW`; expose order ID/number, supplier/customer safe labels, required and captured amounts, provider connection/mode/reference, event timestamps/outcome, and cancellation data. Never expose credentials, secret ARN, raw webhook body, or unrestricted tenant data. Do not add recovery actions, refunds, or reopening.

OpenAPI access must use explicit record DTOs and mappers; avoid introducing `@JsonView`.

## 8. Migrations and compatibility

- Add nullable cancellation columns to `orders`; existing rows remain valid. Keep cancellation metadata write-once in the domain transition.
- Add a due-obligation index if query plan/code inspection shows current indexes are insufficient. Do not introduce cross-schema/global scans: payment/order data is tenant-scoped.
- Hibernate validation must pass against the Liquibase schema.
- Keep compatibility for existing placed-order cancellation requests. Add the new supplier pending-payment cancellation endpoint instead of making existing clients provide a reason for unrelated order statuses.
- An OpenAPI contract change requires refreshing `b2b-street-client-ui/docs/api/om-v3-api-docs.json` from the running local OM endpoint, validating the downloaded JSON, and including the snapshot in the same UI PR. If that endpoint is unavailable at implementation time, ask the user to start OM before completing the snapshot.

## 9. Verification and remaining test coverage

Implementation checks passed as recorded in `agent-implementation-notes.md`. No test task was run in this session. The following focused cases remain suitable for a future test pass:

- expiry at `deadline - epsilon`, exact deadline, and after deadline;
- repeat scheduler execution and concurrent worker candidates;
- expiry versus verified success and supplier cancellation versus verified success;
- supplier scope/permission, non-pending order, blank/short/long reason, and cross-supplier access;
- supplier cancellation writes metadata, cancels obligation, releases stock once, and emits one notification;
- third terminal attempt cancels immediately; attempts one/two do not; ambiguous/processing attempt does not;
- late verified success retains `CANCELLED`, released stock, and `LATE_SUCCESS_REVIEW` data;
- customer and supplier order detail visibility and safe system/supplier reason mapping;
- index/migration/entity validation and status DTO contract.

Follow root AGENTS.md: run backend Gradle from `easylyf-om` root; use focused compile/test checks during iteration, no `clean` until pre-PR workflow; no test or verification claim without actually running it. The UI OpenAPI snapshot was refreshed and validated from local OM for this contract change.

## 10. Implementation record checklist

1. Preserve the accepted required 10–500 character supplier free-text reason contract in request validation, persistence, API documentation, and UI copy.
2. Read Slice 3 implementation and inspect the exact provider-result transaction, admin reconciliation endpoints, order DTO projections, existing order permissions, and stock cancellation transaction boundaries.
3. Implement one shared idempotent pending-payment cancellation operation with order-then-snapshot lock order.
4. Add supplier cancellation API and bounded expiry worker; connect third-attempt terminal failure to the same operation.
5. Persist/map cancellation metadata and add customer/supplier/admin read visibility plus notification reason.
6. Add Liquibase/entity/index changes, API docs, and focused tests.
7. Refresh the UI OpenAPI snapshot from local OM, implement responsive customer/supplier UI affordances, run targeted checks, and update the agent notes with exact results.
8. Inspect all changed repositories for permission scope, race behavior, tenant isolation, duplicate stock effects, DTO exposure, and migration correctness.
