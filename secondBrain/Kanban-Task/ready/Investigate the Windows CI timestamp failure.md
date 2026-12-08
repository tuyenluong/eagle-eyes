---
Creation_date: 2026-12-08
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
Priority: 1
---

----

## Goal

The Windows CI job passes `EventConsumerTests.A_valid_payload_from_the_publisher_stores_with_every_field_mapped`, because the timestamp the test compares and the timestamp the database stores use the same precision.

## Acceptance criteria

- [x] The failing assertion, the expected value, and the actual value from the Windows log are written here
- [ ] The store code confirms why the last digit changed, or the note says what is still missing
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

## Blocked by

## Links

- Related: [[POC repo layout and CI]]
