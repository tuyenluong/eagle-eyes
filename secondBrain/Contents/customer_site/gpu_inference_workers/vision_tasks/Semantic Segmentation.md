---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Semantic Segmentation

## What it outputs

A **class id for every pixel** (a dense class map). It does not separate objects: three people standing together are one "person" area. Good for amorphous regions without countable objects.

## Labels and dataset format

- One single-channel mask image per frame; each pixel value is a class id; a reserved value marks "ignore" pixels excluded from training. Polygon labels can be converted to masks
- Labelling effort: **very high**; every pixel of every class in the frame (or marked ignore)
- Model-assisted labelling (promptable segmentation proposing regions) is almost required for cost

## Metrics

- **mIoU** (mean intersection over union per class): overlap between predicted and true area
- Per-class IoU; small, rare classes (spill) are hidden by large ones (floor, wall)
- For CCTV, area-based event metrics (e.g. spill area > X inside zone detected within N seconds)

## Model sizes and cost

Every task comes in the same size ladder (nano → small → medium → large → extra-large). Bigger models are more accurate but slower and need more GPU memory. Pick the smallest model that meets the acceptance criteria on the target edge GPU with the real number of streams; a small model is a sensible first try. Dense per-pixel output, often at higher resolution, makes it one of the more expensive tasks.

## Training notes

- Pretrained models are usually trained on street scenes or general indoor / outdoor scenes; check classes before relying on them
- Run at a low frame rate where possible: areas like floor coverage change slowly

## CCTV and building examples

- Liquid spill or water on floors, flooding
- Smoke or haze regions
- Floor / walkway / road areas for automatic zone suggestions
- Crowd density as area coverage, landscape or roof areas

## When not to use it

- When you need to count or track individual objects → [[Instance Segmentation]] or [[Object Detection]]
- When a box is enough for the rule
- When the target is small and rare in the frame (very hard to learn)

## Impact on the flow

- **[[01 Intake]]**: Express the rule as class area inside a zone; check that the target is visible at substream resolution
- **[[02 Data and Labeling]]**: Pixel guide with ignore rules; budget heavily for labelling and QA
- **[[03 Training and Evaluation]]**: Per-class IoU per camera and lighting; area-based event metrics
- **[[04 Deployment and Monitoring]]**: Run at reduced FPS; monitor area distribution drift (lighting, reflections)
- **[[05 Change Management]]**: Class list change = MAJOR; relabel all masks

## Vendor SDK questions

- Does the SDK support pixel-level segmentation (spill, smoke), or only detection-based alerts?
- At what resolution and FPS on our GPU?

## Related

- [[Choosing a Task]]
- [[Object Tracking]]
- [[Model Lifecycle]]
