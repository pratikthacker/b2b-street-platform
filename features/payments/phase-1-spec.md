# Supplier Direct Payment Gateway — Phase 1 Specification

## Status

Product and architecture decisions recorded so far are summarized below. Slices 1 through 4 are implemented and merged to their master branches. Slice 3 sandbox verification and manual EC2 profile association remain pending. Slice 5 implementation is underway locally and remains unmerged. The [integrated slices](phase-1-slices/README.md) are the delivery plan. This specification is canonical when a slice is unclear; update both together when a refinement changes an accepted decision.

## 1. Product Goal

Let a customer pay for a supplier's cart order through a payment provider when the supplier requires payment during checkout. If the supplier allows pay later, the customer can place the order without B2B Street requiring an online payment. Customer funds settle directly to the supplier.

## 2. Phase 1 Scope

### In scope

- Payment gateway checkout and collection apply only to customer-cart orders. Slice 5 order amendments and shipment fulfillment also apply to eligible supplier-created sales orders.
- Easebuzz is the only provider integrated in Phase 1. Each supplier may have multiple configured payment connections, but at most one is active per supplier/runtime environment; platform administration selects it and checkout uses it automatically. Keep provider adapters open for additional gateways and distinct bank-direct APIs in later phases; no generic shared bank protocol is assumed.
- Named payment policies define reusable terms and are assigned directly to customers; each customer has at most one assigned policy. Other customers use the supplier-wide default policy. Phase 1 terms are pay later or required upfront payment (full amount or a configured minimum percentage); optional online payment is deferred to a future phase.
- For pay-later terms, B2B Street places the order through the existing direct checkout path without collecting or tracking subsequent payment.
- Required-upfront cart checkout creates an order in `PAYMENT_PENDING`. Verified required payment moves it to `PLACED`; supplier fulfillment is blocked until that transition. A supplier may cancel an unpaid pending order when it cannot fulfill it, with a reason and immediate inventory release. Customer abandonment waits for the order-level expiry.
- Required-payment window defaults to 30 minutes and is configurable by B2B Street platform administrators per supplier connection from 15 minutes through 24 hours. Starting each permitted retry resets the current order-level deadline using the snapshotted duration; the provider attempt may expire sooner. There is no additional grace period after the current deadline. Allow at most three provider attempts per order, including the initial attempt. Expiry of the current order window or failure/cancellation of the third attempt cancels the unpaid order, releases reserved inventory, and shows the reason to customer and supplier.
- Versioned supplier-applied changes to eligible customer-cart and supplier-created sales orders until full delivery, including shortages, substitutions, agreed quantity increases/reductions, item additions, and removal of undelivered items; durable before/after audit history visible to customer and supplier; and shipment dispatch snapshots plus final delivered quantities recorded per shipment. Shipment quantities can be adjusted in `PACKING` or `SHIPPED` and become immutable at `DELIVERED`; post-dispatch adjustments preserve the original dispatch snapshot and record actor/time/reason. Customer approval in B2B Street is not required. If a payment snapshot exists, the gateway amount received at checkout remains immutable; Phase 1 does not adjust it when final supply differs.
- Shipment count per order is unbounded. Current estimates are one shipment for most orders and two or three for some; this is capacity planning context, not a product, database, API, or UI limit. Record each actual order-status transition once in a compact history row containing old status, new status, timestamp, and actor or system source. Keep detailed amendment and shipment facts in their own records and link them from the order timeline; do not duplicate their snapshots in status history. Do not fabricate historical transition details that are not available at migration time.
- Payment gateway fee allocation is controlled by the provider account configuration. B2B Street does not provide supplier/customer fee-bearer settings, calculate gateway fees, or alter the order amount for them. A provider-specific input is considered only if the selected provider explicitly requires it; Easebuzz Phase 1 calls do not send one.
- B2B Street system-admin management of multiple supplier-scoped provider connections and credentials. Initial credential provisioning may use controlled database operations; no public credential-management API is required for the first rollout.
- Durable payment and order records, webhook processing, signature verification, retries, and operational reconciliation.
- Payment module boundaries that support additional providers and later extraction from the OM module monolith.

### Out of scope

- Payment collection for supplier-created orders (design for a later extension, but no phase-one UI or flow).
- Platform collection, escrow, or split settlement.
- Credit limits, credit periods, due-date calculation, accounts receivable, and automated or manual tracking of any amount paid outside B2B Street.
- Immediate customer cancellation of a `PAYMENT_PENDING` order (customer abandonment waits for expiry), chargebacks, post-delivery return/quality-claim workflows, supplier settlement payouts, and tracking supplier/customer credits or offline payments. All refund, top-up, and other gateway payment-adjustment flows are out of scope. Supplier cancellation of an unpaid pending order is in scope.
- Actual GST invoice generation, invoice registration, shipment-based invoicing, and statutory invoice/credit-note adjustment workflows are out of scope. The current UI's “invoice” is an order-details PDF; generating or viewing it does not block order amendments. The future invoice workflow will define its own amendment and correction rules.
- Implementing a second provider adapter or bank API in Phase 1. Multiple supplier-scoped connections can be configured, but only one is active at a time per supplier/runtime environment. Automatic fallback after an attempt starts is out of scope because the first provider may still capture funds.

