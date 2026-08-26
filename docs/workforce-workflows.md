# Workforce workflows

Parousia Phase 3 extends trusted attendance into employee requests and
accountable manager decisions.

## Available in the controlled pilot

- Annual, sick, and unpaid leave submissions
- Clear pending, approved, and rejected states
- Separate employee history and manager approval views
- Human-readable rejection explanations
- Duplicate-submission protection
- Independent decisions and auditable history
- In-app request and decision notifications with clear unread state
- Dashboard notification preview with unread state, deep links, and resilient
  polling
- Replay-safe notification creation through a transactional delivery boundary
- Employee attendance-correction requests with independent manager review
- Append-only correction evidence that preserves the original attendance event
- Responsive, keyboard-accessible interaction
- Configurable serial approval levels for controlled workforce use cases
- Role- and identity-scoped human task ownership with SLA visibility
- Time-bounded delegation and explicit, non-decisional escalation
- Self-approval prevention and four-eyes separation across approval levels
- Append-only approval and escalation evidence

## Governance boundary

An approved request does not automatically alter payroll, attendance evidence,
or entitlement balances in the current slice. In-app notifications contain
workflow status only; external email, SMS, push, and webhook delivery remains
disabled. Approved corrections are queued for controlled recalculation and do
not silently change payroll totals. Those effects and channels require approved HR rules,
jurisdiction-specific policy, production identity, consent, retention, and
payroll-integration decisions.

## Next workforce slices

- Effective-dated schedules, policy simulation, and deterministic daily
  timesheets
- Explainable late, early-departure, missed-punch, overtime, and location
  exceptions
- Configurable entitlements, accrual, carry-over, holidays, and partial days
- Missing-punch manual entry and policy-governed attendance recalculation
- Source-specific adapters that migrate proven single-step flows into governed
  multi-level routes without rewriting historical evidence
- Overtime requests and policy-governed calculation
- External notification channels and calendar effects
- Payroll-period review, locking, variance reports, and controlled exports
- Versioned public APIs, service accounts, and signed webhook delivery

The platform keeps sensitive employment decisions explainable and subject to
authorized human review.
