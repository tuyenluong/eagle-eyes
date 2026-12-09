---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[inProgress]]"
  - "[[vms_service_stack]]"
---

----
## Goal

The POC does not fill its own disk and stop. Oldest footage goes first, by age and by volume
occupancy, and the index never points at a file that is gone.

## Acceptance criteria

- [ ] Deletes by age and by volume high-water mark, whichever hits first
- [ ] The index row goes when the file goes; a playback request for deleted footage gets a clean
      "not available", not an exception
- [ ] A clip or snapshot referenced by an event is not deleted by segment retention
- [ ] Proven by filling a small test volume and watching it stabilise instead of stopping
- [ ] What was deleted and why is in the log

## Scope

**In:** the retention job, the policy, the deletion order, protection of event artefacts.

**Out:** per-camera and per-rule retention policies. One policy for the POC.

## Where the work happens

`backend/EagleEyes.Service`

## Plan

- [x] Policy as options, not constants, so the 72-hour run can be tuned without a rebuild
- [x] Delete file then row, or row then file, and write down which, because a crash between the two
      has to leave a recoverable state
- [ ] Test on a deliberately small volume. This is the only honest test

## Model

Sonnet.

## Session log

- 2026-12-09 20:00 · DONE · Pulled from Ready by the 20:00 night tick (Priority 2); no Testing card could be proven on the Mac and the recorder card has only owner decisions and the soak left.
- 2026-12-09 20:03 · DONE · First slice, the policy and a pure planner, no file or database I/O yet, in `backend/EagleEyes.Service/Retention/`. `RetentionOptions` (section `Retention`: `Enabled` false, `MaxAgeHours` 168, `HighWaterPercent` 90, `LowWaterPercent` 80, `IntervalSeconds` 60) with a validator (age at least 1 h, 0 < low < high <= 99, interval at least 5 s) and `AddRetentionOptions`, which binds and validates only. `RetentionPlanner.Plan(candidates, now, volume, options, segmentRoot)`: every segment that ended before now minus the max age goes with reason `Age`; then, if used space is still above the high-water mark, the oldest go first (start time, then id) with reason `Volume` until used is at or below the low-water mark; the result says whether that target was reached. The newest row of each camera is never planned, and a path that is not under the segment root (separator-aware prefix, so `/a/bc` is not under `/a/b`) is never planned, so a clip or snapshot file cannot be deleted by segment retention. 22 new tests; `dotnet test --solution EagleEyes.NonWindows.slnf` 363 to 385 passed, 0 failed, 0 skipped, re-run by the session; `dotnet build EagleEyes.sln` 0 warnings, 0 errors (subagent reading). The subagent saw `RecordingPidFileTests.A_real_process_left_by_a_crashed_run_is_killed_before_the_next_start` fail once and pass on rerun, untouched. Commit `0d16f79` on dev, not pushed. Unproven: a path with `..` is not normalised before the root check; the prefix check is case-sensitive, which is too strict on Windows; nothing deletes anything yet. No acceptance criterion ticked.
- 2026-12-09 20:18 · DONE · Second slice, the deletion job, in `backend/EagleEyes.Service/Retention/RetentionPass.cs`. Seams `IVolumeInfo` (real `DriveVolumeInfo` over `DriveInfo`) and `IRetentionSegmentStore` (real `DbRetentionSegmentStore`, short-lived context per call, closed rows only). `RetentionPass.RunOnceAsync(now, ct)` first removes rows under `Recording:OutputRoot` whose file is gone (reason `Missing`), then runs the planner and deletes the FILE first, then the row; an already-missing file counts as deleted; an IOException or UnauthorizedAccessException is logged, the row kept, the pass continues; one log line per deletion with camera, file name and reason; returns counts by reason, failures, and whether the target was reached. `RetentionHostedService` does nothing unless `Retention:Enabled`, runs a pass every `IntervalSeconds`, survives a failing pass. `AddRetention` registers it all and `Program.cs` calls it after the recorder; off by default. 7 new unit tests (real temp folder, fake volume, in-memory row store); `dotnet test --solution EagleEyes.NonWindows.slnf` 385 to 392 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings, 0 errors (subagent reading). Commit `907692a` on dev, not pushed. Unproven: the real row store and volume reader have no test against Postgres or a real disk; the failed-delete test is Unix-only; the heal step only touches rows under the output root. Criteria 1 and 5 are now coded but not ticked until the small-volume proof.

## Next slices

1. ~~Policy as options and a pure planner.~~ Done at `0d16f79`.
2. ~~The job.~~ Done at `907692a`. Was: a hosted service on `IntervalSeconds` that reads the volume of `Recording:OutputRoot`, loads `recording_segments` rows, runs the planner, and deletes. Order to write down and test: delete the FILE first, then the row; a crash between the two leaves a row whose file is gone, and the next pass removes every row whose file is missing, so the index heals itself. Row first would leave an orphan file that the recorder startup sweep would index again. Log one line per deletion with camera, file, reason.
3. Playback of a deleted range returns a clean "not available" (shared with [[gRPC API and playback endpoint]]).
4. The small-volume proof: a size-capped disk image on this Mac filled by a real recorder until it stabilises.

## Blocked by

Depends on [[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Hardware Sizing]]