## 3. Actors

- Customer user: submits a cart order and pays the required upfront amount when policy requires it.
- Supplier owner: initially manages payment policy, applies order amendments, manages shipments, and may cancel an unpaid payment-pending order if unable to fulfill; permission checks should allow later decomposition into supplier roles.
- Fulfillment staff: work from the separate Shipments area and shipment-focused APIs to prepare/confirm shipments and mark delivery when authorized by the supplier company. They see the operational order context required for the shipment, without order totals, line prices, charges, or payment amounts.
- The supplier and delivery-staff shipment lists share the Sales Orders responsive queue structure: status tabs with counts, search/date/filter toolbar, and a Compact table / Extended cards toggle (Compact by default). Keep status, transporter, text, date, sort, and layout state in the URL. Initially fetch grouped per-status counts for the selected filters (the created-date range defaults to anytime) and open the Packing queue by default. Fetch each selected queue with infinite scroll. Order tabs as Packing, Shipped, Returned, Delivered, Cancelled, and All. All shows newest shipments first by default; each individual status tab shows oldest shipments first so packing staff can work through older shipments. Users can override either tab with the other sort. Apply filtering and sorting on the server before pagination and keep each role's existing company scope.
- Customer user: sees the current order revision, supplier-applied changes with before/after values, actor, reason, and time, current shipment quantities and relevant post-dispatch adjustments, supplier-reported delivery state grouped by shipment, and the original gateway amount received as an advance.
- B2B Street system administrator: provisions and manages supplier gateway configuration.
- Payment provider: creates payment orders, presents enabled payment methods, and reports results via signed callback/webhook.

## 4. Proposed Product Model

### 4.1 Supplier payment policy

Each supplier can configure one broad default payment policy for every customer without a direct policy assignment. A supplier can create named reusable payment policies and assign them directly to one or more customers who need terms different from that broad default. A customer can be assigned to at most one policy. Policies are term records, not customer groups.

Phase 1 policy terms are `PAY_LATER` and `REQUIRED_UPFRONT`. Required upfront payment uses a whole-number percentage from 1 through 100; its default is 100, meaning full order value, while a lower percentage means the minimum amount due at checkout. Phase 1 does not let a customer elect to pay online under `PAY_LATER`; checkout places that order directly using today's pay-later behavior. A later phase may add a separate optional-full-payment term without changing the meaning of either Phase 1 term.

Before supplier payment settings or checkout terms apply, check safe gateway readiness. Ready means B2B Street's system administrator configured and activated one usable supplier-scoped payment connection. When none is ready, payment-related supplier configuration is unavailable and checkout uses `PAY_LATER` with today's direct order placement, regardless of saved policies or supplier defaults. Keep saved values dormant so they can apply again if gateway readiness returns. Phase 1 does not offer customer provider selection.

When the gateway is ready, resolve terms by direct customer policy, then explicit supplier-wide default, then the implicit system default of `REQUIRED_UPFRONT` at 100%. The supplier can explicitly choose `PAY_LATER` or `REQUIRED_UPFRONT` with a 1–100% amount as its broad default. A customer has one direct policy assignment and there is no priority-based resolution.

Payment readiness is derived from B2B Street system-admin-managed supplier connection configuration and safe provider metadata; do not add a second supplier-editable gateway-enabled flag to `CompanySettings`. Phase 1 integrates Easebuzz only, while the provider boundary remains open to additional gateways and bank-direct provider adapters in later phases.

### 4.2 Amount and lifecycle semantics

