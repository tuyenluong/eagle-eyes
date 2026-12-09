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

- 2026-12-10 01:16, night tick 01:10: second slice, platform-neutral, in
  `client/EagleEyes.Client.Core/Playback/`. `AlarmList` and `AlarmEntry`: newest first by `ts_utc`
  compared as instants, ties broken by the server cursor descending (a `ulong`, compared as a number,
  not as text; the subagent's first version used text and put 9 above 10, fixed by the session with a
  test), a cursor already held is ignored so a reconnect replay does not double an entry, optional cap
  drops the oldest, filter by camera set and class set where empty means all. `SegmentPicker.Pick`
  over `RecordedSegment` (id, range, anchor): a segment covers Start <= ts < End, so the end instant
  belongs to the next one as on the server; overlapping segments, the latest start wins (our choice,
  not confirmed against the server); a gap or no segment returns NoFootage, never throws.
  `ClipOpenResult`: Available(segment, seek offset), ClipGone, NoFootage, UnknownCamera, and a map from
  the playback endpoint's 404 reasons `file-missing`, `no-footage`, `unknown-camera`. 20 new test
  cases; NonWindows suite 694 passed, 0 failed, 0 skipped with the gRPC slice of the same tick; build
  0 errors, 3 warnings all in Data.Tests ConcurrencyTests. Commit `48f2371` on dev, not pushed. No
  acceptance criterion ticked: nothing is wired into WPF or fed by the real event stream. Not done:
  UniformToFill. `AlarmList` is not thread-safe; the UI must call it on one thread.
  Next on the Mac: UniformToFill only. The rest waits for [[WPF client shell]] on Windows, the
  clock-camera proof and the second-monitor scale.

## Blocked by

Depends on [[WPF client shell]], [[gRPC API and playback endpoint]] and
[[Event clip and snapshot extraction]].

## Links

- Related: [[VMS Client stack decision]], [[POC scope]], [[Architecture Decisions]]
