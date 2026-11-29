---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Pose Estimation

## What it outputs

For each person (or object): a **box + a set of keypoints** (x, y, optional visibility flag), each with a confidence. For people, the keypoints are body joints (shoulders, hips, knees, ankles…), giving the body posture.

## Labels and dataset format

- One row per object: class id + box (centre, size) + each keypoint's x, y (and optionally visibility), normalised to 0–1
- Labelling effort: **high**; every keypoint on every person, with occlusion marked; a fixed skeleton definition (number and order of keypoints) must be agreed first
- Pretrained human keypoint datasets exist; custom skeletons (e.g. for a machine or vehicle) need full custom labelling

## Metrics

- **Pose mAP** based on **OKS** (object keypoint similarity: how close predicted keypoints are to true ones, scaled by object size and per-keypoint tolerance)
- Box metrics as for detection
- For CCTV, event-level recall of the posture event (fall, lying, climbing) matters more than keypoint precision

## Model sizes and cost

Every task comes in the same size ladder (nano → small → medium → large → extra-large). Bigger models are more accurate but slower and need more GPU memory. Pick the smallest model that meets the acceptance criteria on the target edge GPU with the real number of streams; a small model is a sensible first try. Cost is close to detection at the same size; posture logic over time adds CPU work.

## Training notes

- Start from pretrained human pose weights; fine-tune only if camera angles are unusual (very high, fisheye, top-down)
- High-mounted and top-down cameras distort posture; collect footage from the real mounting angles
- Rare events (falls) need staged or replayed data and careful test sets

## CCTV and building examples

- Fall detection, person lying on the floor (care homes, stairs, warehouses)
- Climbing fences / barriers, hands raised, crouching behind objects
- Ergonomics or unsafe posture near machines
- Better person geometry for zones: foot keypoints give a more accurate floor position than the box bottom

## When not to use it

- When presence or counting is enough → [[Object Detection]]
- When people are tiny in the frame (keypoints become unreliable)
- When the camera is top-down or fisheye and no matching training data exists

## Impact on the flow

- **[[01 Intake]]**: Define the posture event as keypoint geometry + duration; confirm people are large enough in frame
- **[[02 Data and Labeling]]**: Agree skeleton and occlusion rules; plan for staged rare events and privacy
- **[[03 Training and Evaluation]]**: Pose mAP (OKS) per camera angle; event-level recall on staged and real events
- **[[04 Deployment and Monitoring]]**: Combine with tracking and temporal smoothing to avoid one-frame false alarms
- **[[05 Change Management]]**: Skeleton change = MAJOR and needs relabelling of all splits

## Vendor SDK questions

- Does the SDK provide human pose or fall detection out of the box, and from which camera angles?
- Does it return keypoints, or only a "fall" event?

## Related

- [[Choosing a Task]]
- [[Object Tracking]]
- [[Model Lifecycle]]
