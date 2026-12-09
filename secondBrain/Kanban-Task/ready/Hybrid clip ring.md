---
Creation_date: 2026-12-10 00:34
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[architecture_decisions]]"
Priority: 18
---

----
## Goal

A Hybrid camera that is not marked important still yields pre-event clips, cut from a short ring of
our own segments, with the NVR as the fallback source (D5h).

## Acceptance criteria

- [ ] The retention pass honours a per-camera age in minutes for ring cameras, and never deletes a
      segment an in-flight clip cut is reading
- [ ] The clip cutter works unchanged on ring segments, proven with the existing clip tests run on
      a ring camera
- [ ] When the ring is off for a camera (NVR stream limit), the clip is fetched from the NVR by time
      and lands in the object store under the same key
- [ ] The ring's disk use is bounded and visible as a metric

## Scope

- In: retention per camera, the ring path in clip extraction, the NVR fallback call
- Out: choosing which cameras are important (an open question in [[Architecture Decisions]])

## Where the work happens

- Repo or vault path: `backend/EagleEyes.Service`
- Related notes: [[Clip Store]], [[Recorder]], [[Architecture Decisions]] D5h
- Anything outside this machine this touches (push, publish, deploy, send): no

## Plan

- [ ] Per-camera retention age
- [ ] Guard against deleting a segment under an active cut
- [ ] NVR fallback through the adapter

## Model

Sonnet.

## Session log

- 2026-12-10 00:50 · DONE · card written from the Miro board drift review; `<OWNER>` ruled that the board is the new standard on this point and set the priority low · [[Architecture Decisions]]

## Blocked by

Nothing to start. Depends on [[Recording Mode per site and camera]]; the NVR fallback depends on
[[NVR adapter over ONVIF]].

## Links

- Related: [[Retention by age and size]], [[Event clip and snapshot extraction]]
