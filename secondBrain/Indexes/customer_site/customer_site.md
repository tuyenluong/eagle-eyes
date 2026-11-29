---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:59:00
Indexes:
  - "[[home]]"
---

----

Map of content for the on-site stack: cameras on an isolated VLAN, the core engine on the edge box, and the edge agent that is the only outbound path.

The same core engine ships two ways: a single on-prem Docker Compose stack per site first, and later as edge boxes talking to a multi-tenant control plane. These notes cover the customer site only. Module details live in the matching content notes under `Contents/customer_site`.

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

- [[cctv_cameras]] — RTSP / ONVIF sources on an isolated VLAN
- [[ingest]] — decode and keep only the latest frame
- [[gpu_inference_workers]] — swappable model: YOLO or vendor SDK
- [[rules_engine]] — zone + class + time + dwell + action
- [[local_event_bus]] — MQTT / NATS
- [[connectors]] — BMS, alarms, webhooks
- [[clip_store]] — pre/post-event clips in MinIO
- [[local_config]] — scene templates and per-camera zones
- [[edge_agent]] — outbound-only mTLS, sync, OTA, heartbeat

```dataview
table Creation_date, Modification_date
from [[customer_site]]  sort Creation_date DESC
```

---
## Flash cards section
