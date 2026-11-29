---
Creation_date: 2026-11-29 23:59
Modification_date: Monday 30th November 2026 00:46:00
Indexes:
  - "[[ingest]]"
---

----

## Purpose

Pull frames from cameras and feed inference with the latest picture only, not a backlog of stale video.

## Responsibilities

- Connect and reconnect to each camera RTSP / ONVIF URL
- Decode the substream used for AI
- Drop frames older than the latest one (latest-frame-only)
- Enforce a per-camera FPS budget so one busy camera cannot starve the GPU
- Surface stream health: disconnects, decode errors, actual FPS vs budget

## Inputs / outputs

- In: RTSP / ONVIF from [[cctv_cameras_content]]
- Out: current frames (or frame pointers) to [[GPU Inference Workers Overview]]

## Interfaces / tech choices

- RTSP client and decoder (FFmpeg / GStreamer, or vendor SDK decode)
- Per-camera queue of size 1, or a ring that always overwrites
- Reconnect with backoff

## Key design decisions

- Keep only the latest frame — latency matters more than completeness for live rules
- Do not buffer a long inference backlog; event clips are cut later from a short rolling buffer in [[clip_store_content]]
- Per-camera FPS budget is first-class config, not an afterthought

## Open questions

- How long a rolling buffer is kept for pre-event clips (owned with [[clip_store_content]])
- Hardware decode vs software decode on the edge box
- Whether a vendor SDK can ingest RTSP itself or only raw frames

## Links

- Upstream: [[cctv_cameras_content]]
- Downstream: [[GPU Inference Workers Overview]]
- Related: [[clip_store_content]], [[local_config_content]]
