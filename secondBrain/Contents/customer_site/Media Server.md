---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[media_server]]"
---

----

## Purpose

Be the single fan-out point for camera video. MediaMTX pulls each camera stream once and serves it to every local and remote consumer. Cameras never see more than one connection per stream.

## Responsibilities

- Pull each camera stream exactly once, over RTSP/TCP.
- Fan the stream out to the [[Recorder]], the [[VMS Client]] and the AI edge server ([[Frame Ingest]]).
- Publish one path per stream: main, sub and third for each camera.
- Accept path changes from [[VMS Service]] through the MediaMTX REST API: add a path, remove a path, set `sourceOnDemand`.
- Report path and reader status to VMS Service for health checks.

## Inputs / outputs

- In: RTSP streams from [[CCTV Cameras]] on the isolated camera VLAN.
- Control in: REST calls from [[VMS Service]] (add and remove paths, `sourceOnDemand`).
- Out: RTSP over TCP to the recorder (main), the VMS Client (sub, main) and the AI edge server (third, or sub when no third exists).

## Interfaces / tech choices

- MediaMTX, running locally on the VMS PC (D3)
- RTSP over TCP on the camera side and the consumer side
- REST API, bound to localhost only, controlled by VMS Service
- No inbound route from the internet (D14)

## Key design decisions

- One connection per camera stream, regardless of consumer count. Cheap cameras drop streams when clients open their own sessions.
- `sourceOnDemand` only helps the sub and third streams. Those can be closed when nobody reads them.
- The main stream is never idle. It is recorded 24/7, so its source stays open. `sourceOnDemand` must be off for main.
- The AI server reads from MediaMTX, not from cameras (D1, D3).
- Without this fan-out layer, the recorder, the wall and the AI would each open a separate connection to the camera. That multiplies load on cheap hardware.

## Open questions

- Maximum sustained RTSP sessions per camera model before drops, measured on the chosen cameras.
- Whether a MediaMTX restart drops the recorder's FFmpeg input, and how [[Recorder]] reconnects when that happens.
- Port and bind address policy for the REST API and the RTSP listener on the VMS PC firewall.
- Whether the AI edge server needs a separate RTSP credential from the VMS Client.

## Links

- Upstream: [[CCTV Cameras]]
- Downstream: [[Recorder]], [[VMS Client]], [[Frame Ingest]]
- Control: [[VMS Service]]
- Related: [[Security and Network]], [[Observability]], [[System Connectors]]
