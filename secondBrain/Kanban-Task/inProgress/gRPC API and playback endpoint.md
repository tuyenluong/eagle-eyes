---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-10
Indexes:
  - "[[inProgress]]"
  - "[[vms_service_stack]]"
---

----
## Goal

The one surface the client talks to: gRPC for state and live events, HTTP range for video. Nothing
else crosses the boundary.

## Acceptance criteria

- [x] Camera list and camera add and remove over gRPC (`19d58c5`; with `Cameras:Source=Database`, 16 test cases over a real gRPC client, real host and real SQLite; the running recorder and MediaMTX path control pick a change up only on restart)
- [x] Event stream as server streaming, and a client that reconnects gets the events it missed rather
      than a silent hole (`3a1a849`; cursor resume, 6 tests over a real gRPC client, real host and real SQLite)
- [ ] Playback by time over HTTP range, seekable in a normal player as well as in our client
- [x] A range request for a time with no footage returns a clean answer, not a 500 (`7ae119a`; 404 JSON with reason unknown-camera, no-footage or file-missing, 400 for a bad time; in-process tests on real SQLite rows and real files)
- [x] Every call carries the contract version, and an unknown version is refused clearly (`8536aa9`; one shared check on ListCameras, GetConfig and StreamEvents, tests over a real gRPC client)

## Scope

**In:** the gRPC service implementation, the range endpoint, the health endpoint.

**Out:** authentication and roles. The seam stays in the call; nothing is built. Config push; there
is nothing to push to yet.

## Where the work happens

`backend/EagleEyes.Service`

## Plan

- [ ] Contract first, from the proto in `Contracts`
- [x] Decide how a reconnecting client catches up: a cursor, a timestamp, or a replay window. Write
      the choice down, because the client depends on it (`3a1a849`; a cursor, written down under
      "Event stream catch-up" in `backend/EagleEyes.Contracts/Protos/README.md`)
- [x] Test the range endpoint with a plain player before touching the WPF client, so a failure has
      only one possible cause (`7ae119a`; ffprobe and ffmpeg over the URL)

## Model

Sonnet, with the catch-up decision on Opus.

## Session log

