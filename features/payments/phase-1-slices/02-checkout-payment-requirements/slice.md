# Slice 2 — Checkout Payment Requirements

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.1–4.2, 5 (FR-003–FR-004, FR-008, FR-010), 6, and 7–8 (ST-PAY-03, ST-PAY-07–ST-PAY-10).

## Status

Requirements are refined and checkout implementation is in progress. Slice 1 policy management is merged to the master branches. The current implementation boundary, repository evidence, and handoff details are in [implementation design](implementation-design.md).

## Session outcome

Customer cart checkout applies the effective supplier-customer policy and persists an immutable payment requirement snapshot with the order. Supplier-created order payment remains out of scope. Payment attempts and provider interaction belong to Slice 3; expiry and automatic cancellation belong to Slice 4.

## Existing code findings

- `CartService.checkoutCartInternal` obtains the customer's supplier relationship, prepares a priced order, persists it through `OrderService.createOrder`, clears the cart, publishes `ORDER_CREATED`, and returns `OrdersDto`.
- Cart-created orders currently start at `OrderStatus.PLACED`. `OrderService.createOrder` performs the existing inventory checks/reservation. Expiry cancellation must use the existing cancellation operation so its inventory release and notification effects are preserved.
- `Orders.totalOrderValue` is the existing persisted grand-total field. `OrderCalculationService` owns all order pricing and tax calculations; Slice 2 reads its result and must not change those calculations.
- `EffectivePaymentPolicyResolver` already implements readiness-first resolution and returns an internal `ResolvedPaymentPolicy`. Its conditional capability currently reports `NOT_CONFIGURED`, which means the real checkout currently resolves to direct pay-later until Slice 3 supplies admin-managed provider capability.
- The order lifecycle has `PLACED`, `ACCEPTED`, `PROCESSING`, `SHIPPED`, `DELIVERED`, and `CANCELLED`. UI tabs, transitions, reports, and supplier actions are built around those statuses. Adding `PAYMENT_PENDING` to `OrderStatus` would touch many existing surfaces.
- Supplier order editing currently permits changes to order items and charges in early statuses. This can change the grand total after checkout and must be gated for orders with a required payment snapshot.
- The current checkout method is not a request-idempotent replay contract: a repeated request after the first successful checkout encounters the deleted cart rather than returning the existing order. `@RetryOnOptimisticLock` does not by itself provide a client request idempotency key.

## Agreed checkout and amount rules

- Check gateway readiness first. If it is not `READY`, use the existing direct `PAY_LATER` order path regardless of saved terms. Do not create a payment requirement or attempt.
- When ready, use Slice 1's `EffectivePaymentPolicyResolver`; do not implement a second copy of policy precedence in cart/order code.
- For a required-upfront order, calculate from the persisted `Orders.totalOrderValue` at checkout. This is the existing grand total after the order's current discounts, GST treatment, and applicable freight/labour charges and taxes. Do not add a second pricing calculation or a client-provided amount. Current `OrderCalculationService` resets `roundOffAmount` to zero, so payment must not independently add an order round-off.
- Phase 1 order and gateway currency is INR. Do not add currency conversion or a customer-selectable currency.
- A 100% policy charges the exact persisted total to paise. For 1–99%, calculate `advance = round_to_nearest_rupee(orderGrandTotal × requiredPercentage / 100)` using `HALF_UP` for positive amounts (50 paise rounds up). In every required-upfront case, `remainingAtCheckout = orderGrandTotal - advance` exactly; this is not an accounts-receivable record or later online payment obligation in Phase 1.
- The payment-window duration is configured per supplier gateway by platform administrators and snapshotted for the order. After a terminal failed/cancelled attempt, each permitted retry started before the current order deadline resets that deadline using the same duration. The provider attempt may expire sooner. Allow at most three attempts total including the initial attempt. A customer who abandons payment leaves the order pending until the current order deadline; expiry or failure/cancellation of the third attempt cancels the order and releases reserved inventory.
- Existing order pricing, GST, and tax behavior remains unchanged. The order grand total is the input to payment calculation, not an output to rewrite.

