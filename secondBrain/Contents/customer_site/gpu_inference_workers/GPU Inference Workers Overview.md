---
Creation_date: 2026-11-29 23:59
Modification_date: Monday 30th November 2026 00:46:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

## Purpose

Run object detection (and later tracking or description) on ingested frames, behind one swappable model interface.

## Responsibilities

- Accept frames from [[ingest_content]]
- Batch and schedule work across GPUs
- Return detections (class, score, box) plus a model / version id
- Swap the backing model without changing the rest of the engine

## Inputs / outputs

- In: frames from [[ingest_content]]
- Out: detection records to [[rules_engine_content]]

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

- [[Model Module Lifecycle]]: end-to-end flow, gates, roles, artifacts, versioning
- [[Intake and Requirements]]: framing and acceptance criteria
- [[Data Collection and Annotation]]: data collection, privacy, annotation, dataset versions
- [[Training and Evaluation]]: baseline ladder, training, evaluation, thresholds
- [[Deployment and Monitoring]]: shadow, pilot, rollout, drift, feedback loop
- [[Changing and Retiring a Module]]: modify, update, rollback, retire
- [[Module Card Template]]: module card template
- [[Sources and Video Notes]]: sources

## Links

- Upstream: [[ingest_content]]
- Downstream: [[rules_engine_content]]
