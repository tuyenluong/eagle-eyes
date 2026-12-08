---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[inProgress]]"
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

-

## Blocked by

Nothing. This card unblocks every other card.

## Links

- Related: [[POC scope]], [[Stack Version Baseline]], [[VMS Service stack decision]]
