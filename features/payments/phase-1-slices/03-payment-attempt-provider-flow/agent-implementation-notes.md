# Slice 3 — Agent Implementation Notes

This file records the implementation shape in the current worktree so a coding agent can continue without re-deciding the approved design. The user approved implementation. Keep Phase 1 to Easebuzz, one active connection per supplier/runtime environment, and provider-side fee configuration. Do not add a supplier/customer fee allocation model.

## Implemented API surface

OM routes below are relative to `/om`. Deployed clients and Easebuzz callbacks reach them through the active tenant hostname at `https://<tenant-public-host>/api/om`; Nginx strips `/api` before forwarding through API Gateway to OM.

| Route | Access | Purpose |
| --- | --- | --- |
| `GET /payment/orders/{orderId}` | Authenticated order party | Read order payment status and latest safe attempt summary. |
| `POST /payment/orders/{orderId}/attempts` | Authenticated customer for the order | Start or resume payment. Body contains a client idempotency key; amount, supplier, provider, and connection come from stored order state. |
| `POST /payment/easebuzz/return` | Public provider callback | Verify signed form callback, query Transaction V2, apply outcome, redirect to configured customer return template. |
| `POST /payment/easebuzz/webhook` | Public provider callback | Same form callback verification and provider lookup, with durable event deduplication. Merchant account framing/acknowledgement still needs sandbox confirmation. |
| `GET /admin/payment-provider-connections?supplierId=…` | Platform admin | List safe connection metadata. |
| `POST /admin/payment-provider-connections` | Platform admin | Provision an `EASEBUZZ` connection using a Secrets Manager ARN. Secret JSON is not accepted by this API. |
| `POST /admin/payment-provider-connections/{id}/activate` | Platform admin | Activate the chosen connection and deactivate the previous one in that supplier/environment. |
| `POST /admin/payment-provider-connections/{id}/disable` | Platform admin | Disable future use. Existing attempts keep their saved connection context. |
| `POST /admin/payment-provider-connections/{id}/rotate-credentials` | Platform admin | Validate replacement secret access and pin its current `VersionId` for future attempts. |
| `PATCH /admin/payment-provider-connections/{id}/payment-window` | Platform admin | Set 900–86400 seconds for orders created after the change. |
| `POST /admin/payment-attempts/{id}/reconcile` | Platform admin | Query the attempt's saved provider connection and credential version. |

`easylyf-gateway` allows the public callback POSTs through to OM, guards customer/admin routes by coarse role, and leaves OM responsible for order/company scoping and provider signature checks. The OM controllers also check platform-admin role for admin operations.

## Domain and state behavior

- Liquibase `042-payment-attempt-provider-flow.sql` creates `payment_provider_connection`, `payment_attempt`, and `payment_provider_event`; it also removes the obsolete fee-responsibility columns and adds payment deadline/captured amount fields. Master changelog includes change set 042.
- Connection types are currently `EASEBUZZ`; environments are `TEST`/`LIVE`; statuses are `CONFIGURED`/`ACTIVE`/`DISABLED`/`RETIRED`. The database permits multiple configurations and constrains the active connection to one per tenant, supplier, and environment.
- Attempt states are `INITIATION_PENDING`, `INITIATION_UNKNOWN`, `AWAITING_CUSTOMER`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `EXPIRED`, and `RECONCILIATION_REQUIRED`. Attempt rows retain connection ID, provider type/environment, secret ARN/version, transaction reference, amount/currency, order deadline, and provider deadline.
- `PaymentAttemptWriter.prepareAttempt` derives the customer and amount from the stored order, locks payment/order and the supplier connection selection, handles idempotent replay, enforces three total attempts, and rejects attempts after deadline. Retry before the order deadline uses the snapshotted duration to reset that deadline. The third active attempt may finish until its current effective deadline.
- A verified success updates captured amount, payment obligation, and order status under the existing order/payment lock. A success received after order cancellation/expiry is retained for reconciliation; it must not silently re-place the cancelled order.
- Provider callbacks store a digest and safe outcome, not full callback payload. Browser callback signature alone never settles an order: adapter verifies the Easebuzz reverse hash and retrieves Transaction V2 before state changes.