- Order value is calculated by existing OM pricing logic and is not changed by payment processing. The payment calculation basis is the persisted `Orders.totalOrderValue` at checkout, including every component the existing calculation puts in that grand total (line pricing/discounts, GST treatment, and applicable freight/labour charges and taxes). Do not add a separate component outside the existing grand total; current `OrderCalculationService` sets `roundOffAmount` to zero.
- Phase 1 order and gateway currency is INR only; currency conversion is out of scope.
- For a 100% upfront policy, require the exact persisted grand total to paise. For a 1–99% upfront policy, calculate the configured percentage and round the amount due to the nearest whole rupee using `HALF_UP` for positive values. Snapshot `remainingAtCheckout` as the exact order total minus the amount due. This remainder is a checkout calculation only, not an accounts-receivable, due-date, or subsequent payment record.
- A required-upfront amount is always at least ₹1.00, as confirmed by the product owner. The provider adapter sends that amount as a fixed two-decimal INR string without rounding it again or adding a gateway fee.
- Payment window configuration defaults to 30 minutes, allows platform-admin values from 15 minutes to 24 hours, and has no additional grace period. The selected duration is snapshotted at checkout; a permitted retry resets the deadline from the same snapshot.
- Provider-side gateway charges do not alter product, tax, freight, or order value fields. B2B Street does not calculate or decide who bears them. If a provider explicitly requires a fee-related request input or returns a fee amount required for reconciliation, handle only that provider-specific field in the adapter and keep it separate from the order payment obligation.
- A payment-required checkout creates a durable order/payment obligation before redirecting to provider checkout. It must not be treated as supplier-fulfillable until the required upfront amount is confirmed.
- A required-upfront cart order is `PAYMENT_PENDING` until server-verified payment meets the snapshotted requirement, then becomes `PLACED`. Failed attempts do not reset the order to pay later. Each permitted retry creates a new attempt window using the snapshotted supplier duration; at most three attempts total are allowed per order.
- Supplier-applied order changes until full delivery are versioned and audited atomically, with no customer approval step. Preserve before/after order values, line/charge changes, supplier actor, reason, and timestamp; show the history in customer and supplier order views. Keep the original checkout total and gateway amount received immutable, and keep each commercial revision, dispatch snapshot, pre-delivery shipment adjustment, and final delivered quantity separately traceable. If the supplier will not deliver the remaining quantity, reduce or remove it through this same revision flow. The current order-details PDF is not a tax invoice or edit lock.
- The gateway amount received remains an advance against the eventual supply even if supplier-applied revisions or shipped quantities change the order value. The supplier reconciles any commercial difference, refund, or extra collection in its accounting software. B2B Street must not label the online capture as settlement of the final supply or invent a balance due.
- Actual invoice/e-invoice generation, registration, and correction are not part of Slice 5. Future invoicing may be shipment-based and must define its own immutable document and order-change boundary.
- Gateway browser success is not authoritative. Server-side signature verification plus provider status/webhook reconciliation determines payment success.
- Each payment attempt stores the current order-level deadline derived from the supplier-specific duration snapshotted for the order, plus its provider-specific deadline when shorter. A retry is allowed only after the previous attempt reaches a terminal failed/cancelled state, before the current order deadline, and while fewer than three attempts have been created; starting it resets the order deadline using the same duration. Expiry of the current order deadline cancels an unpaid order and releases inventory. If the third attempt fails or is cancelled, no further retry is available and the order is cancelled; if it remains in progress, it can finish until its own provider/order deadline. Late success after cancellation/expiry must be reconciled explicitly and must not silently create duplicate orders or apply money twice.
- For pay later, checkout places the order without creating a payment attempt. Any COD, direct bank payment, or other collection arrangement is managed by the supplier outside B2B Street.
- If the supplier requests a partial upfront amount, B2B Street records the required and collected gateway amounts and may snapshot the exact arithmetic remainder for order context. It does not track that remainder as an accounts receivable, due date, or payment obligation.

## 5. Functional Requirements

### FR-001 — Policies

When the supplier gateway is ready, supplier owner can create, edit, deactivate, and directly assign reusable named payment policies to customers, and separately set or clear broad supplier default terms. If no explicit default is set, ready gateway configuration implies `REQUIRED_UPFRONT` at 100%. When the gateway is not ready, these settings are not applicable and checkout uses `PAY_LATER`; stored settings are retained dormant. Changing a policy affects future checkouts; each order retains a snapshot of the effective payment terms used at checkout.

### FR-002 - Customer assignment

Supplier can assign each customer in the supplier company scope to one payment policy or clear the assignment so the customer inherits broad supplier default terms. Checkout checks gateway readiness first. When the gateway is ready, it resolves direct policy, explicit supplier default, then implicit `REQUIRED_UPFRONT 100%`. When it is not ready, checkout resolves `PAY_LATER` before consulting saved policy settings.

### FR-003 — Checkout decision

Checkout first checks gateway readiness. If the gateway is not ready, the payment flow is not applicable and cart checkout places the order directly without a gateway attempt, as it does today. If the gateway is ready, `PAY_LATER` also places the order directly; `REQUIRED_UPFRONT` creates a `PAYMENT_PENDING` order and requires the full or configured upfront amount before transitioning it to fulfillable `PLACED`. Failed attempts leave the order pending while retries remain; each retry restarts the supplier-configured window, with three attempts total including the initial attempt. Supplier cancellation of an unpaid pending order records a reason and releases stock immediately; customer abandonment waits for active-window expiry or exhaustion of failed attempts. Customer-elected optional payment under pay-later terms is out of scope for Phase 1.

