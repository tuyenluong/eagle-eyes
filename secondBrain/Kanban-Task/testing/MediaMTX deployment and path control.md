---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
  - "[[vms_service_stack]]"
---

----
## Goal

MediaMTX running as a service with a known configuration, and the backend able to add and remove a
camera path over its REST API, so one puller per camera is a fact rather than an intention.

## Acceptance criteria

- [ ] MediaMTX starts with the machine and survives a reboot
- [x] Adding a camera in the backend creates its paths; removing it removes them, with no orphan left
      after a backend restart
- [ ] Proven with the camera's own connection count that only one session reaches the camera no
      matter how many clients watch
- [ ] A camera that is unplugged and plugged back in reconnects without a backend restart
- [x] Credentials for the camera RTSP URL are not written into a file that lands in git

## As delivered

**9 new tests against a real MediaMTX v1.22.1 started by the test, on this Mac.** The whole suite is
128 passing, 0 failing. Nothing was mocked at the MediaMTX boundary.

Created: `deploy/mediamtx/mediamtx.yml` (REST API bound to `127.0.0.1:9997` only, RTSP over TCP on
`:8554`, RTMP/HLS/WebRTC/SRT/MoQ all off, read for loopback, nobody may publish, and **no camera
paths at all** because the backend owns them), `deploy/mediamtx/install-windows.ps1`, and
`backend/EagleEyes.Service/MediaServer/` with `MediaServerOptions`, `MediaMtxClient` (a typed
`HttpClient` implementing `IMediaServerControl`), `DesiredPaths` and `PathReconciler`.
`Program.cs` gained a `/health/media` endpoint; the existing `/health` is unchanged.

**Reconcile, running at startup and every 30 s:**

| Case | What it does |
|---|---|
| Path missing | Adds it |
| Present and correct | Leaves it alone |
| Present but wrong source URL or `sourceOnDemand` | Replaces it |
| In MediaMTX but not wanted, including a disabled camera | Deletes it as an orphan |
| MediaMTX unreachable | Logs a warning, retries next interval, never crashes the host |

The orphan test runs the real host with two paths, stops it, restarts it with one, and shows the
other deleted: the log line reads `removed orphans [beta]`. A second test shows that a MediaMTX
restart loses API-added paths and that the reconciler puts them back.

**Credentials.** They live in configuration keys `CameraCredentials:<cameraId>:Username` and
`...:Password`, supplied as environment variables or `dotnet user-secrets`. What is committed is a
`SourceUrl` with no user-info, and **the backend rejects a URL containing `user:pass@`**. A test
scans `appsettings.json` and everything under `deploy/mediamtx` and fails on `rtsp://...@` or on any
password or username key with a value; another test asserts the fake password never appears in the
MediaMTX process log. The session owner re-ran that scan by hand over `src` and `deploy`: nothing.
No real camera credential was used anywhere, and the test passwords exist only in test code.

**One MediaMTX behaviour worth knowing: it redacts credentials in its own API**, returning
`rtsp://<redacted>:<redacted>@...`. That made a correct path look wrong, so the comparison now
strips user-info from both sides. The consequence: **a changed password with an unchanged URL is not
detected.** The path has to be removed and re-added to apply it.

## Waiting to be tested

**Proven on this Mac:**

- Criterion 2, add, remove and no orphan after a backend restart: three tests against a real
  MediaMTX, including the full host restart.
- Criterion 5, credentials out of git: implemented, tested, and re-checked by hand.
- Health: reachable with path state, unreachable when nothing listens, and `/health/media` returning
  503 when MediaMTX is down and 200 when it is up.

**Unproven, and not provable on this machine:**

- **Criterion 1, starts with the machine and survives a reboot.** `install-windows.ps1` registers a
  boot-triggered scheduled task running as SYSTEM, restarted on failure. `mediamtx.exe` is not a
  Windows service binary, so a scheduled task was chosen over adding NSSM or WinSW. **The script has
  never been run.** To close this: install it on the Windows PC, reboot, and check `/v3/paths/list`
  answers.
