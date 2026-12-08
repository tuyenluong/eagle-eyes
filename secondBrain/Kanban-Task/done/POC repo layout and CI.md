---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[done]]"
  - "[[vms_service_stack]]"
---

----
## Goal

One shared repository holding the backend, the client, the contracts and the tools, with a build
that runs on every push, so nobody spends the POC arguing about where a file goes.

## Acceptance criteria

- [x] `dotnet build` and `dotnet test` succeed from a clean clone with no manual step
- [x] Every package version is declared in one place, not per project
- [x] CI builds and tests on push and reports red or green
- [x] A new contributor can find the backend, the client, the contracts and the tools without asking

## Scope

**In:** solution and project skeleton, central package management, analyzers, editorconfig, CI
workflow, README naming the layout and how to run the POC.

**Out:** packaging and installers, that is `[[POC ops and run scripts]]`. No application logic here.

## Where the work happens

The code repo `~/Documents/projects/eagleEyes`, at its root. Layout:

```
backend/EagleEyes.Contracts   proto files, the event schema, generated code
backend/EagleEyes.Core        domain types and the four seam interfaces
backend/EagleEyes.Data        EF Core model, migrations
backend/EagleEyes.Service     the monolith: host, recorder, MQTT, gRPC, HTTP
client/EagleEyes.Client       WPF. It references Core and Contracts. Those two stay in backend/ so there is one schema.
tools/FakeAiPublisher         MQTT event simulator
tools/Bench                   spikes and measurement scripts
deploy/mediamtx               mediamtx.yml and the path templates
deploy/scripts                run the POC, install the service
tests/                        unit and integration tests
```

## Plan

- [ ] One solution, projects as above. `Directory.Packages.props` for central package management,
      versions taken from [[Stack Version Baseline]]
- [ ] `Directory.Build.props`: nullable on, warnings as errors on `Core` and `Contracts` at least
- [ ] CI: restore, build, test. Nothing clever; a red build has to be obvious
- [ ] README: the layout above, and the one command that starts the POC

## Model

Haiku. This is scaffolding with a known shape.

## Session log

Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

- 2026-12-08 08:46 · DONE · Built the solution skeleton, central package management, editorconfig, NonWindows solution filter, CI workflow and README · `dotnet build EagleEyes.NonWindows.slnf` 0 warnings 0 errors; `dotnet test EagleEyes.NonWindows.slnf` 4 passed; `dotnet build EagleEyes.sln` fails on macOS with NETSDK1100 (expected, WPF); CI workflow not yet run on GitHub
- 2026-12-08 08:48 · DONE · Set EnableWindowsTargeting on the WPF project so a bare `dotnet build` and `dotnet test` work on macOS; README and Results updated · clean `dotnet build` 0 warnings 0 errors incl. EagleEyes.Client, `dotnet test` 4 passed, slnf build still passes
- 2026-12-08 13:40 · CHECK · The code remote exists and `dev` is already the default branch. `dev` is at `b0e6211`, the same commit as `origin/dev`. CI run 48003498184: the macos job succeeded; the windows job built the full solution, then `dotnet test` exited 1. The public annotation does not name the failing test, and the job log needs a signed-in admin to download. Card stays in Testing.
- 2026-12-08 14:41 · CHECK · Windows CI on `a89b2fe` failed in `dotnet test`. Build succeeded. macOS succeeded. The one failure is `EventConsumerTests.A_valid_payload_from_the_publisher_stores_with_every_field_mapped`: stored `TsUtc` `2026-12-08T07:38:29.6023550+00:00`, expected `...6023557+00:00`. Seven MediaMTX tests skipped because the runner looked for the Mac binary. · run 48012235953, job 147292688033
- 2026-12-08 14:16 · DONE · The five projects moved out of `src/`. The WPF app is `client/EagleEyes.Client`. Service, Data, Core and Contracts are `backend/`. The client still references Core and Contracts, so there is one schema. On this Mac, `dotnet test EagleEyes.NonWindows.slnf` was 161 passed, 0 failed, and `dotnet build EagleEyes.sln` was 0 warnings, 0 errors, including the client. The Windows test job was not re-run. · client/, backend/

- 2026-12-08 20:00 · DONE · Fixed a CI defect this card owns: `Prereq.MediaMtxBinary` looked for the `darwin_arm64` binary by name, so the seven MediaMTX tests skipped themselves on the Windows job, and a skip reads as green on the one platform the product ships on. The helper now derives the platform folder and the file name from the running OS, and both CI jobs download the pinned, checksum-verified release before the test step. Local suite after the change: 170 passed, 0 failed, 0 SKIPPED. One of the seven, the single-puller test, also needs ffmpeg and a sample file and will still skip on CI until those are provided. Not pushed, so CI has not run it. · commit bffff2b

