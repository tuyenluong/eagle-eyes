---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:56:00
Indexes:
  - "[[customer_site]]"
---

----

## Purpose

Deliver events to site systems: BMS, alarms, and webhooks.

## Responsibilities

- Subscribe to the local bus
- Map events to each target's protocol and payload
- Retry, time out, and dead-letter without blocking the engine
- Keep site credentials and endpoints in config, not in code

## Inputs / outputs

- In: events from [[local_event_bus]]
- Out: BMS points, alarm contacts, HTTP webhooks

## Interfaces / tech choices

- Webhooks over HTTP
- Alarm outputs (relay or vendor alarm panel)
- BMS protocol per site — cameras themselves have no BACnet, Modbus, or MQTT

## Key design decisions

- Integration happens on the edge box, not on the camera
- A failed connector must not stall inference or the bus
- Delivery is idempotent, keyed by event id

## Open questions

- First BMS protocols to support
- Auth, signing, and retry policy for webhooks
- Whether alarm acknowledgement flows back onto the bus

## Links

- Upstream: [[local_event_bus]]


```dataview
table Creation_date, Modification_date
from [[connectors]]  sort Creation_date DESC
```

---
## Flash cards section
