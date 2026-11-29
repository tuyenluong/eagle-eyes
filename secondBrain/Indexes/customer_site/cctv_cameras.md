---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:56:00
Indexes:
  - "[[customer_site]]"
---

----

## Purpose

Provide live video to the edge box. Cameras are sources only; they do not run the site AI pipeline or reach the internet.

## Responsibilities

- Expose a main stream for recording and a substream for AI
- Stay on an isolated camera VLAN
- Accept configuration and snapshots over the vendor HTTP API

## Inputs / outputs

- In: power and network on the camera VLAN; config from the installer or `configManager.cgi`
- Out: RTSP (and ONVIF) streams to [[ingest]]; optional snapshots via `snapshot.cgi`; optional built-in analytics events (not the primary path)

## Interfaces / tech choices

- RTSP / ONVIF
- Dahua HTTP API V3.68 for the customer (2024-10-28): Digest auth only; endpoints under `/cgi-bin/`
  - Stream: `rtsp://<host>:554/cam/realmonitor?channel=1&subtype=0|1` (`0` = main, `1` = sub)
  - Snapshot: `snapshot.cgi`
  - Encode / FPS: `configManager.cgi` with `name=Encode`
  - Events: `eventManager.cgi?action=attach&codes=[All]&heartbeat=5`
  - Built-in analytics: `VideoAnalyseRule`, coordinates 0–8192; capabilities via `devVideoAnalyse.cgi?action=getcaps`
  - No MQTT, BACnet, or Modbus on the camera

## Key design decisions

- Cameras never get internet access
- AI uses the substream; recording uses the main stream
- Built-in camera analytics are optional extras, not a substitute for the core engine
- Site integration (BMS, alarms, webhooks) happens on the edge box, not on the camera

## Open questions

- ONVIF profile and RTSP stability per camera model
- Whether built-in `VideoAnalyseRule` events are worth ingesting alongside the core engine
- Multi-channel devices: channel mapping and stream budgets

## Links

- Downstream: [[ingest]]


```dataview
table Creation_date, Modification_date
from [[cctv_cameras]]  sort Creation_date DESC
```

---
## Flash cards section
