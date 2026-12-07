---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[connectors]]"
---

----

## Purpose

Deliver events from the MQTT bus to site systems: BMS, alarm outputs, and webhooks.

## Responsibilities

- Subscribe to the MQTT bus as a consumer, with its own account
- Map events to each target's protocol and payload
- Retry, time out, and dead-letter without blocking the engine or the bus
- Keep site credentials and endpoints in config, not in code
- Keep delivery idempotent, keyed on `event_id`

## Inputs / outputs

- In: events from [[Event Bus]] (MQTT topics)
- Out: BMS points, alarm contacts, HTTP webhooks

Out of scope for this note: the Notification Service (Zalo OA, FCM, SMTP) is a separate component with its own note, [[Notification Service]]. It is also a bus consumer and not a router.

## Interfaces / tech choices

- BMS protocol per site. Cameras themselves have no BACnet, Modbus, or MQTT
- Alarm outputs (relay or vendor alarm panel)
- HTTPS webhooks. These are for sites that need them, and are not the primary event path
- Connectors run on the AI edge server, on the same site network as the bus
- Only [[Notification Service]] has outbound WAN access. BMS and alarm connectors are site-local and reach no WAN endpoint (see [[Security and Network]])
- Connector health (failures, retries, dead-letter counts) is exported to [[Observability]]

## Key design decisions

- Integration happens on the edge box, not on the camera
- A failed connector must not stall inference or the bus
- Delivery is idempotent, keyed by event id
- Each connector is a separate bus consumer. The rule engine does not call connectors directly

## Open questions

- First BMS protocols to support
- Auth, signing, and retry policy for webhooks, since webhooks are a fallback path
- Whether alarm acknowledgement flows back onto the bus

## Links

- Upstream: [[Event Bus]]
- Related: [[Notification Service]] (separate component, WAN-facing), [[Security and Network]], [[Observability]]
