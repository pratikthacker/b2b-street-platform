# Slice 2 — Checkout Payment Requirement Design

This is the implementation handoff for [Slice 2](slice.md). Product decisions listed as open in earlier refinement have been resolved in the parent specification and slice document. Backend and UI implementation is in progress; the current code state and remaining follow-up work are recorded below.

## 1. Scope boundary

Slice 2 makes checkout policy-aware and stores an immutable payment-terms snapshot for each cart order, with an obligation state when upfront payment is required. It must not call Easebuzz. Slice 3 owns gateway credentials, supplier readiness integration, attempts, hosted checkout, verification, and retry. Slice 4 owns expiry and automatic cancellation.

The actual supplier configuration UI/API-key provisioning should be owned by Slice 3 with the provider adapter. Slice 2 only depends on the existing provider-neutral `SupplierPaymentCapabilityService` and treats every non-`READY` capability as pay-later. Credentials remain server-side and must never enter cart/customer contracts.

## 2. Current code path and integration points

### Backend

1. `CartController.checkoutMyCart` delegates to the idempotent `CartService.checkoutCart(quoteToken, idempotencyKey)` operation. The reviewed quote and canonical UUID key have distinct purposes.
2. `CartService.checkoutCartInternal` authenticates the customer, resolves the supplier relationship, reads the cart, validates the cart and reviewed quote, and calls `prepareOrderFromCart`.
3. `prepareOrderFromCart` uses existing `OrderService` order preparation and `OrderCalculationService` pricing/tax behavior. The resulting order has a computed `totalOrderValue`.
4. `OrderService.createOrder` persists the order and performs existing inventory work. The checkout method then saves a payment snapshot, deletes the cart, creates the order notification, and explicitly maps a `CartCheckoutResponse` record.
5. Inject and use `EffectivePaymentPolicyResolver` only after the authenticated supplier/customer relationship is resolved. Capture its internal result in the same transactional checkout operation as order persistence.

`OrderService.createOrder` recalculates `totalOrderValue` before saving the order. Create the payment snapshot only after that final recalculation, by reading the saved order object returned from `createOrder`. Save the snapshot before deleting the cart, inside the existing `CartService` transaction. For required payment, create the order as `PAYMENT_PENDING` and snapshot the supplier-specific payment-window duration at this point. Slice 3 records the current order-level deadline and provider-specific deadline for every attempt; a permitted retry resets the order deadline using the same snapshotted duration. A later provider initialization failure must leave a recoverable pending order; it must not roll the order back into an ambiguous “no order” UI state.

Current implementation stores the checkout idempotency key and reviewed quote hash on `orders`, with tenant-scoped uniqueness for the key. The checkout cart is pessimistically locked. `order_payment_snapshot` stores frozen policy provenance, INR totals, required amount, remainder, window duration, and obligation state. The currently merged snapshot also contains the earlier fee-responsibility field; the latest decision removes it from target payment behavior, so Slice 3 must account for its API/entity/schema cleanup without changing the order amount. `PAYMENT_PENDING` is set only after quote validation; this preserves the existing cart quote hash, which includes the fulfillment status. The existing order price and tax calculation stays unchanged.

### Existing order lifecycle and supplier mutations

- `OrderStatus` is a fulfillment lifecycle enum. The client lists/filters, seller transitions, dashboard aggregates, and detail actions all enumerate its current values.
- `OrderService.updateOrderStatus` is the server-side transition path and executes inventory release on cancellation. Fulfillment transitions must reject a payment-required order until the obligation is satisfied.
- Order item and charge update paths can change `totalOrderValue` in `PLACED` and other early statuses. They must consult the payment requirement and enforce the agreed amendment rule. Frontend-only disabling is not sufficient.
- Expiry cancellation should invoke the existing cancellation domain operation from Slice 4, including inventory release and existing notification behavior, with a persistent reason.

### Frontend

- Cart checkout currently calls the existing checkout API and routes to the order-placed experience.
- Customer and supplier order pages derive display and available actions from `OrderStatus`.
- Add `PAYMENT_PENDING` to customer and supplier order contracts and status metadata. Keep it out of the fulfillment tracker sequence that begins at `PLACED`; expose it in a clear pending-payment view. The backend remains authoritative for action eligibility.
- The current UI keeps the existing cart review sheet and checkout result page. It retains the idempotency key through an ambiguous network failure, includes pending status and the due-now amount on the result page, and keeps pending orders visible in the active order view. The pay-now gateway action itself remains Slice 3.
- New response fields require refreshing `b2b-street-client-ui/docs/api/om-v3-api-docs.json` from the running local OM OpenAPI endpoint, then validating the JSON.

