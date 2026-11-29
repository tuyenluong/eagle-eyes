---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Object Detection

## What it outputs

For each object: an axis-aligned **bounding box + class + confidence score**. It tells you what is where, but not the exact shape. This is the default task for CCTV and the base that tracking, pose and crop classification build on.

## Labels and dataset format

- One label row per object: class id + box centre x, y + width, height, normalised to 0–1; one label file per image; an image with no objects needs no label file (it acts as a background / negative example)
- Labelling effort: **low**; a box per object, every instance in the frame, tight around the visible object
- Background images with no target objects help reduce false positives
- Datasets in other common formats (e.g. COCO JSON) can be converted

## Metrics

- **Precision** (how many alerts are real), **recall** (how many real objects are found), **F1**
- **IoU**: overlap between predicted and true box
- **mAP50** (lenient, IoU ≥ 0.5) and **mAP50-95** (averaged over stricter overlaps). If mAP50 is fine but mAP50-95 is much lower, objects are found but boxes are loose
- Per-class AP: a decent overall mAP can hide a weak class
- Low precision → too many false detections (raise threshold, add hard negatives); low recall → missed objects (more / better data)
- For CCTV, also measure event-level results after the rules engine (see [[03 Training and Evaluation]])

## Model sizes and cost

Every task comes in the same size ladder (nano → small → medium → large → extra-large). Bigger models are more accurate but slower and need more GPU memory. Pick the smallest model that meets the acceptance criteria on the target edge GPU with the real number of streams; a small model is a sensible first try. Detection is the cheapest per-object task at a given input size; standard input is 640 px.

## Training notes

- Start from weights pretrained on a general dataset (COCO has person, car, truck, backpack, handbag, suitcase…); many CCTV classes already exist there, so try the pretrained model before training (baseline ladder)
- Fine-tune on footage from the actual cameras; keep the input resolution close to what the workers see
- Small, distant objects (a bag at the far end of a lobby) may need higher input resolution or tiling

## CCTV and building examples

- Intrusion into restricted areas, perimeter, after-hours presence
- People and vehicle counting, line crossing, occupancy (with [[Object Tracking]])
- Unattended objects, loitering (with tracking + dwell rules)
- PPE items (helmet, vest) as their own classes
- Parking bay occupancy, loading-dock vehicles

## When not to use it

- When the rule depends on exact shape, area or overlap at an irregular edge → [[Instance Segmentation]]
- When objects are long, rotated and packed together, seen from above → [[Oriented Bounding Boxes]]
- When there is no countable object (smoke, water, floor area) → [[Semantic Segmentation]]
- When only a whole-scene state matters (door open / closed) → [[Image Classification]]
- When body posture matters (fall, lying, hands up) → [[Pose Estimation]]

## Impact on the flow

- **[[01 Intake]]**: Default task; express the rule as box position (e.g. feet point) + zone + time
- **[[02 Data and Labeling]]**: Box guide: tight box, label every instance, minimum size, occlusion rule; add background frames
- **[[03 Training and Evaluation]]**: Try pretrained classes first; evaluate per class, per camera, then event-level
- **[[04 Deployment and Monitoring]]**: Cheapest to run; monitor alert rate and confidence distribution per camera
- **[[05 Change Management]]**: New class = MAJOR; more data = MINOR; threshold / zone = PATCH

## Vendor SDK questions

- Which classes are detected out of the box, and can we add our own classes by fine-tuning?
- Does it return boxes with confidence scores, or only events?
- What input resolution and speed per stream on our GPU?

## Related

- [[Choosing a Task]]
- [[Object Tracking]]
- [[Model Lifecycle]]
