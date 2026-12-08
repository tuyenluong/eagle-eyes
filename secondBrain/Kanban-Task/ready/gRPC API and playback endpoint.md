---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
---

----
## Goal

The one surface the client talks to: gRPC for state and live events, HTTP range for video. Nothing
else crosses the boundary.

## Acceptance criteria

- [ ] Camera list and camera add and remove over gRPC
- [ ] Event stream as server streaming, and a client that reconnects gets the events it missed rather
      than a silent hole
- [ ] Playback by time over HTTP range, seekable in a normal player as well as in our client
- [ ] A range request for a time with no footage returns a clean answer, not a 500
- [ ] Every call carries the contract version, and an unknown version is refused clearly

## Scope

**In:** the gRPC service implementation, the range endpoint, the health endpoint.

**Out:** authentication and roles. The seam stays in the call; nothing is built. Config push; there
is nothing to push to yet.

## Where the work happens

`src/EagleEyes.Service`

## Plan

- [ ] Contract first, from the proto in `Contracts`
- [ ] Decide how a reconnecting client catches up: a cursor, a timestamp, or a replay window. Write
      the choice down, because the client depends on it
- [ ] Test the range endpoint with a plain player before touching the WPF client, so a failure has
      only one possible cause

## Model

Sonnet, with the catch-up decision on Opus.

## Session log

-

## Blocked by

Depends on [[Contracts and core seams]], [[POC database and migrations]] and
[[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
