---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:56:00
Indexes:
  - "[[customer_site]]"
---

----

## Purpose

Run object detection (and later tracking or description) on ingested frames, behind one swappable model interface.

## Responsibilities

- Accept frames from [[ingest]]
- Batch and schedule work across GPUs
- Return detections (class, score, box) plus a model / version id
- Swap the backing model without changing the rest of the engine

## Inputs / outputs

- In: frames from [[ingest]]
- Out: detection records to [[rules_engine]]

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

## Links

- Upstream: [[ingest]]
- Downstream: [[rules_engine]]


```dataview
table Creation_date, Modification_date
from [[gpu_inference_workers]]  sort Creation_date DESC
```

---
## Flash cards section
