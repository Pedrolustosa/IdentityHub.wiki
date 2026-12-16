# System Architecture

## Overview

IdentityHub is organized as a monorepo with two main components:

- `IdentityHubServer`: ASP.NET Core API.
- `IdentityHubClient`: Angular single-page application (SPA).

Project documentation and images are stored in the `docs/` directory.

## Clean Architecture on the server

The server follows Clean Architecture, with dependencies directed toward the application core. The `Infrastructure` layer implements abstractions declared in `Application`.

```mermaid
flowchart TB
    Api[IdentityHub.Api]
    App[IdentityHub.Application]
    Domain[IdentityHub.Domain]
    Infra[IdentityHub.Infrastructure]
    Tests[IdentityHub.Tests]

    Api --> App
    Api --> Infra
    App --> Domain
    Infra --> App
    Infra --> Domain
    Tests --> Api
    Tests --> App
    Tests --> Infra
```

### Backend projects

| Project | Responsibility described in the documentation |
|---|---|
| `IdentityHub.Api` | Controllers, authentication and authorization, startup validation, and Swagger. |
| `IdentityHub.Application` | Use cases, commands/queries and handlers, DTOs, and abstractions. |
| `IdentityHub.Domain` | Entities, enums, and role and permission catalog. |
| `IdentityHub.Infrastructure` | EF Core, Identity, OpenIddict, email, storage, AI integration, and health checks. |
| `IdentityHub.Tests` | Unit and integration tests using WebApplicationFactory and Moq. |

Use cases are organized by feature and implemented as commands or queries with dedicated handlers (`ICommandHandler` / `IQueryHandler`).

## Angular client

The client organizes code into functional areas:

| Directory | Responsibility |
|---|---|
| `core/` | Services, guards, interceptors, models, and validators. |
| `features/` | Feature-specific functionality. |
| `layout/` | Main layout, navbar, and sidebar. |
| `shared/` | Reusable components. |

## Communication and integrations

```mermaid
flowchart LR
    Browser[Browser / Angular] -->|JWT| API[IdentityHub API]
    Scripts[Scripts] -->|API key| API
    Apps[External applications] -->|OpenID Connect| API
    API --> DB[(SQLite)]
    API --> SMTP[SMTP server]
    API -.-> AI[Optional AI provider]
```

The API persists data in SQLite through EF Core-based infrastructure, sends email through SMTP, and can query an optional AI provider.

## High-level flow

1. The web client sends authenticated requests to the API using JWT.
2. Scripts and automations use API keys in request headers.
3. External applications use the OIDC endpoints under `/connect/*`.
4. The infrastructure layer handles persistence, email delivery, and optional integrations.

## References

For additional details, see the README and the `docs/development.md`, `docs/configuration.md`, and `docs/deployment.md` guides.
