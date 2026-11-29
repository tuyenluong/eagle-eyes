---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Oriented Bounding Boxes

## What it outputs

For each object: a **rotated box** (four corners, or centre + width + height + angle) + class + score. It hugs elongated or rotated objects much more tightly than an axis-aligned box. A box and its 180° rotation are the same, so the angle gives orientation but not direction (front vs back).

## Labels and dataset format

- One row per object: class id + four corner points, normalised to 0–1
- Labelling effort: **medium**; more than a box (rotation must be set) but much less than a polygon
- Public pretrained OBB models are mostly trained on aerial imagery; check the licence of the source dataset for commercial use

## Metrics

- **OBB mAP** (mAP50 and mAP50-95 with rotated-box overlap)
- Per-class AP, plus event-level results

## Model sizes and cost

Every task comes in the same size ladder (nano → small → medium → large → extra-large). Bigger models are more accurate but slower and need more GPU memory. Pick the smallest model that meets the acceptance criteria on the target edge GPU with the real number of streams; a small model is a sensible first try. OBB models are usually run at higher input resolution (around 1024 px) for small top-down objects, which makes them noticeably slower than detection at 640 px.

## Training notes

- Pretrained OBB weights see the world from above (satellite / drone); CCTV angles differ, so expect to fine-tune on own footage
- Useful mainly for high or top-down mounted cameras
- When tracking rotated boxes, angles can wrap; downstream code must handle the 180° ambiguity

## CCTV and building examples

- Forklifts, pallets, trolleys and vehicles seen from high warehouse or car-park cameras
- Parked cars in angled bays, trucks at loading docks
- Long objects on the floor: ladders, pipes, boards (blocking an exit)

## When not to use it

- Eye-level cameras where objects are mostly upright → [[Object Detection]]
- When exact shape is needed → [[Instance Segmentation]]
- When direction of travel matters (OBB has no front / back); use tracking for heading

## Impact on the flow

- **[[01 Intake]]**: Consider only for high / top-down cameras with rotated, packed objects
- **[[02 Data and Labeling]]**: Rotation rule in the guide (which edge is width); medium labelling cost
- **[[03 Training and Evaluation]]**: Compare against plain detection on the same data; adopt only if errors drop
- **[[04 Deployment and Monitoring]]**: Higher resolution = fewer streams per GPU; measure
- **[[05 Change Management]]**: Switching detection → OBB = MAJOR; relabel boxes as rotated boxes

## Vendor SDK questions

- Does the SDK support rotated boxes, and was it trained for top-down CCTV or only aerial imagery?

## Related

- [[Choosing a Task]]
- [[Object Tracking]]
- [[Model Lifecycle]]
