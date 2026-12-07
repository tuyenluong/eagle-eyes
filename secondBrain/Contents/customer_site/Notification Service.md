---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[notification_service]]"
---

----

## Purpose

Turn rule-fired events into messages for people: Zalo OA, app push and email. It is a consumer of the event bus. It is never a router in the event path.

## Responsibilities

- Subscribe to the MQTT event topics on the bus.
- Decide, per recipient and channel, whether to send. Apply the notification settings held by the site.
- Deliver to Zalo OA, FCM (app push) and SMTP (email).
- Retry failed deliveries with backoff. Apply a timeout to each delivery call.
- Move a message that keeps failing to a dead-letter queue. Expose it for review.
- Skip an event already sent. Deduplicate on `event_id`, so a redelivered event does not produce a duplicate alert.
- Be the only component with outbound WAN access (D13, D14).

## Inputs / outputs

- In: events from the MQTT bus (fixed schema: `event_id, camera_id, rule_id, module_id@version, class, zone_id, ts_utc, pts, confidence, bbox, clip_ref`).
- Out: Zalo OA messages, FCM pushes, SMTP emails. Delivery status and dead-letter records to [[Observability]].
- Snapshot and clip links: taken from `clip_ref` in the event; the object store is read, not written.

## Interfaces / tech choices

- Python, FastAPI for the HTTP surface (health, status, dead-letter inspection)
- Celery workers for delivery jobs, with Redis as the broker and the idempotency store
- MQTT client subscribed to the bus with its own account (D6, [[Event Bus]])
- Delivery channels: Zalo OA API, FCM, SMTP
- Runs on the AI edge server, in Docker Compose ([[GPU Workers Overview]] sits on the same host)

## Key design decisions

- The notification service is a consumer, not a router. It must not sit between [[Rules Engine]] and [[VMS Service]] (D6).
- The bus does not wait for delivery. A slow or failing channel does not block event handling for other consumers.
- Delivery is at-least-once, so every send is idempotent on `event_id`. A key is recorded before the send and checked again on redelivery.
- Retry, timeout and dead-letter are required. A message is never silently dropped.
- Outbound WAN access is limited to this service. The VMS PC and the AI server expose no inbound ports to the internet (D14).

## Open questions

- Idempotency window: how long a sent `event_id` is remembered in Redis, and what happens after a Redis restart.
- Zalo OA template approval: which message templates Zalo requires, and the lead time for approval.
- Retry policy values (count, backoff, timeout) for each channel, based on measured API behaviour.
- Dead-letter handling: who reviews it, and whether a rule can be configured to re-send.
- Where personal data (snapshots, names of people) may be sent to third-party APIs under Decree 13/2023/NĐ-CP. Counsel to confirm.

## Links

- Upstream: [[Event Bus]] (MQTT), [[Rules Engine]] (through the bus only)
- Downstream: Zalo OA, FCM, SMTP (external services). Status to [[Observability]].
- Related: [[VMS Service]] (also a consumer of the same events), [[Clip Store]] (clip links), [[Security and Network]], [[Edge Agent]] (later phase)
