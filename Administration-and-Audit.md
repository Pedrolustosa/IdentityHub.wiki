# Administration and Audit

## Administrative dashboard

The dashboard presents indicators related to users, sign-ins, 2FA adoption, sessions, and API keys. The audit report includes screenshots in both light and dark themes.

## Audit log

The log records successful and failed operations. The audit documentation states that critical operations are completed only when their corresponding audit event has been recorded.

## HMAC integrity chain

Entries are linked by HMAC, with each record connected to the previous one. This chain helps detect changes to records. Verification runs periodically and can also be triggered through an administrative endpoint.

The README states that critical operations and their audit entries are saved in the same transaction.

## Application health

The application provides:

- `/health/live`: liveness probe.
- `/health/ready`: readiness probe.
- `/api/admin/health`: administrative details about components such as the database, migrations, keys, storage, email, backup, cleanup, and audit.

## AI assistant

The AI assistant is optional and answers administrative questions in natural language through read-only tools, according to the supplied documentation.

## Detailed reference

See [`docs/administration.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/administration.md) for details about the dashboard, audit log, integrity, and assistant.
