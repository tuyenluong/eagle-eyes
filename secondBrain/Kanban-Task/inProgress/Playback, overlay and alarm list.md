---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-10
Indexes:
  - "[[inProgress]]"
  - "[[vms_client_stack]]"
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
- [x] Put the coordinate conversion in one tested place; it is wrong in two directions and nobody
      notices until a demo
- [ ] Prove the frame match by recording a camera pointed at a clock

## Model

Opus for the time and coordinate alignment, Sonnet for the list and the chrome.

## Session log

- 2026-12-10 00:44, night tick 00:30: first slice, platform-neutral only, because the WPF shell,
  the gRPC playback endpoint and clip extraction are not finished. Added to
  `client/EagleEyes.Client.Core/Playback/`: `OverlayGeometry` (normalised 0 to 1 box to control
  rect and back, Uniform letterbox and pillarbox, Fill, DPI scale, clamping, a point in the bars
  returns null, degenerate sizes return null), `FrameMatcher` (exact pts, else nearest within half
  a frame interval, else no draw; median frame gap when no interval is given), `SeekMapper`
  (ts_utc to seek position from a recording anchor, never the local clock) and `TimelineCoverage`
  (merge unsorted or overlapping segments, gaps inside a window with a jitter tolerance). 82 new
  test cases; NonWindows suite 587 to 669 passed, 0 failed, 0 skipped; build 0 errors, 3 warnings
  all in Data.Tests ConcurrencyTests, none from this slice. Commit `e81b02e` on dev, not pushed.
  Notes: the contract pts is a protobuf Duration from stream start, so it cannot wrap; the decoder
  must hand over unwrapped PTS. Client.Core does not reference Contracts (would pull in gRPC), so
  `NormalizedBox` mirrors `BoundingBox`. No acceptance criterion ticked: nothing is wired into WPF
  and nothing ran against real video.
  Next on the Mac: the alarm list model (newest first, filter by camera and class), picking the
  segment and anchor for a ts_utc across several segments, the "clip is gone" state, and
  UniformToFill. The clock-camera proof and the second-monitor scale need Windows.

## Blocked by

Depends on [[WPF client shell]], [[gRPC API and playback endpoint]] and
[[Event clip and snapshot extraction]].

## Links

- Related: [[VMS Client stack decision]], [[POC scope]], [[Architecture Decisions]]