## 3. Selected order state

For required-upfront cart checkout, persist the order in `PAYMENT_PENDING`. A verified payment moves it to the existing `PLACED` state. A terminal failed/cancelled attempt leaves the order in `PAYMENT_PENDING` if its current order-level deadline remains open and fewer than three total attempts have been created. A retry resets that order deadline using the snapshotted duration. Expiry or terminal failure/cancellation of the third attempt moves the order to `CANCELLED` through Slice 4. Gateway-not-ready and `PAY_LATER` checkouts still start at `PLACED` and do not create an attempt.

This matches supplier workflow language: an order exists and inventory is held, but it is not yet released for normal supplier fulfillment. Customer and supplier see it in an explicit payment-pending state. Seller acceptance, processing, shipment, item edits, and charge edits are not available while pending.

Attempt state remains separate. For example, an attempt can be `FAILED` while the order stays `PAYMENT_PENDING` and is retryable. An attempt's browser return is not payment proof. On verified success, persist the attempt result and `PAYMENT_PENDING` → `PLACED` transition atomically. When the current order deadline expires, or the third attempt becomes terminal without success, persist the outcome and cancel/release inventory idempotently. A provider attempt may have an earlier provider-specific deadline; if attempts remain, the customer may retry while the order deadline is still open.

Update the OM enum, query/count/report semantics, notification payloads, frontend status type/labels/tabs/actions, and status-switch consumers. Keep it out of the happy-path fulfillment tracker if that tracker begins at `PLACED`; show it in a dedicated payment-pending section or tab and include it in customer active orders. Do not allow supplier transition to `PLACED`; only verified payment processing can do that.

Current `OrderCreatedNotificationHandler` tells the supplier “New Order Received” when cart checkout emits `ORDER_CREATED`. For a `PAYMENT_PENDING` order, use payment-pending wording and do not imply the supplier can fulfill it. On verified payment, publish the transition to `PLACED` once and send the normal new/placed order notification then. Keep customer pending-payment feedback in checkout/order UI even if the existing order-created notification only targets supplier owners.

## 4. Selected payment snapshot persistence

Persist one `order_payment_snapshot` for every cart-created order, including non-ready-gateway and `PAY_LATER` outcomes. Store immutable effective terms/source and calculated amounts there; set `NOT_REQUIRED` and no attempt for pay-later. A required-upfront snapshot is also the payment obligation, and Slice 3 stores one or more attempts linked to it. Store the order ID with a uniqueness constraint, tenant scope, and supplier/customer scope derived through the order. A flat snapshot survives policy edits and allows payment records to remain in a payment-specific package. Customer/supplier DTOs map a small summary from this record.

Use one snapshot per order, not an installment/receivable ledger. Phase 1 has at most one required upfront amount per order; it does not represent the later collection of the remaining order value. If a later phase supports multiple scheduled obligations, that is a future migration/design.

Candidate snapshot fields (names are illustrative):

| Field | Purpose |
| --- | --- |
| `order_id` | Unique owning order; no customer-provided order/supplier relationship. |
| `tenant_id` | Hibernate tenant scope and tenant-aware indexes. |
| `terms_type`, `required_upfront_percentage` | Frozen effective terms. Percentage is null for `PAY_LATER`. |
| `policy_source` | Audit provenance including readiness fallback and direct/default/system resolution. |
| `policy_id_snapshot`, `policy_name_snapshot` | Optional copied provenance for directly assigned policy; not used to recalculate terms. |
| `order_total_snapshot` | Exact `Orders.totalOrderValue` at checkout, with scale 2. |
| `amount_due_now`, `remaining_at_checkout` | Calculated and frozen values; do not derive from mutable policy settings. For pay-later `NOT_REQUIRED`, amount due is zero and remainder is null. If a required percentage rounds to zero, the policy snapshot remains required, amount due is zero, remainder is the full order total, and no online obligation is opened. |
| `currency` | `INR` only in Phase 1. |
| `payment_window_duration`, `created_at`, `version` | Supplier-specific duration copied at checkout, snapshot creation, and concurrency support. Each payment attempt stores its order-level deadline and provider deadline; `Orders.status` is authoritative for the workflow. |

