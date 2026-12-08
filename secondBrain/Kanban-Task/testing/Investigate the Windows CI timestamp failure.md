---
Creation_date: 2026-12-08
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
---

----

## Goal

The Windows CI job passes `EventConsumerTests.A_valid_payload_from_the_publisher_stores_with_every_field_mapped`, because the timestamp the test compares and the timestamp the database stores use the same precision.

## Acceptance criteria

- [x] The failing assertion, the expected value, and the actual value from the Windows log are written here
- [x] The store code confirms why the last digit changed, or the note says what is still missing
- [ ] A change on `dev` makes this test pass in the Windows CI job

## Scope

- In: the `TsUtc` assertion in `tests/EagleEyes.Service.Tests/EventConsumerTests.cs` and the code that writes and reads that value
- Out: the MediaMTX skips, the xUnit warnings, any other test, and rewriting git history

## Where the work happens

- Repo or vault path: code repo, `tests/EagleEyes.Service.Tests/EventConsumerTests.cs`. The card stays in the vault.
- Related notes: [[POC repo layout and CI]]
- Anything outside this machine this touches (push, publish, deploy, send): a later push of `dev`, then the Windows CI job

## Where

`tests/EagleEyes.Service.Tests/EventConsumerTests.cs` line 316, `Assert.Equal(aiEvent.TsUtc.ToDateTimeOffset(), row.TsUtc)`.

## Why

On commit `a89b2fe`, Windows run 48012235953 stored `2026-12-08T07:38:29.6023550+00:00` and the test expected `2026-12-08T07:38:29.6023557+00:00`. The same test passed on macOS. The build had already succeeded.

## Reason

The stored value lost the last 100-nanosecond digit. That matches a timestamp kept to microseconds. The store code has not been re-read for this card, so the column type is still to be confirmed before anyone edits the test.

## Plan

- [ ] Read how `TsUtc` is written and read
- [ ] Make the stored value and the assertion use the same precision
- [ ] Push `dev` and read the Windows job for this test name

## Model

Sonnet. The failing comparison is one assertion, and the log already names it.

## Session log

- 2026-12-08 15:01 · DONE · Opened in Ready at priority 1 from the Windows CI failure on `a89b2fe`. The code repo was not changed. · run 48012235953
- 2026-12-08 19:32 · CHECK · Read the write path before handing it over. The defect is wider than the test: the schema stores an instant as fixed-width UTC text to MICROSECONDS on purpose (D16, format `yyyy-MM-ddTHH:mm:ss.ffffffZ`), while `EventRowMapper` put the wire value into the row at .NET tick precision, 100 ns. On macOS the clock happens to give whole microseconds so nothing shows; on Windows the seventh digit is real and the row loses it. The same gap made `EventRowMapper.Differences` report a false "frame time" disagreement on a replayed `event_id`, because it compared a stored row against a never-saved one. A data-path defect the test merely exposed, not a wrong assertion. · EagleEyesDbContext.cs, EventRowMapper.cs
- 2026-12-08 19:42 · CHECK · The first agent stopped mid-edit and nothing was running on the machine. `ToStoredPrecision` and `NormaliseInstants` were written but never called: both `SaveChanges` overrides carried a `// off` placeholder, and `EventRowMapper` had only gained a `using`. Suite at that point: 170 tests, 165 passed, 5 failed, and all five failures were this card's own new tests. · `dotnet test EagleEyes.NonWindows.slnf`, git diff
- 2026-12-08 19:49 · DONE · A second agent (Sonnet) finished the wiring: both `SaveChanges` overrides call `NormaliseInstants()` before the base call, and `EventRowMapper` maps both `TsUtc` and `ReceivedAt` through `EagleEyesDbContext.ToStoredPrecision`. `ReceivedAt` was not in the brief; the test asserted it and the test was right. No test file was edited to make a test pass. Verified by the session owner: `dotnet test EagleEyes.NonWindows.slnf` 170 passed, 0 failed; `dotnet build EagleEyes.sln` 0 warnings, 0 errors. · commit 4895ff0 `fix(data): store instants at the column's microsecond precision`
- 2026-12-08 19:52 · TESTING · Card moved In progress -> Testing, NOT Done. The fix is proven on macOS only, which is the platform where the bug never showed. The remaining criterion is the Windows CI job, and that needs the commit pushed, which is the owner's call. Nothing was pushed; `dev` is one commit ahead of `origin/dev`. · git log, `## Waiting to be tested`
- 2026-12-08 21:58 · CHECK · Owner approved the push. Checked first: `git ls-remote origin dev` matched the local `origin/dev` at e0e6acc, `origin/dev` was an ancestor of `dev`, so a clean fast-forward of two commits; both Conventional Commits with no trailers; the diff is 7 files, 309 insertions, 4 deletions, all code and CI, nothing with a name or a secret; tree clean. Re-ran it before pushing: build 0 errors, suite 170 passed 0 failed 0 skipped. · git ls-remote, dotnet test
- 2026-12-08 21:59 · TESTING · Pushed `dev` e0e6acc..bffff2b. CI run 11 queued on bffff2b. The fix is now in front of the Windows runner for the first time. Waiting on that job. · run 48087502043

## Waiting to be tested

CI run 11 on bffff2b, the Windows job above all: it is the only place this bug ever appeared and the last criterion on this card. Run 10 on e0e6acc failed, so the comparison is clean.

## Blocked by

## Links

- Related: [[POC repo layout and CI]]
