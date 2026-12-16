# Environment Configuration

## Prerequisites

According to the README:

- .NET 10 SDK.
- Node.js 22.22.3+, 24.15+, or 26+, with npm.

## Clone the repository

```bash
git clone https://github.com/Pedrolustosa/IdentityHub.git
cd IdentityHub
```

## Configure backend secrets

The repository must not contain passwords or keys. The API will not start until the required secrets are configured.

Generate a JWT key:

```bash
openssl rand -base64 48
```

Configure secrets with User Secrets, from the `IdentityHubServer` directory:

```bash
dotnet user-secrets set "Jwt:Key" "<generated key>" --project src/IdentityHub.Api
dotnet user-secrets set "SeedAdmin:Email" "<email>" --project src/IdentityHub.Api
dotnet user-secrets set "SeedAdmin:Password" "<strong password>" --project src/IdentityHub.Api
```

The README states that the password must contain at least eight characters, including an uppercase letter, a lowercase letter, and a digit.

## Run the API

From the `IdentityHubServer` directory:

```bash
dotnet dev-certs https --trust
dotnet run --project src/IdentityHub.Api --launch-profile https
```

On the first run, the application creates the SQLite database, system roles, and Admin account.

## Run the client

In another terminal, from the repository root:

```bash
cd IdentityHubClient
npm install
npm start
```

## Local addresses listed in the README

| Address | Purpose |
|---|---|
| `http://localhost:4200` | Client application. |
| `https://localhost:5001` | API. |
| `https://localhost:5001/swagger` | API reference, Development only. |

On first sign-in, the Admin must choose a new password before proceeding.

## Startup troubleshooting

If the API stops during startup, the error message identifies missing or unsafe settings. See [`docs/configuration.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/configuration.md), which provides details about settings, secrets, the Admin account, and request limits.
