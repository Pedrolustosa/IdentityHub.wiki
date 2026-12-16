# Authentication and Account Management

## Registration and sign-in

The platform supports email and password accounts. Sign-in can be protected by lockout after failed attempts and supplemented with two-factor authentication.

## JWT and refresh tokens

- The access token lifetime is approximately 15 minutes, according to the technical audit report.
- Refresh tokens are rotated and stored in the database only as SHA-256 hashes.
- The system detects reuse of previously rotated refresh tokens.
- The concurrency grace window is configurable; the README specifies a default of 10 seconds through `Auth:RefreshTokenReuseGraceSeconds`.
- Scheduled cleanup removes expired or revoked tokens according to retention policies.

Outside the grace window, detected token reuse ends the session, records an audit event, and returns `401` with the `refresh_token_reused` code.

## Two-factor authentication (2FA)

2FA uses TOTP, with QR-code setup and single-use recovery codes. The audit report also records lockout after failed attempts.

## Sessions

Users can list active sessions and revoke sessions remotely. Sign-out, password changes, and other relevant administrative actions can invalidate sessions.

Immediate revocation uses `TokenVersion`, a short-lived cache, and invalidation. The README states that ending a session, deactivating a user, changing roles, or changing a password through `POST /api/auth/change-password` invalidates already-issued access tokens and revokes that user's refresh tokens.

## Password reset

Password reset is performed by email. In Development, the reset link may be written to the console; sensitive information must not be exposed in production logs.

## API keys

Personal API keys allow scripts to authenticate. They can be configured as read-only or full access. The value is shown only when issued and is stored as a hash.

## Detailed reference

See [`docs/authentication.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/authentication.md) in the repository for complete procedures and contracts.
