---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Depth Estimation

## What it outputs

A **distance value (in metres) for every pixel** from a single normal camera (monocular depth). It estimates 3D layout without a depth sensor.

## Labels and dataset format

- Training needs ground-truth depth (from depth sensors or lidar), which normal CCTV cannot provide; custom labelling is **very high** effort, so pretrained models are used as-is
- Accuracy depends heavily on how similar the scene is to the training data

## Metrics

- **δ1**: share of pixels within 25 % of the true depth
- **abs_rel** (mean relative error) and **RMSE** in metres
- Published results often use scale alignment against ground truth; raw metric accuracy on a new camera is usually worse

## Model sizes and cost

Every task comes in the same size ladder (nano → small → medium → large → extra-large). Bigger models are more accurate but slower and need more GPU memory. Pick the smallest model that meets the acceptance criteria on the target edge GPU with the real number of streams; a small model is a sensible first try. Dense output at higher resolution makes depth one of the slower tasks per frame.

## Training notes

- Treat as experimental for CCTV; validate against measured distances on site
- For fixed cameras, a one-time **camera calibration** (known distances on the floor) is usually more accurate and far cheaper than running depth on every frame

## CCTV and building examples

- Approximate distance between a person and a machine or edge where calibration is impossible
- Rough 3D layout for setting up zones on a new camera (offline, once)

## When not to use it

- Distance or speed rules on fixed cameras where calibration is possible
- Safety-critical distance decisions (use certified sensors)
- High-FPS, many-stream workloads

## Impact on the flow

- **[[01 Intake]]**: Ask first whether calibration solves the need
- **[[02 Data and Labeling]]**: Usually no custom labels; collect a few measured distances for validation
- **[[03 Training and Evaluation]]**: Validate against on-site measurements, per camera
- **[[04 Deployment and Monitoring]]**: Run offline or at very low FPS
- **[[05 Change Management]]**: Camera move = re-validate

## Vendor SDK questions

- Does the SDK provide any distance estimation, and is it calibration-based or learned?

## Related

- [[Choosing a Task]]
- [[Object Tracking]]
- [[Model Lifecycle]]
