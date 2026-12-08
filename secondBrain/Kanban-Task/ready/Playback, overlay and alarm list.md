---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_client_stack]]"
Priority: 6
---

----
## Goal

From an event in a list to the right frame on screen with the box drawn in the right place. This is
the thing a customer judges the product by.

## Acceptance criteria

- [ ] An alarm list from the backend, newest first, filterable by camera and class
- [ ] Clicking an event opens its clip and the box is drawn on the right frame, matched by `ts_utc`
      and `pts`, not by wall clock arithmetic
- [ ] Seeking to a timestamp on the timeline lands on the right moment, with NTP running
- [ ] Gaps in the recording are drawn as gaps on the timeline
- [ ] Normalised 0 to 1 coordinates convert correctly at every window size, including after a resize
      and on a second monitor with a different scale factor
- [ ] An event whose clip is gone says so instead of showing a black frame

## Scope

**In:** the timeline, seek, the clip player, the overlay renderer, the alarm list.

**Out:** export, bookmarks, multi-camera synchronised playback.

## Where the work happens

`client/EagleEyes.Client`

## Plan

- [ ] Overlay by frame timestamp, per D16. Anything else drifts
- [ ] Put the coordinate conversion in one tested place; it is wrong in two directions and nobody
      notices until a demo
- [ ] Prove the frame match by recording a camera pointed at a clock

## Model

Opus for the time and coordinate alignment, Sonnet for the list and the chrome.

## Session log

-

## Blocked by

Depends on [[WPF client shell]], [[gRPC API and playback endpoint]] and
[[Event clip and snapshot extraction]].

## Links

- Related: [[VMS Client stack decision]], [[POC scope]], [[Architecture Decisions]]
