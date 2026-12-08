---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[inProgress]]"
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
      (shown on this Mac at `55f3820` with a real ffmpeg and a real migrated database, lavfi input;
      not ticked until it is shown on Windows with a camera stream through MediaMTX)
- [ ] Restarting the service does not orphan an FFmpeg process and does not start a second one for
      the same camera
- [ ] Every segment has a row with its camera, its real start time and its duration, written when
      the segment closes, not when it opens
- [ ] A segment left half-written by a crash is detected on startup and either repaired or marked
- [ ] 8 cameras for 24 hours with the index showing no unexplained gap

## Settings that came out of the clip-cut spike

[[Spike clip cut accuracy]] is Done and these are its outputs. They are measured, not assumed.
Do not re-litigate them here; if one has to change, change it in the spike card too.

- **Keyframe interval 2 s** (`-g 30` at 15 fps, `-force_key_frames expr:gte(t,n_forced*2)`). It bounds
  the worst-case clip start error at 1.99 s, it keeps segment files exactly on length, and it costs
  only 2.5 % more storage than an 8 s interval on synthetic high-motion content. An 8 s interval
  quadrupled the error and made a 60 s target produce 64/56/64/56 s files, because the segmenter can
  only cut at a keyframe.
- **Segment length 60 s.** It had no effect on cut accuracy at all, so it is chosen for index size and
  for how much is lost in a crash. **Keep it a whole multiple of the keyframe interval.**
- **No pre-event buffer is needed.** Cutting backwards out of segments already on disk was never late
  in 44 measured cuts.

**Condition on D5, and this is the one that bites.** The recorder must **NOT** read event times out of
the `segment` muxer's `segment_list` file. Measured: that list is written on the output pts timeline,
not on seconds since the first recorded frame, with a constant two-frame bias on every segment after
the first (`[0.0, 0.1333 x9]`, identical in both measured configurations). It exits 0 and looks right.
**Stamp each segment with its own wall-clock open time and its frame count**, and index that. This is
the same requirement as the acceptance criterion about "its real start time", now with a reason and a
measurement behind it.

Two more traps from the same spike, for whoever writes the clip extraction next door: `-ss` before a
`-f concat` input with `-c copy` silently ignores the seek, and concat `inpoint`/`outpoint` are
absolute file timestamps, not offsets from the file's `start_time`. Both exit 0 and produce a playable
file with the wrong content.

## Scope

**In:** process supervision, segment naming, the index, gap detection, startup reconciliation.

**Out:** retention, which is `[[Retention by age and size]]`. Event clips, which are their own card.

## Where the work happens

`backend/EagleEyes.Service`, behind the recorder interface from `Core`

## Plan

- [ ] Supervise FFmpeg rather than fire and forget: track the child process, read its stderr, restart
      with backoff, and never leave an orphan
- [ ] Derive the segment start time from the file and from the clock, and record which one was used
- [ ] Treat a gap as data: a missing interval gets a row, so the timeline can draw it
- [ ] Soak for 24 hours before calling this done

## Model

Opus. This is the product. A silent gap here is the worst defect this system can have.

## Session log

