# ADR-0001: Webhook payloads carry a state snapshot with a monotonic per-charge version

- **Status:** Accepted
- **Date:** 2026-12-03
- **Related stories:** Merchant webhook notifications

## Context
Payflow notifies merchants about charge lifecycle changes (authorization, capture, refunds, failures) through webhooks. Several characteristics of this channel shape the design:

- **Out-of-order delivery.** Webhooks are retried on failure, and a merchant endpoint may be down for minutes or hours. When it comes back, deliveries for the same charge can arrive in any order. A merchant that blindly applies each webhook can end up with a stale state (e.g., "captured" overwriting a later "partially refunded").
- **Simple integrations.** Many merchants are small businesses with minimal integration effort. They need to know the *current* state of a charge from a single webhook, without reconstructing it from a sequence of events.
- **Bounded payload size.** A charge may receive many partial refunds over its lifetime. The payload must not grow with the number of events on the charge.

Non-functional requirements: at-least-once delivery, idempotent processing on the merchant side, predictable payload size, and minimal integration complexity.

## Considered options
1. **Ordered queue by timestamp** – guarantee in-order delivery per charge by serializing webhooks in a queue ordered by event timestamp.
2. **Full event history** – each webhook carries the complete list of events for the charge, so the merchant can rebuild the state.
3. **Thin webhook** – the webhook only signals that something changed; the merchant calls `GET /charges/{id}` to fetch the current state.
4. **Current state snapshot + monotonic per-charge version** – each webhook carries the current state of the charge and a version number that increases with every state change.

## Decision
We chose **Option 4: current state snapshot + monotonic per-charge version**.

Each webhook payload includes:

- `status` – current charge status
- `approved_amount` – amount approved/captured
- `refunded_amount` – total refunded so far
- `refundable_balance` – amount still available for refund
- `event_type` – the event that triggered this notification
- `version` – monotonic, per-charge version number

Rules:

- Merchants **discard** any webhook whose `version` is less than or equal to the last version they processed for that charge.
- **Retries always resend the latest state**, not the state at the time of the original event. A retried delivery therefore never regresses the merchant's view.
- The full sequence of transitions is available at `GET /charges/{id}/events` for merchants that need auditability or reconciliation.

Why not the alternatives:

- **Option 1** cannot truly guarantee ordering once retries and merchant downtime are involved, adds head-of-line blocking per charge, and pushes significant complexity into the delivery infrastructure.
- **Option 2** produces payloads that grow without bound for charges with many partial refunds, and forces every merchant to interpret history.
- **Option 3** is robust, but doubles traffic, requires every merchant to implement an authenticated API call on each notification, and adds latency and failure modes to the simplest integrations.

## Consequences
**Positive**
- Order-independent: merchants converge on the correct state regardless of delivery order.
- Constant payload size, independent of how many events a charge has.
- Simple merchant integration: store the last `version`, compare, and overwrite.
- Retries are naturally idempotent and self-healing.

**Negative / trade-offs**
- Individual intermediate transitions may be skipped from the merchant's perspective (e.g., a merchant may never observe a given intermediate status if a newer version arrives first). They are only visible through the history endpoint.
- Payflow must maintain and atomically increment a per-charge version together with every state change.

**Risks and mitigation**
- *Merchants ignore the version and apply every webhook.* Mitigation: document the rule prominently, provide integration examples, and highlight it in the webhook reference.
- *Version increments not atomic with the state change*, leading to duplicate or skipped versions. Mitigation: persist the version in the same transaction as the state change; cover with concurrency tests.
- *Merchants needing per-transition business logic* (e.g., reacting to each partial refund). Mitigation: `event_type` identifies the trigger, and `GET /charges/{id}/events` provides the full history.

## References
- Related ADRs: none yet
