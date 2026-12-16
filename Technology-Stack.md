# Technology Stack

## Backend

| Technology | Usage described in the documentation |
|---|---|
| C# / .NET 10 | Server platform and language. |
| ASP.NET Core | HTTP API and web infrastructure. |
| Entity Framework Core | Data persistence and access. |
| SQLite | Database. |
| ASP.NET Core Identity | Identity and password management. |
| JWT | API authentication access tokens. |
| OpenIddict | OpenID Connect provider implementation. |
| Swagger | Interactive API reference in Development. |
| xUnit and Moq | Testing and dependency mocking. |

## Frontend

| Technology | Usage described in the documentation |
|---|---|
| Angular 22 | Client-side SPA. |
| TypeScript | Client application language. |
| Tailwind CSS and Sass | Styling. |
| ngx-toastr | Toast notification feedback. |
| ngx-translate | Internationalization. |
| Vitest / jsdom | Client-side testing. |
| PWA | Application installation and shell caching. |

## Patterns and approaches

- Clean Architecture on the server.
- Feature-organized handlers for commands and queries.
- Permission-based authorization policies.
- `Result` / `ErrorCodes` pattern for representing results and errors.
- Angular OnPush components and signals.

## Integrations

- SMTP for password reset emails.
- Optional AI provider, with tools described as read-only.

> Actual versions and dependencies should be verified in the project files and manifests committed to the repository.