- **Criterion 3, one session reaches the camera.** The mechanism is proven, but against a stand-in: a
  second MediaMTX that requires a login and counts RTSP sessions, fed by a looped ffmpeg publisher.
  Our MediaMTX pulled it, three ffmpeg clients read from ours, and the stand-in's session count was
  2 both before and after, the publisher plus exactly one puller. The test also waits until our
  MediaMTX reports at least 3 client sessions, so the three clients really were watching. **This is
  not a camera's own connection count**, which the criterion asks for and which may also include
  things like the camera's web UI.
- **Criterion 4, unplug and replug.** The same test kills the looped publisher, waits for
  `ready=false`, restarts it, and waits for `ready=true`, with no reconcile call and no backend
  restart. **A killed publisher is not an unplugged camera**: nothing here exercises a real camera's
  network behaviour, such as TCP timeouts when the cable is pulled, and the retry timing was not
  measured.

Both remaining items need the owner's two outstanding decisions: a Windows PC, and at least one real
camera.

## Three gaps in `IMediaServerControl`, left unchanged on purpose

The interface was workable and the agent was told to change nothing outside its own files.

1. **`MediaServerPath` cannot carry `sourceOnDemand`**, so detecting a wrong path needed an extra
   method on the concrete client. Suggest adding the field.
2. **No health method on the interface.** `GetHealthAsync` sits on the concrete class, but seam S3
   mentions health checks, so it probably belongs on the seam.
3. **Credentials do not fit the shape.** `MediaServerPath.SourceUrl` can never round-trip a camera's
   login, because MediaMTX redacts it on read.

Two smaller facts: **the path name is the camera's `StreamPath`**, lower-cased by `CameraId`, not the
camera Id, because the gRPC contract exposes them separately even though the seam comment says the id
is also the path name. And **MediaMTX must be dedicated to Eagle-Eyes**, since anything unwanted gets
deleted; the built-in `all_others` path and names starting with `~` are skipped.

## Scope

**In:** the MediaMTX configuration, the REST client behind `IMediaServerControl`, reconnect and
health checks.

**Out:** ONVIF discovery and setting encoder parameters. Cameras are configured by hand for the POC.

## Where the work happens

`deploy/mediamtx`, and the `IMediaServerControl` implementation in `backend/EagleEyes.Service`

## Plan

- [x] Pin MediaMTX to the version in [[Stack Version Baseline]] and keep the config in the repo
- [x] Implement add, remove, list and health against the REST API; no shelling out
- [x] Reconcile on startup: what the config says versus what MediaMTX has, and fix the difference
- [ ] Verify the single-puller claim from the camera side, not from our own logs

## Model

Sonnet.

## Session log

- 12:06 · STARTED · Sonnet, owning `deploy/mediamtx`, `src/EagleEyes.Service/MediaServer` and its tests only. Explicitly told: keep RTSP credentials in environment variables or user-secrets, put no credential and no credential-shaped placeholder in a committed file, and invent no real-looking credential anywhere.
- 12:32 · DONE · Built and tested against a real MediaMTX, finished 36 minutes inside its deadline. The first full run had 4 failures, all fixed in code or test rather than hidden: MediaMTX redacting credentials in its API made a correct path report as updated, a lint regex matched an empty `pass:` key, and a test asserted the word "secret" was absent from a message containing "user-secrets". The `NU1510` warning about `Microsoft.Extensions.Http` was fixed by removing the explicit reference, since the Web SDK already provides it.
- 12:34 · DONE · VERIFIED by the session owner: full suite re-run, **total 128, failed 0**; a hand-written scan for `rtsp://...@` and for password values across `src` and `deploy` found nothing; and `git status` is clean of the stray `auto.crt`/`auto.key` pair that MediaMTX writes into its working directory, which the agent flagged after creating and deleting one during an early manual check.
- 12:39 · TESTING · Card goes to Testing, not Done. Two of the five criteria, the reboot and the real-camera single-puller check, were implemented and exercised against stand-ins but cannot be demonstrated on a Mac with no camera attached. Criterion 4 is in the same position. Nothing was marked complete on a stand-in's word.

## Blocked by

Nothing is blocking the code; it is built and the buildable half is tested. What is missing is
hardware: a Windows PC for the boot test, and one real camera for the single-puller and replug
checks. Both are the owner's to supply, which is why this sits in Testing rather than Blocked.

## Links

- Related: [[POC scope]], [[Architecture Decisions]], [[Hardware Sizing]]