## Easebuzz contract in code

`EasebuzzPaymentProviderAdapter` uses Spring `RestClient.Builder`, which receives OM's pooled Apache HttpClient 5 customizer. This fits the synchronous form-encoded API and runtime selection of fixed test/live hosts; no OpenFeign dependency was added.

- Initiation: form POST to `/payment/initiateLink` on `testpay.easebuzz.in` or `pay.easebuzz.in`; amount is converted from integer paise to fixed two-decimal INR. Hash uses `key|txnid|amount|productinfo|firstname|udf1..udf10|salt`. UDF1 carries the provider transaction reference. The response must have status `1` and a 64-character lowercase hex access key; the redirect is built from the trusted Easebuzz host plus `/pay/{access_key}`.
- Browser return and webhook: public routes accept `application/x-www-form-urlencoded`; callback reverse hash is validated with the saved credential version. Both `surl` and `furl` use the return route. Transaction V2 is queried before success/failure mutation. The account's webhook payload/acknowledgement must be verified against sandbox/merchant docs before enabling the webhook.
- Transaction lookup: form POST to `/transaction/v2/retrieve` on the test/live dashboard host; request hash is `SHA-512(key|txnid|salt)`. Compare returned transaction reference, status, and amount against the saved attempt.
- Initiation sends no fee-bearer field. `firstname` is reduced to a safe bounded ASCII name, `productinfo` is the fixed string `B2B Street order`, and Indian `+91` contact numbers are normalized to the 10-digit format to avoid rejecting arbitrary customer/order text or a country prefix at the gateway.
- No refunds, payouts, settlement reporting, Easy Collect, iframe/seamless checkout, split payments, or direct-bank implementation.

