# Unified workflow integration

Phase 3D.2 connects existing workforce requests to configurable approval routes while preserving the originating record as the authoritative business object.

## Public capability summary

- Pending leave, attendance-correction, and policy-review requests can enter compatible versioned routes.
- A request can have only one active orchestration link.
- Linked requests are protected from duplicate decisions in their original queues.
- Final human decisions synchronize atomically to the source workflow.
- Attendance corrections remain append-only; original evidence is never overwritten.
- Policy activation retains effective dating and independent-review controls.
- SLA evaluation produces deduplicated reminder evidence and never approves, rejects, escalates, or changes payroll.

## Trust boundary

Automation owns routing, deadlines, reminders, and visibility. Authorized people retain decision authority. Self-approval and repeated approver controls remain enforced, and sensitive deployment details stay in the private repository.