## Selected order/payment workflow

Use a distinct `PAYMENT_PENDING` order status for required-upfront checkout. Verified payment moves the order to the existing `PLACED` state. A supplier may cancel an unpaid pending order with a reason and immediate inventory release. The status matrix and implementation details are in [implementation design](implementation-design.md).

| Checkout branch | Order status | Payment requirement | Customer experience | Supplier experience |
| --- | --- | --- | --- | --- |
| Gateway not ready | Existing `PLACED` | Snapshot says `NOT_REQUIRED`; no payable obligation/attempt | Existing order-placed behavior | Existing new-order behavior; can fulfill normally |
| Gateway ready, `PAY_LATER` | Existing `PLACED` | Snapshot says `NOT_REQUIRED`; no payable obligation/attempt | Existing order-placed behavior | Existing new-order behavior; can fulfill normally |
| Gateway ready, `REQUIRED_UPFRONT` | `PAYMENT_PENDING` | Snapshot requires the configured amount | Show amount due, order total, and pending/retry path | Show payment-pending order with reserved stock; block fulfillment actions and total-changing edits |
| Required payment verified | `PLACED` | Required amount is satisfied | Show payment confirmed and order awaiting supplier | Normal fulfillment actions become available |
| Attempt fails or customer closes provider checkout | Remains `PAYMENT_PENDING` | Failed/cancelled attempt is not success; obligation remains open | Explain failure/cancellation and allow safe retry until expiry | Continue to show payment pending; do not accept/process |
| Required attempt expires unpaid | Existing `CANCELLED` via Slice 4 | Expired/cancelled with persistent reason | Show the cancellation reason | Show the cancellation reason; use existing inventory-release behavior |

Browser return alone never marks payment successful. A provider failure or customer closing hosted checkout must not silently turn a required-payment order into a pay-later order. Leaving without paying keeps the order pending until its current order-level deadline. The supplier may cancel an unpaid pending order earlier when a stock or fulfillment problem is discovered.

## Policy and amount snapshot

At checkout, create a durable payment-terms snapshot for every cart order, including `PAY_LATER` and gateway-not-ready outcomes. A `NOT_REQUIRED` snapshot does not create a payable obligation or provider attempt. For a required-upfront order, the same snapshot is also the obligation record. Do not rely on re-reading mutable supplier settings or a live policy to interpret an existing order. The snapshot should include at least:

- effective terms: `PAY_LATER` or `REQUIRED_UPFRONT`, and the effective whole-number percentage where applicable;
- resolution source (`GATEWAY_NOT_READY`, direct customer policy, supplier default, or ready-gateway system default), plus policy ID and a copied policy name when a direct policy supplied the terms;
- currency (`INR`), order grand total used as the calculation base, amount due now, and exact remainder at checkout;
- a creation timestamp and snapshotted supplier-specific payment-window duration. Every payment attempt stores the current order-level deadline derived from that duration and its provider-specific deadline when shorter. A retry is allowed only after a terminal failed/cancelled attempt, before the current order deadline, and while fewer than three total attempts exist; starting it resets the order deadline. The user-visible order workflow is `PAYMENT_PENDING` → `PLACED` after verified payment → existing fulfillment statuses, or `CANCELLED` when the current order deadline expires or the third attempt fails/cancels.

The copied terms and calculated amounts are authoritative for the order even after supplier policy edits, gateway readiness changes, or later policy deactivation. Keep policy source/name/ID out of customer-facing checkout APIs. Supplier order views may show the customer-relevant requirement and payment status without exposing gateway secrets.

See the implementation design for the storage options and recommendation. Payment attempts are child records owned by Slice 3; do not create provider attempt state in Slice 2.

## Acceptance criteria

