# Slice 3 — Payment Attempt and Provider Flow

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.2, 5 (FR-005–FR-008), 7–8 (ST-PAY-04–ST-PAY-09, ST-PAY-11, ST-PAY-14–ST-PAY-17), and 9–10.

## Session outcome

An eligible customer can start an upfront payment attempt through a supplier-scoped payment connection, and the platform records and reconciles provider outcomes reliably. Easebuzz is the only provider implemented in Phase 1. The connection model supports multiple independent connections per supplier and leaves a provider-neutral extension boundary for later bank-direct APIs. Platform administrators manage supplier-scoped connections and each supplier's payment-window duration.

The implementation is in the worktree. See [implementation design](implementation-design.md) and [agent implementation notes](agent-implementation-notes.md) for the contract, code map, operational configuration, and outstanding verification steps. The user approved implementation. The local OM OpenAPI snapshot has been refreshed. Sandbox verification and manual EC2 profile association remain pending; a read-only AWS check found the running instance currently has no attached profile.

## Resolved decisions

- A supplier can have multiple configured connections, with at most one active connection per supplier and runtime environment in Phase 1. Checkout automatically chooses that active connection. Switching affects new attempts only.
- Phase 1 implements Easebuzz hosted checkout. The adapter boundary remains open to separate bank-specific direct APIs; no universal bank adapter or bank integration is included.
- Store Easebuzz Key/Salt as JSON in AWS Secrets Manager. OM persists the ARN and credential version reference and resolves credentials with server IAM. No secret values belong in application configuration or database rows.
- Use the supplier connection's payment window for new order snapshots: 30-minute default, configurable from 15 minutes through 24 hours. A retry before expiry resets the deadline using the same order snapshot and is capped at three attempts total.
- Easebuzz account configuration determines gateway charges. B2B Street has no fee-responsibility setting, fee calculation, or fee-bearer request input in this implementation.
- Required upfront amounts are at least ₹1.00. Preserve the exact amount and reject invalid stored values; never round the amount up.
- Existing attempts retain their selected connection, environment, credential version, amount, and deadline so connection changes and credential rotation do not rewrite history.
- Callback signatures are verified and successful returns are confirmed with Transaction V2 before order state changes. Ambiguous outcomes can be reconciled by a platform administrator.
- Sandbox account behavior, enabled methods, webhook framing/acknowledgement, and live onboarding remain merchant-account operational checks.

## Acceptance criteria

- Only an authorized customer can start or inspect payment for their order.
- Only platform administrators can provision/enable/disable/rotate supplier gateway configuration and set that supplier's payment-window duration; supplier/customer APIs never expose secrets. Store Key/Salt in AWS Secrets Manager, persist only the secret ARN/version reference in OM, and access it through least-privilege server IAM.
- Snapshot the supplier-specific payment-window duration when an order enters `PAYMENT_PENDING`. Each attempt records the order-level deadline derived from that duration and any shorter provider-specific deadline. After a terminal failed/cancelled attempt, a retry started before the current order deadline resets it using the same duration. Allow no more than three attempts total, including the initial attempt. The active third attempt may finish until its effective deadline, but no fourth attempt is allowed. Duplicate/replayed initiation requests do not consume another attempt.
- Default duration is 30 minutes, with platform-admin configuration bounded inclusively from 15 minutes through 24 hours. No grace period is added after the deadline; existing expiry cancellation and late-success reconciliation rules apply.
- The attempt uses the amount and terms snapshotted by Slice 2.
- Provider credentials and callback verification remain server-side.
- Easebuzz `surl`/`furl` use the trusted public hostname of the tenant that started payment, so callbacks resolve under the same Nginx-selected tenant. Direct local runs may use the explicit static callback-base fallback when trusted proxy headers are absent.
- Repeated requests and callbacks cannot create duplicate attempts or apply a payment more than once.
- Provider account configuration controls gateway charges. B2B Street does not model or calculate fee responsibility, and the Easebuzz requests in this slice do not send a fee-bearer input.
- Attempts and outcomes are auditable and visible through the agreed UI/API.

## Boundaries and dependencies

- Depends on Slice 2’s `PAYMENT_PENDING` order state, immutable terms/amount/duration snapshot, and Slice 3's per-attempt expiry records.
- Easebuzz is selected; confirm operational prerequisites rather than reopening provider selection absent new evidence.
- A supplier may have multiple configured provider connections, but Phase 1 has at most one active connection per supplier/runtime environment. Platform administration selects it; checkout automatically uses it. If none is active and usable, Slice 2's non-ready `PAY_LATER` behavior applies.
- Phase 1 implements Easebuzz only. The architecture remains open to distinct bank-specific adapters for direct merchant APIs; no universal bank protocol or platform-wide bank credential is assumed.
- Payment window defaults to 30 minutes; platform admins may configure 15 minutes through 24 hours per supplier connection. There is no additional grace period after expiry.
- Store provider Key/Salt in AWS Secrets Manager. OM stores only the secret ARN/version reference and obtains the secret through its least-privilege server IAM role.
- Changing the active connection affects new attempts only. Existing attempts retain their provider, connection, environment, and credential-version reference for verification and reconciliation. A started attempt never silently falls back to another connection.
- Bank-direct boundary now; implement a bank integration only in a later slice after selecting a bank and confirming its onboarding, API, and status/reconciliation requirements.
- Refunds, top-ups, all other payment adjustments, and customer cancellation before capture are out of scope.
- Slice 4 owns automatic expiry cancellation and shared reason, plus the supplier's ability to cancel an unpaid `PAYMENT_PENDING` order with a reason and immediate inventory release.
- Payment success records the amount received as an advance; it does not promise online settlement against later order amendments or actual fulfillment.

## Likely touchpoints

Payment orchestration, provider integration, OM order/payment persistence, API gateway routes only if required, and customer/supplier UI.
