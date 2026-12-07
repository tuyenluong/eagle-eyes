---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[gpu_inference_workers]]"
---

----

## Purpose

Run object detection (and later tracking or description) on frames from the VMS PC, behind one swappable model interface. The workers run on the AI Edge Server, a separate machine.

## Responsibilities

- Read frames from [[Frame Ingest]], which pulls them from MediaMTX on the VMS PC
- Batch and schedule work across GPUs
- Return detections (class, score, box, PTS) plus `module_id@version`
- Stamp every detection with `module_id@version` so the event schema can carry it
- Report the `config_version` in use in the heartbeat, after `POST /config` from [[VMS Service]]
- Swap the backing model without changing the rest of the engine

## Inputs / outputs

- In: frames from [[Frame Ingest]] (RTSP from [[Media Server]], third stream or sub stream fallback); versioned config from [[VMS Service]]
- Out: detection records to [[Rules Engine]], each with `module_id@version`. Events leave the engine on the MQTT bus with the fixed schema `event_id, camera_id, rule_id, module_id@version, class, zone_id, ts_utc, pts, confidence, bbox, clip_ref`.
- Metrics (GPU VRAM and temperature, queue depth) to [[Observability]]

## Interfaces / tech choices

- Deployment: a separate Ubuntu machine (the AI Edge Server) with NVIDIA driver and Docker Compose. It is not the same box as the VMS PC, which runs Windows.
- Input transport: RTSP from MediaMTX on the VMS PC. The workers do not pull from cameras.
- One model interface: input frame(s) → list of detections
- Open-source path: YOLO, NVIDIA DeepStream, Frigate
- Vendor path: Taiwan SDK / vendor SDK, if it can sit behind the same interface
- GPU workers, batching, model version pinned on the output (`module_id@version`)

## Key design decisions

- The workers run on their own Ubuntu + NVIDIA + Docker Compose machine. The VMS PC and the AI Edge Server are two machines, not one edge box.
- Frames come from MediaMTX over RTSP, so each camera stream is pulled once and fanned out on the VMS PC.
- Every detection carries `module_id@version`. Results can be traced to the exact model module that produced them.
- The SDK or YOLO replaces only this module (at most this plus ingest), not the rules engine or connectors
- Prefer a local, offline model. A remote model call is a different product, with different failure modes and network needs
- Open-vocabulary and vision-language models reduce retraining, but they do not remove per-camera setup (zones, calibration)

## Open questions

Confirm on the vendor SDK:

- Does the model run locally and offline, or is it a remote call?
- Can we train or load our own models?
- Does it accept RTSP, raw frames, or both?

If any answer is no, the open-source path (YOLO / DeepStream / Frigate) is the default.

## Model modules

Each business use case runs on the workers as a versioned **model module** (weights + thresholds + rule defaults + test pack + module card). Every detection carries `module_id@version`. The repeatable process for adding, changing and retiring modules:

- [[Model Lifecycle]]: end-to-end flow, gates, roles, artifacts, versioning
- [[01 Intake]]: framing and acceptance criteria
- [[02 Data and Labeling]]: data collection, privacy, annotation, dataset versions
- [[03 Training and Evaluation]]: baseline ladder, training, evaluation, thresholds
- [[04 Deployment and Monitoring]]: shadow, pilot, rollout, drift, feedback loop
- [[05 Change Management]]: modify, update, rollback, retire
- [[Choosing a Task]]: which vision task fits a use case (decision table)
  - [[Object Detection]], [[Object Tracking]], [[Image Classification]], [[Pose Estimation]]
  - [[Instance Segmentation]], [[Semantic Segmentation]], [[Oriented Bounding Boxes]], [[Depth Estimation]]
- [[Model Card Template]]: module card template
- [[Sources]]: sources

## Links

- Upstream: [[Frame Ingest]], fed by [[Media Server]] (MediaMTX on the VMS PC)
- Config source: [[VMS Service]] (`POST /config`, versioned)
- Downstream: [[Rules Engine]]
- Metrics: [[Observability]]