### FR-004 — Checkout payment record

Persist the original checkout total, required upfront amount, confirmed gateway amount received, currency, and payment status as distinct values. Capture and provider event records must be immutable/auditable enough to explain callbacks and retries. Phase 1 has no refund/top-up/payment-adjustment records, no final-settlement calculation, and no credit-term, due-date, offline-payment, or supplier/customer credit tracking.

### FR-005 — Gateway configuration

System admin can provision multiple supplier-scoped provider connections, each with an explicit provider and test/live mode, and activate one connection per supplier/runtime environment through a controlled operational process. Store provider credentials in AWS Secrets Manager; OM stores only the secret ARN/version reference and reads the exact needed version through least-privilege server IAM. Never expose secret material through APIs, logs, UI, or exception messages. Keep environment/mode explicit to prevent test/live key mixing. Switching the active connection affects future attempts only; existing attempts retain their provider connection and secret-version snapshot for reconciliation.

### FR-006 — Provider boundary

Provider-neutral application services own payment intent lifecycle and internal statuses. Provider-specific request/response mapping, signature verification, and webhook parsing stay behind a provider adapter. Provider IDs and raw webhook evidence are retained safely for support and reconciliation.

### FR-007 — Provider-managed gateway charges

Gateway configuration determines who bears gateway charges. B2B Street does not expose supplier/customer fee-bearer settings, calculate or add gateway fees, or include them in the order amount. Easebuzz is configured account-side and its Phase 1 calls send no fee-bearer input. For a future provider, introduce a provider-specific input only if its API explicitly requires one; keep it inside that adapter and do not add a supplier policy choice.

### FR-008 — Idempotency and concurrency

Duplicate checkout and amendment requests, provider callbacks, and webhooks must not create duplicate orders/revisions or apply an event more than once. Concurrent payment attempts, amendments, and shipment submissions for one order must be controlled. No payment adjustment operation is provided in Phase 1.

### FR-009 — Expiry and reconciliation

Snapshot the supplier-specific payment-window duration when the order enters `PAYMENT_PENDING`. Use a 30-minute default and permit platform-admin configuration from 15 minutes through 24 hours per supplier connection. There is no grace period after expiry. The initial attempt sets the order-level payment deadline; each permitted retry sets a fresh order-level deadline using the same duration. Store that deadline and any shorter provider deadline on the attempt. Allow at most three total attempts including the initial attempt. If the current order deadline expires, or the third attempt ends failed/cancelled, automatically cancel the still-unpaid order with a persistent reason visible to customer and supplier and release inventory through the existing order cancellation path. Supplier-initiated cancellation of an unpaid `PAYMENT_PENDING` order requires free-text reason from 10 through 500 characters after trimming whitespace. Persist that explanation with a stable machine-readable reason code; system expiry and attempt exhaustion use reason codes and display messages. Use one shared OM expiry scheduler across tenants: discover only due tenant IDs, then process each under its tenant context. Do not gate expiry on an active gateway connection, since an existing obligation must still expire if its connection is disabled. The third active attempt may still succeed before its deadline. Reconcile asynchronous provider events and late success/failure against local state. Expiry and callback processing must be idempotent.

If the provider reports a successful capture after the order is already expired or cancelled, retain the order as `CANCELLED`, leave inventory released, and record the late success for platform-admin reconciliation. Do not reopen the order automatically or start a refund workflow; refunds and other payment adjustments remain outside Phase 1.

### FR-011 — Order amendments and shipments