- 12:20 · NOTE from [[WPF client shell]] · Part of this card's surface already exists. `src/EagleEyes.Contracts/Protos/camera.proto` defines `service CameraService { rpc ListCameras }` with a `Camera` message, and `src/EagleEyes.Service/Cameras/` implements and serves it, with 3 passing tests over a real gRPC client. It was built early because the client shell had nothing to connect to. What is STILL this card's work: the playback endpoint, events, alarms, the `ts_utc`/`pts` mapping, and whatever streaming the UI needs. Extend the existing proto package `eagleeyes.v1` rather than starting a new one. The POC serves plaintext HTTP/2 on port 5080 and health on 5081, because without TLS Kestrel will not mix HTTP/1.1 and HTTP/2 on one port.
- 14:16 · NOTE · The files named in the 12:20 note now live under `backend/EagleEyes.Contracts` and `backend/EagleEyes.Service`. That note was left as written.
- 22:04 · first slice, the playback range endpoint (`7ae119a`). `GET /playback/{cameraId}?at=<ISO-8601>` serves the closed segment whose [start, end) covers the instant, as `video/mp2t` with range support, plus `X-Segment-Start` and `X-Segment-End` in UTC. A segment still being written is not served. Not available is a 404 JSON `{ status: not-available, reason }` with reason `unknown-camera`, `no-footage` (also a path outside `Recording:OutputRoot`, and a failed lookup, logged as Error) or `file-missing` (logged as Warning with the file name); a missing or bad `at` is a 400. It runs on the Http1 endpoint (5081), because a normal player speaks HTTP/1.1 and the gRPC port is Http2 only. 13 new tests: 12 in-process on a real host with real SQLite and real files (206 with `Content-Range: bytes 100-1099/5000` and exactly those bytes, 200 with `Accept-Ranges: bytes`, start instant served and end instant refused, offset converted to UTC, every not-available case incl. a `..` path), and 1 live test: a 10 s real H.264 .ts segment on a real host port, ffprobe over the URL reads h264 and 10.000000 s, and `ffmpeg -ss 6` over the URL gives a frame byte-identical to the same seek on the local file and different from frame 0. Suite 448 to 461 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings, 0 errors (subagent reading). Criterion 3 not ticked: shown with ffmpeg on this Mac only, not in our client and not on Windows; the seek check compares pictures, not timestamps. With an empty `Recording:OutputRoot` every request answers no-footage. Next: the catch-up decision for the event stream (Opus), then the event stream itself.
- 22:36 · second slice, the event stream with catch-up (`3a1a849`). Decision: a server cursor, not a timestamp and not a replay window. A timestamp resume drops late arrivals because `ts_utc` is frame time and events arrive late and out of order; a replay window drops anything older than the window. The cursor is the existing `events.id`, INTEGER primary key with SQLite autoincrement, so it only goes up and is never reused after retention deletes rows; no migration. Wire change in `vms.proto`, no field renumbered: `StreamEvents` now returns `stream StreamedEvent { uint64 cursor = 1; AiEvent event = 2; }`, so `AiEvent` keeps its 12 contract fields and stays identical to the bus payload; `StreamEventsRequest` gains `uint64 resume_after = 2` (0 = live only, from now). An unknown `schema_version` is FAILED_PRECONDITION before any event, naming the supported version. The server subscribes to the live feed first, then replays from the store in pages of 500, then forwards live items past the last replayed cursor. The ingestor stores and publishes under one gate (singleton) and publishes only after the commit, so the live feed is in cursor order. Each subscriber has a bounded buffer (`EventStream:SubscriberBuffer`, default 1024); publish never waits, a full buffer ends that stream with RESOURCE_EXHAUSTED naming the `resume_after` to reconnect with. 6 new tests over a real gRPC client: in-order live delivery with rising cursors, reconnect gets exactly the 4 missed events and none of the 3 already seen, an event one hour earlier in frame time is still delivered on reconnect, 1,100 backlog plus 3 ingested during the replay all arrive exactly once, versions 99 and 0 refused with no event, a non-reading subscriber with buffer 4 is cut off without blocking ingestion and catches up on reconnect. Suite 465 to 471 passed, 0 failed, 0 skipped, re-run by the session; build 0 warnings, 0 errors (subagent reading); the subagent ran the 6 tests 5 more times, no failure. `AiEventSchemaTests` changed one assertion from `AiEvent` to `StreamedEvent` output. Unproven: the replay and live overlap in the race test relies on HTTP/2 flow control, not a hook; a cursor higher than anything stored gets live only, noted in the README; nothing feeds the ingestor in production while the MQTT card is Blocked; our WPF client does not consume the stream yet. Left on this card: criterion 1 (camera add and remove over gRPC), criterion 3 (playback in our client and on Windows), criterion 5 (contract version on every call; StreamEvents already checks it, ListCameras and GetConfig do not), GetConfig still unimplemented.
- 22:48 · third slice, the contract version on every call (`8536aa9`). `ListCamerasRequest` gains `uint32 schema_version = 1` (no field renumbered), so every request message now carries it. One shared check, `SchemaVersionGate.Require` in the Service project, runs first in ListCameras, GetConfig and StreamEvents and answers FAILED_PRECONDITION naming the received and the supported versions; StreamEvents keeps its old message word for word. GetConfig is now overridden only to check the version, then still answers UNIMPLEMENTED. The WPF client's camera list sends the current version; `dotnet build client/EagleEyes.Client -p:EnableWindowsTargeting=true` compiles with 0 errors on this Mac, the client was not run. Rule written in the Protos README: every new rpc calls the same check. 5 new tests over a real gRPC client: ListCameras versions 0 and 99 refused, GetConfig versions 0 and 99 refused, GetConfig version 1 gets UNIMPLEMENTED; the 2 existing ListCameras tests now send the version. Suite 471 to 476 passed, 0 failed, 0 skipped, build 0 warnings 0 errors, both re-run by the session. Open point for the owner: the API version and the event payload version are one number today (`EventSchema.SupportedVersions`), so bumping the event payload also bumps every call. Breaking on the wire: a client built before this commit gets FAILED_PRECONDITION on ListCameras. Left on this card: criterion 1 (camera add and remove, which means moving cameras from configuration to the database behind `ICameraSource` and making the recorder and MediaMTX path control follow), criterion 3 (playback in our client and on Windows), GetConfig itself.
- 23:04 · fourth slice, camera add and remove over gRPC (`19d58c5`). `CameraService` gains `AddCamera` and `RemoveCamera`, both carrying `schema_version` and checked first by `SchemaVersionGate.Require`. A setting `Cameras:Source` selects the camera list: `Configuration` (default, existing configs unchanged; both new calls answer FAILED_PRECONDITION) or `Database`, where `DatabaseCameraSource` serves `ICameraSource` and the new write interface `ICameraStore` over the existing cameras and camera_streams tables. Migration `CameraStreamPathAndRemoval` adds `cameras.stream_path` (unique) and `cameras.removed_at`; added cameras sit under a site `default`, created on first add; the source URL is stored as the Main stream row. Validation: bad id or stream path, a non-rtsp URL, or a URL with user info is INVALID_ARGUMENT (credentials never stored); a taken id or stream path is ALREADY_EXISTS; removing an unknown id is NOT_FOUND. Remove deletes a camera nothing references, and marks one with segments, gaps or events as removed, so its footage and events stay until retention; a removed camera leaves the list and keeps its id and path reserved. Semantics written in the Protos README. 16 new test cases over a real gRPC client, real host and real SQLite; one guard test now expects the three CameraService calls. Suite 476 to 492 passed, 0 failed, 0 skipped, build 0 warnings 0 errors, both re-run by the session; the WPF client still compiles with EnableWindowsTargeting (subagent reading). Unproven: the recorder and MediaMTX path control do not follow an add or remove until restart; nothing runs migrations at service start; two concurrent adds of one id are handled but not tested. Left on this card: criterion 3 (playback in our client and on Windows, which may ride with [[Playback, overlay and alarm list]]), GetConfig itself, and making the recorder and path control follow the database list live.

