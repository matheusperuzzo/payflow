# Payflow

Payflow is a payment gateway built as a study and portfolio project. It is the first phase of a larger ecosystem.

## Product vision

| Phase | Product | Description |
|-------|---------|-------------|
| **Phase 1** | **Payflow** – payment gateway | Charges, captures, refunds, and merchant webhook notifications. |
| Phase 2 | Order management platform | Manages orders end to end and uses Payflow to process payments. |
| Phase 3 | AI assistant | Helps merchants and operators query and act on payments and orders. |

## Current status

**Phase 1 – Sprint 1**

The framework, database, and architectural style have not been chosen yet. These decisions will be recorded as ADRs before any application code is written.

## Architecture decisions

Architecture decisions are recorded as ADRs in [`docs/adr/`](docs/adr/README.md).

- [ADR-0001: Webhook payloads carry a state snapshot with a monotonic per-charge version](docs/adr/0001-webhook-state-snapshot-and-versioning.md) – Accepted

## Repository layout

```
docs/
├── adr/           Architecture Decision Records
├── api/           API contracts (OpenAPI, upcoming)
├── architecture/  Architecture diagrams
└── sprints/       Sprint summaries
```

## Getting started

TBD
