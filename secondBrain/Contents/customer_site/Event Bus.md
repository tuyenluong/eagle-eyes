---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-11-30
Indexes:
  - "[[local_event_bus]]"
---

----

## Purpose

Local pub/sub for events on the edge box, so rules, connectors, clips, and the edge agent stay decoupled.

## Responsibilities

- Carry rule-fired events and related site messages
- Deliver at least once
- Keep consumers idempotent so duplicate events are safe
- Use a topic layout that scales from one site to many cameras

## Inputs / outputs

- In: events from [[Rules Engine]]
- Out: [[System Connectors]], [[Clip Store]], [[Edge Agent]]

## Interfaces / tech choices

- MQTT or NATS (choose one for the on-prem stack)
- Stable event schema: camera id, rule id, class, zone, timestamp, confidence, clip id, event id
- Event ids for deduplication

## Key design decisions

- The bus is local and on-site; cameras do not speak MQTT
- At-least-once delivery plus idempotent consumers, not exactly-once
- Consumers subscribe by topic; the rules engine does not call connectors directly

## Open questions

- MQTT vs NATS for the first on-prem stack
- Topic naming and retention (QoS, replay window)
- Event schema versioning and compatibility

## Links

- Upstream: [[Rules Engine]]
- Downstream: [[System Connectors]], [[Clip Store]], [[Edge Agent]]
