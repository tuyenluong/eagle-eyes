---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
  - "[[vms_service_stack]]"
---

----
## Goal

One shared repository holding the backend, the client, the contracts and the tools, with a build
that runs on every push, so nobody spends the POC arguing about where a file goes.

## Acceptance criteria

- [ ] `dotnet build` and `dotnet test` succeed from a clean clone with no manual step
- [ ] Every package version is declared in one place, not per project
- [ ] CI builds and tests on push and reports red or green
- [ ] A new contributor can find the backend, the client, the contracts and the tools without asking

## Scope

**In:** solution and project skeleton, central package management, analyzers, editorconfig, CI
workflow, README naming the layout and how to run the POC.

**Out:** packaging and installers, that is `[[POC ops and run scripts]]`. No application logic here.

## Where the work happens

The code repo `~/Documents/projects/eagleEyes`, at its root. Proposed layout:

```
src/EagleEyes.Contracts     proto files, the event schema, generated code
src/EagleEyes.Core          domain types and the four seam interfaces
src/EagleEyes.Data          EF Core model, migrations
src/EagleEyes.Service       the monolith: host, recorder, MQTT, gRPC, HTTP
src/EagleEyes.Client        WPF
tools/FakeAiPublisher       MQTT event simulator
tools/Bench                 spikes and measurement scripts
deploy/mediamtx             mediamtx.yml and the path templates
deploy/scripts              run the POC, install the service
tests/                      unit and integration tests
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
The Windows CI job has not run on GitHub yet, so the Windows build is unverified.

## Waiting to be tested

**Unproven criterion:** "CI builds and tests on push and reports red or green".
**Test that would prove it:** push to a remote, watch both CI jobs, read what the `windows` job says.
**What that test needs:** a GitHub remote for this repo, which is the owner's decision to make. Nothing
on this Mac can substitute for it.

The owner, for one decision: whether this code repo gets a GitHub remote.

Everything else in this card is finished and verified on this Mac. The acceptance criterion "CI builds
and tests on push and reports red or green" cannot be met without a remote, because the workflow has
never run and the `windows` job, which is the real gate since the product target is Windows, is
entirely unverified. The WPF client compiles on macOS but has never been launched anywhere.

Once a remote exists: push, watch both CI jobs, and fix whatever the Windows job finds. Until then this
card cannot be called done, and calling it done would hide an unverified Windows build.

## Links

- Related: [[POC scope]], [[Stack Version Baseline]], [[VMS Service stack decision]]