- 2026-12-08 23:20 · DONE · Pulled from Ready by the 23:16 night tick (priority 1); no Testing card could be proven on the Mac.
- 2026-12-08 23:21 · DONE · First slice, the two pure pieces everything else leans on, in `backend/EagleEyes.Service/Recording/`. `RestartBackoff`: 1 s doubling to a 60 s cap, reset after a 2-minute healthy run, overflow-safe. `RecordingTimeline.FindGaps`: gaps of a window from wall-clock segment starts and lengths, sorted, overlap-safe, with a jitter tolerance that must stay under the 2 s keyframe interval so a lost GOP is still reported. 14 new tests; `dotnet test --solution EagleEyes.NonWindows.slnf` 191 passed, 0 failed, 0 skipped. Commit `42af3b9` on dev, not pushed. No acceptance criterion is ticked by this slice.
- 2026-12-08 23:27 · DONE · Second slice, the index schema, migration `RecorderIndexSchema` in `backend/EagleEyes.Data`. `recording_segments` gains `frame_count` (null until the segment closes) and `start_clock` (`Wall` or `File`, CHECKed), and existing rows migrate to `Wall`. New table `recording_gaps`: camera FK, `started_at`, `ended_at` with `ended_at > started_at` CHECKed, `reason` (`ProcessExited`, `CameraUnreachable`, `ServiceDown`, `Unknown`, CHECKed), optional `detail`, index on `(camera_id, started_at)`. The CHECK makes EF rebuild the segment table, which drops the column default, so a raw insert without `start_clock` is now refused; the test seeder writes `Wall` explicitly. 12 new tests, including a migrate-from-InitialPocSchema test with old-shape rows. `dotnet test --solution EagleEyes.NonWindows.slnf` 203 passed, 0 failed, 0 skipped. Commit `13114e8` on dev, not pushed. The runtime migration question is untouched. No acceptance criterion is ticked by this slice.
- 2026-12-08 23:47 · DONE · Third slice, the FFmpeg supervisor core, in `backend/EagleEyes.Service/Recording/`. `RecordingProcess.cs`: the launcher seam `IRecordingProcessLauncher` and a real launcher over `System.Diagnostics.Process` that reads stderr asynchronously, keeps the last non-empty line, and kills the whole process tree on stop. `CameraRecordingSupervisor.cs`: one loop per camera that starts the child, waits for its exit, waits `RestartBackoff.NextDelay`, restarts, and reports ONE gap per outage from the exit instant to the next start through `IRecordingGapSink` (reason `ProcessExited`, detail `exit code N: <last stderr line>`); a gap whose end is not after its start is skipped, a failed gap write is logged and the loop goes on, a requested stop kills the child with no restart and no gap. Exposes `RecorderStatus` for `IRecorder.GetStatusAsync`. 7 new tests with a fake launcher and a manual fake clock, plus one real-process test through `/bin/sh` (exit code, last stderr line, kill of a `sleep 30` child), skipped on Windows. `dotnet test --solution EagleEyes.NonWindows.slnf` 210 passed, 0 failed, 0 skipped. Commit `577a101` on dev, not pushed. No acceptance criterion is ticked yet: criterion 2 needs the database gap sink and a live FFmpeg kill.
- 2026-12-09 00:04 · DONE · Fourth slice, the database gap sink, `backend/EagleEyes.Service/Recording/DbRecordingGapSink.cs`. One short-lived context per write, in the style of `EventStore`; one `recording_gaps` row per reported outage. A span that is empty at the stored microsecond precision is refused with `ArgumentException` before the DB CHECK sees it; `detail` (the last stderr line) is capped at 1000 characters without splitting a surrogate pair; DB refusals propagate, and the supervisor already logs them and keeps recording. Not registered in DI yet. Note the name clash: `Recording.RecordingGap` (timeline) and `Data.RecordingGap` (row) both exist, the new files write `Data.RecordingGap`. 8 new tests against a migrated SQLite DB (round trip, null detail, empty and reversed spans, unknown camera FK, two gaps, truncation). `dotnet test --solution EagleEyes.NonWindows.slnf` 218 passed, 0 failed, 0 skipped, re-run by the session after the subagent. Commit `130adb4` on dev, not pushed. No acceptance criterion ticked yet.
- 2026-12-09 00:19 · DONE · Fifth slice, the FFmpeg argument line, `backend/EagleEyes.Service/Recording/FfmpegRecordingArguments.cs`, a pure builder returning an argument list (never one joined string): `-hide_banner -nostdin -loglevel error -rtsp_transport tcp -i <url> -map 0:v:0 -c copy -f segment -segment_format mpegts -segment_time 60 -reset_timestamps 1 -strftime 1 <root>/<camera>/%Y%m%dT%H%M%SZ.ts`. Input and output parts can be taken separately. Validation refuses a segment length that is not a whole, positive multiple of the 2 s keyframe interval, an empty or non-rtsp/rtsps URL, a relative output root, and a camera id that cannot be a folder name. FFmpeg expands `-strftime` in the child's LOCAL time, so the child runs with `TZ=UTC0` and names end in `Z`; `IRecordingProcessLauncher` gained an environment overload whose default refuses a non-empty environment instead of dropping it, and `CameraRecordingSupervisor` takes an optional environment. **Container MPEG-TS by default**: a `.ts` cut short by a crash is readable to its last whole packet, an mp4 without its trailer is not. The spike measured cut accuracy on mp4 only, so cut accuracy on `.ts` segments is NOT re-measured; the clip card has to check it. Video only (`-map 0:v:0`), as the spike measured. 27 new tests, one of them real FFmpeg (libx264 testsrc 15 fps `-g 30`, 2 s segments through the real launcher with the UTC environment, names checked against the UTC run window on a +07:00 host), skipped on Windows or without ffmpeg. `dotnet test --solution EagleEyes.NonWindows.slnf` 245 passed, 0 failed, 0 skipped, re-run by the session; `dotnet build EagleEyes.sln` 0 warnings, 0 errors. Commit `428832d` on dev, not pushed. Unproven: that `TZ=UTC0` is honoured by the Windows FFmpeg build; two starts in the same wall-clock second would collide on a name. No acceptance criterion ticked yet.
- 2026-12-09 00:35 · DONE · Sixth slice, the recorder seam, `backend/EagleEyes.Service/Recording/FfmpegRecorder.cs` with `RecordingOptions.cs` and `RecordingRegistration.cs`. `FfmpegRecorder : IRecorder` keeps one `CameraRecordingSupervisor` per camera in a locked map: a second `StartAsync` for the same camera launches nothing (the in-process half of criterion 3), unknown or disabled cameras are refused, `StopAsync` kills and removes, an unknown stop is a no-op, `GetStatusAsync` lists every started camera, disposal stops every child and refuses later starts. Source URL is `Recording:MediaServerRtspBaseUrl` (default `rtsp://127.0.0.1:8554/`, refused when not rtsp/rtsps or when it carries user info) plus the camera's `StreamPath`; segments go to `<OutputRoot>/<camera id>`; every child gets `TZ=UTC0`. `AddRecorder` registers options with a validator, the OS launcher, `DbRecordingGapSink` (same database as events, through the registration `AddAiEventConsumer` already makes) and `IRecorder` through `SeamCompatibility.EnsureSupported`. No hosted service: nothing records on host start. `OutputRoot` is empty in appsettings on purpose, so resolving `IRecorder` in the real host fails fast until an absolute path is set. 20 new tests with the fake launcher, plus host tests that resolve the recorder and refuse a relative root. `dotnet test --solution EagleEyes.NonWindows.slnf` 265 passed, 0 failed, 0 skipped, re-run by the session; `dotnet build EagleEyes.sln --no-incremental` 0 errors, 3 warnings, all xUnit analyzer warnings in `tests/EagleEyes.Data.Tests/ConcurrencyTests.cs`, which this slice did not touch (last changed at `1bffacc`); the earlier "0 warnings" readings were incremental builds. Commit `09a91c1` on dev, not pushed. Unproven: a real ffmpeg pulling from a real MediaMTX through the recorder; children are stopped at host disposal, not at the earlier host-stop step; a `StreamPath` needing URL escaping is passed through raw. No acceptance criterion ticked yet.
- 2026-12-09 00:48 · DONE · Seventh slice, the hosted service, `backend/EagleEyes.Service/Recording/RecordingHostedService.cs`, registered in `AddRecorder`. New option `Recording:Enabled`, default false and set to false in appsettings: while it is false the host starts, logs one warning that recording is off, and never resolves `IRecorder`, so an empty `OutputRoot` no longer stops the rest of the host. `Enabled` is read straight from configuration, because reading `IOptions<RecordingOptions>` runs the validator that refuses an empty root; with `Enabled` true the validator is unchanged and a relative root fails host start. On start it resolves the recorder (bad options fail the start), then in the background lists cameras and starts each enabled one; one failing camera is logged and the others still start. On host STOP it cancels pending starts, then stops every camera it started plus every camera `GetStatusAsync` reports, concurrently, each failure logged; container disposal stays the last safety net. 7 new tests (fake launcher), including the real host with default appsettings starting and launching nothing, and the real host recording two cameras and killing both children at host stop. `dotnet test --solution EagleEyes.NonWindows.slnf` 272 passed, 0 failed, 0 skipped, re-run by the session after the subagent; clean `dotnet build EagleEyes.sln` 0 errors, 3 known xUnit warnings in `tests/EagleEyes.Data.Tests/ConcurrencyTests.cs` (subagent reading). Commit `b9bbf3b` on dev, not pushed. Unproven: a stop token cancelled mid-stop; real ffmpeg; a failed camera list is logged and nothing records until restart, with no retry. No acceptance criterion ticked yet.
- 2026-12-09 01:04 · DONE · Eighth slice, no orphan across a service restart, `backend/EagleEyes.Service/Recording/RecordingPidFile.cs`. Each started child writes `<OutputRoot>/<camera id>/.recorder.pid` (temp file then move) holding `pid`, `started` (OS process start time, UTC ticks) and `name`; the file is deleted when the child exits or is stopped. Before the FIRST start for a camera the supervisor reads a leftover file: the process is killed (whole tree, 10 s cap, warning logged) only when pid, name and start time (1 s tolerance) all match, so a reused pid is never killed; a dead pid, a mismatch or a corrupt file is logged and the file removed, and only cancellation escapes the check. OS bits sit behind `IRecordingProcessInspector`; `IRecordingProcess` gained `int? ProcessId` (null in fakes). 13 new tests, two of them real `/bin/sh` processes (a crash leftover is dead before the next start; a live process with a mismatching start time survives), skipped on Windows. `dotnet test --solution EagleEyes.NonWindows.slnf` 285 passed, 0 failed, 0 skipped, re-run by the session after the subagent; `dotnet build EagleEyes.sln` 0 warnings, 0 errors. Commit `14d1885` on dev, not pushed. Unproven: Windows and Linux start-time and name readings; a real ffmpeg and a real kill -9 of the service; if the old process outlives the 10 s cap a second ffmpeg still starts, so the guarantee is best-effort there. Criterion 3 is NOT ticked: it needs the real restart demonstrated.
- 2026-12-09 01:17 · DONE · Ninth slice, criterion 2 shown live on this Mac, test only, `tests/EagleEyes.Service.Tests/RecordingKillGapLiveTests.cs`. A `CameraRecordingSupervisor` with the real OS launcher, the real `DbRecordingGapSink` on a migrated SQLite database and the default backoff runs a real ffmpeg 8.1.2 (`-re -f lavfi -i testsrc`, libx264, the built output arguments, 2 s segments); the test kills the child from outside by pid, then asserts a new child with a different pid, exactly one `recording_gaps` row with reason `ProcessExited`, `ended_at > started_at` and a span between 0.9 s and 10 s, and that the restarted child is dead after stop. No production code changed: the supervisor already takes file name, arguments and launcher. `dotnet test --solution EagleEyes.NonWindows.slnf` 286 passed, 0 failed, 0 skipped, re-run by the session; the new test alone passed 3 of 3 for the subagent and 2 of 2 for the session, about 4.6 s each; `dotnet build EagleEyes.sln` 0 warnings, 0 errors (subagent reading). Commit `55f3820` on dev, not pushed. Unproven: Windows; an rtsp input through MediaMTX; the exact gap span was not logged. The test returns early (counts as passed) on Windows or without ffmpeg/libx264. Criterion 2 is NOT ticked: it needs the Windows target. Still open from step 2: a start failure gets its own gap reason (needs a schema CHECK change).
- 2026-12-09 01:32 · DONE · Tenth slice, a failed start gets its own gap reason. `GapReason.StartFailed = 4` appended (existing values unchanged); the `ck_recording_gaps_reason` CHECK gains `'StartFailed'` through migration `20261208183100_GapReasonStartFailed`, whose Up drops and re-adds the CHECK and whose Down first turns `StartFailed` rows into `ProcessExited`, then restores the four-value CHECK. `CameraRecordingSupervisor` keeps the reason of the event that began an outage: a launcher exception begins it as `StartFailed` with detail `start failed: <message>`, a child exit as `ProcessExited`; a child that exits and then fails to restart stays one `ProcessExited` gap. 4 new tests (two supervisor with a fake launcher that throws N times, two data: `StartFailed` round trip, a gap row written at `RecorderIndexSchema` survives the migration and a `StartFailed` row inserts after it). `dotnet test --solution EagleEyes.NonWindows.slnf` 290 passed, 0 failed, 0 skipped, re-run by the session; `dotnet build EagleEyes.sln --no-incremental` 0 errors, the 3 known xUnit warnings in the Data test project. Commit `51b38ed` on dev, not pushed. Unproven: the migration Down path has no test; Windows. Step 2 of the next slices is complete; next is step 3, segment close detection.
- 2026-12-09 01:49 · DONE · Eleventh slice, segment close detection, the pure pieces and the index writer; not wired into the supervisor yet. `backend/EagleEyes.Service/Recording/SegmentCloseDetector.cs`: `TryParseStart` reads the UTC start from the `%Y%m%dT%H%M%SZ` name stamp and ignores a wrong extension, a missing `Z`, an invalid date or a stray prefix; `Detect(files, container, processExitedAt?)` closes every file that has a newer file for the same camera (end = next file's start), keeps the newest file open until an exit instant is given (end = exit instant), and drops a final file whose exit is not after its start. It never reads `segment_list`. `SegmentIndexWriter.cs`: `ISegmentIndexWriter.RecordClosedAsync` and `DbSegmentIndexWriter` (one short-lived context per write) insert one `recording_segments` row with `start_clock` `Wall`, `ended_at` set and size from the file, so the row exists only after close; a repeat report returns false and writes nothing (check-then-insert, no unique index on camera and path); an unknown camera is refused by the FK. `frame_count` stays null, it needs ffprobe. 14 new tests; `dotnet test --solution EagleEyes.NonWindows.slnf` 304 passed, 0 failed, 0 skipped, re-run by the session. Commit `f59810c` on dev, not pushed. Unproven: real ffmpeg files, whether the name stamp equals the first-frame time, two writers racing. No acceptance criterion ticked; next is wiring detection into the supervisor (poll the camera folder, final close on exit or stop) and registering the writer in DI, then the startup sweep for files from before a restart.
- 2026-12-09 02:02 · DONE · Twelfth slice, segment close detection wired in. `CameraRecordingSupervisor` takes an optional `ISegmentIndexWriter` and the camera output folder: while a child runs it polls the folder (5 s default, own delay seam) and reports each newly closed segment; at child exit or stop it scans once more with the exit instant so the last file is closed too. Reported paths are kept per camera so a segment is written once; a writer failure is logged, recording continues, and the segment is retried on the next scan. `FfmpegRecorder` passes the writer to each supervisor and `AddRecorder` registers `DbSegmentIndexWriter`. 3 new tests with the fake launcher and fake segment files; suite 304 to 307 passed, 0 failed, 0 skipped, re-run by the session after the subagent. Not shown: rows from a real ffmpeg run (the live test was not extended), the poll interval is not in `RecordingOptions`. Commit `cbfc6fe` on dev, not pushed.

## Next slices

1. ~~**Index schema.**~~ Done at `13114e8`. How the service applies a migration is still the open To do card [[Decide how the service meets its database schema]].
2. ~~**FFmpeg supervisor core.**~~ Done at `577a101`. Left from this step, in this order: ~~a database `IRecordingGapSink` writing `recording_gaps`~~ done at `130adb4`; ~~the FFmpeg argument line~~ done at `428832d`; ~~an `IRecorder` over the supervisors wired into DI~~ done at `09a91c1`; ~~a hosted service that starts enabled cameras and stops every child at host stop~~ done at `b9bbf3b`; ~~no orphan on service restart (a pid file per camera, checked on start)~~ done at `14d1885`; ~~a start failure gets its own reason~~ done at `51b38ed`; ~~a live test that kills a real FFmpeg child and finds the gap row (criterion 2)~~ done at `55f3820`.
3. **Segment close detection** and the row written on close, not on open: the detector and the DB writer are done at `f59810c`; left, in this order: ~~wire it into the supervisor and DI~~ done at `cbfc6fe`; a live test that finds `recording_segments` rows from a real ffmpeg; fill `frame_count` if ffprobe is present, a startup sweep for files from before a restart and for a half-written last file.
4. **The 24-hour soak** with 8 streams from `tools/Bench/stream-rig`. Runs on this Mac for the logic, but the card's last criterion is the target machine.

## Blocked by

Depends on [[MediaMTX deployment and path control]] and [[POC database and migrations]].

The verdict from [[Spike clip cut accuracy]] has ARRIVED and is written into this card above, so that
dependency is cleared.

## Links

- Related: [[POC scope]], [[Hardware Sizing]], [[Architecture Decisions]]
