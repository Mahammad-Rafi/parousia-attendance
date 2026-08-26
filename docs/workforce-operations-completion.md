# Workforce operations completion

Parousia Phase 3E closes the controlled-test workforce workflow contract while
preserving explicit human and payroll safety boundaries.

## Product capabilities

- Missing-punch and overtime requests with requester/approver separation
- Source-linked multi-level routes that cannot be bypassed after routing
- Append-only manual attendance evidence instead of destructive ledger edits
- Auditable leave-entitlement grants and derived remaining balances
- Daily timesheets materialized only from accepted events and approved overtime
- Payroll-period locking that fails closed when required punches are missing
- Integrity-fingerprinted export jobs with payroll posting disabled
- Tenant-scoped service accounts with one-time, hashed credentials
- A scoped read-only workforce API
- HTTPS webhook subscriptions with HMAC-signed, append-only outbox evidence
- In-app notifications plus a deduplicated future-delivery outbox

## Responsible operation

Phase 3 prepares trustworthy evidence; it does not transmit payroll, make an
autonomous employment decision, or send data to an unapproved endpoint. External
delivery requires an approved worker, egress policy, retry/dead-letter controls,
operational ownership, and production identity. Biometric processing remains a
separate legal, privacy, and governance decision.

## Validation boundary

The release passed type, lint, unit, production-build, migration, API-security,
functional workflow, and responsive-interface checks in an isolated test
environment. Detailed infrastructure identifiers, test records, backups,
credentials, logs, proprietary source, and rollback procedures remain private.
