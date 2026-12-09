---
Creation_date: 2026-12-08 02:30
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
Priority: 13
---

----

## Goal

A single monolithic VMS backend plus the WPF client, running against 8 real cameras for 72 hours
without a gap, proving the five things that would be expensive to discover late.

## Acceptance criteria

The POC is finished when all five of these are demonstrated, not when the feature list is ticked.

- [ ] **Recording holds.** 8 cameras recorded continuously for 72 hours. The segment index shows no
      unexplained gap. Any gap that exists is visible in the timeline, not silent.
- [ ] **The camera wall holds.** 9 sub-stream tiles decoded at once with GPU decode on, with CPU and
      GPU use measured and written down, not described as "smooth".
- [ ] **A clip can be cut backwards out of the 24/7 segments** within a stated accuracy, in seconds.
      This is what D5 rests on; if it cannot be done cleanly, the no-pre-buffer decision is wrong and
      better found now.
- [ ] **Playback lands on the right moment.** Seek to a timestamp from the alarm list and the frame
      matches, with NTP running on every box (D16).
- [ ] **An event from outside arrives, is stored, and draws.** Published over MQTT in our schema by a
      fake publisher standing in for the AI provider, stored idempotently, clip cut, box drawn on
      playback by `ts_utc`/`pts`.
- [ ] Retention deletes the oldest segments when the volume hits its cap, so the POC does not fill
      the disk and stop by itself.

## Scope

**In — the POC feature list:**

- Add a camera by RTSP URL by hand, with its main and sub stream
- Create and remove MediaMTX paths over its REST API
- One FFmpeg process per camera, `-c copy`, segments on a dedicated volume
- Segment index in SQLite, with the time lookup playback needs
- Camera wall on the sub stream, 9 tiles, GPU decode
- Fullscreen on the main stream
- Playback by time over HTTP range from the backend
- MQTT consumer for events, idempotent on `event_id`
- Clip and snapshot cut out of the segments on an event, written to the local filesystem behind an
  S3-shaped interface
- Alarm list: events, open the clip, draw the box on playback
- Retention by age and by size
- A fake AI publisher: a small script that publishes events in our schema, so everything can be
  built and tested before a provider exists

**Out — deliberately, and each for a reason:**

- Users, roles and login. Leave the seam in the gRPC call; do not build it. It proves nothing the
  POC is for.
- ONVIF discovery and `SetVideoEncoderConfiguration`. Fiddly, vendor-specific, and not a risk that
  kills the product. Configure cameras by hand for the POC.
- Config versioning and `POST /config`. Nothing to push to yet.
- MinIO. The filesystem behind an S3-shaped interface is enough; swap it when the interface has
  proved stable.
- Notification service, Zalo OA, FCM, SMTP. A separate product surface.
- Prometheus and Grafana. A health endpoint and structured logs are enough at this size.
- PostgreSQL, multi-site, the edge agent.
- Scene templates and rule editing in the UI. The POC's rules come from a config file.
- **Hosting the backend inside the WPF client process.** Asked and rejected, see D19. The gain is one
  less process to start during development; the cost is that recording dies with the window, with a
  Windows log-off, with an unhandled UI exception, and during every client update. It also makes a
  second client impossible, including the common case of demoing from a laptop. The POC runs about 11
  processes either way (1 MediaMTX, 8 FFmpeg, 1 backend, 1 client), so merging removes one of eleven
  and takes the product's one hard requirement with it.
  The real want behind the question — one thing to start — is answered instead by building the
  backend as a `Microsoft.Extensions.Hosting` worker that runs as a console in development and as a
  Windows service in production, with the client connecting over gRPC on localhost either way.

## Where the work happens

- Repo: the code repo, not this vault
- Related notes: [[VMS Service Stack]], [[VMS Client Stack]], [[VMS database model]], [[Integration Contract]], [[Hardware Sizing]], [[Architecture Decisions]]
- Anything outside this machine this touches: nothing, as long as the POC stays on the bench. The
  moment it records a real site, faces and plates are personal data under Decree 13/2023/NĐ-CP, see
  [[Security and Network]].

## Plan

- [ ] Settle the three stack cards first; this card builds what they decide
- [ ] One .NET process for the backend. "Monolith" means one backend process, not one binary:
      MediaMTX and FFmpeg are separate processes no matter what, and the WPF client is a second
      application
- [ ] Keep four boundaries as interfaces inside the monolith, even though nothing crosses a process:
      the AI adapter, the object store, the media server control, and the recorder. These are the
      four seams most likely to be replaced, and an interface costs nothing today
- [ ] Build the fake AI publisher first, so the event path can be exercised from day one
- [ ] Record the measured numbers in the note as they come in; a POC that proves nothing measurable
      has not finished

## Model

Opus for the recording and clip-cutting path and for the camera wall, because those are the two
places this design can be wrong in a way that is expensive later. Sonnet for the rest of the build.
Haiku for scaffolding and test data.

## Session log

Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

-

## Blocked by

The owner, for two things: access to real cameras and a machine to run 72 hours on, and confirmation
that the POC stays on the bench rather than at a customer site.

## Links

- Related: [[VMS Service stack decision]], [[VMS Client stack decision]], [[VMS database model]], [[Choose the AI provider]]