Add an immutable terms/amount/duration snapshot using a Liquibase migration that matches JPA and `ddl-auto: validate`. Do not persist current gateway secrets or mutable capability details in the snapshot. A policy source snapshot records which resolution branch applied, not credential readiness data. Copy the supplier's effective payment-window duration when `PAYMENT_PENDING` starts; later configuration changes do not alter it. Slice 3 stores the initial order-level payment deadline and a deadline snapshot per attempt using the copied duration; a provider-specific deadline may be shorter. A retry is available only after a terminal failed/cancelled attempt, before the current order deadline, and while fewer than three attempts exist. It resets the order deadline using the same duration. Limit each order to three attempts total, including the initial attempt.

## 5. Amount calculation

Input is the persisted `Orders.totalOrderValue` in rupees, with two decimal places. It includes the current order line totals/discounts, applicable GST, and freight/labour charges and taxes as computed by OM. The payment layer must not recompute any of those parts. Current `OrderCalculationService` sets `roundOffAmount` to zero; do not add it separately to payment base or total.

For positive total `T` and required percentage `p`:

```text
rawAdvance = T × p ÷ 100
advance = min(T, rawAdvance rounded to nearest whole INR rupee)
remainingAtCheckout = T − advance
```

For `p == 100`, `advance = T` exactly to paise. For `1 <= p <= 99`, round the calculated advance to the nearest whole rupee using `HALF_UP` for positive values. Store/display all amounts in INR with two decimal places. `remainingAtCheckout = T - advance` exactly; do not round `T` or overwrite `Orders.totalOrderValue`.

Never accept a client-supplied base, percentage, or payment amount. Validate that the saved order grand total is a valid positive amount and the resolved percentage is within the policy's existing 1–100 invariant.

With nearest-rupee rounding, an advance below ₹0.50 rounds to ₹0.00. The current implementation treats that as no payable online obligation: checkout proceeds to `PLACED`, the snapshot retains the required policy and records a zero due-now amount and the full order total as the remainder. This avoids creating an unpayable zero-amount gateway attempt and follows the specified rounding rule without adding an unapproved ₹1 minimum. The rounded amount is capped at the order total so a sub-₹1 order cannot produce a negative remainder.

## 6. Checkout idempotency and concurrency

Current cart checkout does not provide an idempotent response after a committed order if the HTTP response is lost: the cart has been deleted and a retry cannot find it. Optimistic-lock retry around the method is not a substitute for request idempotency.

Recommended implementation:

- Require a client-generated UUID in an `Idempotency-Key` header for a reviewed cart submission, scoped to tenant, authenticated customer, and supplier. Keep the key across HTTP retries for that submission; a new deliberate checkout gets a new key.
- Persist the key on the created cart order or a checkout-operation record with a unique constraint. Duplicate requests return the same order and its current payment summary, never create another order or snapshot.
- Ensure cart/order creation, obligation snapshot, idempotency key, and cart consumption are transactionally consistent. Lock or version the cart as needed to prevent two distinct requests racing over the same contents.
- Keep `X-Order-Quote` separate: it validates reviewed order contents and can be regenerated; its purpose is quote freshness, not uniqueness/replay.
- Payment attempt provider idempotency is Slice 3 and must use its own stable key per attempt; order idempotency does not authorize duplicate attempts.

The UI should retain the key until checkout outcome is known and reuse it when retrying after a timeout/connection loss. The backend should reject reuse of one key across a different customer/supplier scope. Cover duplicate and concurrent requests with focused tests.

## 7. Customer and supplier contract

Use a new `CartCheckoutResponse` Java record with an explicit mapper, rather than adding new payment fields to the legacy `OrdersDto`/ModelMapper response. Keep the existing `id`, `orderNumber`, and `message` fields the current UI reads; add the payment action/summary fields. The existing checkout route can return the new contract. Example shape (final field names follow OM conventions):

```text
CartCheckoutResponse(id, orderNumber, message, orderStatus, orderTotal, checkoutAction, amountDueNow, currency, paymentStatus)
checkoutAction = PLACE_ORDER | PAY_ONLINE
paymentStatus = NOT_REQUIRED | AWAITING_PAYMENT | SATISFIED
```

