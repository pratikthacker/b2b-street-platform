# Slice 3 — Payment Attempt and Provider Flow

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.2, 5 (FR-005–FR-008), 7–8 (ST-PAY-04–ST-PAY-09, ST-PAY-11, ST-PAY-14–ST-PAY-17), and 9–10.

## Session outcome

An eligible customer can start an upfront payment attempt through Easebuzz, and the platform records and reconciles provider outcomes reliably. Platform administrators manage supplier-scoped gateway configuration and each supplier's payment-window duration.

## Decisions to refine

- Easebuzz merchant account access, sandbox credentials, enabled payment methods, and supplier-specific setup prerequisites.
- Secure supplier-scoped gateway configuration, system-admin provisioning/rotation, and the exact payment-window duration default/range.
- Whether customer-paid gateway fees are supported for the account and each enabled payment method; the supplier-wide preference must be honored safely.
- Payment-attempt states and transitions, separate from order fulfillment status.
- Retry behavior after a failed required-upfront attempt, including deadline restart and the three-attempt total cap.
- Customer/supplier visibility for pending, success, and failure.
- Handling duplicate, delayed, and out-of-order provider events.

## Acceptance criteria

- Only an authorized customer can start or inspect payment for their order.
- Only platform administrators can provision/enable/disable/rotate supplier gateway configuration and set that supplier's payment-window duration; supplier/customer APIs never expose secrets.
- Snapshot the supplier-specific payment-window duration when an order enters `PAYMENT_PENDING`. Each attempt records the order-level deadline derived from that duration and any shorter provider-specific deadline. After a terminal failed/cancelled attempt, a retry started before the current order deadline resets it using the same duration. Allow no more than three attempts total, including the initial attempt. The active third attempt may finish until its effective deadline, but no fourth attempt is allowed. Duplicate/replayed initiation requests do not consume another attempt.
- The attempt uses the amount and terms snapshotted by Slice 2.
- Provider credentials and callback verification remain server-side.
- Repeated requests and callbacks cannot create duplicate attempts or apply a payment more than once.
- Fee bearer follows the supplier-wide preference and verified Easebuzz/account/method capability; unsupported fees are never fabricated.
- Attempts and outcomes are auditable and visible through the agreed UI/API.

## Boundaries and dependencies

- Depends on Slice 2’s `PAYMENT_PENDING` order state, immutable terms/amount/duration snapshot, and Slice 3's per-attempt expiry records.
- Easebuzz is selected; confirm operational prerequisites rather than reopening provider selection absent new evidence.
- Refunds, top-ups, all other payment adjustments, and customer cancellation before capture are out of scope.
- Slice 4 owns automatic expiry cancellation and shared reason, plus the supplier's ability to cancel an unpaid `PAYMENT_PENDING` order with a reason and immediate inventory release.
- Payment success records the amount received as an advance; it does not promise online settlement against later order amendments or actual fulfillment.

## Likely touchpoints

Payment orchestration, provider integration, OM order/payment persistence, API gateway routes only if required, and customer/supplier UI.
