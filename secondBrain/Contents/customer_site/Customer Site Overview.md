---
Creation_date: 2026-11-30 00:03
Modification_date: 2026-11-30
Indexes:
  - "[[customer_site]]"
---

----

## Overview

Map of content for the on-site stack: cameras on an isolated VLAN, the core engine on the edge box, and the edge agent that is the only outbound path.

The same core engine ships two ways: a single on-prem Docker Compose stack per site first, and later as edge boxes talking to a multi-tenant control plane. These notes cover the customer site only.

```mermaid
flowchart LR
  subgraph Site["Customer site, isolated camera network"]
    CAM["CCTV cameras<br/>(RTSP / ONVIF)"] --> ING["Ingest<br/>(keeps only the latest frame)"]
    subgraph Core["Core engine on the edge box"]
      ING --> INF["GPU inference workers<br/>(swappable model: YOLO or Taiwan SDK)"]
      INF --> RULES["Rules engine<br/>(zone + class + time + dwell)"]
      RULES --> BUS["Local event bus<br/>(MQTT / NATS)"]
      BUS --> CONN["Connectors<br/>(BMS, alarms, webhooks)"]
      BUS --> CLIP["Clip store<br/>(MinIO)"]
      CFG["Local config<br/>(templates + per-camera zones)"] --> RULES
    end
    AGENT["Edge agent"]
    BUS --> AGENT
  end

  AGENT -- "outbound only, mTLS" --> CLOUD["Control plane<br/>(later phase)"]
```

## Modules

- [[CCTV Cameras]] — RTSP / ONVIF sources on an isolated VLAN
- [[Frame Ingest]] — decode and keep only the latest frame
- [[GPU Workers Overview]] — swappable model: YOLO or vendor SDK
- [[Rules Engine]] — zone + class + time + dwell + action
- [[Event Bus]] — MQTT / NATS
- [[System Connectors]] — BMS, alarms, webhooks
- [[Clip Store]] — pre/post-event clips in MinIO
- [[Local Config]] — scene templates and per-camera zones
- [[Edge Agent]] — outbound-only mTLS, sync, OTA, heartbeat
