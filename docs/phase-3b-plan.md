# Phase 3B public plan

Parousia is currently a Phase 3 controlled workforce pilot. Attendance capture,
leave workflows, in-app notifications, and auditable correction requests are
available for controlled testing. The next advanced slice connects that trusted
event foundation to schedules and policy without prematurely enabling payroll
or biometric decisions.

## Planned capabilities

- Effective-dated shift templates and employee assignments, including
  cross-midnight schedules and explicit time zones
- Versioned grace, break, overtime, rounding, and missed-punch policies with
  simulation before activation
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
