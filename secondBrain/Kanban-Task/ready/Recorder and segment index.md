---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
---

----
## Goal

Continuous recording that survives the things that actually happen: a camera dropping, FFmpeg dying,
the service restarting, the disk filling. Plus an index that makes a gap visible instead of silent.

## Acceptance criteria

- [ ] One FFmpeg process per camera, `-c copy`, segments of a fixed length on a dedicated volume
- [ ] Killing an FFmpeg process is noticed and restarted with a backoff, and the gap is written to
      the index as a gap
- [ ] Restarting the service does not orphan an FFmpeg process and does not start a second one for
      the same camera
- [ ] Every segment has a row with its camera, its real start time and its duration, written when
      the segment closes, not when it opens
- [ ] A segment left half-written by a crash is detected on startup and either repaired or marked
- [ ] 8 cameras for 24 hours with the index showing no unexplained gap

## Scope

**In:** process supervision, segment naming, the index, gap detection, startup reconciliation.

**Out:** retention, which is `[[Retention by age and size]]`. Event clips, which are their own card.

## Where the work happens

`src/EagleEyes.Service`, behind the recorder interface from `Core`

## Plan

- [ ] Supervise FFmpeg rather than fire and forget: track the child process, read its stderr, restart
      with backoff, and never leave an orphan
- [ ] Derive the segment start time from the file and from the clock, and record which one was used
- [ ] Treat a gap as data: a missing interval gets a row, so the timeline can draw it
- [ ] Soak for 24 hours before calling this done

## Model

Opus. This is the product. A silent gap here is the worst defect this system can have.

## Session log

-

## Blocked by

Depends on [[MediaMTX deployment and path control]], [[POC database and migrations]] and the verdict
from [[Spike clip cut accuracy]], which sets the segment length and keyframe interval.

## Links

- Related: [[POC scope]], [[Hardware Sizing]], [[Architecture Decisions]]