Supplier may directly apply an order change against the current revision for a customer-cart order or supplier-created sales order until the order is fully delivered. This includes agreed quantity increases or reductions, adding items, and removing items with no delivered quantity. Include a reason for offline discussions; customer approval in B2B Street is not required. Preserve delivered quantities. When a reduction makes undelivered allocations exceed the new order quantity, automatically trim allocations in reverse shipment-number order in the same transaction and record the amendment reason. Apply each amendment atomically through existing OM pricing/tax and inventory logic and record immutable before/after values, revision, supplier actor, reason, and timestamp for customer and supplier order views. One order can be fulfilled through one complete shipment or any number of partial shipments. A supplier owner or authorized staff member creates a shipment, defaulting to all quantities available to allocate. Fulfillment staff use a separate Shipments area and shipment-focused APIs. The supplier owner and fulfillment staff may reduce/remove quantity from a shipment in `PACKING` or `SHIPPED`; the owner or staff with the required permission may add items or increase quantity from the order while the shipment is undelivered. A reduction returns that quantity to the order's available-to-allocate remainder. If an authorized quantity adjustment leaves a PACKING or SHIPPED shipment with no positive lines, cancel it and release its allocation; reserve RETURNED for an actual failed trip. Preserve the original dispatch snapshot and record post-dispatch adjustments with actor, time, and reason; freeze final quantities when the shipment is marked `DELIVERED`. If a reduction makes undelivered shipment allocations exceed revised quantity, trim those allocations in reverse shipment-number order in the amendment transaction, preserve dispatch snapshots, and record each adjustment with the amendment reason. Added or increased order quantity stays available to allocate until an authorized supplier user assigns it from shipment detail or creates another shipment. Each shipment has its own address and transport snapshot, defaulted from the order and changeable while packing. Authorized supplier users may mark each shipment delivered, with actor and time recorded. Customers see current shipment quantities, adjustment details needed to explain a post-dispatch change, shipment-specific address/transport, and supplier-reported delivery state. Customer and supplier order details show per-item packing, shipped, delivered, and pending quantities inline under each order line when the user enables the Shipment progress toggle beside Tax Details. Show the toggle only when at least one non-cancelled shipment is visible to that user; ordered quantity remains in the normal order line. Shipment summary cards focus on shipment-level details and links without repeating per-item progress; shipment pages link back to their order. The aggregate order becomes `DELIVERED` only when delivered shipment quantities cover the current revision and no undelivered shipment quantity remains. If the supplier will not deliver a remainder, reduce or remove it through this same audited order-amendment flow; once all quantities in the revised order are delivered, the order is automatically `DELIVERED`. Keep any existing checkout payment snapshot and confirmed gateway amount received unchanged; do not create payment adjustments or represent the difference as a tracked balance/refund. Supplier handles resulting collection/refund/accounting in its accounting software. The current order-details PDF is not an actual invoice and does not block amendments. Actual GST invoice generation/registration and future shipment-based invoice rules are outside this flow. Post-delivery return/quality-claim workflows and offline credit tracking are out of scope.

If the supplier will not deliver an unfulfilled remainder, apply a normal audited order revision to reduce or remove it; no separate fulfillment-closure action or order status is needed. For example, if the current order is revised from 10 cases to 6 while a shipment currently has 6 cases in transit, the order stays `SHIPPED` until that shipment is marked delivered, then automatically becomes `DELIVERED`. The shipment can also be adjusted before delivery; any quantity removed returns to the order's available remainder and preserves the original dispatch snapshot with a quantity-adjustment record. Inventory for an order quantity removed by an order amendment is released through that amendment. Each shipment can be marked delivered by an authorized supplier user; the aggregate order becomes `SHIPPED` when all current revised quantities are at least in `SHIPPED` state and none remain in packing or available to allocate, and becomes `DELIVERED` when delivered shipment quantities cover the current revision. For Phase 1, inventory stays reserved through packing and transit and is adjusted only when a shipment is marked delivered to the customer, regardless of transport type; carrier handover or quantity reallocation alone does not consume inventory. Amendments, shipment quantity adjustments, shipment confirmation, and delivery marking do not require a ready payment gateway. Gateway payment policy applies only to customer cart checkout; shipment workflow applies to eligible customer-cart and supplier-created sales orders.

