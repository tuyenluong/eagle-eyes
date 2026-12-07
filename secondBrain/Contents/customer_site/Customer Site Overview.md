---
Creation_date: 2026-11-30 00:03
Modification_date: 2026-12-07
Indexes:
  - "[[customer_site]]"
---

----

## Overview

Map of content for the on-site stack: cameras on an isolated VLAN, a Windows VMS PC that records
and serves video, and a separate Linux AI edge server that detects, applies rules and publishes
events onto a local MQTT bus.

The site runs on **two machines**, not one. The VMS PC (Windows) runs MediaMTX, the VMS Service and
the VMS Client together; closing the UI does not stop recording. The AI edge server (Ubuntu, NVIDIA
driver, Docker Compose) receives video over RTSP from MediaMTX and never connects to a camera
directly.

The decisions behind this shape, and what they replaced, are recorded in
[[Architecture Decisions]]. The multi-tenant control plane and the [[Edge Agent]] that reaches it
are a later phase and out of v1 scope.

```mermaid
flowchart LR
  CAM["CCTV cameras<br/>(RTSP / ONVIF, isolated VLAN)"]

  subgraph VMSPC["VMS PC — Windows"]
    MTX["Media server<br/>(MediaMTX, RTSP fan-out)"]
    REC["Recorder<br/>(FFmpeg -c copy)"]
    DISK["Recording volume<br/>(surveillance HDD / RAID)"]
    SVC["VMS Service<br/>(.NET Worker)"]
    DB["VMS database<br/>(SQLite + EF Core)"]
    OBJ["Object store<br/>(MinIO / S3)"]
    UI["VMS Client (WPF)<br/>wall + playback"]
  end

  subgraph AIBOX["AI edge server — Ubuntu"]
    INF["GPU inference workers<br/>(YOLO or vendor SDK)"]
    RULES["Rules engine<br/>(zone + class + time + dwell)"]
    BUS["Event bus<br/>(MQTT, TLS)"]
    NOTI["Notification service"]
    CONN["Connectors<br/>(BMS, alarms, webhooks)"]
  end

  CAM -->|main / sub / third| MTX
  MTX --> REC --> DISK
  MTX -->|main + sub| UI
  MTX -->|third, or sub| INF
  INF --> RULES --> BUS
  BUS --> SVC
  BUS --> NOTI
  BUS --> CONN
  SVC --> DB
  SVC -->|"POST /config (versioned)"| RULES
  SVC -->|clip + snapshot| OBJ
  SVC -->|"gRPC + HTTP range"| UI
  NOTI --> OUT["Zalo OA · FCM · SMTP"]
```

## Modules

### Video path

- [[CCTV Cameras]] — RTSP / ONVIF sources on an isolated VLAN, three streams per camera
- [[Media Server]] — MediaMTX on the VMS PC, pulls each stream once and fans it out
- [[Recorder]] — FFmpeg `-c copy`, fMP4/MP4 segments, 24/7 from the main stream
- [[Clip Store]] — the recording volume, and MinIO for event snapshots and clips
- [[Frame Ingest]] — decode for AI from MediaMTX, latest frame only, per-camera FPS budget

### VMS

- [[VMS Service]] — .NET Worker: ONVIF, discovery, MediaMTX control, database, clip cutting, gRPC
- [[VMS Client]] — one WPF app with two screens: live wall and playback with alarms
- [[Local Config]] — scene templates and per-camera geometry, owned by the VMS database

### AI and events

- [[GPU Workers Overview]] — swappable model behind one interface: YOLO or vendor SDK
- [[Rules Engine]] — zone + class + time + dwell + action
- [[Event Bus]] — MQTT, at-least-once, idempotent on `event_id`
- [[Notification Service]] — Zalo OA, FCM and SMTP delivery
- [[System Connectors]] — BMS, alarms, webhooks

### Cross-cutting

- [[Architecture Decisions]] — the decisions this design rests on, and what they replaced
- [[Security and Network]] — VLAN isolation, MQTT TLS, access control, WAN boundary, privacy
- [[Observability]] — what the system measures about itself
- [[Edge Agent]] — outbound-only mTLS to a control plane; later phase, not in v1
