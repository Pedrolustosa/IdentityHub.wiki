# Architecture Decision Records

This page records decisions and rationales that can be identified in the supplied materials. It does not replace formal ADRs versioned in the repository.

## ADR-001 — Separate API and web client

**Observed decision:** Keep the ASP.NET Core backend and Angular client as separate components in the same monorepo.

**Context:** The product exposes an API to the browser, scripts, and external applications.

**Consequences:** Each component has its own structure, dependencies, and quality pipeline.

## ADR-002 — Clean Architecture on the backend

**Observed decision:** Organize the server into Api, Application, Domain, and Infrastructure, with dependencies directed inward.

**Context:** Separate use cases and core rules from infrastructure details.

**Consequences:** Abstractions reside in Application and are implemented by Infrastructure; use cases are grouped by feature and handled by dedicated handlers.

## ADR-003 — SQLite and recommended single-instance operation

**Observed decision:** Use SQLite and recommend single-instance operation.

**Context:** The report links this recommendation to the audit integrity chain and in-memory state used for immediate revocation.

**Consequences:** Distributed deployment should not be assumed based on the supplied materials; changing this model would require a specific architectural assessment.

## ADR-004 — Fine-grained permission-based authorization

**Observed decision:** Compose custom roles from `resource.action` permissions instead of relying only on fixed roles.

**Context:** Different applications and resources may require specific capabilities.

**Consequences:** The system provides effective-access evaluation, a simulator, and temporary grants.

## ADR-005 — Rotating and hashed refresh tokens

**Observed decision:** Rotate refresh tokens and persist only their hashes.

**Context:** Reduce the impact of exposed stored credentials and detect reuse of old tokens.

**Consequences:** The flow handles concurrency through a configurable grace window and revokes sessions when reuse is considered improper.

## ADR-006 — HMAC-chained audit log

**Observed decision:** Chain audit records using HMAC and persist critical operations together with their events.

**Context:** Provide tamper evidence and ensure critical operations are recorded.

**Consequences:** Chain verification is part of administrative and operational capabilities.

## How to evolve this page

For each future decision, record its status, context, alternatives considered, decision, consequences, and date. Do not present a rationale as a historical decision without confirming that it reflects the actual reason for the implementation.
