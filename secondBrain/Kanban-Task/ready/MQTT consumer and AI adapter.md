---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[integration_contract]]"
---

----
## Goal

Events arrive from outside, are translated by the adapter, and are stored exactly once even though
delivery is at-least-once. This is the seam that keeps the provider replaceable.

## Acceptance criteria

- [ ] Subscribes over TLS with its own account and reconnects after the broker restarts, without
      losing a subscription
- [ ] The same `event_id` delivered five times produces one row, proven against the unique index
      rather than by a lookup-then-insert race
- [ ] A malformed event is rejected, logged with enough detail to chase, and does not stop the
      consumer
- [ ] The provider's field names appear only inside the adapter; nothing downstream knows them
- [ ] Rejected and dropped events are counted and visible, not silently discarded

## Scope

**In:** the MQTT client, the adapter, validation, idempotent persistence, backpressure when the
database is slower than the stream.

**Out:** clip cutting, which is the next card. Rules; the POC's rules live with the provider or in a
config file.

## Where the work happens

`src/EagleEyes.Service`, behind the AI adapter interface from `Core`

## Plan

- [ ] Lean on the database for idempotency: insert and handle the unique violation. Do not check
      first and then insert
- [ ] Decide and record the QoS and the topic layout, and add them to [[Integration Contract]]
- [ ] Every failure path emits something countable. An integration that fails quietly is the failure
      mode we said we would not accept

## Model

Opus. Idempotency and reconnect are easy to get subtly wrong and hard to notice.

## Session log

-

## Blocked by

Depends on [[Fake AI publisher]] and [[POC database and migrations]].

## Links

- Related: [[Integration Contract]], [[POC scope]]
