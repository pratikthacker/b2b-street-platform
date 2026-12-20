# Testing Standards

## Backend (`easylyf-om`, `easylyf-gateway`)

- **Framework**: JUnit 5 (`useJUnitPlatform()`), Spring Boot Test.
- **Gateway (`easylyf-gateway`)**: `@WebFluxTest`, `WebTestClient`, `reactor-test`, `spring-security-test`.
- **Expectations**:
  - Add focused unit tests for business rules, pricing/order calculations, authorization checks, and partial-update semantics.
  - Keep sensitive pricing and order calculation tests green whenever touching pricing/SKU/order modules.
- **Execution**:
  - Linux/macOS/CI: `./gradlew test`
  - Windows (if Gradle daemons contend or stall): `.\gradlew.bat test --no-daemon`
  - Target specific suites with `--tests "<pattern>"` when iterating.

## Frontend (`b2b-street-client-ui`)

- Run Prettier formatting check, `pnpm typecheck` (`tsc --noEmit`), and `pnpm build` (client + PWA + SSR).
- Run `pnpm lint` (`oxlint`) when running on a supported Node version; if skipped due to local Node version, report it explicitly.

## Verification Honesty

- Always report exact commands executed and any checks skipped (never claim unrun checks passed).
