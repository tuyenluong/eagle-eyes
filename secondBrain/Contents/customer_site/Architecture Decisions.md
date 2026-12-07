---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[architecture_decisions]]"
---

----

## Purpose

Record the decisions the on-site design rests on, so a note, a spec or a pull request can be checked
against them instead of re-arguing them.

The rest of this vault is reference knowledge: how cameras work, how to choose a vision task, how to
take a model from intake to retirement. That knowledge is general and outlives any one design. This
note is the opposite — it is specific, dated, and expected to change. When the two disagree, this
note wins for the current product, and the reference note stays as it is.

## Decisions

| # | Decision | Why | Detail |
|---|---|---|---|
| D1 | Two machines: a Windows VMS PC and a separate Ubuntu AI edge server | The VMS records and serves video on Windows; AI needs an NVIDIA GPU and a Linux toolchain | [[VMS Service]], [[GPU Workers Overview]] |
| D2 | Three streams per camera: main, sub, third | Recording, the wall grid and AI have different resolution and frame-rate needs; one stream cannot serve all three | [[CCTV Cameras]] |
| D3 | MediaMTX on the VMS PC is the only client of the cameras | Each stream is pulled once and fanned out; without it recorder, wall and AI each open their own connection and cheap cameras drop streams | [[Media Server]] |
| D4 | We record continuously ourselves, FFmpeg `-c copy` to a dedicated volume | The product is a VMS that records, not an AI box bolted onto someone else's NVR. Stream copy costs almost no CPU | [[Recorder]] |
| D5 | Two storage targets: a recording volume and an object store. No separate pre-event buffer | Pre- and post-event clips are cut backwards out of the 24/7 segments, so a second buffer would duplicate data | [[Clip Store]] |
| D6 | MQTT (Mosquitto) is the event bus, between the rules engine and every consumer | The notification service must be a consumer, never a router. If it sits on the path, losing it makes the VMS blind while AI is still running | [[Event Bus]] |
| D7 | The VMS database is the single source of truth for cameras, zones, rules and thresholds | Config is edited in the client, pushed to AI with a versioned `POST /config`, and the AI reports the version it runs | [[Local Config]], [[Rules Engine]] |
| D8 | Geometry is stored in a normalised 0–1 space | Changing a stream's resolution must not move a zone. Dahua analytics use 0–8192 and models use pixels; convert at the edges | [[Local Config]] |
| D9 | The analysis FPS is per-camera config: 5 fps for presence, 12–15 fps for counting and dwell | Below about 10 fps a tracker loses IDs on fast movement, and counts go wrong in a way customers notice | [[Frame Ingest]], [[Object Tracking]] |
| D10 | SQLite via EF Core for v1, PostgreSQL as the documented upgrade path | One machine, one database file. EF Core makes the provider swap cheap when a site outgrows it | [[VMS Service]] |
| D11 | gRPC server streaming between client and service; one client application, two screens | The same API still works when the client later runs on another machine. Named Pipes would not | [[VMS Client]] |
| D12 | The client never reads the recording volume; VMS Service serves segments over HTTP range | Disk permissions and user authorisation stay in one place | [[VMS Client]], [[Security and Network]] |
| D13 | Notification service is Python, FastAPI + Celery + Redis, on the AI server | Retry and dead-letter without blocking the bus | [[Notification Service]] |
| D14 | Cameras have no internet; MQTT uses TLS with an account per service; only the notification service reaches the WAN | A compromised connector must not be able to publish as the rules engine | [[Security and Network]] |
| D15 | Prometheus and Grafana collect from VMS Service, MediaMTX and the AI workers | A 24/7 system without measurement finds out it is broken when a customer phones | [[Observability]] |
| D16 | NTP across cameras, VMS PC and AI server; the overlay draws by frame timestamp / PTS | Without common time the overlay drifts and playback lands on the wrong moment | [[VMS Client]] |

## Superseded

Earlier notes in this vault described a different shape. These statements are no longer the design:

- A single on-prem Docker Compose stack per site. Superseded by D1.
- Two streams per camera, main for recording and sub for AI. Superseded by D2.
- Ingest connecting to each camera's RTSP URL directly. Superseded by D3.
- Continuous recording left to an existing NVR. Superseded by D4.
- A short rolling buffer per camera for pre-event footage. Superseded by D5.
- "MQTT or NATS, choose one." Superseded by D6.
- Local Config as a standalone module with its own file or database store. Superseded by D7.
- The open question on coordinate space. Closed by D8.

## Open questions

- MQTT topic layout, retention and QoS per topic
- Event schema versioning: how a consumer handles a field it does not know
- Segment length on the recording volume, traded against how precisely a clip can be cut
- How many cameras one VMS PC can carry, measured rather than estimated
- Whether the vendor SDK can sit behind the same model interface as YOLO, which is still unanswered
- Whether built-in camera analytics events are worth ingesting alongside the core engine
- Retention defaults and disk sizing for the first hardware SKU
- Legal confirmation of the Decree 13/2023/NĐ-CP handling for faces and plates

## Links

- Related: [[Customer Site Overview]], [[Security and Network]], [[Observability]]
- Reference knowledge this design draws on: [[Model Lifecycle]], [[Choosing a Task]]
