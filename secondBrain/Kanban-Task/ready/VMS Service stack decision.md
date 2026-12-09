---
Creation_date: 2026-12-08 01:15
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
Priority: 9
---

----

## Goal

`secondBrain/Contents/techstack/VMS Service Stack.md` exists and answers, with a version and a
reason for each, what the VMS Service backend is built with — so a developer can create the solution
without asking another question.

## Acceptance criteria

- [ ] Every question in `## Plan` has an answer, each with a version number and one sentence of why
- [ ] Every version quoted matches [[Stack Version Baseline]], or the baseline is updated first
- [ ] Each answer that contradicts nothing is stated as a choice; each answer that needs the owner is in `## Open questions`, not guessed
- [ ] Does not contradict [[Architecture Decisions]] D1, D7, D10, D11, D12, D15
- [ ] Follows the vault note format and is written in English
- [ ] Every wiki link in the note resolves

## Scope

- In: the backend process on the Windows VMS PC — the Worker Service, its database, its APIs, its
  libraries, its project layout and its patterns
- Out: the WPF client (its own card), the database schema itself (its own card), anything on the
  Ubuntu AI server

## Where the work happens

- Repo or vault path: `secondBrain/Contents/techstack/VMS Service Stack.md`
- Related notes: [[Stack Version Baseline]], [[VMS Service]], [[Architecture Decisions]], [[Local Config]], [[Event Bus]], [[Recorder]], [[Clip Store]], [[Security and Network]], [[Observability]]
- Anything outside this machine this touches: nothing. Local note only, committed on `main`.

## Plan

The questions to answer, in order:

- [ ] **Runtime**: .NET 11 (STS) or .NET 10 (LTS), and why. Both end support 2028-11-14, so the usual LTS argument may not hold — check it.
- [ ] **Host**: `Microsoft.Extensions.Hosting.WindowsServices` Worker Service. How many `BackgroundService` jobs, and what each one owns (health checks, retention, clip export, MQTT consumer, MediaMTX reconciler, config push).
- [ ] **Project layout**: how many projects in the solution and what each one may reference. Name the layering rule in one sentence.
- [ ] **Pattern for application logic**: feature folders / vertical slices against a layered service+repository shape. Decide explicitly whether a repository sits over EF Core or `DbContext` is used directly as the unit of work.
- [ ] **Database access**: EF Core 11 with the SQLite provider. SQLite settings that are not optional for a 24/7 writer: WAL journal mode, busy timeout, one writer, connection pooling. Say what they are set to.
- [ ] **Migration technology**: EF Core Migrations against FluentMigrator or DbUp. If EF Core Migrations, say how a migration runs on a customer machine that has no .NET SDK — `dotnet ef migrations bundle` produces a self-contained executable. Also say who runs it: the installer or the service at startup.
- [ ] **Keeping the PostgreSQL path open (D10)**: which EF Core features must be avoided so the provider swap stays cheap, and whether migrations are kept per provider.
- [ ] **gRPC**: contract-first `.proto` in a shared project with `Grpc.Tools`; where the `.proto` files live so client and service share one copy; how server streaming handles a client that disappears.
- [ ] **MQTT client**: MQTTnet 5, TLS, one account for this service. Where the idempotency check on `event_id` lives — a unique index in the database is the cheap answer.
- [ ] **Object store client**: `AWSSDK.S3` against MinIO rather than the MinIO SDK. Confirm or overturn.
- [ ] **ONVIF and WS-Discovery**: which library, or hand-rolled. This is the weakest part of the .NET ecosystem, so name the candidates and the fallback.
- [ ] **FFmpeg control**: process arguments managed by the service, or `FFMpegCore`. Say how a dead FFmpeg process is noticed and restarted.
- [ ] **Validation**: FluentValidation on config edits, or data annotations.
- [ ] **Resilience**: Polly policies for camera HTTP, ONVIF and the AI server `POST /config`.
- [ ] **Logging and metrics**: Serilog sinks and where they write on a Windows box; Prometheus exposure (D15); whether OpenTelemetry traces are in v1 or later.
- [ ] **Configuration**: `appsettings.json` plus the options pattern; what belongs in the file against what belongs in the database (D7 says the database owns cameras, zones, rules).
- [ ] **Testing**: xUnit v3; where Testcontainers is worth it (a real Mosquitto, a real PostgreSQL) and where it is not.
- [ ] **Packaging**: how the service is installed and updated on a customer PC.

## Model

Sonnet for drafting each section against the questions above. Opus for the four that are real
architecture judgement and not lookup: project layout, the application-logic pattern, the migration
strategy, and keeping the PostgreSQL path open. Haiku only for formatting and link checking.

## Session log

Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

-

## Blocked by

Nothing. The runtime choice and the FFmpeg licence question can be left in `## Open questions`
rather than blocking the note.

## Links

- Related: [[Stack Version Baseline]], [[VMS Client stack decision]], [[VMS database model]]