- Customer cart checkout resolves terms through Slice 1's readiness-first resolver.
- A non-ready gateway uses direct `PAY_LATER`, snapshots that effective outcome as `NOT_REQUIRED`, creates no payable obligation or attempt, and keeps the current order-placement behavior.
- A ready gateway with `PAY_LATER` snapshots that effective outcome as `NOT_REQUIRED`, creates no payable obligation or attempt, and keeps the normal placed order behavior.
- A ready gateway with `REQUIRED_UPFRONT` persists exactly one order payment snapshot using the server-computed, snapshotted INR amount and creates the order as `PAYMENT_PENDING`; checkout cannot silently bypass it.
- Calculation uses the existing persisted grand total; 100% is exact to paise and 1–99% rounds to the nearest rupee with `HALF_UP`. `remainingAtCheckout` equals the exact grand total minus the due-now amount.
- `PAYMENT_PENDING` orders cannot become fulfillable before verified payment. A retry is available after a terminal failed/cancelled attempt while the current order deadline is open and fewer than three total attempts have been created. A retry resets the order deadline; a fourth attempt is rejected.
- The verified gateway amount received at checkout remains an immutable advance record. Supplier amendments and actual dispatch quantities cannot change payment captures or create a top-up/refund flow.
- Policy edits, supplier default changes, and gateway readiness changes do not rewrite an existing order's payment snapshot.
- Amount-changing order edits are blocked while required payment is outstanding. Post-payment/pre-invoice amendments and fulfillment quantities are specified in Slice 5.
- Checkout retry/replay cannot create duplicate orders or payment obligations. The UI can recover the existing pending order after a response loss.
- Customer and supplier views distinguish awaiting payment from a normal placed order and explain the next action. Customer output contains only the amount/action needed, not policy identity/source or gateway configuration.
- Existing order price and tax calculations remain unchanged. Focused implementation tests cover each checkout branch, rounding, idempotency, snapshot stability, fulfillment gating, and cross-company authorization.

## Boundaries and dependencies

- Depends on Slice 1's policy and assignment contract and `EffectivePaymentPolicyResolver`.
- Slice 2 owns the order payment requirement/snapshot and checkout-facing contract.
- Slice 3 owns supplier gateway credential configuration/readiness integration, provider attempts, provider callbacks, and retries. Slice 2 consumes the capability port; it does not add a supplier API-key settings UI or store raw credentials.
- Slice 4 owns attempt expiry, automatic order cancellation, cancellation reason visibility, and late-success recovery.
- Do not alter protected pricing calculations in `CustomerPricingService`, `ProductService.updatePricingFields`, `CartService`, or `OrderService` without explicit approval. Adding a read-only amount calculation from the persisted grand total is allowed by this requirements slice.
- Current Slice 1 fallback is `NOT_CONFIGURED`; test the required-payment branch with a controlled test capability. Do not expose a client toggle or supplier-editable readiness flag to make it appear ready.

## Decisions recorded and carry-forward

Slice 2's order-state and amount decisions are recorded: use `PAYMENT_PENDING` until verified payment; a supplier may cancel an unpaid pending order with a reason and immediate stock release; 100% is exact to paise and 1–99% rounds to the nearest rupee (`HALF_UP`); currency is INR. Customer abandonment waits until the current order deadline. A retry after terminal failure/cancellation resets that deadline, with a cap of three attempts total.

Slice 5 owns supplier-applied pre-invoice changes, visible audit history, multiple partial shipments, reducing an undelivered remainder through the normal order-amendment flow, overship guards, and the invoice-issuance boundary. Customer approval is not required. The original gateway capture remains an advance; refunds, top-ups, and other payment adjustments remain out of scope.

## Likely touchpoints

`easylyf-om`: cart/order checkout, payment policy resolver integration, order payment persistence, order read/update authorization and fulfillment guards, order DTOs, and Liquibase. `b2b-street-client-ui`: customer checkout/payment-required state and supplier order/payment summary. `easylyf-gateway`: only if a new checkout/order API route needs a coarse route rule. Refresh the UI OM contract snapshot from local OM after API changes.
