---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[testing]]"
  - "[[vms_service_stack]]"
---

----
## Goal

The POC does not fill its own disk and stop. Oldest footage goes first, by age and by volume
occupancy, and the index never points at a file that is gone.

## Acceptance criteria

- [x] Deletes by age and by volume high-water mark, whichever hits first (age: unit tests; volume: real 64 MB volume, `cac43fb`)
- [x] The index row goes when the file goes; a playback request for deleted footage gets a clean
      "not available", not an exception (`2193f3f`; real pass and real endpoint on one SQLite file, Mac only)
- [x] A clip or snapshot referenced by an event is not deleted by segment retention (`6f860f4`; real files on disk, fake row store)
- [x] Proven by filling a small test volume and watching it stabilise instead of stopping (`cac43fb`; segments are copies of one real ffmpeg clip, not a running recorder)
- [x] What was deleted and why is in the log (`6f860f4`; captured logger, one Information entry per deletion)

## Scope

**In:** the retention job, the policy, the deletion order, protection of event artefacts.

**Out:** per-camera and per-rule retention policies. One policy for the POC.

## Where the work happens

`backend/EagleEyes.Service`

## Plan

- [x] Policy as options, not constants, so the 72-hour run can be tuned without a rebuild
- [x] Delete file then row, or row then file, and write down which, because a crash between the two
      has to leave a recoverable state
- [x] Test on a deliberately small volume. This is the only honest test

## Model

Sonnet.

## Session log

