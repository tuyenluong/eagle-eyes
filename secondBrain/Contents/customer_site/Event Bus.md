---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[local_event_bus]]"
---

----

## Purpose

Carry rule-fired events on the local site network, so the VMS, notifications, and site systems stay decoupled from the rule engine.

## Responsibilities

- Carry rule-fired events from [[Rules Engine]] to every consumer
- Deliver at least once
- Keep consumers idempotent on `event_id` so duplicate events are safe
- Use a topic layout that scales from one site to many cameras
- Authenticate every client with TLS and a separate account per service

## Inputs / outputs

- In: events from [[Rules Engine]]
- Out, by subscription:
  - [[VMS Service]]: stores the event and links it to the recording and clip
  - [[Notification Service]]: sends Zalo OA, FCM and SMTP messages
  - BMS / site systems: through [[System Connectors]]

## Interfaces / tech choices

- MQTT with Mosquitto, TLS on, one account per service
- Event schema, fixed as the contract:

  `event_id, camera_id, rule_id, module_id@version, class, zone_id, ts_utc, pts, confidence, bbox, clip_ref`

  - `event_id` is the deduplication key
  - `ts_utc` and `pts` let the client draw the AI overlay by frame time, not arrival time (see NTP in [[Security and Network]])
  - `clip_ref` points to the event clip in the object store (MinIO)
- An HTTPS webhook is available as a fallback only, not as the primary path
- NATS was considered and not chosen

## Key design decisions

- MQTT is the event bus. The bus sits between the rule engine and every consumer
- The notification service is a consumer of the bus, never a router. It must not sit between the rule engine and [[VMS Service]]
- At-least-once delivery plus idempotent consumers keyed on `event_id`, not exactly-once
- Consumers subscribe by topic; the rules engine does not call consumers directly
- Cameras do not speak MQTT. Only the rule engine, VMS Service, notification service and connectors use the bus
- **Webhook fallback (D6, amended 2026-12-10).** An AI server that cannot publish to MQTT may POST events over HTTPS to VMS Service, in our schema. VMS Service validates and stores them through the same ingest as MQTT, idempotent on `event_id`, then republishes each one onto the bus, so the notification service and the connectors keep listening to one place

## Open questions

- Topic naming and retention (QoS level, replay window after a consumer is offline)
- Event schema evolution: how a new field is added without breaking existing consumers, given `module_id@version` is already in the event

## Links

- Upstream: [[Rules Engine]]
- Downstream: [[VMS Service]], [[Notification Service]], [[System Connectors]]
- Later phase, out of v1 scope: [[Edge Agent]]

## A working proposal for the open topic question, 2026-12-08

Not a decision. [[Fake AI publisher]] had to pick something to publish, so it picked this, and it now
works against a real Mosquitto 2.1.4 with TLS:

- Topic `eagleeyes/events/{camera_id}`, QoS 1.
- Payload: protobuf canonical JSON of `AiEvent`, with proto field names.
- One account per service, and the publisher's ACL allows `write eagleeyes/events/#` only.

Decide topic layout, QoS per topic, retention and the replay window on [[MQTT consumer and AI adapter]],
and change the publisher at the same time. Until then, treat the above as what the code does rather
than as what was chosen.
