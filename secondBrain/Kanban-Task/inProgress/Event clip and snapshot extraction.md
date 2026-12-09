---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[inProgress]]"
  - "[[vms_service_stack]]"
---

----
## Goal

An event produces a clip and a snapshot, cut backwards out of the 24/7 segments, written behind an
S3-shaped interface, and linked from the event row.

## Acceptance criteria

- [ ] A clip covering the configured seconds before and after the event, cut from the segments, with
      the accuracy measured in [[Spike clip cut accuracy]]
- [x] A cut spanning two segment files works (2026-12-09, live test on real H.264 MPEG-TS segments, 3 of 3)
- [ ] A snapshot at the event timestamp lands on the right frame
- [ ] `clip_ref` on the event row resolves, and a missing artefact is visible as missing
- [ ] An event whose footage has already been deleted by retention fails cleanly and says why
- [ ] The object store is used only through its interface, with the filesystem behind it for the POC

## Scope

**In:** the extraction job, the queue in front of it, the object store interface and its filesystem
implementation.

**Out:** MinIO. Swapped in once the interface has proved stable.

## Where the work happens

`backend/EagleEyes.Service`, behind the object store interface from `Core`

## Plan

- [ ] Queue the work; do not cut on the MQTT thread. A burst of events must not stall the consumer
- [ ] Reuse the exact approach the spike validated, not a second implementation of it
- [ ] Decide what happens when extraction fails: retry how often, then what. Write it down

## Model

Sonnet, on top of the Opus spike result.

## Session log

- 21:00 · card moved Ready to In progress · DONE · pulled as Priority 3. The MQTT consumer it depends on is Blocked on owner decisions, so the first slices build extraction against the segment index and an event time, and the wiring to the consumer comes last
- 21:05 · first slice · DONE · code commit 8fb7957 on dev, not pushed. Under `backend/EagleEyes.Service/Clips/`: `FilesystemObjectStore` (IObjectStore over a root folder; empty, rooted and `..` keys refused; temp file then move; null for a missing key), `ClipPlanner` (pure: event time plus pre and post seconds onto the segment rows of one camera, or NoFootage, PartialFootage, FileMissing with a reason; open rows ignored; a gap up to 1 s counts as continuous), `FfmpegClipCutter` (`-c copy` into mp4; one file with `-ss` before `-i`; several files with the concat demuxer, absolute `inpoint`/`outpoint` from each file ffprobe start_time, never `-ss` before a concat input; plus a JPEG snapshot with `-ss` after the input). 21 new tests; full Mac suite 402 to 423 passed, 0 failed, 0 skipped, re-run by the session. Live test, 3 of 3 with identical numbers: 3 segments of 3 s, 10 fps, keyframe every 1 s; inside one file, requested 4.3 to 5.7 s, stored start 4.0 s, duration 1.700 s; spanning two files, requested 1.5 to 4.5 s, stored start 1.0 s, duration 3.500 s, more than 15 frames from each file. ffmpeg 8.1.2
- 21:05 · finding · DONE · on MPEG-TS, the recorder container, the container seek does NOT snap back to a keyframe the way the spike saw on mp4: `-ss 0.5` with copy kept only the frames from the next keyframe, and a concat `inpoint` between keyframes started exactly at the request. So the cutter reads the keyframe at or before the in point with ffprobe and cuts from that time; the stored start is then exact and never late, and a clip runs up to one keyframe interval longer than requested. This deviates from plan item 2 on purpose and is the reason
- Open: the snapshot check reads only the JPEG magic bytes, not the frame (criterion 3); no queue, retry policy or job yet; no `clip_ref` wiring; mp4 segment files and audio not tested; no cap on window length

## Blocked by

Depends on [[MQTT consumer and AI adapter]], [[Recorder and segment index]] and
[[Spike clip cut accuracy]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
