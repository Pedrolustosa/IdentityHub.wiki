# Operations and Deployment

## Operating model

The audit report recommends deployment as a single instance. This recommendation takes into account the audit chain and immediate session revocation using in-memory state.

## Production requirements

- HTTPS is required outside Development.
- Use restrictive CORS and `AllowedHosts` settings.
- Supply secrets through User Secrets or environment variables, as appropriate for the environment.
- Persist Data Protection keys to disk.
- Configure the reverse proxy securely, when one is used.

## Health checks

- `/health/live`: liveness.
- `/health/ready`: readiness.
- `/api/admin/health`: administrative details about dependencies and operational tasks.

## Logs and diagnostics

Outside Development, logs are structured as JSON. The documentation states that a correlation ID is used and shown to users as a support code when the server fails.

## Backup and restore

The system provides online SQLite backups with configurable retention. According to the README, backups are disabled by default and should be verified before being retained.

The audit report highlights that a backup strategy must include, in addition to the database:

- OIDC keys.
- Data Protection keys.
- Secrets, stored separately.

## Token cleanup

The `Cleanup` task removes expired or revoked refresh tokens and OpenIddict tokens/authorizations that have passed their retention period. The README specifies a default run interval of 24 hours and default retention periods of 30 days for refresh tokens and 14 days for OIDC. Audit records are not removed by this routine.

## Key rotation and incident response

The documentation records JWT and audit key rotation with temporary acceptance of previous keys. OIDC keys can be rotated through the administrative interface without restarting the application.

## Runbook

The operational runbook is maintained in Portuguese at [`docs/operacao.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/operacao.md). It covers deployment, rollback, key rotation, incidents, monitoring, backup, and restore.

For production requirements, also see [`docs/deployment.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/deployment.md).
