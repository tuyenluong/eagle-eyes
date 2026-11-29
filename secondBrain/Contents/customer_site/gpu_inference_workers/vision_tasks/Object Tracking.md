---
Creation_date: 2026-11-30 01:15
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Object Tracking

## What it outputs

**Detections plus a persistent id per object across frames.** Tracking is a mode on top of a detector (or segmentation, pose, OBB model), not a separately trained model in the usual setup. It turns "a person in this frame" into "person #17 has been in the zone for 75 s".

## Labels and dataset format

- No extra labels are needed to run a tracker on top of a trained detector
- Evaluating tracking needs **video labels with ids** (the same object keeps one id across frames), which are more expensive than per-frame boxes; label short clips, not whole days
- Optional appearance re-identification (ReID) uses an embedding model; training custom ReID needs identity-labelled crops

## Metrics

- Detection metrics of the underlying detector
- Tracking quality: **ID switches** (one person gets a new id), fragmented tracks, lost tracks; standard multi-object tracking metrics such as MOTA / IDF1 / HOTA exist for formal comparisons
- For CCTV, what matters is the effect on rules: count error, dwell-time error, duplicate or missed line crossings

## Model sizes and cost

Tracking itself is cheap compared with the detector (motion model + matching). Optional ReID adds an embedding model per detection, which costs GPU time. Trackers differ: simple motion-only trackers are fastest; trackers with camera-motion compensation suit moving cameras (PTZ); appearance-based ones reduce id swaps in crowds at extra cost.

## Training notes

- Key tuning knobs (process level): confidence needed to start a new track, confidence to continue one, how many frames a lost track is kept (occlusion tolerance), and matching strictness
- Fixed cameras rarely need camera-motion compensation; PTZ cameras do
- Tracking needs a steady frame rate; dropping frames under load breaks tracks; plan FPS per stream accordingly
- Keep one tracker instance per camera stream

## CCTV and building examples

- People counting, line crossing (in / out), occupancy
- Dwell time, loitering, queue waiting time
- Unattended object: bag track stationary while the owner's track leaves
- Wrong-way movement, tailgating at access doors

## When not to use it

- Single-frame decisions (scene state, a helmet check where one frame suffices)
- Very low frame rates (e.g. 1 FPS) with fast-moving objects: ids will switch
- Tracking the same person across different cameras needs cross-camera ReID, a separate, harder and privacy-sensitive problem

## Impact on the flow

- **[[01 Intake]]**: Rules with time (dwell, count, crossing) need tracking; fix the minimum FPS per stream
- **[[02 Data and Labeling]]**: Label a few short clips with ids for tracking evaluation
- **[[03 Training and Evaluation]]**: Measure ID switches and count / dwell error on test clips, not just detector mAP
- **[[04 Deployment and Monitoring]]**: Monitor FPS stability and track fragmentation; frame drops break dwell rules
- **[[05 Change Management]]**: Tracker settings change = PATCH (re-run event test pack); detector change requires re-checking tracking

## Vendor SDK questions

- Does the SDK include tracking with ids, and does it expose track ids to us?
- Which settings (occlusion buffer, thresholds) can we tune?
- Does it do cross-camera re-identification, and how is that data handled for privacy?

## Related

- [[Choosing a Task]]
- [[Object Detection]]
- [[Model Lifecycle]]
