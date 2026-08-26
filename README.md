# Parousia Attendance Platform

Parousia is a privacy-aware workforce intelligence platform for trusted
attendance, scheduling, operational visibility, and smart-campus workflows. It
is designed for employees, managers, HR teams, payroll teams, auditors, and
platform operators.

> This is the public showcase repository. It contains product documentation and
> sanitized visuals only. The proprietary application source and deployment
> configuration are maintained in a separate private repository.

## Product vision

Parousia brings workforce presence into one governed operational layer. The
platform emphasizes explainable policy decisions, immutable attendance events,
tenant isolation, accessible user experiences, and human review for sensitive
or automated decisions.

## Interface preview

![Parousia workforce operations dashboard](docs/images/dashboard-overview.png)

The preview shows the controlled pilot environment: operational metrics,
workflow notifications, platform health, and explicit governance gates. The
latest Phase 3E release completes the workforce-operations application boundary
without enabling autonomous employment or payroll decisions.

## Capabilities

- Employee clock-in, clock-out, breaks, and correction workflows
- Offline-capable mobile attendance with synchronization safeguards
- Sites, geofences, schedules, policies, grace periods, and exceptions
- Live manager visibility and approval workflows
- Professional adaptive navigation for desktop, phone, and landscape use, with
  labelled destinations, visible focus, safe-area spacing, and keyboard access
- Employee leave requests with transparent status history and human decisions
- Privacy-aware in-app workflow notifications with unread-state controls
- Employee attendance-correction requests with independent human review
- Append-only attendance evidence and auditable corrections
- Deterministic policy simulations with human-readable rule explanations
- Four-eyes policy activation with effective dates and self-approval prevention
- Configurable multi-level approval routes with task ownership and SLA visibility
- Time-bounded delegation and non-decisional escalation
- Four-eyes approval separation with append-only decision evidence
- Unified leave, attendance-correction, and policy-review route intake
- Transactional synchronization from final human decisions to source workflows
- Deduplicated SLA reminders that cannot make decisions
- Executive workforce signals with explainable, advisory-only recommendations
- Transparent data-readiness gates that prevent unsupported productivity,
  absence, overtime, or payroll claims
- Governed people profiles with skills, certifications, training, projects,
  work history, privacy-filtered attendance evidence, and transparent completeness
- Payroll periods, reports, exports, APIs, and signed webhooks
- Device, kiosk, and terminal integration boundaries
- Registered-device enrollment, human trust decisions, authenticated heartbeat
  health, and irreversible credential revocation
- Optional face, liveness, and ANPR workflows behind legal and privacy gates
- Visitor, parking, emergency mustering, facility, and smart-campus extensions
- Explainable anomaly review and policy simulation with human authorization

## Architecture

```mermaid
flowchart LR
    Employee[Employee mobile] --> API[Parousia API]
    Operations[Operations web console] --> API
    Devices[Kiosks and approved devices] --> API
    API --> Ledger[(Attendance ledger)]
    API --> Cache[(Cache and queues)]
    API --> Objects[(Private object storage)]
    API --> Integrations[Payroll and enterprise integrations]
    GovernedAI[Governed intelligence services] --> API
    Audit[Audit and privacy controls] --- API
```

The initial implementation uses a modular architecture with independently
deployable web, API, mobile, data, and governed-intelligence boundaries. See
[the public architecture summary](docs/architecture.md).

## Technology stack

| Area | Technology |
| --- | --- |
| Web | Next.js, React, TypeScript |
| API | NestJS, Fastify, OpenAPI |
| Mobile | Flutter |
| Data | PostgreSQL, Redis, S3-compatible object storage |
| Intelligence boundary | FastAPI, policy-gated model adapters |
| Packaging | OCI containers with Podman or Docker |
| Orchestration target | Kubernetes with namespace and network isolation |
| Security | OIDC, tenant-scoped authorization, append-only audit evidence |

## Installation and usage overview

The public repository is intentionally not an installable distribution. An
authorized private deployment follows these stages:

1. Provision an isolated identity provider, database, cache, and object store.
2. Inject credentials through an approved secret manager.
3. Run database migrations and deploy signed container images.
4. Configure tenants, sites, people, schedules, and attendance policies.
5. Validate privacy, security, accessibility, backup, and recovery controls.
6. Enable attendance capture for a controlled pilot.

Biometric or ANPR processing remains disabled unless its legal, privacy,
retention, accuracy, and human-review requirements are approved.

## Current status

The platform foundation, trusted-attendance pilot, and **Phase 3E workforce
operations application boundary** are complete for controlled testing. Phase 3
now covers leave, corrections, schedules, policy versions, notifications,
governed people profiles, reusable approval routes, missing-punch recovery,
overtime, entitlement balances, accepted-evidence timesheets, payroll-period
locking, integrity exports, scoped service accounts, a read-only public API, and
signed webhook outbox evidence. Four-eyes decisions remain human controlled,
unresolved punches block payroll locks, and payroll posting remains disabled.
The current interface release adds a polished responsive application shell and
complete mobile navigation without changing attendance or approval evidence.

Phase 4A device trust is now available for controlled testing with biometric
processing still disabled. Production identity, approved outbound delivery workers, scale and security
certification, recovery exercises, and cloud migration remain later production
gates. See the
[public workforce-workflow summary](docs/workforce-workflows.md) and
[smart-approval overview](docs/smart-approval-orchestration.md) and the
[unified workflow integration summary](docs/unified-workflow-integration.md), and
[workforce operations completion summary](docs/workforce-operations-completion.md).
The [professional interface summary](docs/professional-interface.md) documents
the public-facing accessibility and responsive-design principles.

## Roadmap

- **Trusted attendance MVP:** mobile capture, offline queue, geofences,
  exceptions, corrections, and essential reporting
- **Workforce workflows (Phase 3 complete for controlled testing):** leave,
  overtime, missing-punch recovery, entitlements, notifications, auditable
  corrections, schedules, policy activation, governed people profiles,
  multi-level approvals, timesheet preparation, payroll locks and exports,
  scoped APIs, and signed webhook evidence. See the
  [Phase 3B public plan](docs/phase-3b-plan.md)
- **Governed devices:** registered-device integrity, kiosks, and terminals
  with one-time credentials, human trust control, heartbeat health, and
  revocation. See the [device trust summary](docs/device-trust-foundation.md)
- **Optional biometrics:** privacy-approved liveness and face workflows
- **Operational intelligence:** explainable anomaly review and forecasting
- **Smart campus:** visitors, parking, mustering, facilities, and digital twin
- **Production and cloud readiness:** approved outbound workers, identity,
  performance, disaster recovery, security, and migration rehearsal

## Privacy and responsible automation

Parousia treats location, identity, employment, and biometric information as
sensitive data. Risk signals inform review queues; they do not autonomously make
disciplinary or payroll decisions. Evidence retention, access, and processing
must follow the applicable jurisdiction and organizational policy.

## Security

Do not report vulnerabilities or disclose personal data in public issues. Read
[the security policy](SECURITY.md) for private reporting guidance.

## Repository scope

The [public disclosure statement](docs/public-disclosure.md) explains what is
safe to publish and what remains private.

## Copyright

Copyright © 2026 Mahammad Rafi. All rights reserved. See [LICENSE](LICENSE).
