---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Image Classification

## What it outputs

One **label + confidence** for the whole image (or for a crop). No location, no count. The simplest and cheapest task.

## Labels and dataset format

- Folder structure: one folder per class inside train / val (/ test) folders; no box or polygon files
- Labelling effort: **very low**; sort images or crops into folders
- Typical input is small (around 224 px); crop-based resizing assumes roughly square images and can cut off important regions of very wide images, so letterboxing (resize + pad) may be needed for full CCTV frames

## Metrics

- **Top-1 accuracy** (and top-5 for many-class problems)
- For CCTV, use **per-class recall and precision** and a confusion matrix; overall accuracy hides rare classes (e.g. "tampered" is rare)

## Model sizes and cost

Every task comes in the same size ladder (nano → small → medium → large → extra-large). Bigger models are more accurate but slower and need more GPU memory. Pick the smallest model that meets the acceptance criteria on the target edge GPU with the real number of streams; a small model is a sensible first try. Classification is the cheapest task by far; small classifiers run on crops at very low cost.

## Training notes

- Keep classes balanced or weight them; rare states need deliberate collection
- Two common CCTV patterns: **whole-frame state** (scene classifier) and **second stage** on crops from a detector (person crop → helmet / no helmet)
- For crop classifiers, train on crops cut the same way the detector will cut them at runtime

## CCTV and building examples

- Door / gate / shutter open or closed; barrier up or down
- Camera health: blurred, covered, moved, IR mode, too dark
- Lights on / off, room in use, shelf full / empty (coarse)
- PPE attribute on a person crop (helmet / no helmet, vest / no vest)

## When not to use it

- When you need where or how many → [[Object Detection]]
- When several objects with different states share one frame (classify crops instead of the whole frame)
- When the state is a small part of a large scene (crop the region first, or detect)

## Impact on the flow

- **[[01 Intake]]**: Ask whether the rule is about a whole-scene state; if yes, classification may be enough
- **[[02 Data and Labeling]]**: Cheapest labels; define class boundaries clearly (half-open door?) and collect rare states
- **[[03 Training and Evaluation]]**: Confusion matrix per camera; per-class recall for rare states
- **[[04 Deployment and Monitoring]]**: Can run at a low frame rate (a state rarely changes every frame); watch class balance drift
- **[[05 Change Management]]**: Adding a state = MAJOR; crop classifier tied to a detector version must be re-validated when the detector changes

## Vendor SDK questions

- Does the SDK offer scene or attribute classification (e.g. PPE attributes on a person)?
- Can we train our own classes, and does it support running a classifier on detector crops?

## Related

- [[Choosing a Task]]
- [[Object Tracking]]
- [[Model Lifecycle]]
