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
- [x] A snapshot at the event timestamp lands on the right frame (2026-12-09, live test on real H.264 MPEG-TS segments, cutter level: given the offset inside a segment, the snapshot matches the decoded frame and not a neighbour; event time to offset is the planner, covered by unit tests; off-grid times not tested)
- [x] `clip_ref` on the event row resolves, and a missing artefact is visible as missing (2026-12-09, ClipArtefactResolver answers NotSet, Present or Missing for the clip and the snapshot through IObjectStore; real-store test deletes the clip file and gets Missing with its key)
- [ ] An event whose footage has already been deleted by retention fails cleanly and says why
- [x] The object store is used only through its interface, with the filesystem behind it for the POC (2026-12-09, the worker takes IObjectStore; FilesystemObjectStore is registered only in AddClipExtraction)

## Scope

**In:** the extraction job, the queue in front of it, the object store interface and its filesystem
implementation.

**Out:** MinIO. Swapped in once the interface has proved stable.

## Where the work happens

`backend/EagleEyes.Service`, behind the object store interface from `Core`

## Plan

- [x] Queue the work; do not cut on the MQTT thread. A burst of events must not stall the consumer (bounded channel, TryEnqueue never waits, a full queue drops and logs a Warning with the event id)
- [ ] Reuse the exact approach the spike validated, not a second implementation of it
- [x] Decide what happens when extraction fails: retry how often, then what. Write it down. Rule: NoFootage, PartialFootage and FileMissing are permanent, never retried, one Warning with the event id and reason, clip reference stays empty. An ffmpeg, temp-file or object-store exception retries up to Clips:MaxAttempts (default 3) with Clips:RetryDelaySeconds (default 5) between, then one Error and the clip reference stays empty (seam S6). PartialFootage is permanent because the planner returns no files for it; cutting what exists would need a planner change

## Model

Sonnet, on top of the Opus spike result.

## Session log

- 21:00 · card moved Ready to In progress · DONE · pulled as Priority 3. The MQTT consumer it depends on is Blocked on owner decisions, so the first slices build extraction against the segment index and an event time, and the wiring to the consumer comes last
- 21:05 · first slice · DONE · code commit 8fb7957 on dev, not pushed. Under `backend/EagleEyes.Service/Clips/`: `FilesystemObjectStore` (IObjectStore over a root folder; empty, rooted and `..` keys refused; temp file then move; null for a missing key), `ClipPlanner` (pure: event time plus pre and post seconds onto the segment rows of one camera, or NoFootage, PartialFootage, FileMissing with a reason; open rows ignored; a gap up to 1 s counts as continuous), `FfmpegClipCutter` (`-c copy` into mp4; one file with `-ss` before `-i`; several files with the concat demuxer, absolute `inpoint`/`outpoint` from each file ffprobe start_time, never `-ss` before a concat input; plus a JPEG snapshot with `-ss` after the input). 21 new tests; full Mac suite 402 to 423 passed, 0 failed, 0 skipped, re-run by the session. Live test, 3 of 3 with identical numbers: 3 segments of 3 s, 10 fps, keyframe every 1 s; inside one file, requested 4.3 to 5.7 s, stored start 4.0 s, duration 1.700 s; spanning two files, requested 1.5 to 4.5 s, stored start 1.0 s, duration 3.500 s, more than 15 frames from each file. ffmpeg 8.1.2
- 21:05 · finding · DONE · on MPEG-TS, the recorder container, the container seek does NOT snap back to a keyframe the way the spike saw on mp4: `-ss 0.5` with copy kept only the frames from the next keyframe, and a concat `inpoint` between keyframes started exactly at the request. So the cutter reads the keyframe at or before the in point with ffprobe and cuts from that time; the stored start is then exact and never late, and a clip runs up to one keyframe interval longer than requested. This deviates from plan item 2 on purpose and is the reason
- 21:20 · second slice · DONE · code commit 9b73a8f on dev, not pushed. New in `backend/EagleEyes.Service/Clips/`: `ClipExtractionOptions` (Clips:Enabled default false, PreSeconds 5, PostSeconds 10, QueueCapacity 100, MaxAttempts 3, RetryDelaySeconds 5, StoreRoot), `ClipRetryPolicy` (pure), `ClipExtractionQueue` (bounded, non-blocking enqueue), `ClipExtractionWorker` (plan, cut clip and snapshot to temp files, store snapshot then clip under `<cameraId>/<eventRowId>/clip.mp4` and `snapshot.jpg`, then set the clip reference with a conditional update that never overwrites a value already set). Wired in Program.cs, off by default. 14 new tests (11 with fakes, one live with real ffmpeg and real SQLite: an event 4.5 s into three 3 s segments, two-file cut, clip reference resolved to an object of 50445 bytes, snapshot starts with FF D8 FF). Full Mac suite 423 to 437 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings (subagent reading)
- 21:33 · third slice · DONE · code commit aa15d58 on dev, not pushed. New `ClipArtefactResolver` (NotSet, Present with size, Missing with key, for the clip and for `snapshot.jpg` in the same folder; only through IObjectStore; registered in AddClipExtraction). Live test `SnapshotFrameLiveTests`: segments from a lavfi source where every frame has a different brightness (3 s, 10 fps, keyframe every 1 s, MPEG-TS), reference frames decoded without `-ss`, snapshot decoded to the same gray format, mean absolute difference (0 to 255): first segment frame 15 event 0.47, previous 42.78, next 42.93; second segment frame 17 event 0.42, previous 87.09, next 87.07; second segment frame 5 event 0.46, previous 69.78, next 42.99. The cutter needed no change. 8 new tests; full Mac suite 437 to 445 passed, 0 failed, 0 skipped, build 0 warnings 0 errors, both re-run by the session. ffmpeg 8.1.2. Criteria 3 and 4 ticked, 4 of 6 done
- Open after 21:33: criterion 1 (accuracy against the spike numbers for the configured pre and post window, end to end from an event time), criterion 5 after a real retention pass rather than a fake segment store, off-grid event times for the snapshot, the resolver test on a worker-produced object, the live test returns early instead of skipping when libx264 or geq is missing, nothing calls TryEnqueue yet (MQTT consumer card Blocked), hosted loop untested
- Open after 21:20: nothing calls TryEnqueue yet (the MQTT consumer card is Blocked), the hosted loop and Program.cs with Clips:Enabled=true are untested, a failing object store is covered only by a throwing fake, criterion 5 is shown only with a fake segment store not after a real retention pass, and a missing artefact behind a set clip reference is not yet reported as missing (criterion 4)
- Open: the snapshot check reads only the JPEG magic bytes, not the frame (criterion 3); no queue, retry policy or job yet; no `clip_ref` wiring; mp4 segment files and audio not tested; no cap on window length

## Blocked by

Depends on [[MQTT consumer and AI adapter]], [[Recorder and segment index]] and
[[Spike clip cut accuracy]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
