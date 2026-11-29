---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

## Purpose

Run object detection (and later tracking or description) on ingested frames, behind one swappable model interface.

## Responsibilities

- Accept frames from [[Frame Ingest]]
- Batch and schedule work across GPUs
- Return detections (class, score, box) plus a model / version id
- Swap the backing model without changing the rest of the engine

## Inputs / outputs

- In: frames from [[Frame Ingest]]
- Out: detection records to [[Rules Engine]]

## Interfaces / tech choices

- One model interface: input frame(s) → list of detections
- Open-source path: YOLO, NVIDIA DeepStream, Frigate
- Vendor path: Taiwan SDK / vendor SDK, if it can sit behind the same interface
- GPU workers, batching, model version pinned on the output

## Key design decisions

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

- Upstream: [[Frame Ingest]]
- Downstream: [[Rules Engine]]