For pay-later/non-ready checkout, `NOT_REQUIRED` must not imply B2B Street tracks offline payment. For required payment, return only `PAY_ONLINE` and the amount due. Never return policy ID/name/source, `gatewayReady`, supplier credentials, or supplier policy configuration to the customer. Gateway-charge allocation remains provider-managed and is not part of this checkout response. Follow the workspace contract rules: Java record DTOs, explicit mapping, and no new `@JsonView`.

Supplier order detail/list responses may show “awaiting customer payment”, amount due, and verified amount received as Slice 3 supplies it. Do not call an uncollected remainder an accounts receivable. Gateway success means the customer paid B2B Street's gateway amount; record it as an advance received against eventual supply, not final supplier settlement.

Checkout must be recoverable if provider initialization or browser return fails. A durable order with an awaiting obligation is the source of truth; the customer can resume/retry through Slice 3 until expiry. Browser redirect parameters never satisfy the obligation.

## 8. FMCG order changes after payment

Typical FMCG pick/pack/dispatch can discover short stock, damaged/expired goods, pack-size substitutions, or an opportunity to add a few cases to the vehicle. The supplier may apply these pre-invoice changes directly without in-app customer approval. Each applied change must be durable and auditable with before/after values, reason, supplier actor, and timestamp, and visible to both supplier and customer.

### Phase 1 supplier changes and fulfillment facts

Keep every supplier-applied order revision traceable. A supplier edit becomes current atomically after existing pricing/tax recalculation and an immutable audit record. The initial checkout revision and gateway capture remain immutable.

- Keep each revision's quantity, price, tax, and charge values separately traceable. The original checkout total, required upfront amount, and verified gateway amount received never change when a supplier edit is applied.
- Treat the verified gateway capture as an advance against eventual supply. Do not calculate a final amount due, refund owed, top-up amount, or net settlement in B2B Street. The supplier handles extra collection, refund, credit, or final invoice reconciliation in its accounting software.
- Record actual quantities separately per dispatch and preserve current ordered quantities. Support multiple partial deliveries; keep a short remainder open until supplier explicitly closes fulfillment.
- Permit commercial amendments only before invoice issuance in Phase 1. After invoice issuance, preserve the issued invoice; record factual dispatch quantities and show a variance where needed, but leave any statutory/accounting correction to the supplier's accounting workflow. Post-invoice commercial amendments, credit/debit note generation, refund, and top-up flows are out of scope.
- Reject dispatch quantity above the current order quantity. Before invoice issuance, the supplier can apply an audited order revision to increase quantity before dispatch. After invoice issuance, extra goods follow the supplier's separate accounting/order process.

