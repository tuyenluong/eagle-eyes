---
Creation_date: 2026-11-30 00:03
Modification_date: Monday 30th November 2026 00:46:00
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

- [[cctv_cameras_content]] — RTSP / ONVIF sources on an isolated VLAN
- [[ingest_content]] — decode and keep only the latest frame
- [[GPU Inference Workers Overview]] — swappable model: YOLO or vendor SDK
- [[rules_engine_content]] — zone + class + time + dwell + action
- [[local_event_bus_content]] — MQTT / NATS
- [[connectors_content]] — BMS, alarms, webhooks
- [[clip_store_content]] — pre/post-event clips in MinIO
- [[local_config_content]] — scene templates and per-camera zones
- [[edge_agent_content]] — outbound-only mTLS, sync, OTA, heartbeat
