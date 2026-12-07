---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[ingest]]"
---

----

## Purpose

Pull frames from MediaMTX on the VMS PC and feed inference with the latest picture only, not a backlog of stale video. The AI side never connects to cameras directly.

## Responsibilities

- Connect and reconnect to the RTSP paths published by [[Media Server]] (MediaMTX) on the VMS PC
- Read the third stream per camera for AI, or the sub stream when the camera has no third stream
- Decode the stream used for AI
- Drop frames older than the latest one (latest-frame-only)
- Enforce a per-camera FPS budget so one busy camera cannot starve the GPU
- Tag each frame with its PTS and capture time so detections can be placed on the correct moment (NTP-synced clocks)
- Surface stream health: disconnects, decode errors, actual FPS vs budget

## Inputs / outputs

- In: RTSP from MediaMTX on the VMS PC (one path per camera, third or sub stream). Camera paths and FPS budgets come from the VMS database via [[VMS Service]] and its config push.
- Out: current frames (or frame pointers) with PTS to [[GPU Workers Overview]]
- Health out: stream and FPS metrics to [[Observability]]

## Interfaces / tech choices

- RTSP client over TCP, pulling from MediaMTX (not from cameras)
- Decoder: FFmpeg / GStreamer
- Per-camera queue of size 1, or a ring that always overwrites
- Reconnect with backoff
- Per-camera FPS budget set in the camera config (see below)

## Key design decisions

- Keep only the latest frame. Latency matters more than completeness for live rules.
- Do not buffer a long inference backlog. Event clips are not cut from ingest. VMS Service cuts pre-event and post-event footage backwards out of the 24/7 recorded segments when an event arrives.
- Per-camera FPS budget is first-class config, not an afterthought. Budgets are set per camera, not as one global number:
  - 5 fps for presence / intrusion in a zone (detection only)
  - 12–15 fps for counting, line crossing, dwell and tailgating (anything that needs tracking)
  - Below about 10 fps, ByteTrack loses track IDs on fast-moving people and vehicles, and counts go wrong. The generic "2–5 FPS per camera is enough" guidance does not apply to tracking rules.
- Reads from MediaMTX mean each camera stream is pulled once, regardless of how many consumers use it.

## Open questions

- Hardware decode vs software decode on the AI Edge Server
- Whether the vendor SDK can ingest RTSP itself or only raw frames
- Concurrent camera count per AI Edge Server at the 5 fps and 12–15 fps budgets (needs measurement on the target GPU)

## Links

- Upstream: [[Media Server]] (MediaMTX on the VMS PC), which reads from [[CCTV Cameras]]
- Downstream: [[GPU Workers Overview]]
- Control and config: [[VMS Service]], [[Local Config]]
- Metrics: [[Observability]]
- Related: [[Clip Store]] (clips are cut from the recording volume, not from this path)
