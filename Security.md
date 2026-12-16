# Security

## Secrets and secure configuration

The API validates configuration at startup and rejects missing, weak, placeholder, or previously published values. Secrets must be supplied through User Secrets or environment variables and must not be committed to the repository.

The first Admin account is provisioned through configuration and must change its password at first sign-in.

## Credential and token storage

- Passwords are protected by ASP.NET Core Identity.
- API keys, OIDC client secrets, and refresh tokens are stored as hashes.
- Sensitive values are displayed or returned only at issuance time, where applicable.
- Logs and audit records must not contain passwords, tokens, codes, or keys.

## Session protection

Immediate revocation uses `TokenVersion`, a short-lived cache, and invalidation. Improper refresh-token reuse is detected and audited.

## Rate limiting

Policy-based limits are applied to routes such as sign-in, refresh, 2FA, and `connect/token`, with stricter limits for sensitive operations.

## HTTP and transport protections

The documentation records security headers and a Content Security Policy (CSP) for the static host. HTTPS is required outside Development, and CORS and `AllowedHosts` should be restrictive.

## Data Protection and keys

Data Protection keys are persisted to disk to protect provider cookies and password-reset tokens. The audit report mentions `None`, `Certificate`, and `Dpapi` modes. JWT and audit key rotation accepts previous keys during transition; OIDC keys can be rotated through the UI.

## History of compromised secrets

The README warns that early versions of the repository contained a JWT key and an Admin password in `appsettings.json`; these values remain in Git history and are considered compromised. If they were ever used, they must be replaced according to the configuration guide.

## Automated checks

The workflows include CodeQL, dependency review, and Gitleaks. The pipeline also checks for vulnerable dependencies.

## Before production

Read [`docs/deployment.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/deployment.md) and [`docs/configuration.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/configuration.md). This page is a summary and does not replace the complete operational checklist.
