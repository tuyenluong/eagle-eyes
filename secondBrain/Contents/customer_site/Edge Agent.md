---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[edge_agent]]"
---

----

## Purpose

**Status: later phase, out of v1 scope.** Do not build this for v1. The multi-tenant control plane and this agent arrive with the platform phase. The design below is kept for that phase.

The only process that leaves the site network. It talks outbound to the control plane over mTLS for sync, OTA, and heartbeat.

## Responsibilities

- Outbound-only connection (no inbound ports from the internet)
- Heartbeat and health reporting
- Sync events, config, and optionally clips
- Receive OTA updates and licenses when the platform phase exists
- Work offline; queue and flush when the link is back

## Inputs / outputs

- In: events and clip references from [[Event Bus]] (MQTT); local health; config versions from [[Local Config]]
- Out: mTLS session to the control plane (later phase). Nothing inbound.

## Interfaces / tech choices

- mTLS, outbound only
- Local queue for offline operation
- OTA and heartbeat protocols, defined with the control plane
- Event bus feeding the agent: MQTT (Mosquitto), with TLS and a separate account for the agent

## Key design decisions

- Cameras and the core engine stay off the public network
- The agent is a client, never a server on the WAN
- On-prem works without the agent being connected; the cloud control plane is a later phase
- Only [[Notification Service]] has outbound WAN access in v1. The agent takes over outbound sync only in the later phase, and it must keep the same rule: no inbound ports.

## Open questions

- What must sync in v1: heartbeats only, or events and config too (decide when the platform phase starts)
- Clip upload policy: always, on demand, or never by default
- Certificate issuance and rotation on an isolated site

## Links

- Upstream: [[Event Bus]] (MQTT)
- Related: [[Local Config]], [[Clip Store]], [[Security and Network]], [[Observability]]
