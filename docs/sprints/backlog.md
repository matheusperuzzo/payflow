# Phase 1 Backlog: Payment Gateway MVP

Merchants charge customers by card (simulated acquirer), receive notifications about the result, and can issue refunds.

Last updated: 2026-12-03 (Sprint 1 planning)

---

## Sprint 1 plan

**Sprint goal:** a merchant can securely charge a card and is never charged twice.

**Dates:** Thursday, Dec 3, 2026 to Thursday, Dec 17, 2026. Demo and acceptance on **Thursday, Dec 17, 2026**.

### Committed

1. Story 6: Merchant credentials
2. Story 7: Simulated acquirer, **charge scenarios only**: test cards per result, delay and unavailable, lookup at the acquirer, approval after the deadline with automatic reversal, and test cards valid only in the test environment. The refund scenario moves to Sprint 2 together with story 4.
3. Story 1: Charge by card
4. Story 2: Never charge twice

### Stretch

- Story 3: Get notified about the result. Only if it fits; stories 6, 7, 1 and 2 must be solid first.

### Demo checklist

- [ ] Charges without valid credentials do nothing, and merchant A can't touch merchant B's charges.
- [ ] Every test card gives the right result and reason.
- [ ] Invalid amounts, cards, documents and brands are rejected with clear messages.
- [ ] The delay card: declined at 2 minutes, then reversed automatically when the bank approves.
- [ ] Resends, expired identifiers, "order already paid", "payment in progress" and a new attempt after a decline.
- [ ] The full card number never shows up anywhere the merchant can see.

---

## Backlog overview

| # | Story | Priority | Business value | Status |
|---|-------|----------|----------------|--------|
| 6 | Merchant credentials | Must | High | Sprint 1 |
| 7 | Simulated acquirer | Must | High | Sprint 1 (charge scenarios); refund scenario in Sprint 2 |
| 1 | Charge by card | Must | High | Sprint 1 |
| 2 | Never charge twice | Must | High | Sprint 1 |
| 3 | Get notified about the result | Must | High | Sprint 1 stretch |
| 4 | Refund a charge | Must | Medium-high | Planned for Sprint 2 |
| 5 | Look up a charge | Should | Medium | Not planned yet |

---

## General rules (apply to everything)

- No one is ever charged twice.
- Every charge has a final status within 2 minutes.
- PCI/LGPD: the full card number is never shown to the merchant, only the brand and last 4 digits. We only ask for data we actually use.
- Each merchant only sees and operates their own data.

---

## 1. Charge by card

**Priority:** Must. **Business value:** High.

As a merchant, I want to charge my customer by credit card, so that I get paid for my store's sales.

**Charge data**

- Attempt identifier: required (see story 2)
- Order reference: required (groups the attempts of one order)
- Amount: required
- Card: number, security code, expiry date and holder name, all required
- Holder document: optional. If sent, must be a valid CPF or CNPJ
- Purchase description: optional
- The merchant is identified by their credentials, not by a field

**Rules:** in BRL, single payment (no installments), from R$ 1.00 to R$ 50,000.00, at most 2 decimal places. Valid card number and non-expired card. Accepted brands: Visa, Mastercard and Elo. PayFlow identifies the brand from the number; if the merchant sends a brand, it's ignored.

```gherkin
Scenario: Valid charge
  Given a merchant with valid credentials
  When they send a valid charge
  Then the charge is recorded as "approved" or "declined"
  And the identified brand appears on the charge

Scenario: Invalid data
  When the merchant sends an amount, card or document outside the rules
  Then no charge is created
  And the merchant gets a clear message about what to fix

Scenario: Brand not accepted
  When the card number belongs to a brand we don't accept
  Then no charge is created
  And the merchant gets the message "brand not accepted"
```

## 2. Never charge twice

**Priority:** Must. **Business value:** High.

As a merchant, I want resent or repeated charges not to create new ones, so that my customer is never charged twice.