- 2026-12-09 20:00 · DONE · Pulled from Ready by the 20:00 night tick (Priority 2); no Testing card could be proven on the Mac and the recorder card has only owner decisions and the soak left.
- 2026-12-09 20:03 · DONE · First slice, the policy and a pure planner, no file or database I/O yet, in `backend/EagleEyes.Service/Retention/`. `RetentionOptions` (section `Retention`: `Enabled` false, `MaxAgeHours` 168, `HighWaterPercent` 90, `LowWaterPercent` 80, `IntervalSeconds` 60) with a validator (age at least 1 h, 0 < low < high <= 99, interval at least 5 s) and `AddRetentionOptions`, which binds and validates only. `RetentionPlanner.Plan(candidates, now, volume, options, segmentRoot)`: every segment that ended before now minus the max age goes with reason `Age`; then, if used space is still above the high-water mark, the oldest go first (start time, then id) with reason `Volume` until used is at or below the low-water mark; the result says whether that target was reached. The newest row of each camera is never planned, and a path that is not under the segment root (separator-aware prefix, so `/a/bc` is not under `/a/b`) is never planned, so a clip or snapshot file cannot be deleted by segment retention. 22 new tests; `dotnet test --solution EagleEyes.NonWindows.slnf` 363 to 385 passed, 0 failed, 0 skipped, re-run by the session; `dotnet build EagleEyes.sln` 0 warnings, 0 errors (subagent reading). The subagent saw `RecordingPidFileTests.A_real_process_left_by_a_crashed_run_is_killed_before_the_next_start` fail once and pass on rerun, untouched. Commit `0d16f79` on dev, not pushed. Unproven: a path with `..` is not normalised before the root check; the prefix check is case-sensitive, which is too strict on Windows; nothing deletes anything yet. No acceptance criterion ticked.
- 2026-12-09 20:18 · DONE · Second slice, the deletion job, in `backend/EagleEyes.Service/Retention/RetentionPass.cs`. Seams `IVolumeInfo` (real `DriveVolumeInfo` over `DriveInfo`) and `IRetentionSegmentStore` (real `DbRetentionSegmentStore`, short-lived context per call, closed rows only). `RetentionPass.RunOnceAsync(now, ct)` first removes rows under `Recording:OutputRoot` whose file is gone (reason `Missing`), then runs the planner and deletes the FILE first, then the row; an already-missing file counts as deleted; an IOException or UnauthorizedAccessException is logged, the row kept, the pass continues; one log line per deletion with camera, file name and reason; returns counts by reason, failures, and whether the target was reached. `RetentionHostedService` does nothing unless `Retention:Enabled`, runs a pass every `IntervalSeconds`, survives a failing pass. `AddRetention` registers it all and `Program.cs` calls it after the recorder; off by default. 7 new unit tests (real temp folder, fake volume, in-memory row store); `dotnet test --solution EagleEyes.NonWindows.slnf` 385 to 392 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings, 0 errors (subagent reading). Commit `907692a` on dev, not pushed. Unproven: the real row store and volume reader have no test against Postgres or a real disk; the failed-delete test is Unix-only; the heal step only touches rows under the output root. Criteria 1 and 5 are now coded but not ticked until the small-volume proof.
- 2026-12-09 20:35 · DONE · Third slice, the small-volume proof, test only, in `tests/EagleEyes.Service.Tests/Retention/`. Correction to the 20:18 line: the service database is SQLite, not Postgres. `DbRetentionSegmentStoreTests` runs the real row store on a migrated SQLite file: lists closed rows only, deletes a row, a second delete of the same row is fine, the open row is untouched. `RetentionSmallVolumeLiveTests` (macOS only, skips without hdiutil or ffmpeg) creates and attaches a 64 MB HFS+ disk image, detaches it with `-force` in `finally`, and writes two cameras x 90 ticks of a 1.2 MB real H.264 MPEG-TS clip (made once by ffmpeg, testsrc2 at 8 Mbit/s, then copied under new names), about 107 MB onto 64 MB, indexed through the real `DbSegmentIndexWriter`; the real `RetentionPass`, `DbRetentionSegmentStore` and `DriveVolumeInfo` run after every tick with high water 50 and low water 30. Trajectory: used rises 4.2 to 48.8 % over 25 ticks with no deletion, then 50.6 to 29.3 at tick 26, then a 12-tick cycle 29.3 up to 51.5 and back to 29.3, five cycles, end at 36.7; peak before a pass 51.5, peak after a pass 49.7; 143 segments deleted; no disk-full error, no delete failure, every row has its file and every file its row, newest segment per camera kept. 3 of 3 passes for the subagent; `hdiutil info` shows no stray volume. Suite 392 to 394 passed, 0 failed, 0 skipped, re-run by the session; build 0 errors, 3 warnings (subagent reading). Commit `cac43fb` on dev, not pushed. Criteria 1 and 4 ticked. Unproven: a live recorder writing onto the capped volume; criterion 3 only at planner level; criterion 5 has no test asserting the log line. Next: the playback "not available" answer (shared with [[gRPC API and playback endpoint]]).
- 2026-12-09 20:48 · DONE · Fourth slice, criteria 3 and 5. `RetentionPlanner.IsUnder` now normalises the path and the root with `Path.GetFullPath`, so a `segments/../clips/x.mp4` row is not under the root; it compares case-insensitively on Windows, ordinal elsewhere, keeps the separator-aware prefix check, and a path that GetFullPath rejects is not under the root. `RetentionPass` lost its own weaker copy of the check and calls the planner's, so a stray row outside the root whose file is gone is no longer healed away. New `RetentionEvidenceTests`: a temp folder with `segments/`, sibling `clips/` and `snapshots/`, real files, stray rows for the clip, the snapshot and a `..` path, volume at 99 % and every segment past the max age; the clip and snapshot files and their rows survive, the older segments go, the newest per camera stays. A list-collecting logger shows one Information entry per deletion for Age, Volume and Missing, each with camera id, file name and reason, and a failed delete gives one Warning and no deleted entry (Unix only). 7 new test methods, 8 runs; `dotnet test --solution EagleEyes.NonWindows.slnf` 394 to 402 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings, 0 errors (subagent reading). Commit `6f860f4` on dev, not pushed. Criteria 3 and 5 ticked. Unproven: the Windows case-insensitive branch; the evidence tests use a fake row store. Left: criterion 2 only, the playback "not available" answer, which needs the playback endpoint of [[gRPC API and playback endpoint]] (Ready, Priority 4); there is no playback code in the service yet.
- 2026-12-09 22:17 · TESTING · Fifth slice, criterion 2, test only: `tests/EagleEyes.Service.Tests/Retention/PlaybackAfterRetentionTests.cs`, 4 tests. One real SQLite database and real segment files (random bytes; the endpoint serves bytes) shared by the real `RetentionPass` with `DbRetentionSegmentStore` (fake volume) and the real `GET /playback/{cameraId}?at=` hosted in-process. Age: 3 old segments served before the pass, deleted by age with 0 failures, files and rows gone, each now 404 `{"status":"not-available","reason":"no-footage"}`, the 2 kept still served byte-identical. Volume: 9500 of 10000 used, 2 oldest deleted by volume, target reached, same 404 for them, the 3 newer served. File removed before its row (crash between file and row): 404 `file-missing`, the pass heals 1 row and deletes nothing else, then 404 `no-footage`, neighbours served. Every deleted midpoint of 5 gives 404, never 500. No production change needed. `dotnet test --solution EagleEyes.NonWindows.slnf` 461 to 465 passed, 0 failed, 0 skipped, re-run by the session; build 0 errors, 3 older warnings outside this card (subagent reading). Commit `2193f3f` on dev, not pushed. All five criteria ticked on the Mac; moved In progress to Testing, all three parts. Missing machine: Windows (the case-insensitive path check and the endpoint have never run there); a live recorder writing onto a capped volume belongs to [[The 72 hour run]].

## Next slices

1. ~~Policy as options and a pure planner.~~ Done at `0d16f79`.
2. ~~The job.~~ Done at `907692a`. Was: a hosted service on `IntervalSeconds` that reads the volume of `Recording:OutputRoot`, loads `recording_segments` rows, runs the planner, and deletes. Order to write down and test: delete the FILE first, then the row; a crash between the two leaves a row whose file is gone, and the next pass removes every row whose file is missing, so the index heals itself. Row first would leave an orphan file that the recorder startup sweep would index again. Log one line per deletion with camera, file, reason.
3. ~~Playback of a deleted range returns a clean "not available"~~ Done at `2193f3f`. (shared with [[gRPC API and playback endpoint]]). The only criterion left. No playback code exists yet, so it lands with that card; until then this card has no code slice of its own.
4. ~~The small-volume proof.~~ Done at `cac43fb`, with copied segment files; a run with a live recorder writing onto the capped volume is still worth doing in the 72-hour run.

## Blocked by

Depends on [[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Hardware Sizing]]
