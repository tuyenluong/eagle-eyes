---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:56:00
Indexes:
  - "[[customer_site]]"
---

----

## Purpose

The only process that leaves the site network. It talks outbound to the control plane over mTLS for sync, OTA, and heartbeat.

## Responsibilities

- Outbound-only connection (no inbound ports from the internet)
- Heartbeat and health reporting
- Sync events, config, and optionally clips
- Receive OTA updates and licenses when the platform phase exists
- Work offline; queue and flush when the link is back

## Inputs / outputs

- In: events and clip references from [[local_event_bus]]; local health; config versions from [[local_config]]
- Out: mTLS session to the control plane (later phase). Nothing inbound.

## Interfaces / tech choices

- mTLS, outbound only
- Local queue for offline operation
- OTA and heartbeat protocols, defined with the control plane

## Key design decisions

- Cameras and the core engine stay off the public network
- The agent is a client, never a server on the WAN
- On-prem works without the agent being connected; the cloud control plane is a later phase

## Open questions

- What must sync in v1: heartbeats only, or events and config too
- Clip upload policy: always, on demand, or never by default
- Certificate issuance and rotation on an isolated site

## Links

- Upstream: [[local_event_bus]]
- Related: [[local_config]], [[clip_store]]


```dataview
table Creation_date, Modification_date
from [[edge_agent]]  sort Creation_date DESC
```

---
## Flash cards section