- 2026-12-08 21:59 · TESTING · Pushed with the owner's approval, `dev` e0e6acc..bffff2b. CI run 11 is the first run that both downloads MediaMTX on each runner and actually executes those tests. Waiting on the result. · run 48087502043
- 2026-12-08 22:14 · CHECK · The MediaMTX half of run 11 worked: the download step succeeded on Windows and those tests ran instead of skipping, 170 total with 1 skip, which is the ffmpeg single-puller as predicted. Running them found a real Windows-only harness defect straight away: `MediaMtxProcess.Log` read `mtx.log` with `File.ReadAllText` while the harness still held a write handle, and Windows refuses a read that does not share write access. Fixed with `FileShare.ReadWrite | FileShare.Delete`. That is the value of not skipping. · job 147551877788 log, commit e537741
- 2026-12-08 22:30 · DONE · Run 12 is GREEN, so the criterion this card has carried all day is met and it moves to Done. Job 147562789079: every step success, `dotnet test --solution EagleEyes.sln --no-build` 170 total, 0 failed, 169 passed, 1 skipped, 25 s. The one skip is the ffmpeg single-puller and the log prints the missing sample path, so it is a stated gap rather than a silent pass. Two caveats recorded rather than hidden: that test still does not run anywhere in CI, and CI no longer watches macOS at all. · run 48090575119

- 2026-12-08 22:22 · DONE · CI is one job now, Windows only, on the owner's instruction: macOS minutes on GitHub-hosted runners are the scarce resource and the Windows job already builds and tests the whole solution on the platform the product ships on. The trade-off is written into `## Waiting to be tested` so nobody has to rediscover it: a Mac-only regression is now a person's job, via `dotnet test EagleEyes.NonWindows.slnf`. Pushed with approval, `dev` bffff2b..0367037, run 12 started. · commit 0367037, run 48090575119

## Results

Passing on macOS (Apple Silicon, SDK 11.0.100), from the repo root with no arguments:

```
dotnet build   # picks EagleEyes.sln, includes the WPF client; 0 warnings, 0 errors
dotnet test    # 4 tests, 4 passed
```

Also passing, as the faster day-to-day variant that skips the client:

```
dotnet build EagleEyes.NonWindows.slnf   # 0 warnings, 0 errors
dotnet test EagleEyes.NonWindows.slnf    # 4 tests, 4 passed
```

Tests run through Microsoft.Testing.Platform (set in `global.json`, required by xunit.v3 on the .NET 11 SDK).

WPF on macOS: before the fix, `dotnet build EagleEyes.sln` failed verbatim with:

```
error NETSDK1100: To build a project targeting Windows on this operating system, set the EnableWindowsTargeting property to true. [.../src/EagleEyes.Client/EagleEyes.Client.csproj]
```

Fixed by `<EnableWindowsTargeting>true</EnableWindowsTargeting>` in `EagleEyes.Client.csproj`. The client now compiles on macOS but cannot be run there.
The Windows CI job has now run. The full solution built. `dotnet test` on that job exited 1, so the Windows gate is red.

## Waiting to be tested

Nothing. Run 12 on `0367037` is green: 170 tests, 0 failed, 169 passed, 1 skipped, and that skip
names its own reason (`Sample media .tools\media\cam01.mp4 missing; run tools/Bench/stream-rig/make-sample.sh`).
Kept below for the record, because it is the history of a gate that was red for four runs.

**Was unproven until run 12:** the Windows CI job had never been green. Runs 9, 10 and 11 were all red in
`dotnet test`; the build has passed throughout.
**Test that would prove it:** CI run 12 on `0367037`, the first run with both harness fixes and the
first with the MediaMTX tests actually executing on Windows.
**Shape of CI as of 22:22:** one job, `windows`, building and testing the whole `EagleEyes.sln`.
The macOS job was removed on the owner's instruction because macOS minutes on GitHub-hosted
runners are scarce, and the Windows job already covers the platform the product ships on. The
consequence, stated plainly: a defect only a Mac would show is now caught by a person running
`dotnet test EagleEyes.NonWindows.slnf` locally, not by CI.

The remote decision is made: `dev` is the default branch and it has been pushed. This card stays in
Testing until the Windows test job is green. Calling it Done would hide a red Windows gate. The WPF
client compiles on macOS but has never been launched anywhere.

## Links

- Related: [[POC scope]], [[Stack Version Baseline]], [[VMS Service stack decision]]