**Rules**

- A resend is recognized by the attempt identifier, per merchant. Same amount and same card do NOT mean a repeat.
- The identifier is valid for 24h, counted from when PayFlow first received it. Resends don't restart the clock. After that, it's rejected as expired.
- Each attempt is its own charge. A declined attempt is never updated or reused.
- An order can have only one successful charge. A new attempt is only allowed if every previous attempt was declined or the approved charge was fully refunded.
- Different order references are treated as different purchases. The docs must state: one purchase = one order reference.

```gherkin
Scenario: Identical resend
  Given a charge with identifier "X"
  When the merchant resends "X" with the same data
  Then they get the original result and nothing new is charged

Scenario: Same identifier, different data
  When the merchant resends "X" with another amount
  Then the attempt is rejected with a clear message
  And the original doesn't change

Scenario: Resend while the original is in progress
  Given "X" is waiting for the bank
  When the merchant resends "X"
  Then no new charge is made

Scenario: Different merchants
  When merchants A and B use identifier "X"
  Then they are independent charges

Scenario: Identifier sent after 24 hours
  Given PayFlow first received "X" at 10:00 on day 1
  And the merchant resent "X" at 09:00 on day 2
  When the merchant sends "X" again at 10:01 on day 2
  Then no charge is made
  And the merchant gets a clear "identifier expired" message
  And the original charge stays unchanged and can still be looked up

Scenario: New attempt after a decline
  Given every attempt for order "P1" was declined
  When the merchant sends a new attempt for "P1" with a new identifier
  Then a new charge is made normally

Scenario: Order already paid
  Given order "P1" has an approved charge
  When the merchant sends a new attempt for "P1"
  Then no charge is made
  And the merchant gets a clear "order already paid" message

Scenario: Order partially refunded
  Given order "P1" has an approved charge of R$ 100
  And R$ 40 of it was refunded
  When the merchant sends a new attempt for "P1"
  Then no charge is made
  And the merchant gets a clear "order already paid" message

Scenario: Order fully refunded
  Given order "P1" had an approved charge that was fully refunded
  When the merchant sends a new attempt for "P1"
  Then a new charge is made normally

Scenario: Attempt already in progress (double-click)
  Given order "P1" has an attempt waiting for the bank
  When the merchant sends a new attempt for "P1" with another identifier
  Then no charge is made
  And the merchant gets a clear "payment in progress" message
```

## 3. Get notified about the result

**Priority:** Must. **Business value:** High.

As a merchant, I want to be notified at the address I registered whenever a charge changes status, so that I can release or cancel the order within seconds.

**Notification content:** current status, sequence number, our identifier, attempt identifier, order reference, reason, original amount, refundable balance, date and time, brand and last 4 digits.

**Deliverable:** integration docs for merchants, explaining simply and with an example how to recognize and ignore an older notification.

```gherkin
Scenario: Every change triggers a notification
  When a charge or refund changes status
  Then the merchant gets a notification, even if the response was already immediate

Scenario: Merchant's system is down
  When a notification isn't delivered
  Then we keep retrying for up to 24 hours

Scenario: Authenticity
  When the merchant receives a notification
  Then they can confirm it really came from PayFlow

Scenario: Notifications delivered out of order
  Given a charge that was approved and then refunded
  And the "approved" notification wasn't delivered in time
  When the merchant receives the notifications in any order
  Then every notification states the current status and refundable balance
  And the merchant can identify and ignore an older notification
  And retries always carry the most recent status
```

## 4. Refund a charge

**Priority:** Must. **Business value:** Medium-high.

As a merchant, I want to refund an approved charge, fully or partially, so that I can return money for exchanges and cancellations.

