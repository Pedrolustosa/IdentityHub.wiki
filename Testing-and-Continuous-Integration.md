# Testing and Continuous Integration

## Backend tests

The test suite uses xUnit, Moq, and `Microsoft.AspNetCore.Mvc.Testing` with `WebApplicationFactory`. The audit report describes unit and integration tests, including scenarios with real SQLite and OIDC components in integration tests.

Covered areas include handlers, startup validation, rate limits, authentication, session revocation, authorization, audit, API keys, 2FA, OIDC, key rotation, health checks, backups, the access simulator, and assistant tools.

The report dated 2026-12-16 records approximately 760 discovered backend tests, expanding to around 774 cases when theories are expanded.

## Frontend tests

The client uses Vitest, TestBed, HttpTestingController, and jsdom. Tests cover services, guards, components, and internationalization parity.

Documented conventions:

- `*.spec.ts` files are located next to the files they test.
- Shared helpers are stored in `src/testing`.
- Test names follow the `action_Condition_ExpectedResult` format.
- Frontend bug fixes must include a test that would fail without the fix.

The report records approximately 521 Vitest tests across about 61 `*.spec.ts` files.

## GitHub Actions

### CI pipeline

The `ci.yml` workflow runs backend and frontend stages:

- Backend: restore, Release build, tests with TRX results, High/Critical vulnerable-package checks, and informational formatting checks.
- Frontend: `npm ci`, build, tests without watch mode, and production dependency audit for High vulnerabilities.

### Security pipeline

The `security.yml` workflow includes:

- CodeQL for C# and TypeScript.
- Dependency review on pull requests.
- Gitleaks for secret detection.

### Artifacts

The report lists test-result artifacts, `identityhub-api`, and `identityhub-client`, published on pushes to `master`, with a stated retention period of seven days.

## Frontend test commands

Run these commands from the `IdentityHubClient` directory:

```bash
npm ci
npm test
npm test -- --watch=false
```

## Detailed reference

See [`docs/development.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/development.md) for conventions, dependencies, GitHub settings, and CI details.