If a tax invoice has already been issued, the supplier may need to handle a statutory correction in its accounting software: CGST Act Section 34 covers credit notes when invoiced value/tax exceeds actual supply or goods are returned/deficient; invoice rules specify goods/quantity/value particulars. Phase 1 records fulfillment facts but does not create or track that adjustment. [CGST Act, Section 34](https://cbic-gst.gov.in/hindi/CGST-bill-e.html), [CBIC tax invoice rules](https://cbic-gst.gov.in/gst-invoice-rules.html).

**Decision:** Use supplier-applied, reasoned, versioned pre-invoice changes with customer/supplier audit visibility and no in-app buyer approval. Keep per-dispatch quantities distinct from ordered quantities. The original gateway capture remains an advance and no payment adjustment flow is included. Preserve issued invoices and leave statutory/commercial settlement outside B2B Street.

## 9. Inventory and order edit behavior

Current `OrderService.createOrder` reserves inventory for cart orders. Keep stock reserved during `PAYMENT_PENDING`; supplier-specific payment-window duration defaults to 30 minutes, is configurable by platform admins from 15 minutes through 24 hours per supplier connection, and is snapshotted when the order enters pending. Each permitted retry restarts the current attempt window using the same duration; cap each order at three attempts total. There is no extra grace period after the deadline; Slice 4 expiry must release reserved inventory through existing cancellation behavior. Easebuzz may impose a shorter provider-specific deadline, which Slice 3 verifies for the merchant account/method.

For required-payment orders, server-side checks should:

- reject supplier fulfillment status transitions while `OrderStatus.PAYMENT_PENDING`;
- reject item/charge edits while `PAYMENT_PENDING`;
- after verified payment, preserve the original checkout payment snapshot and use the versioned pre-invoice amendment/fulfillment design in Section 8;
- after invoice issuance, block commercial amendments but allow factual per-dispatch quantity records;
- do not bypass guards in alternate order-edit endpoints or supplier APIs.

Do not apply those guards to non-required pay-later orders. Do not change existing general order editing behavior outside the required-payment branch without explicit agreement.

## 10. Supplier gateway configuration handoff

Supplier-specific provider credentials, provider readiness, and the payment-window duration are Slice 3 work because that slice owns Easebuzz request creation and capability integration (ST-PAY-04 through ST-PAY-06). Platform administrators configure the duration per supplier connection, with a 30-minute default and 15-minute to 24-hour bounds. The current `SupplierPaymentCapability` includes an obsolete fee-support field; Slice 3 should remove it and extend the safe capability with the effective payment-window duration (or add a narrowly scoped safe configuration read) so checkout can snapshot it without exposing gateway credentials. Store credentials in AWS Secrets Manager; OM stores an opaque secret ARN and version reference, and the server retrieves the exact version through least-privilege IAM for the active connection and historical attempts.

For Slice 2, the safe supplier capability contract supplies readiness and the effective payment-window duration. A missing/unavailable readiness implementation fails closed as not ready. No customer or supplier setting may self-assert readiness.

## 11. Current implementation and remaining work

Implemented in the current coding pass:

- Added `PAYMENT_PENDING` to OM and the UI's order status metadata. Normal supplier status transitions, order line edits, and charge edits are blocked while an order is payment pending.
- Changed cart checkout to require `Idempotency-Key`, return a purpose-built response, snapshot policy and amount after the final order total, and lock the cart during checkout.
- Added the payment-window duration to the safe supplier capability contract. A `READY` capability without a positive whole-second duration fails closed to pay-later.
- Updated the existing customer cart review/result and order status surfaces to show a pending-payment outcome without changing the page structure.
- Added a supplier notification message that identifies customer payment as pending.

Verification completed in this coding pass:

- OM `compileJava` and `compileTestJava` completed successfully. Tests were not executed.
- The local OM service started with the new migration/entity and served the updated checkout contract; its OpenAPI document was downloaded and validated into `b2b-street-client-ui/docs/api/om-v3-api-docs.json`.
- UI TypeScript typecheck, targeted Oxlint, targeted Prettier, and the production Vite build completed successfully.
- The UI build reported the existing DaisyUI empty-selector and large-chunk warnings.

Still required before Slice 2 is complete:

- Add and run focused business-flow tests for payment policy branching, amount rounding, snapshot immutability, company scoping, and duplicate/concurrent checkout replay when verification is authorized.
- Verify the ready-gateway branch manually after Slice 3 provides real capability configuration and a payment initiation action. Slice 4 still owns supplier cancellation with a required reason, automatic expiry, and late-success reconciliation.
- Keep payment attempt creation and the payment-window deadline out of Slice 2; this slice snapshots duration and obligation only.

## 12. Focused implementation verification

When coding is authorized, add/run focused checks for:

1. Not-ready capability short-circuits stored required policy to direct pay-later, snapshots `NOT_REQUIRED` terms, starts the order at `PLACED`, and creates no attempt.
2. Ready pay-later starts at `PLACED` and has no attempt.
3. Ready required checkout creates `PAYMENT_PENDING`; only verified payment transitions it to `PLACED`.
4. Every cart order snapshots source, terms, policy provenance, INR order total, and required-order due-now amount, exact remainder, and supplier payment-window duration. Attempts store the current order-level and provider deadlines; terminal failed/cancelled attempts can be retried before the current order deadline, resetting it. Enforce the three-attempt total cap.
5. Percentage boundaries and rounding, including paise totals, `.50` ties, exact 100%, GST-on/off, discounts, freight, and labour. Confirm payment uses `totalOrderValue` without independently adding `roundOffAmount`.
6. Policy edits, assignment changes, supplier default changes, and gateway readiness changes do not mutate an existing snapshot.
7. Failed/cancelled attempts leave the order `PAYMENT_PENDING`; verified success enables normal supplier fulfillment; expiry uses existing cancellation/inventory release exactly once.
8. Payment-pending order transitions and visibility are covered for customer and supplier; all status consumers understand `PAYMENT_PENDING`.
9. Required-order edits follow the selected Phase 1 amendment rule; pay-later behavior remains unchanged.
10. Duplicate and concurrent checkout requests return one order/snapshot, including lost-response retry behavior.
11. Customer and supplier responses remain company-scoped and customer responses omit policy/gateway configuration details.
12. Liquibase/JPA consistency and updated UI OpenAPI snapshot validation.
