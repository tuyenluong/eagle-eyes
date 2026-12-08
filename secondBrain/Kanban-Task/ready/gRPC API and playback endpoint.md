---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
Priority: 4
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

`backend/EagleEyes.Service`

## Plan

- [ ] Contract first, from the proto in `Contracts`
- [ ] Decide how a reconnecting client catches up: a cursor, a timestamp, or a replay window. Write
      the choice down, because the client depends on it
- [ ] Test the range endpoint with a plain player before touching the WPF client, so a failure has
      only one possible cause

## Model

Sonnet, with the catch-up decision on Opus.

## Session log

- 12:20 · NOTE from [[WPF client shell]] · Part of this card's surface already exists. `src/EagleEyes.Contracts/Protos/camera.proto` defines `service CameraService { rpc ListCameras }` with a `Camera` message, and `src/EagleEyes.Service/Cameras/` implements and serves it, with 3 passing tests over a real gRPC client. It was built early because the client shell had nothing to connect to. What is STILL this card's work: the playback endpoint, events, alarms, the `ts_utc`/`pts` mapping, and whatever streaming the UI needs. Extend the existing proto package `eagleeyes.v1` rather than starting a new one. The POC serves plaintext HTTP/2 on port 5080 and health on 5081, because without TLS Kestrel will not mix HTTP/1.1 and HTTP/2 on one port.
- 14:16 · NOTE · The files named in the 12:20 note now live under `backend/EagleEyes.Contracts` and `backend/EagleEyes.Service`. That note was left as written.

## Blocked by

Depends on [[Contracts and core seams]], [[POC database and migrations]] and
[[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
