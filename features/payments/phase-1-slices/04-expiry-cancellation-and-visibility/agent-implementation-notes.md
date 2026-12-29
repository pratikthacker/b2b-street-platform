# Slice 4 — Agent Implementation Notes

**Purpose:** Codebase map, implementation record, and constraints for Slice 4. The user approved implementation. Backend and UI code is implemented; OM compile, UI typecheck, targeted lint/format, build, and local API snapshot refresh are complete.

## Read first

1. `../../phase-1-spec.md` — accepted product/domain rules.
2. `../03-payment-attempt-provider-flow/implementation-design.md` and `../03-payment-attempt-provider-flow/agent-implementation-notes.md` — attempt states, connection and provider event behavior.
3. `slice.md` — scope and the outstanding cancellation-reason decision.
4. `implementation-design.md` — proposed transaction, API, scheduler, visibility and verification plan.
5. Workspace root `AGENTS.md` and `b2b-street-client-ui/AGENTS.md` before UI work.

## Baseline code map

### OM order lifecycle and inventory

- `easylyf-om/src/main/java/com/easylyf/om/order/OrderService.java`
  - `updateOrderStatus(...)` currently loads an order by ID and acting company, rejects all `PAYMENT_PENDING` transitions, handles customer/supplier status constraints, invokes stock release through `orderInventoryProcessor` on cancellation, saves status, and publishes status notification.
  - `orderInventoryProcessor.prepareCancelInventoryOperations(...)` plus `inventoryOperationService.process(...)` is the existing release path to preserve.
  - Existing supplier order item edits use permission checks and a pessimistic lock in `loadEditableOrderForCommit(...)`; inspect company scope and permission patterns rather than copying blindly.
- `easylyf-om/src/main/java/com/easylyf/om/order/OrderController.java`
  - Current status route is `PATCH /orders/{orderId}` with `status` request parameter. Proposed supplier cancellation should have an explicit request contract rather than accidentally widening this generic route.
- `easylyf-om/src/main/java/com/easylyf/om/order/entity/Orders.java`
  - Slice 4 adds nullable cancellation source, stable reason code, supplier reason, cancellation timestamp, and actor ID fields. Existing cancelled orders remain valid with null metadata.
- `easylyf-om/src/main/java/com/easylyf/om/order/entity/OrderStatus.java`
  - Already includes `PAYMENT_PENDING`, `PLACED`, and `CANCELLED`.
- `easylyf-om/src/main/java/com/easylyf/om/order/dto/OrderDetailsDto.java`, `OrdersDto.java`, and order mapping in `OrderService.toOrderDetailsDto(...)`
  - Detail mapping currently uses ModelMapper. Follow the applicable existing API contracts, but use explicit payment/cancellation DTO mapping where needed and never add a new `@JsonView`.

### Payment state and provider outcomes

- `easylyf-om/src/main/java/com/easylyf/om/payment/entity/OrderPaymentSnapshot.java`
  - Stores `paymentWindowSeconds`, current `paymentDeadlineAt`, payment obligation status, amount and captured amount.
- `easylyf-om/src/main/java/com/easylyf/om/payment/entity/PaymentAttempt.java`
  - Stores attempt number/status and attempt `orderDeadlineAt` plus optional `providerDeadlineAt`.
- `PaymentObligationStatus` already has `AWAITING_PAYMENT`, `SATISFIED`, `EXPIRED`, `CANCELLED`, and late-review state; inspect exact enum before adding anything.
- `PaymentAttemptStatus` already has attempt initialization, customer action, terminal, expiry, and reconciliation states; inspect exact enum before adding anything.
- `easylyf-om/src/main/java/com/easylyf/om/payment/service/PaymentAttemptWriter.java`
  - `prepareAttempt(...)` checks pending order and awaiting obligation, counts the three-attempt cap, snapshots retry deadline and creates attempt under order then snapshot locks.
  - Verified result processing sets the order `PLACED` only when it observes pending/awaiting; late success is recorded as reconciliation review when cancelled/expired. Inspect transaction annotation and repository locking before integrating immediate third-attempt cancellation.
  - `getStatus(...)` computes retry eligibility from the current snapshot deadline and attempt terminality. Preserve and test these invariants.
- `PaymentController` and payment response records expose customer/supplier payment status. Keep response fields safe, and make sure terminal order cancellation disables retry/checkout UI.
- Search `PaymentProviderAdminController` / admin service for existing platform-admin read-only reconciliation behavior before adding a route. Late capture evidence belongs in payment events/attempt records; do not expose raw payloads.

### Notifications and scheduler

- `OrderManagementApplication` has `@EnableScheduling`.
- `notification/scheduler/NotificationDispatcher.java` is the only scheduled class found during refinement; no payment expiry job exists yet.
- The existing `NotificationDispatcher` uses `JdbcTemplate` to discover tenant IDs from due outbox rows, then wraps tenant-scoped JPA processing in `TenantContext.runWithTenantId(...)`. Use one analogous shared expiry scheduler across tenants. Discovery should return tenant IDs with due obligations only and no-op when empty.
- Do not use “at least one active payment gateway exists” as the expiry worker's idle guard: a connection may be disabled after an order was created, and its pending obligation still must expire. The due-obligation discovery query itself is the appropriate low-cost guard.
- `notification/metadata/OrderStatusChangedMetadata.java`, `OrderService.publishOrderStatusChangedNotification(...)`, and `notification/handler/impl/OrderStatusChangedNotificationHandler.java` implement existing status notifications. Before Slice 4, the cancellation handler notified only the other party's owner and omitted a reason; Slice 4 extends it for system cancellation and safe reason copy.

