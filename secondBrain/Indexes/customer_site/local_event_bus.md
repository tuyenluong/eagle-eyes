---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:56:00
Indexes:
  - "[[customer_site]]"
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

- In: events from [[rules_engine]]
- Out: [[connectors]], [[clip_store]], [[edge_agent]]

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

- Upstream: [[rules_engine]]
- Downstream: [[connectors]], [[clip_store]], [[edge_agent]]


```dataview
table Creation_date, Modification_date
from [[local_event_bus]]  sort Creation_date DESC
```

---
## Flash cards section
