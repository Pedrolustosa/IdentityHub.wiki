# Overview

## What is IdentityHub?

IdentityHub is a self-hosted identity and access management (IAM) platform. Its purpose is to centralize sign-in, authorization, and access administration for applications you own.

The solution supports three main interaction types:

- **People:** use the web application to authenticate and manage their accounts and access.
- **Scripts and integrations:** use API keys with read-only or full-access permissions.
- **External applications:** delegate authentication to IdentityHub through OpenID Connect using Authorization Code with PKCE.

## Core capabilities

- Email and password authentication with JWT access tokens and rotating refresh tokens.
- TOTP-based two-factor authentication (2FA) and single-use recovery codes.
- Session management and revocation.
- System and custom roles with granular `resource.action` permissions.
- Just-in-Time (JIT) temporary access requests and grants, with human approval and expiration.
- Effective-access simulator and what-if scenarios.
- OpenID Connect provider.
- Personal API keys.
- HMAC-chained audit log designed to provide evidence of tampering.
- Administrative dashboard, health checks, backups, and scheduled token cleanup.
- Optional AI assistant with read-only tools.
- Portuguese and English interface, light and dark themes, and installable PWA.

## Intended audience and use cases

IdentityHub is intended for environments that need to centralize user identity and control access to their own applications. Its model supports human users, automation, and integrated applications.

## Deployment model

The project documentation recommends running a single instance. This recommendation is related to the audit integrity chain and immediate session revocation, which uses in-memory state.

## Visual evidence

The technical audit report includes screenshots of the main areas: sign-in, 2FA sign-in, light and dark dashboards, user management, roles and permissions, access simulator, audit log, sessions, API keys, OIDC applications, consent, profile, and 2FA setup. Screenshots use fictional demonstration data.

See the images maintained in [`docs/images`](https://github.com/Pedrolustosa/IdentityHub/tree/master/docs/images).