The request paths and signing sequences were checked against Easebuzz-owned examples: [initiateLink](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/easebuzz-lib/initiate_payment.php), [Transaction V2](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/easebuzz-lib/transaction.php), [hash and environment helpers](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/easebuzz-lib/utils.php), and [callback verification](https://github.com/easebuzz/paywitheasebuzz-php-lib/blob/master/response.php). Merchant-specific details still require a sandbox transaction.

## Secrets and deployment configuration

Secrets Manager string content is JSON of this shape:

```json
{"key":"<Easebuzz merchant key>","salt":"<Easebuzz merchant salt>"}
```

OM's `PaymentCredentialResolver` accepts only ARNs under `PAYMENT_PROVIDER_SECRET_ARN_PREFIX`, retrieves and validates credentials server-side, and returns the `VersionId`. An attempt pins that version so rotation does not change verification for earlier attempts. Secret values never enter OM DTOs, logs, Terraform variables, or source control.

### Supplier/Easebuzz onboarding checklist

For each supplier's Easebuzz merchant account, collect only the provider credentials needed by the current adapter:

- Test/sandbox Merchant `Key` and `Salt` for end-to-end sandbox checks.
- Live Merchant `Key` and `Salt` after Easebuzz approves and activates the supplier's production account. Keep these in a separate production secret; do not put test and live credentials in one secret.
- The B2B Street supplier/company record to which the connection belongs, and the requested environment (`TEST` or `LIVE`). These are connection setup inputs, not secret JSON fields.
- Confirmation from the supplier/Easebuzz that the required payment methods (at minimum UPI if the supplier wants to accept UPI) are enabled for that merchant account. The current hosted-checkout request does not select individual methods.

The exact JSON fields are case-sensitive and must be strings named `key` and `salt`:

```json
{
  "key": "<Easebuzz Merchant Key>",
  "salt": "<Easebuzz Salt>"
}
```

Use a separate Secrets Manager secret per supplier and environment, for example `b2b-street/test/payment-gateways/easebuzz/<supplier-id>` and `b2b-street/prod/payment-gateways/easebuzz/<supplier-id>`. OM stores the secret ARN and resolves the appropriate version. Do not put the credentials in Tofu variables, app environment variables, API request bodies, tickets, or source control. Easebuzz's per-transaction hosted `access_key` is returned by `initiateLink`; it is not a merchant credential and must not be collected or saved as this secret.

No separate merchant ID, client ID/secret, API password, webhook signing key, or API base URL is required by the current adapter. The merchant supplies/controls its account through Easebuzz; B2B Street does not need the supplier's bank account or settlement details. Those belong in the supplier's Easebuzz onboarding and settlement configuration.

For deployed environments, the public API path is `/api/om`. Nginx removes the leading `/api` before forwarding through API Gateway to OM. The externally reachable callback paths therefore use the tenant's public hostname plus `/api/om`:

- Browser return (also sent as `surl` and `furl` on each initiation): `https://<tenant-public-host>/api/om/payment/easebuzz/return`
- Transaction webhook: `https://<tenant-public-host>/api/om/payment/easebuzz/webhook`

After Nginx removes `/api`, OM receives `/om/payment/easebuzz/return` and `/om/payment/easebuzz/webhook`.

#### Tenant-specific callback routing requirement

`PaymentAttemptService` receives its callback base URL from `PaymentCallbackUrlResolver`. For proxied requests, the resolver uses the first value in Nginx's `X-Forwarded-Host` header and creates `https://<host>/api/om`; Nginx sets `X-Tenant-ID` from the same incoming host. The current Nginx config at `D:\Projects\easylyf-deployment\b2bstreet.in` maps `b2bstreet.in` and `www.b2bstreet.in` to tenant `marketplace`, and `kharawalas.b2bstreet.in` to tenant `kharawalas`.

Payment callbacks look up the attempt within the tenant context selected for that callback request. Therefore a fixed callback host such as `b2bstreet.in` routes callbacks to `marketplace` and cannot reliably find attempts belonging to `kharawalas` or future tenants with distinct tenant IDs. A single static callback host is safe only if every relevant domain maps to the same tenant context, which is not true for the current Nginx map.

The callback host is taken only from the proxy-forwarded host header, never from a customer-provided URL. Spring Cloud Gateway may append another forwarded-host value; the resolver uses the first value set by Nginx. Production requires this header and fails closed when it is missing or invalid. The Easebuzz browser return therefore reaches the same hostname that initiated checkout, and Nginx selects the same tenant context for verification. Each new tenant domain must still be added to Nginx's `$tenant_id` map; OM then derives its callback host without a per-domain application setting. Configure each supplier's Easebuzz Transaction Webhook with that tenant's public hostname too; Easebuzz does not receive the webhook address in the initiation request.

Local calls without Nginx can set `PAYMENT_PROVIDER_REQUIRE_FORWARDED_HOST=false` and use `PAYMENT_PROVIDER_PUBLIC_BASE_URL` as the explicit callback fallback (for a public tunnel, include the tunnel's route base). Keep the default `PAYMENT_PROVIDER_REQUIRE_FORWARDED_HOST=true` in deployed environments so a missing proxy host cannot silently route a callback into the wrong tenant. For customer return, `{tenantBaseUrl}` is supported in `PAYMENT_CUSTOMER_RETURN_URL_TEMPLATE`, for example `{tenantBaseUrl}/app/orders/{orderId}?paymentStatus={status}`; in deployed mode, an existing absolute template is also rebased onto the callback's tenant origin. Local UI testing may instead use an explicit localhost UI origin.

Runtime settings in `application.yml`:

- `PAYMENT_PROVIDER_AWS_REGION` (default `ap-south-1`)
- `PAYMENT_PROVIDER_RUNTIME_ENVIRONMENT` (default `TEST`; use `LIVE` in production)
- `PAYMENT_PROVIDER_SECRET_ARN_PREFIX` (must match the Tofu secret namespace, without wildcard)
- `PAYMENT_PROVIDER_REQUIRE_FORWARDED_HOST` (default `true`; keep enabled behind Nginx, set `false` only for direct local runs without Nginx)
- `PAYMENT_PROVIDER_PUBLIC_BASE_URL` (fallback used only when forwarded-host enforcement is disabled, such as direct localhost sandbox work)
- `PAYMENT_CUSTOMER_RETURN_URL_TEMPLATE` (trusted URL template with `{tenantBaseUrl}`, `{orderId}`, and `{status}` placeholders; use an explicit localhost UI origin for direct local runs)

### Local sandbox use

Local OM can make outbound Easebuzz test API calls from the workstation if the merchant account permits that source network/IP. The Secrets Manager client uses the AWS SDK default credential chain; set `AWS_PROFILE` to a locally logged-in profile that can read the dedicated test secret. The EC2 instance profile created by Tofu is not used by a local process, and the production role policy is scoped only to the production secret path.

Keep the test Key/Salt in a separate AWS Secrets Manager test secret with this shape, and give the local AWS profile only `secretsmanager:GetSecretValue` access to that test secret:

```json
{"key":"<Easebuzz test merchant key>","salt":"<Easebuzz test merchant salt>"}
```

Set only non-secret runtime settings in the local run configuration:

```text
AWS_PROFILE=<profile-with-test-secret-read-access>
PAYMENT_PROVIDER_AWS_REGION=ap-south-1
PAYMENT_PROVIDER_RUNTIME_ENVIRONMENT=TEST
PAYMENT_PROVIDER_SECRET_ARN_PREFIX=arn:aws:secretsmanager:ap-south-1:<account>:secret:b2b-street/test/payment-gateways/
PAYMENT_PROVIDER_REQUIRE_FORWARDED_HOST=false
PAYMENT_PROVIDER_PUBLIC_BASE_URL=https://<public-dev-tunnel>/om
PAYMENT_CUSTOMER_RETURN_URL_TEMPLATE=http://<local-ui-origin>/app/orders/{orderId}?paymentStatus={status}
```

Create and activate a supplier connection with `environment=TEST` through the local platform-admin API, using the test secret ARN. No `EASEBUZZ_KEY`/`EASEBUZZ_SALT` environment-variable fallback exists.

The local tunnel example assumes the tunnel forwards directly to the local OM service, whose route base is `/om`. If the tunnel instead forwards through Nginx, use `https://<public-dev-tunnel>/api/om` because Nginx removes `/api`. The browser return may be reachable from the same local browser, but that is not a reliable whole-flow setup. Easebuzz guidance calls for publicly accessible callback/webhook URLs, and a server-to-server webhook cannot reach a private localhost listener. The webhook must also match the account's supported form and acknowledgement behavior. Do not assume Easebuzz account/IP settings allow a localhost callback.

The OpenTofu module at `D:\Projects\easylyf-deployment\Setup\om-teraform\modules\payment-secrets-access` creates a dedicated IAM role/profile and least-privilege secret-read policy. Existing EC2 and legacy resources remain CloudFormation-managed. A read-only `DescribeInstances` check confirmed the running production EC2 currently has no attached instance profile. Associate the new profile manually in the AWS Console; the association is represented as commented Tofu in the production root for the future migration. No `tofu apply` or mutating AWS call was run.

## UI implementation

The customer order-detail page displays required payment due, remaining attempts, and start/resume/retry states. It polls while initiation is unknown/pending and invalidates order lists/details after a verified status transition. UI code is under `b2b-street-client-ui/src/modules/payments/`; the policy settings UI no longer exposes fee responsibility. UI copy lives in the English locale file. The OpenAPI snapshot was fetched from the running local OM endpoint and validated with all six payment routes present.

## Remaining steps

1. OpenAPI snapshot is refreshed and validated from `http://localhost:8082/om/v3/api-docs`; six payment routes are present.
2. OM and gateway `gradle compileJava` succeeded. UI TypeScript `tsc --noEmit`, targeted Oxlint, and targeted Prettier checks succeeded using the repository-installed tool binaries. The global `pnpm`/Corepack commands are unavailable in this workstation shell. No tests were run, per workspace instructions.
3. Associate the new Tofu-created profile manually through the AWS Console. Do not add that association to CloudFormation or active Tofu configuration while EC2 remains CloudFormation-owned. Tofu v1.13.11 formatting, backend-disabled initialization with a read-only lockfile, and validation passed. A read-only production plan proposed three additions (IAM role, instance profile, and scoped inline policy), with zero changes or destroys. The commented profile association was excluded. Nothing was applied.
4. With Easebuzz sandbox credentials, confirm initiation response, hosted return, webhook framing/acknowledgement, and Transaction V2 status/amount mapping. Do not use production payment flows for verification.