Supplier-created sales orders default to `PLACED` and can move directly into shipment preparation. Creating the first `PACKING` shipment moves the aggregate order to `PROCESSING`; do not require separate Accept or Start packing actions. Keep `ACCEPTED` in the backend enum for compatibility and possible future review workflows, but hide it from current UI labels/actions and migrate current orders in that status to `PLACED`. If every shipment on an order is `CANCELLED`, return the order to `PLACED` so the supplier can create a replacement shipment. Keep partial-shipment progress derived from shipment quantities rather than persisting `PARTIALLY_SHIPPED`.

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
- Given a provider reports success after an unpaid order has expired or been cancelled, the order remains cancelled with stock released and the payment is recorded for platform-admin reconciliation; it is not automatically reopened.
- Given a verified payment success, when the provider event is delivered more than once, then the payment is applied exactly once and the order is confirmed exactly once.
- Given a required-payment attempt fails, when the customer starts another attempt before the current order deadline and fewer than three total attempts exist, then the retry resets the order deadline using the snapshotted supplier duration. A provider-specific attempt deadline may be shorter. After three total attempts, no fourth attempt is allowed; the active third attempt can finish until its deadline.
- Given a required upfront attempt expires unpaid, then the order is automatically cancelled, the reason is visible to customer and supplier, and the expired attempt cannot be reused.
- Given a delayed success arrives after local expiry, when reconciliation runs, then the event is recorded and handled without duplicate order/payment application or silent loss.
- Given supplier A tries to view or change supplier B's policies/configuration, then the operation is denied even when IDs are known.
- Given Easebuzz account configuration controls gateway-charge allocation, then B2B Street sends no fee-bearer instruction and does not calculate or add a gateway fee to the order amount.
- Given a future provider explicitly requires a fee-bearer request input, then a separately refined provider adapter may map provider-connection configuration into that input; supplier payment policies and order pricing remain unchanged.
- Given the customer completes checkout in provider UI but the browser never returns, then a valid webhook/provider verification can still settle the local attempt.
- Given a supplier has exactly one eligible payment connection for the obligation, when the customer starts payment, then that connection is selected automatically and snapshotted on the attempt.
- Given a provider initialization or payment attempt has an ambiguous outcome, then the system does not silently start an attempt through a different connection; it reconciles the original attempt first.
- Given a supplier applies an in-scope order change before full delivery, then the change is immediately current, its before/after values, actor, reason, and time are visible to both parties, and the original checkout amount received remains unchanged and visible as an advance.
- Given a paid order is partially shipped, then actual quantities per shipment remain distinct from accepted order quantities and the payment summary does not claim that the final supply has been paid in full.
- Given an order-details PDF already exists for an order, then it does not block commercial amendments and is not presented as a GST invoice.
- Given the supplier will not deliver an unshipped remainder, then it is reduced or removed through an audited order revision, and the order becomes `DELIVERED` once all quantities in the revised order are delivered.
- Given an order is partly fulfilled or has a returned shipment, then its order status and shipment summary do not claim undelivered or returned quantities as delivered.
- Given a shipment is created, then it copies the current order shipping address and transport defaults, can have its own values while packing, and preserves those values after shipping; changing order defaults does not rewrite existing shipment details.
- Given a user views shipment details, then only lines with a positive effective quantity are shown with one clear Quantity value; zero-quantity lines remain available to audit and restore, and quantity-change history appears separately below the item list.
- Given a shipment has quantity changes, then history entries are ordered newest first by change time, show the timestamp as the entry heading, and identify the affected item in the change summary.
- Given supplier users view an order, then each line and the order summary distinguish packing, in-transit, delivered, and available-to-allocate quantities, with links to shipment details and back to the order.
- Given fulfillment staff use the Shipments tab and its APIs, then they receive shipment and operational order context only, without order totals, item prices, charges, or payment amounts.
- Given a supplier creates a shipment from an order, then the quick action allocates all available quantities by default and a separate action lets the supplier choose smaller quantities; contextual actions are available only when valid for the order/shipment state and user permission.

## 7. Initial Epic and Story Map

### EP-PAY-01 — Supplier payment policies and customer assignment

- ST-PAY-01: As a supplier owner, I can set broad supplier-wide default terms and create named reusable payment policies for customer-specific terms (pay later or required upfront with a 1–100% amount). Gateway-charge allocation is provider-managed.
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

### EP-PAY-05 — Provider-managed charges and provider-neutral module boundary

- ST-PAY-15: As the system, I follow fee configuration at the payment-provider account. B2B Street does not model who bears gateway fees or calculate/add those fees to order amounts; only a provider API requirement may introduce a provider-specific server-side input.
- ST-PAY-16: As a customer, I can see the provider's checkout amount and any provider-presented fee before confirming payment; B2B Street does not estimate or calculate it.
- ST-PAY-17: As a developer, I can integrate the selected provider behind provider-neutral payment contracts and add another provider without changing order policy logic.

### EP-PAY-06 — Order revisions and fulfillment facts

- ST-PAY-18: As a supplier owner, I can apply a versioned change to an eligible customer-cart or supplier-created sales order until it is fully delivered, with a reason and line/charge changes, and both parties can see the audit history without requiring an in-app customer approval.
- ST-PAY-19: As a supplier, I can record actual quantities in one or more shipments without overwriting the current order revision or previously recorded shipments.
- ST-PAY-20: As a customer or supplier, I can distinguish the current order quantities, per-item packing/in-transit/delivered/available-to-allocate totals, and each shipment's quantities, address, transport, and delivery state; (when a payment snapshot exists) I can also see the original checkout total and immutable gateway amount received as an advance.
- ST-PAY-21: As a fulfillment staff member, I can use a separate shipment work area and shipment-focused APIs that show only operational order context, without exposing order totals or payment amounts.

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
- TASK-PAY-025: Implement safe retry semantics against the same order obligation: each retry before the current deadline starts a fresh window using the snapshotted supplier duration, with three attempts total including the initial attempt.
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

- TASK-PAY-035: Implement scheduled expiry for unpaid orders using each attempt's deadline derived from the supplier-specific duration snapshotted on `PAYMENT_PENDING`; retries restart the window and no more than three attempts total are allowed.
- TASK-PAY-036: Keep an order cancelled after a provider success reported after local expiry/cancellation; retain released stock and record the late capture for platform-admin reconciliation without automatic reopening or refund handling.
- TASK-PAY-037: Add an admin/operator read-only payment reconciliation view or report with provider reference and event history.
- TASK-PAY-038: Add tests for expiry races, late success, and repeated expiry execution.

