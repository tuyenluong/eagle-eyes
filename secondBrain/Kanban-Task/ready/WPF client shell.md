---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_client_stack]]"
---

----
## Goal

The client application that everything else in the UI lives inside: host, DI, MVVM, navigation, and
a gRPC connection that recovers on its own.

## Acceptance criteria

- [ ] Starts, connects, and shows the camera list from the backend
- [ ] The backend restarting does not require restarting the client; the connection comes back and
      says so in the UI
- [ ] The backend being down shows a clear state instead of a frozen window or a crash
- [ ] Two windows across two screens, as the design calls for
- [ ] No view model talks to gRPC types directly; the generated types stop at a client service

## Scope

**In:** the host, DI, MVVM wiring, the gRPC client service, reconnect, the shell and navigation,
settings.

**Out:** the camera wall and playback, which are their own cards. Login, which the POC does not build.

## Where the work happens

`src/EagleEyes.Client`

## Plan

- [ ] `Microsoft.Extensions.Hosting` inside WPF, so the client gets the same DI and logging as the
      service
- [ ] CommunityToolkit.Mvvm; no hand-rolled MVVM base classes
- [ ] Reconnect with backoff, and a visible connection state. An operator has to know what they are
      looking at
- [ ] Decide where the video control lives, because `[[Camera wall]]` and
      `[[Playback, overlay and alarm list]]` both need it

## Model

Sonnet.

## Session log

-

## Blocked by

Depends on [[gRPC API and playback endpoint]] and the verdict from [[Spike camera wall decode]].

## Links

- Related: [[VMS Client stack decision]], [[POC scope]]
