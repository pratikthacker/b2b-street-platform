# Slice 3 — Payment Attempt and Provider Flow

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.2, 5 (FR-005–FR-008), 7–8 (ST-PAY-04–ST-PAY-09, ST-PAY-11, ST-PAY-14–ST-PAY-17), and 9–10.

## Session outcome

An eligible customer can start an upfront payment attempt through Easebuzz, and the platform records and reconciles provider outcomes reliably.

## Decisions to refine

- Easebuzz merchant account access, sandbox credentials, enabled payment methods, and supplier-specific setup prerequisites.
- Whether customer-paid gateway fees are supported for the account and each enabled payment method; the supplier-wide preference must be honored safely.
- Payment-attempt states and transitions, separate from order fulfillment status.
- Retry behavior after a failed required-upfront attempt.
- Customer/supplier visibility for pending, success, and failure.
- Handling duplicate, delayed, and out-of-order provider events.

## Acceptance criteria

- Only an authorized customer can start or inspect payment for their order.
- The attempt uses the amount and terms snapshotted by Slice 2.
- Provider credentials and callback verification remain server-side.
- Repeated requests and callbacks cannot create duplicate attempts or apply a payment more than once.
- Fee bearer follows the supplier-wide preference and verified Easebuzz/account/method capability; unsupported fees are never fabricated.
- Attempts and outcomes are auditable and visible through the agreed UI/API.

## Boundaries and dependencies

- Depends on Slice 2’s order payment requirement and amount snapshot.
- Easebuzz is selected; confirm operational prerequisites rather than reopening provider selection absent new evidence.
- Refunds, partial refunds, and manual cancellation before capture are out of scope.
- Slice 4 owns automatic expiry cancellation and its shared reason.

## Likely touchpoints

Payment orchestration, provider integration, OM order/payment persistence, API gateway routes only if required, and customer/supplier UI.