- 2026-12-10 01:16, night tick 01:10 · fifth slice, the recorder and the MediaMTX path control follow a camera add or remove without a restart (`13696b8`). With `Cameras:Source=Database`, `DatabaseCameraSource` now also serves `ICameraChangeNotifier` and raises a payload-free `Changed` only after a committed add or remove; a throwing listener is logged and does not fail the write. `RecordingHostedService` waits for its start-up pass, then on each signal re-reads the list and diffs it: removed or disabled cameras stopped through `IRecorder.StopAsync` (the same call as host stop), added ones started, unchanged ones left alone; one pass at a time, signals during a pass collapse into one more pass, one camera failing does not stop the others, a camera that fails to stop stays listed and is retried. `MediaServerReconcileService` runs its full reconcile at once on a signal instead of waiting for the interval, still honouring `ReconcileEnabled=false`. The configuration source never signals, so that mode is unchanged. 6 new tests in `CameraFollowTests` on real SQLite with a fake recorder and an in-memory MediaMTX config API behind the real `MediaMtxClient`: add starts exactly one recorder without touching the running one, remove stops only that camera, quick adds and removes with one failing start converge, no signal means no pick-up, path added and deleted with a one-hour interval so only the signal explains it, notifier registered only for the database source. NonWindows suite 694 passed, 0 failed, 0 skipped, build 0 errors and 3 warnings all in Data.Tests ConcurrencyTests, both run by the session in the main tree. Unproven: no real MediaMTX (not installed on this Mac, its live tests skipped in the subagent worktree) and no real camera or FFmpeg recorder following a change; the signal is in-process only, so a second service instance on the same database would not see it. Left on this card: criterion 3 (playback in our client and on Windows) and GetConfig, which still answers UNIMPLEMENTED.

## Blocked by

Depends on [[Contracts and core seams]], [[POC database and migrations]] and
[[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
