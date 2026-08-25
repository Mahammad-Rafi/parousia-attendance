# Explainable policy governance

Parousia Phase 3B.2 introduces a controlled path from policy draft to active
version. It is intentionally designed as a human-authorized governance layer,
not an automated payroll engine.

```mermaid
flowchart LR
    Draft[Versioned draft] --> Sim[Deterministic simulation]
    Sim --> Evidence[(Append-only evidence)]
    Evidence --> Review[Independent review]
    Review -->|Approve| Active[Effective-dated active version]
    Review -->|Reject with reason| Rejected[Rejected version]
    Active -. no operational mutation .-> Guard[Attendance and payroll safeguards]
```

The simulation explains grace, lateness, early departure, missing punches,
rounding, and overtime thresholds. A stored simulation is required before an
activation request. The creator or requester cannot decide their own request,
and only one version of a policy key may be active for a tenant.

Simulation and activation do not edit source attendance events, create payroll
transactions, or perform biometric processing. Those boundaries remain gated
until later phases pass reconciliation, security, accessibility, and rollback
acceptance testing.