```gherkin
Scenario: Partial refund
  Given an approved charge of R$ 100
  When I request a refund of R$ 40
  Then the refundable balance becomes R$ 60

Scenario: Refund above the balance
  When I request a refund larger than the refundable balance
  Then the request is rejected with a clear message

Scenario: Charge not approved
  When I request a refund on a declined charge
  Then the request is rejected with a clear message

Scenario: Bank declines the refund
  Given the "refund declined" test card
  When I request the refund
  Then it is "declined" and the balance doesn't change
```

## 5. Look up a charge

**Priority:** Should. **Business value:** Medium.

As a merchant, I want to look up a charge and its history, so that I can answer my customers' questions.

```gherkin
Scenario: Lookup by charge
  When the merchant looks up by our identifier or by the attempt identifier
  Then they see the status, reason, description and the history of changes and refunds

Scenario: Lookup by order
  When the merchant looks up by order reference
  Then they see every attempt for that order, declined ones included

Scenario: Another merchant's charge
  When they look up another merchant's charge
  Then it's as if it doesn't exist
```

## 6. Merchant credentials

**Priority:** Must. **Business value:** High.

As a merchant, I want my own credentials, so that only I can operate my charges.

```gherkin
Scenario: No valid credentials
  When someone tries to operate without valid credentials
  Then nothing is done
```

## 7. Simulated acquirer

**Priority:** Must. **Business value:** High.

As the PayFlow team, we want a simulated acquirer with predictable responses, so that we can demo and validate every scenario before signing with a real acquirer.

**Receives:** amount, card, merchant and a unique identifier. **Returns:** result, reason and authorization code. It must be replaceable by a real acquirer later.

### Test cards

Replace `XXXX` with the number prefix of each accepted brand (Visa, Mastercard or Elo). The same suffixes work for every brand.

| Card number | Behavior |
|-------------|----------|
| `XXXX 0000 0000 0000` | Approved |
| `XXXX 0000 0000 0001` | Refund declined: the charge is approved, but any refund on it is declined |
| `XXXX 0000 0001 0000` | Declined: insufficient funds |
| `XXXX 0000 0001 0001` | Declined: card blocked |
| `XXXX 0000 0001 0002` | Declined: suspected fraud |
| `XXXX 0000 0002 0000` | Delay: the bank approves only after the 2-minute deadline, so PayFlow declines it and then reverses it automatically |
| `XXXX 0000 0002 0001` | Unavailable: the bank never answers |

**Agreed rules for test cards**

- Test cards skip the card number check. Only the brand prefix must be real.
- Any other card number is checked exactly as in production and, if valid, is **approved** in the test environment.
- Test cards exist **only in the test environment**. In production, those numbers are simply invalid cards.

```gherkin
Scenario: Test cards per result
  Given the test card for <result>
  When a valid charge is sent
  Then it is <status> with reason <reason>
  Examples: approved | insufficient funds | card blocked | suspected fraud

Scenario: Bank doesn't respond within 2 minutes
  Given the "delay" or "unavailable" test card
  Then the charge is "declined" with reason "bank did not respond"

Scenario: Lookup at the acquirer
  When we look up identifier "Y"
  Then it says whether the charge exists and what the result was

Scenario: Bank approves after the deadline
  Given the charge was already reported as declined
  When the bank approves it
  Then PayFlow reverses the charge at the bank
  And the customer is not charged
  And the merchant still sees "declined"

Scenario: Refund at the acquirer (Sprint 2, with story 4)
  When a refund is sent
  Then the simulator accepts it, except with the "refund declined" test card

Scenario: Test cards only in the test environment
  Given the production environment
  When a merchant sends one of the test card numbers
  Then no charge is created
  And the merchant gets the "invalid card" message

Scenario: Any other valid card in the test environment
  Given the test environment
  When a merchant sends a valid card number that isn't a test card
  Then the charge is approved
```

---

## Open items

- **Installments:** still open. For now, single payment only.
- **Per-merchant limits:** still open. For now, one limit for everyone (R$ 1.00 to R$ 50,000.00).

## Future ideas (not MVP)

- Paying one order with two cards.
- "Charge the difference" on an existing order.
