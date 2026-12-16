# Access Control

## Roles and permissions

IdentityHub provides system roles (`Admin` and `User`) as well as custom roles. Custom roles are composed of permissions in the `resource.action` format.

The technical audit report records the following rules:

- The Admin role has implicit permissions.
- Admin cannot be self-assigned during registration.
- The system protects the last active Admin account.
- The privilege policy allows granting only permissions the acting user already has, with additional restrictions for Admin accounts.

## Temporary access (JIT)

The temporary access flow allows a user to request a role for a limited period. A reviewer can approve or deny the request. A grant can be revoked and expires automatically.

```mermaid
flowchart TD
    A[User requests temporary access] --> B[Reviewer evaluates request]
    B -->|Approve| C[Temporary grant becomes active]
    B -->|Deny| D[Request denied]
    C --> E{Revoked or expired?}
    E -->|Yes| F[Access ends]
    E -->|No| C
```

## Access simulator

The simulator displays a user's effective access, allows a permission to be checked with traceability, and evaluates what-if scenarios before changes are made. AI-powered explanations are available when the optional provider is enabled.

The list of users who hold a permission is aligned with the effective-access evaluator, taking roles and active grants into account.

## Administrative interface

The interface includes screens for managing users, roles, and permissions, as well as the access simulator and temporary-grant workflows.

## Detailed reference

See [`docs/access-control.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/access-control.md) for additional rules and details.
