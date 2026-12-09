---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[inProgress]]"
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
- [x] A range request for a time with no footage returns a clean answer, not a 500 (`7ae119a`; 404 JSON with reason unknown-camera, no-footage or file-missing, 400 for a bad time; in-process tests on real SQLite rows and real files)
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
- [x] Test the range endpoint with a plain player before touching the WPF client, so a failure has
      only one possible cause (`7ae119a`; ffprobe and ffmpeg over the URL)

## Model

Sonnet, with the catch-up decision on Opus.

## Session log

- 12:20 · NOTE from [[WPF client shell]] · Part of this card's surface already exists. `src/EagleEyes.Contracts/Protos/camera.proto` defines `service CameraService { rpc ListCameras }` with a `Camera` message, and `src/EagleEyes.Service/Cameras/` implements and serves it, with 3 passing tests over a real gRPC client. It was built early because the client shell had nothing to connect to. What is STILL this card's work: the playback endpoint, events, alarms, the `ts_utc`/`pts` mapping, and whatever streaming the UI needs. Extend the existing proto package `eagleeyes.v1` rather than starting a new one. The POC serves plaintext HTTP/2 on port 5080 and health on 5081, because without TLS Kestrel will not mix HTTP/1.1 and HTTP/2 on one port.
- 14:16 · NOTE · The files named in the 12:20 note now live under `backend/EagleEyes.Contracts` and `backend/EagleEyes.Service`. That note was left as written.
- 22:04 · first slice, the playback range endpoint (`7ae119a`). `GET /playback/{cameraId}?at=<ISO-8601>` serves the closed segment whose [start, end) covers the instant, as `video/mp2t` with range support, plus `X-Segment-Start` and `X-Segment-End` in UTC. A segment still being written is not served. Not available is a 404 JSON `{ status: not-available, reason }` with reason `unknown-camera`, `no-footage` (also a path outside `Recording:OutputRoot`, and a failed lookup, logged as Error) or `file-missing` (logged as Warning with the file name); a missing or bad `at` is a 400. It runs on the Http1 endpoint (5081), because a normal player speaks HTTP/1.1 and the gRPC port is Http2 only. 13 new tests: 12 in-process on a real host with real SQLite and real files (206 with `Content-Range: bytes 100-1099/5000` and exactly those bytes, 200 with `Accept-Ranges: bytes`, start instant served and end instant refused, offset converted to UTC, every not-available case incl. a `..` path), and 1 live test: a 10 s real H.264 .ts segment on a real host port, ffprobe over the URL reads h264 and 10.000000 s, and `ffmpeg -ss 6` over the URL gives a frame byte-identical to the same seek on the local file and different from frame 0. Suite 448 to 461 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings, 0 errors (subagent reading). Criterion 3 not ticked: shown with ffmpeg on this Mac only, not in our client and not on Windows; the seek check compares pictures, not timestamps. With an empty `Recording:OutputRoot` every request answers no-footage. Next: the catch-up decision for the event stream (Opus), then the event stream itself.

## Blocked by

Depends on [[Contracts and core seams]], [[POC database and migrations]] and
[[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