## Implemented in the current worktree

- Liquibase `043-payment-expiry-cancellation.sql` adds order cancellation metadata and a due-obligation index on `order_payment_snapshot`.
- `PaymentPendingOrderCancellationService` applies supplier, expiry, and third-attempt-exhaustion cancellation in one locked order/snapshot transaction, preserving the existing inventory release path and enqueueing one order status notification.
- `PaymentOrderExpiryService` is one scheduled bean across tenants. It discovers due tenant IDs with `JdbcTemplate`, processes bounded batches under `TenantContext`, and skips quickly when no due rows exist. It does not gate on active provider configuration.
- Provider result processing now locks order, snapshot, then attempt and delegates third-attempt terminal cancellation to the shared operation.
- `OrderController` adds `POST /order/{orderId}/payment-cancellation` with required trimmed 10–500 character reason and supplier permission/company scope checks.
- `OrderDetailResponse` exposes safe cancellation fields. Legacy `@JsonView` list DTOs remain unchanged.
- The existing cancellation notification path now supports system cancellation and includes the safe reason for both party owners on system expiry/exhaustion.
- `GET /admin/payment-attempts/late-success` returns a bounded paginated, sanitized late-capture report for platform admins.
- Customer and supplier detail pages show cancellation reasons. Supplier order detail has a responsive cancellation sheet; payment status polls every 30 seconds while awaiting payment so expiry can refresh the order. Existing list contracts remain unchanged.

## Verification state

- `gradle compileJava` — passed in the normal workstation environment. The restricted shell could not load Gradle's `native-platform.dll`.
- `pnpm typecheck` — passed using workstation pnpm 12.16.1.
- Targeted Oxlint — passed on changed UI source files.
- Targeted Prettier — passed on changed UI source, locale, endpoint, and API snapshot files.
- `pnpm build` — passed. Existing CSS selector optimization and large-chunk warnings were emitted.
- Local OM OpenAPI endpoint `http://localhost:8082/om/v3/api-docs` — snapshot refreshed and JSON validated; both Slice 4 endpoints are present (92 paths total).
- No test task was run.
- Keep notification enqueue in the same committed domain transition/outbox path. The scheduler must not emit notifications before cancellation commits.

## Concurrency rules to preserve

- Order first, payment snapshot second is the required lock order; `prepareAttempt(...)` already follows it. Verify all callback/result writer paths before relying on this statement, and correct inversions within approved Slice 4 integration scope.
- Do not hold a DB lock across provider HTTP requests. Expiry itself needs no provider call.
- Candidate query is advisory only. Recheck order state, payment state, and deadline after acquiring locks.
- One operation must own cancellation metadata, status, payment-obligation terminal state, inventory release, and notification enqueue. All system and supplier cancellation callers reuse it.
- The transition from `PAYMENT_PENDING` to either `PLACED` or `CANCELLED` is race-exclusive. Late success after committed cancellation is evidence, not a reopen operation.
- A provider result that is unknown/processing/reconciliation-required is not definite failed attempt exhaustion.

## Contract and authorization constraints

- Customer/supplier relationship derives from the persisted order. Never accept party/company IDs from a cancellation request.
- `easylyf-gateway` roles are coarse guards. OM must enforce company-scoped `PermissionService` rules and tenant ownership.
- A supplier action must not cancel an order belonging to another supplier even if the caller knows its numeric order ID.
- No new secrets, provider payload, secret ARN, or raw webhook data is part of any customer/supplier response.
- Any API schema change requires fetching and validating `http://localhost:8082/om/v3/api-docs` into `b2b-street-client-ui/docs/api/om-v3-api-docs.json` while the local OM is running. Do not use production or an older snapshot.

## Touched implementation areas

Likely OM areas (final list depends on exact contract and current Slice 3 branch state):

- `order/OrderService.java`, `order/OrderController.java`, order request/response records/DTO mappers, `order/entity/Orders.java`, order repositories and Liquibase migration.
- A payment/order cancellation domain operation, expiry scheduler/candidate repository query, and scheduler properties/configuration.
- `payment/service/PaymentAttemptWriter.java` (only to delegate third terminal-attempt cancellation and ensure consistent lock order), payment status/admin reconciliation read DTOs/controllers if an actual visibility gap remains.
- Order status notification metadata/publisher/handler for safe cancellation reason.
- Focused unit/integration tests for transitions, concurrency, authorization, inventory release, scheduler idempotency, and contract visibility.
- `b2b-street-client-ui` customer/supplier order screens and API client/types, locale copy, and the refreshed OM API snapshot.
- `easylyf-gateway` only if inspection proves a new endpoint needs an explicit route mapping.

Do not assume these are all in the same checkout/branch or that Slice 3 is unmerged; the user stated Slices 1–3 are merged to master. Inspect current git status in each affected repository before implementation and preserve unrelated work.

## Accepted product decision

- Supplier cancellation reason is required free text, 10–500 characters after trimming whitespace. Store the explanation and a separate stable reason code. System expiry/exhaustion uses reason codes and display messages without supplier free text.

Notification channel and reason text are not blocking: keep existing notification behavior, add a concise reason if the payload contract allows it, and make order detail the durable visible source. Do not create a new notification system.
