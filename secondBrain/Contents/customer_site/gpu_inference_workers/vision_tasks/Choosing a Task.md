---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Choosing a Task

Every model module starts with one decision at intake: **which vision task produces the output the rule needs?** Pick the cheapest task that gives the rules engine what it needs. Most CCTV modules are object detection + tracking + rules.

## Tasks at a glance

| Task | Output per frame | Answers |
|---|---|---|
| [[Object Detection]] | Box + class + score per object | What is where, roughly? |
| [[Instance Segmentation]] | Mask (polygon) + class + score per object | Which exact pixels belong to this object? |
| [[Semantic Segmentation]] | One class id per pixel, no separate objects | Which areas are floor / road / water / smoke? |
| [[Image Classification]] | One label + score for the whole image or crop | What is this image (or this crop) about? |
| [[Pose Estimation]] | Box + keypoints (x, y, visibility) per object | How is this person's body positioned? |
| [[Oriented Bounding Boxes]] | Rotated box (4 corners / centre, size, angle) + class | Where is this elongated or rotated object, tightly? |
| [[Object Tracking]] | Detections + a persistent id per object over time | Is this the same object as before; where did it go; how long did it stay? |
| [[Depth Estimation]] | Distance per pixel (dense depth map) | How far from the camera is each surface? |

## Decision table for CCTV use cases

| CCTV / building use case | Recommended task | Labelling cost | GPU cost (relative) | Main metric | Rules-engine fit |
|---|---|---|---|---|---|
| Person / vehicle presence, intrusion into a zone | Detection + tracking | Low (boxes) | Low | Box mAP, event recall / false alarms per day | Box point (e.g. bottom centre) in zone + dwell |
| People counting, line crossing, queue length | Detection + tracking | Low | Low | Count error, ID switches | Track crosses line; count ids in zone |
| Loitering, unattended bag, dwell time | Detection + tracking | Low | Low | Event-level recall / precision | Track age in zone; bag without nearby person |
| PPE (helmet, vest) | Detection of PPE items, or detect person then classify crop | Low–medium | Low (+ small classifier) | Per-class AP, crop accuracy | Person track without helmet for N frames |
| Fall detection, person lying down, raised hands | Pose (+ tracking) | High (keypoints) | Low–medium | Pose mAP (OKS), event recall | Keypoint geometry over time |
| Precise zone edge (platform edge, machine guard) | Instance segmentation | High (polygons) | Medium | Mask mAP | Mask overlap with zone |
| Spill, smoke, water, floor / area coverage | Semantic segmentation | High (pixel masks) | Medium–high | mIoU | Area of class inside zone |
| Forklifts, pallets, vehicles seen from high or top-down cameras | Oriented bounding boxes | Medium | Medium (often higher resolution) | OBB mAP | Rotated box in zone, heading |
| Door open / closed, camera tampered, scene state (lights on, shutter down) | Image classification | Very low (folder per class) | Very low | Accuracy, per-class recall | State change event |
| Distance to an edge or between objects without calibration | Depth (experimental) | Very high for custom data | High | abs_rel, δ1 | Only as an extra signal; prefer camera calibration |

GPU cost is relative to detection at the same input size; Ultralytics' published per-task speed tables show the same ordering for a given model size (classification fastest; segmentation, OBB at higher resolution, semantic and depth slower). Always re-measure on the target edge GPU with the real stream count.

## Decision rules

1. **Start from the rule, not the model.** Write the rule (zone + class + time + dwell) first, then ask what output it needs
2. **Default to detection + tracking.** Most building-security rules only need a box and an id
3. **Escalate only when error analysis shows the box is the problem**: overlapping rotated objects → OBB; exact edges or area → instance segmentation; amorphous areas without objects → semantic segmentation; body posture → pose
4. **Use classification for whole-scene states and as a cheap second stage** on crops from a detector
5. **Combine tasks rather than over-label**: detect person → classify crop for helmet, instead of labelling every helmet as a polygon
6. **Every task change is a MAJOR version** of the module ([[05 Change Management]]): the output meaning and labels change

## Vendor SDK questions

- Which tasks does the SDK support: detection only, or also segmentation, pose, OBB, classification, tracking?
- Does it return raw task outputs (boxes, masks, keypoints, track ids) to us, or only final events?
- Can tasks be chained (detector → crop classifier) inside the SDK, or must we do it outside?

## Related

- [[01 Intake]]
- [[03 Training and Evaluation]]
- [[Model Lifecycle]]
- [[Rules Engine]]
