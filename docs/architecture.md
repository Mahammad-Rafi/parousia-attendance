# Public architecture summary

Parousia separates user experiences, domain orchestration, persistent evidence,
enterprise integrations, and optional intelligence processing.

## Design principles

- Tenant boundaries are enforced at authentication, authorization, and data
  access layers.
- Attendance events are idempotent and append-only; corrections preserve the
  original record.
- Claimed device time, server receipt time, location, device identity, and
  verification evidence remain distinct.
- Policies are versioned so calculated outcomes can identify the rules used.
- Sensitive automation produces explainable review signals and retains human
  authorization.
- Workforce requests keep current status separate from durable decision and
  audit history, preserving who decided what and when.
- Approval orchestration separates versioned route definitions, active cases,
  accountable human tasks, append-only decisions, bounded delegations, and
  escalation evidence.
- Mobile and edge workflows tolerate temporary disconnection and reconcile
  safely.

## Deployment model

Application workloads are packaged as independent OCI images. A production
deployment uses dedicated runtime identities, networks, secrets, databases,
storage, observability, backup, and recovery controls. Detailed manifests,
topology, host information, and operational procedures are confidential and are
not included in this repository.