### ST-PAY-15/ST-PAY-16 tasks

- TASK-PAY-039: Record the selected provider's documented charge behavior. Easebuzz charge allocation is account-side and its integrated API requests have no fee-bearer input.
- TASK-PAY-040: Keep fee-responsibility absent from B2B Street policy and order contracts; add a provider-specific input only for a future API that explicitly requires one.
- TASK-PAY-041: Keep provider-hosted checkout responsible for presenting provider-calculated customer charges; do not calculate or add gateway fees in B2B Street.
- TASK-PAY-042: Retain provider-returned fee/bearer evidence separately only when needed for reconciliation, without changing order value or required payment amount.
- TASK-PAY-043: Add tests proving provider-managed charges do not change the B2B Street order amount and that fee-bearer input is absent unless the adapter contract requires it.

### ST-PAY-17 tasks

- TASK-PAY-044: Define extraction-ready payment module packages and provider-neutral ports without introducing network/service infrastructure.
- TASK-PAY-045: Add architecture decision record for module boundary, credential storage, and direct-to-supplier fund flow.
- TASK-PAY-046: Add provider contract tests that exercise the selected adapter through the provider-neutral port.

### ST-PAY-18/ST-PAY-20 tasks

- TASK-PAY-047: Define compact immutable order revision/audit records with reason, actor, timestamp, before/after snapshots, and a reviewed quote token for stale-edit protection; define shipment create and lifecycle replay behavior.
- TASK-PAY-048: Add company-scoped supplier order-change APIs and customer/supplier order-history reads using explicit Java record DTOs and mappers; no customer approval endpoint is required.
- TASK-PAY-049: Apply supplier changes until full order delivery using existing OM pricing/tax calculations while preserving the original checkout total and gateway capture as immutable payment evidence; do not add top-up/refund or offline settlement tracking.
- TASK-PAY-050: Show current supplier-applied revision, compact order-status transitions (`old status`, `new status`, timestamp, actor or system source), shipment progress, amendment actor/reason/time, and before/after history. Link to revision and shipment records for detail rather than duplicating them in status rows; no-op/replayed changes create no duplicate rows, and missing pre-migration history is not fabricated. Show original checkout total and gateway amount received as advance only when a payment snapshot exists, without labelling it as final settlement or displaying an invented balance/refund.

### ST-PAY-19 tasks

- TASK-PAY-051: Replace or extend the one-to-one shipment representation with one-to-many shipment records and per-shipment order-line quantities that can represent complete and multiple partial shipments.
- TASK-PAY-052: Add idempotent, authorized shipment preparation, confirmation, undelivered quantity adjustment, and delivery marking, with separate shipment APIs/views. Show per-item order, packing, in-transit, delivered, and available-to-allocate quantities to supplier users; show shipment details and links both ways between order and shipment. Do not expose order/payment amounts to fulfillment staff or add per-line partial-delivery tracking within a shipment.
- TASK-PAY-053: Preserve the original dispatch snapshot and record any post-dispatch quantity adjustment with actor/time/reason; freeze the final effective shipment quantities at delivery. Expose quantity variance when actual supply differs; do not silently overwrite order-line quantities or create payment adjustments.

### ST-PAY-21 tasks

- TASK-PAY-054: Add a supplier Shipments tab and shipment-only fulfillment staff views with contextual quick actions, order/shipment navigation, per-shipment address/transport, and separate DTOs that omit sensitive order/payment amounts.
- TASK-PAY-055: Add focused checks for concurrent/replayed amendment and shipment submissions, pre-delivery quantity adjustment in `PACKING` and `SHIPPED`, rejection after `DELIVERED`, order-status recomputation, no inventory movement before delivery, company scope, amount-field redaction for fulfillment staff, revision/dispatch snapshots, address/transport snapshots, unchanged payment capture history, and unbounded shipment count. Verify estimates of one shipment usually and two or three sometimes impose no hard limit, and replace all active `OrderShipment` references before dropping the test-only `order_shipment` table.
- TASK-PAY-056: Start supplier-created sales orders in `PLACED`, create shipments directly from that status, and derive `PROCESSING`, `SHIPPED`, and `DELIVERED` from shipment lifecycle/progress. Hide the Accept and Start packing UI actions while retaining the enum; migrate current `ACCEPTED` orders to `PLACED`, and return orders to `PLACED` when all shipments are cancelled.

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
- The supplier's provider-account fee configuration and applicable payment-method/legal requirements remain operational onboarding concerns. B2B Street does not calculate, configure, or pass through gateway charges as order pricing.
- A gateway success and supplier bank settlement are separate events; B2B Street must not label a payment as settled to bank solely because the customer payment succeeded.
- Existing OM checkout creates a placed order synchronously. Introducing payment-pending state and preserving retry/expiry semantics requires a deliberate order lifecycle/API/UI contract update.
- Platform admin direct SQL provisioning reduces first-release API work but creates operational risks around encryption, audit, environment separation, and rotation. Define the runbook and database access safeguards before enabling live credentials.
- New payment AWS resources are managed exclusively with OpenTofu. Existing EC2 and legacy resources remain CloudFormation-managed while the planned full migration proceeds; changes to those existing resources are made manually in the AWS Console. The payment IAM role/profile is drafted in Tofu and is not attached to the existing EC2 instance. The last read-only `DescribeInstances` check found no profile attached. Associate the new profile manually in the console; do not add the association to either IaC stack until EC2 moves to Tofu.

