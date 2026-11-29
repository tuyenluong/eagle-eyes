---
Creation_date: 2026-11-30 01:05
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Instance Segmentation

## What it is

A vision task that outputs, for every object, a **class + confidence + pixel mask** (the object's outline), not just a bounding box. Each object of the same class gets its own mask, so two people standing close together are two separate masks.

| Task | Output | Question it answers |
|---|---|---|
| Classification | One label per image | "Is there a helmet in this frame?" |
| Object detection | Box + class per object | "Where are the people, roughly?" |
| Semantic segmentation | Class per pixel, no separate objects | "Which pixels are floor / road / water?" |
| **Instance segmentation** | Mask + class per object | "Exactly which pixels belong to this bag / this person?" |
| Panoptic segmentation | Semantic + instance together | "Every pixel labelled, with objects separated" |

## How it works (concept)

- Most modern models are a detector with an extra **mask head**: they find the object (box + class), then predict which pixels inside it belong to the object
- Some designs predict a few shared mask "prototypes" per image and combine them per object, which keeps it fast enough for real time
- Output is a polygon or bitmap per object; downstream logic can compute area, overlap with a zone, shape, length, or even approximate volume when the camera is calibrated
- Quality is measured with **mask AP** (overlap measured on pixels instead of boxes), alongside box AP

## When to use it on fixed CCTV

Use it when the business rule depends on **shape, exact area or exact overlap**, and a box would give wrong answers:

- **Zone intrusion with precise edges**: is the person's body actually over the platform edge / inside the restricted area, or only the box corner? Masks reduce false alarms on diagonal or irregular zones
- **Area and occupancy**: how much of a floor, shelf, dock or parking bay is covered; spill / puddle / smoke area; queue area rather than queue count
- **Objects with long or irregular shapes**: forklifts with forks, ladders, hoses, cables, open doors, vehicles at an angle, where boxes overlap heavily
- **Crowded or overlapping objects**: separating touching objects better than overlapping boxes
- **Measurement**: size or volume estimates, after camera calibration
- **Privacy**: masks of people can drive precise blurring in stored clips

Stay with detection when a box is enough for the rule (counting, presence, dwell in a large zone, helmet yes / no). Detection is cheaper to label, train and run.

## Pros and cons

| Pros | Cons |
|---|---|
| Precise geometry: area, overlap, shape, contact points | Labelling is much slower: a polygon per object instead of a box |
| Fewer false alarms where boxes include background | Heavier model and post-processing; fewer streams per GPU at the same FPS |
| Better separation of touching objects | Mask quality drops on small, distant, blurred or night-time objects, common on CCTV substreams |
| Masks can feed measurement and privacy blurring | More storage and bandwidth if masks are stored with events |
| | Annotation guide needs extra rules (occlusion, holes, boundaries), and agreement between annotators is harder |

## Labels, metrics and cost (Ultralytics reference)

- **Label format**: one row per object: class id + polygon points (x, y) normalised to 0–1, at least 3 points; every object needs a polygon. Existing COCO-style polygon datasets can be converted
- **Metrics**: box mAP and **mask mAP** (mAP50 and mAP50-95 computed on mask overlap). Mask mAP is typically several points below box mAP for the same model
- **Cost**: same size ladder as detection; at the same size and input, segmentation runs slower than detection and has more parameters, so fewer streams per GPU
- Pretrained segmentation models cover general classes only; prompt-based (open-vocabulary) segmentation can cover new classes without retraining as a baseline

## How it fits our process

### [[01 Intake]]

- Add one question at framing: **"Does the rule need a box, or the exact shape / area?"** Write the reason in the model card. Default to detection
- If segmentation is chosen, write acceptance criteria in terms of the rule (e.g. "intrusion alarm only when the foot or body mask crosses the line"), and set the speed budget with the heavier model in mind

### [[02 Data and Labeling]]

- Annotation guide adds mask rules: outline follows the visible object tightly, occluding objects are excluded, minimum object size for a mask, how to treat holes and transparent parts
- **Model-assisted labelling** is almost required for cost: a promptable segmentation model proposes a mask from a click or a box, or the previous model version pre-labels; a human always reviews and corrects
- Boxes can be converted into masks with a promptable model to upgrade an existing detection dataset, but every converted mask must be reviewed
- Label QA compares masks by overlap between annotators, not just class agreement
- The process stays the same: same cameras and lighting as production, splits by camera and time

### [[03 Training and Evaluation]]

- Baseline ladder: try detection + rules first; only move to segmentation if box geometry causes misses or false alarms in the error analysis
- Start from a pretrained segmentation model and fine-tune; pick the smallest that meets the speed budget
- Evaluate **mask AP and box AP**, per camera and per condition, and the event-level metric with the mask-based rule
- Check mask quality on the hardest slices: far objects, night / IR, motion blur

### [[04 Deployment and Monitoring]]

- Measure throughput on the target edge GPU with masks on; segmentation reduces streams per box
- Run masks only where needed: e.g. detect first, segment only on objects inside the rule's zone, or only on cameras whose module needs it
- Monitor mask-specific drift: mask area distribution for a class, confidence distribution, and operator feedback on edge cases

### [[05 Change Management]]

- Switching a module from detection to segmentation changes its output meaning: classify it as a **MAJOR** change, update the guide, relabel (or convert and review) all splits, and re-validate downstream rules
- Changing only the mask-based rule (e.g. overlap ratio needed to alarm) is a config / PATCH change

## Vendor SDK questions

- Does the SDK offer instance segmentation, or only detection and classification?
- If yes, does it return the masks or polygons to us, or only final events?
- What is the speed with segmentation on our target GPU and stream count?
- Can we fine-tune its segmentation models on our own mask labels, and which label format does it accept?
- Does it include a model-assisted mask labelling tool?

## Related

- [[Choosing a Task]]
- [[Semantic Segmentation]]
- [[Model Lifecycle]]
- [[GPU Workers Overview]]
- [[Rules Engine]]
- [[Sources]]
