---
Creation_date: 2026-12-08 01:15
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[vms_client_stack]]"
Priority: 8
---

----

## Goal

`secondBrain/Contents/techstack/VMS Client Stack.md` exists and answers, with a version and a reason
for each, what the WPF operator application is built with — including the video layer, which is the
part most likely to decide whether the product works at all.

## Acceptance criteria

- [ ] Every question in `## Plan` has an answer, each with a version number and one sentence of why
- [ ] Every version quoted matches [[Stack Version Baseline]], or the baseline is updated first
- [ ] The video and GPU-decode section names a measurable limit, not an adjective: tiles per GPU at sub-stream resolution
- [ ] Does not contradict [[Architecture Decisions]] D2, D11, D12, D16
- [ ] Follows the vault note format and is written in English
- [ ] Every wiki link in the note resolves

## Scope

- In: the WPF desktop application — framework, MVVM, video playback, GPU decode, the AI overlay,
  the gRPC client, packaging and updates
- Out: the backend (its own card), the database schema (its own card)

## Where the work happens

- Repo or vault path: `secondBrain/Contents/techstack/VMS Client Stack.md`
- Related notes: [[Stack Version Baseline]], [[VMS Client]], [[Architecture Decisions]], [[Media Server]], [[Security and Network]]
- Anything outside this machine this touches: nothing. Local note only, committed on `main`.

## Plan

- [ ] **Framework**: WPF on the same .NET major as the service. Say whether the two must match and what breaks if they drift.
- [ ] **MVVM**: `CommunityToolkit.Mvvm` 8.4.2 with source generators, against Prism or a hand-rolled base class. Decide whether a full framework earns its weight for two screens.
- [ ] **Dependency injection and startup**: whether the WPF app uses `Microsoft.Extensions.Hosting` like the service, so logging, options and DI work the same way on both sides.
- [ ] **Video playback**: LibVLCSharp 3.10.2 with `VideoLAN.LibVLC.Windows` 3.0.24. Note that LibVLCSharp 4 and libVLC 4 have no stable release and the 4.x API is a rewrite, not a bump — so say what the exit plan is.
- [ ] **Alternatives to have considered on paper**: FFmpeg-based rendering, Media Foundation, or a vendor SDK. One sentence each on why not, so the choice is not re-argued later.
- [ ] **GPU decode**: D3D11VA or NVDEC, and how it is actually switched on through libVLC options rather than assumed.
- [ ] **The camera wall**: how many tiles the design targets, how tiles are recycled when the grid is paged, and what happens when a stream dies. This is where the client will fail first.
- [ ] **Overlay**: a transparent window over the video surface against a `WriteableBitmap` or a D3D interop surface. Say how boxes are placed by `ts_utc` / `pts` rather than arrival time (D16), and what the latency budget is.
- [ ] **Coordinate conversion**: normalised 0–1 from the database to pixels on screen (D8), and who owns that conversion in the client.
- [ ] **Playback timeline**: how HTTP range requests (D12) are consumed, and what the timeline shows where a segment is missing after a power loss.
- [ ] **gRPC client**: `Grpc.Net.Client` 2.85.0; how a broken server stream reconnects without the operator noticing; what the client shows while the service is down.
- [ ] **Two screens**: one process with two windows against two processes. Say how window placement is remembered.
- [ ] **Login and roles**: how the logged-in identity travels on every gRPC call, with authorisation enforced in the service and the client only hiding controls (D14).
- [ ] **Packaging and updates**: MSIX, ClickOnce, Velopack or an installer, and whether v1 has an update channel at all.
- [ ] **Avalonia**: state plainly that it is only the answer if a Linux client is ever needed, and what would have to be true to switch.

## Model

Opus for the video layer, the overlay and the camera-wall limits — those are the judgement calls and
the ones that sink a VMS. Sonnet for the rest. Haiku for formatting and link checking.

## Session log

Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

-

## Blocked by

Nothing on paper. The tiles-per-GPU number cannot be measured without the target VMS PC, so record
it as a measurement to run, not as a guess.

## Links

- Related: [[Stack Version Baseline]], [[VMS Service stack decision]], [[VMS database model]]
