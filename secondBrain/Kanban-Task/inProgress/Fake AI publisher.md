---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[inProgress]]"
  - "[[integration_contract]]"
---

----
## Goal

A small tool that publishes events in our schema onto our broker, so the entire event path can be
built and tested before a provider is chosen. The cheapest card on the board and the one that
unblocks the most.

## Acceptance criteria

- [ ] Publishes valid events against the schema in [[Contracts and core seams]], rejected by our own
      validator if invalid
- [ ] Configurable: cameras, classes, rate, and a burst mode
- [ ] Can replay the same `event_id` deliberately, to prove the consumer is idempotent
- [ ] Can publish malformed and out-of-order events on purpose, to prove the consumer does not crash
- [ ] Runs against the real Mosquitto with TLS and its own account, not a plaintext local broker

## Scope

**In:** the publisher tool and a handful of canned scenarios.

**Out:** any inference. It invents events; it does not look at video.

## Where the work happens

`tools/FakeAiPublisher`

## Plan

- [ ] Mosquitto with TLS and per-service accounts first, because every later card needs it
- [ ] Scenarios as files, so a test can name one
- [ ] Include the nasty cases from day one: duplicate ids, late timestamps, missing `pts`, confidence
      out of range. The provider will send at least one of these eventually

## Model

Haiku for the tool, Sonnet for the nasty-case scenarios.

## Session log

-

## Blocked by

Depends on [[Contracts and core seams]].

## Links

- Related: [[Integration Contract]], [[POC scope]], [[Choose the AI provider]]