## 11. Open Questions for the Next Refinement Pass

No blocking product or architecture decisions remain for Slice 3. Before sandbox/live verification, confirm the actual merchant account's webhook payload framing and acknowledgement behavior.

## 12. Provider Research Notes

- Easebuzz is selected for phase one. It documents hosted checkout/redirect integration, backend transaction verification, webhooks, and sandbox testing. Its public guidance says merchant credentials are generated/provisioned through the merchant dashboard, so access to Kharawala's existing test credentials may determine how quickly development can begin. [Easebuzz integration guide](https://easebuzz.in/explainers/payments/payment-gateway-integration/)
- Slice 3's current Easebuzz API plan is hosted Initiate Payment (`POST {payBase}/payment/initiateLink`), merchant return callbacks (`surl`/`furl`) with reverse-hash verification, and Transaction V2 lookup (`POST {dashboardBase}/transaction/v2/retrieve`) as the server-side confirmation/reconciliation API. Test hosts are `testpay.easebuzz.in` and `testdashboard.easebuzz.in`; live hosts are `pay.easebuzz.in` and `dashboard.easebuzz.in`. The provider adapter converts internal paise to the provider's decimal INR request string and verifies the result against the immutable attempt. These paths and hash sequences are reflected in current Easebuzz-maintained integration examples: [hosted initiation](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/easebuzz-lib/initiate_payment.php), [transaction V2](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/easebuzz-lib/transaction.php), [hash and environment helpers](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/easebuzz-lib/utils.php), [callback verification](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/response.php).
- Use OM's Spring `RestClient` for the synchronous form-encoded provider calls. The service already has Spring Boot's pooled `RestClientCustomizer` backed by Apache HttpClient 5; selecting the provider's test/live host from trusted mode configuration and managing Easebuzz's request signing is simpler with `RestClient` than adding a dynamic-target Feign client. OpenFeign remains available for other integrations. No new HTTP dependency is planned.
- The public Easebuzz developer portal is JavaScript-rendered, so its endpoint detail pages were not text-readable during this refinement. Easebuzz-owned integration examples corroborate the selected API surface. Before live enablement, compare the current merchant-account docs and webhook payload/acknowledgement rules with a sandbox transaction; record any account-specific differences in Slice 3 before implementing its contract tests.
- Initial development can proceed without merchant credentials for the provider-neutral payment model, Easebuzz request/response mapping, signature/hash code, and automated tests using a local fake provider. Public Easebuzz kits expose the expected Key/Salt configuration and test environment, but no official universal shared sandbox credentials were found. A real hosted checkout, provider callback, and end-to-end sandbox test require valid test Key and Salt from an Easebuzz merchant account. [Easebuzz Java kit and environment notes](https://github.com/easebuzz/paywitheasebuzz-java-lib), [Easebuzz official integration guidance](https://easebuzz.in/explainers/payments/payment-gateway-integration/)
- Easebuzz public guidance describes card, UPI, net banking, wallet, and EMI payment methods, subject to business/account approval. Actual methods and fees must be confirmed for Kharawala's account. [Easebuzz UPI and payment gateway overview](https://easebuzz.in/upi-payment-gateway/)
- Kharawala's live D2C site opens a GoKwik checkout. That identifies the checkout technology but not the underlying payment aggregator. GoKwik states it operates as a technology/software provider and that payment processing and settlement are performed by RBI-licensed payment aggregators/acquiring banks contracted with the merchant. [GoKwik grievance policy](https://www.gokwik.co/grievance-policy)
- The user observed an Easebuzz intermediate redirect after entering card details in Kharawala's GoKwik flow. Easebuzz is selected as the phase-one provider based on this evidence and the user's decision.
- GoKwik's public setup material names PayU as a payment partner in a generic setup path; this does not change the phase-one Easebuzz decision. [GoKwik public setup material](https://gokwik.atlassian.net/wiki/spaces/Public/pages/2319581303/Support%2BDoc%2BConnect%2BStore%2BScreen)
