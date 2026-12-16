# OpenID Connect

## Overview

IdentityHub acts as an OpenID Connect provider, allowing other applications to delegate user authentication.

The documented flow is **Authorization Code with PKCE**.

## Provider capabilities

The technical inventory records support for:

- Discovery document.
- JWKS.
- Authorization and token endpoints.
- UserInfo.
- Introspection.
- Logout.
- Public and confidential client registration.
- Explicit consent and a consent screen.
- OIDC key rotation through the administrative interface without restarting the application, retaining old keys for the configured retention period.

The provider endpoints are under `/connect/*`.

## OIDC clients

The administrative interface allows OIDC applications to be managed. The audit report includes screenshots of the application list and consent screen.

## Provider session

The provider cookie `IdentityHub.Idp` is linked to `TokenVersion`. The report records OpenIddict revocation on password, deactivation, and emergency events.

## Integration

To register applications, configure scopes, and test the flow with curl, see [`docs/openid-connect.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/openid-connect.md).

> Actual issuer values, redirect URIs, client IDs, secrets, and scopes depend on each environment's configuration and are not fixed on this page.
