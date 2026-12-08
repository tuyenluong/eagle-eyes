---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[cctv_cameras]]"
---

----

## Purpose

Provide live video to the VMS PC and the AI Edge Server. Cameras are sources only; they do not run the site AI pipeline or reach the internet.

## Responsibilities

- Expose three RTSP streams per camera: main for 24/7 recording and fullscreen, sub for the Camera Wall grid, third for AI
- Fall back to the sub stream for AI when a camera has no third stream
- Stay on an isolated camera VLAN
- Accept configuration and snapshots over ONVIF and the vendor HTTP API

## Inputs / outputs

- In: power and network on the camera VLAN; config from the installer, from [[VMS Service]] (ONVIF), or from `configManager.cgi`
- Out: three RTSP streams per camera, each pulled exactly once by [[Media Server]] (MediaMTX) on the VMS PC; optional snapshots via `snapshot.cgi`; optional built-in analytics events (not the primary path)
- The AI server does not connect to cameras. It reads the third stream (or sub stream fallback) from MediaMTX over RTSP. See [[Frame Ingest]].

## Interfaces / tech choices

- RTSP / ONVIF
- ONVIF calls used by [[VMS Service]]: `GetProfiles`, `GetStreamUri`, `SetVideoEncoderConfiguration`
- Typical stream settings (per camera, set on the camera):

| Stream | Typical settings | Used for |
|---|---|---|
| main | 1080p–4MP, 15–25 fps, H.265 | 24/7 recording, fullscreen view, playback |
| sub | D1 / 720p, 10–15 fps | Camera Wall grid (many tiles) |
| third | 640–1280 px | AI inference |

- Dahua HTTP API V3.68, customer-supplied copy (2024-10-28): Digest auth only; endpoints under `/cgi-bin/`
  - Stream: `rtsp://<host>:554/cam/realmonitor?channel=1&subtype=0|1` (`0` = main, `1` = sub)
  - Snapshot: `snapshot.cgi`
  - Encode / FPS: `configManager.cgi` with `name=Encode`
  - Events: `eventManager.cgi?action=attach&codes=[All]&heartbeat=5`
  - Built-in analytics: `VideoAnalyseRule`, coordinates 0–8192; capabilities via `devVideoAnalyse.cgi?action=getcaps`
  - No MQTT, BACnet, or Modbus on the camera
- MediaMTX controls the connection to each camera. It opens one RTSP/TCP connection per stream and fans it out to [[Recorder]], [[VMS Client]] and the AI server. Each stream is therefore pulled from the camera exactly once.
- `sourceOnDemand` applies only to the sub and third streams. The main stream is recorded 24/7 and is never idle.

## Key design decisions

- Cameras never get internet access. They sit on an isolated VLAN.
- Three streams per camera: main records, sub feeds the Camera Wall, third feeds AI. Fallback to sub when no third stream exists.
- MediaMTX on the VMS PC is the only client that connects to cameras. The AI server and the client read from MediaMTX.
- Built-in camera analytics are optional extras, not a substitute for the core engine.
- Site integration (BMS, alarms, notifications) happens on the VMS PC and the AI server, not on the camera.
- Coordinates for zones and lines are stored normalised (0–1), so camera resolution changes do not move them. Dahua's 0–8192 space is converted at the edge.

## Open questions

- ONVIF profile and RTSP stability per camera model
- Whether built-in `VideoAnalyseRule` events are worth ingesting alongside the core engine
- Multi-channel devices: channel mapping and stream budgets
- Dahua subtype value for the third stream on each model (the API above only documents `0` and `1`)
- Which camera models have no third stream and rely on the sub-stream fallback

## Links

- Downstream: [[Media Server]] (MediaMTX, pulls the streams), then [[Frame Ingest]] (AI side, via MediaMTX)
- Control: [[VMS Service]] (ONVIF configuration, MediaMTX paths)
- Network rules: [[Security and Network]]
