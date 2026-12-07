---
Creation_date: 2026-12-08 01:10
Modification_date: 2026-12-08
Indexes:
  - "[[stack_version_baseline]]"
---

----

## Purpose

Record the version of every candidate component of the VMS stack as it stood on **2026-12-08**, read
from the package registries themselves rather than from memory. A stack decision is only as good as
the versions it was made against, so this note is the dated evidence the decision notes point back
to. It goes stale on purpose. Re-read the registries before trusting it again.

This note records *what exists*, not *what we chose*. The choices live in
[[VMS Service Stack]] and [[VMS Client Stack]].

## Responsibilities

- Hold one table of verified versions, with the date they were verified
- Name the registry each number came from, so anyone can re-check it
- Flag the components whose licence or ownership changed recently, because that decides as much as
  the version number does

## Inputs / outputs

- In: nuget.org flat-container API, the GitHub releases API, Microsoft's .NET support policy page
- Out: the version column that [[VMS Service Stack]] and [[VMS Client Stack]] quote

## Interfaces / tech choices

### Runtime

| Component | Version | Note |
|---|---|---|
| .NET | 11.0 (released 2026-11-10, STS) | Support ends 2028-11-14 |
| .NET (LTS alternative) | 10.0 (released 2025-11) | Support also ends 2028-11-14 |

Since STS support was extended to 24 months, .NET 11 and .NET 10 LTS reach end of support on the
same date. Picking the LTS release buys no extra runway here, which is the opposite of the usual
advice and worth checking against Microsoft's page before it is written into a decision.

### VMS Service (backend, Windows Service)

| Package | Version | Purpose |
|---|---|---|
| Microsoft.Extensions.Hosting.WindowsServices | 11.0.0 | Worker Service hosted as a Windows Service |
| Microsoft.EntityFrameworkCore | 11.0.0 | ORM and migrations |
| Microsoft.EntityFrameworkCore.Sqlite | 11.0.0 | v1 provider (D10) |
| Microsoft.Data.Sqlite | 11.0.0 | SQLite driver under the provider |
| Npgsql.EntityFrameworkCore.PostgreSQL | 11.0.0 | The documented upgrade path (D10) |
| Grpc.AspNetCore | 2.85.0 | gRPC server, server streaming (D11) |
| Grpc.Tools | 2.86.0 | `.proto` code generation |
| MQTTnet | 5.2.0.1603 | MQTT client for the event bus (D6) |
| Serilog | 4.4.2 | Structured logging |
| Serilog.Extensions.Hosting | 11.0.1 | Host integration |
| OpenTelemetry (core) | 1.21.0 | Traces and metrics; 1.22.0-rc.1 is in preview |
| prometheus-net.AspNetCore | 8.2.1 | `/metrics` endpoint for Prometheus (D15) |
| AWSSDK.S3 | 4.1.4 | S3 client, works against MinIO |
| Minio (.NET SDK) | 7.0.0 (2025-11-05) | Vendor SDK, moves far more slowly than AWSSDK.S3 |
| FluentValidation | 12.2.0 | Validating config edits before they reach the database |
| Polly | 8.9.1 | Retry and circuit breaker for ONVIF and camera HTTP calls |
| Quartz.NET | 4.9.2 | Only if cron-style scheduling is needed beyond `BackgroundService` |
| xunit.v3 | 4.0.4 | Test framework |
| Testcontainers | 4.17.0 | Integration tests against a real broker or PostgreSQL |
| FFMpegCore | 6.0.0 | Wrapper if FFmpeg is driven from .NET rather than by process arguments |

### VMS Client (WPF desktop)

| Package | Version | Purpose |
|---|---|---|
| CommunityToolkit.Mvvm | 8.4.2 | MVVM source generators, no heavy framework |
| LibVLCSharp | 3.10.2 | RTSP playback |
| LibVLCSharp.WPF | 3.10.2 | WPF host control |
| VideoLAN.LibVLC.Windows | 3.0.24 | The native libVLC binaries, VLC 3.0 line |
| Grpc.Net.Client | 2.85.0 | gRPC client |
| Avalonia | 12.2.1 | Only if a Linux client is ever needed; not planned for v1 |

LibVLCSharp 4 and libVLC 4 still have no stable release, so the 3.x line is the only shipping
option. That matters because the 4.x API is not source-compatible, so a later move is a rewrite of
the video layer, not a version bump.

### Off-the-shelf services on the two machines

| Component | Version | Note |
|---|---|---|
| MediaMTX | v1.22.1 (2026-12-03) | RTSP fan-out on the VMS PC (D3) |
| FFmpeg | n9.1 (n8.1 is the previous stable line) | 24/7 recording with `-c copy` (D4) |
| Mosquitto | 2.1.4 | MQTT broker (D6) |
| MinIO server | RELEASE.2025-10-15 | Object store for snapshots and clips (D5) |

## Key design decisions

- Versions are verified against the registry on a date, never quoted from memory. Every row above
  was read from nuget.org or the GitHub releases API on 2026-12-08.
- Prefer `AWSSDK.S3` over the MinIO .NET SDK. The S3 API is the contract, the vendor is not, and
  AWSSDK.S3 is maintained far more actively. It also keeps the object store swappable.
- Licence and ownership risk is part of the version decision:
  - **MinIO**: the community edition has been narrowed since 2025 and is AGPL. Anything the product
    ships or exposes needs a licence read before go-live, and an S3-compatible alternative kept in
    reserve.
  - **FFmpeg**: LGPL only when built without GPL components, and it must be linked dynamically with
    the licence notice shipped (see [[Recorder]]).
  - **MediatR** (15.0.0) and **AutoMapper** moved to commercial licensing on recent majors. Neither
    is needed by a Worker Service, so the cheapest answer is not to take the dependency.
- Avoid preview and release-candidate packages in v1. OpenTelemetry 1.22.0-rc.1 is listed above only
  so nobody mistakes 1.21.0 for stale.

## Open questions

- Whether .NET 11 STS and .NET 10 LTS really share the 2028-11-14 end-of-support date. Confirm on
  Microsoft's support policy page before the runtime choice is written down.
- Whether the shipped FFmpeg build can stay closed-source under LGPL, confirmed by counsel.
- Whether MinIO stays the object store, given the licence and feature narrowing.
- Which Windows version the VMS PC ships with, since that caps the WPF, D3D11VA and NVDEC options.

## Links

- Decided against these numbers: [[VMS Service Stack]], [[VMS Client Stack]]
- Design this serves: [[Architecture Decisions]], [[VMS Service]], [[VMS Client]], [[Recorder]], [[Media Server]], [[Event Bus]], [[Clip Store]]
