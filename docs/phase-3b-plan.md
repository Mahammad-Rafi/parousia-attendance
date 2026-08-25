# Phase 3B public plan

Parousia is currently a Phase 3 controlled workforce pilot. Attendance capture,
leave workflows, in-app notifications, and auditable correction requests are
available for controlled testing. The first Phase 3B slice now connects that
trusted event foundation to schedules and governed policy activation without
prematurely enabling calculated exceptions, payroll, or biometric decisions.

## Available for controlled testing

- Immutable, versioned shift templates with weekdays, breaks, and overnight
  shift support
- Effective-dated employee and site assignments with database-enforced overlap
  prevention
- Employee self-service schedule visibility and in-app assignment notification
- Role-scoped management workspace and tenant-scoped records
- Deterministic grace, missing-punch, overtime, rounding, and overnight-shift
  simulations with human-readable explanations
- Append-only simulation evidence linked to an immutable policy version
- Effective-dated activation with a creator/requester self-approval prohibition
- Audited approval/rejection decisions and in-app workflow notifications
- Single-active-version enforcement per tenant and policy key

## Planned capabilities

- Deterministic daily timesheets traceable to original events and policy
  versions
- A manager exception workspace for late, early-departure, missed-punch,
  overtime, and location-review cases
- Payroll-readiness previews and validation, without automatic payroll posting
- Authenticated real-time notification delivery with a resilient polling
  fallback

## Responsible automation

Automation may explain exception causes, prioritize aging work, forecast
schedule gaps, and suggest correction categories. It will not autonomously
reject attendance, discipline an employee, approve leave, or post payroll.
Biometric capabilities remain separately gated by legal, privacy, bias,
retention, and security approval.

## Experience and security direction

The plan adds employee schedules, manager saved views, evidence timelines,
English/Arabic and RTL validation, and responsive accessibility testing. It also
advances production OIDC/MFA, role isolation, row-level data protection,
tamper-evident audit retention, rate limits, content security policy, signed
integration messages, observability, backup, and rollback testing.

The application will use a branded enterprise SSO entry experience when its
identity provider is configured. It will not introduce a separate
application-managed password database or publish demo credentials.
