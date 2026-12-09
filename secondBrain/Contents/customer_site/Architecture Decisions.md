---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-10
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

**Source of truth since 2026-12-10.** The architecture design now lives on the Miro board
"Kiến trúc VMS Desktop C# + AI Python" (private, link in the agent instructions, not here). When
that board and this note disagree, the board wins and this note is brought in line, with one
exception chosen by `<OWNER>`: D17 and D18 stay as written even though the board draws the AI
server's internals (see D17).

## Decisions

| # | Decision | Why | Detail |
|---|---|---|---|
| D1 | Two machines: a Windows VMS PC and a separate Ubuntu AI edge server | The VMS records and serves video on Windows; AI needs an NVIDIA GPU and a Linux toolchain | [[VMS Service]], [[GPU Workers Overview]] |
| D2 | Three streams per camera: main, sub, third | Recording, the wall grid and AI have different resolution and frame-rate needs; one stream cannot serve all three | [[CCTV Cameras]] |
| D3 | MediaMTX on the VMS PC is the only client of the cameras | Each stream is pulled once and fanned out; without it recorder, wall and AI each open their own connection and cheap cameras drop streams | [[Media Server]] |
| D4 | **Revised 2026-12-10.** Who records is a per-site setting, `Recording Mode`, overridable per camera: **VMS** (default: we record continuously, FFmpeg `-c copy` to a dedicated volume), **NVR** (the site's existing Dahua / Hikvision NVR records 24/7, our Recorder is off for that camera), **Hybrid** (the NVR records 24/7, we keep event clips and the cameras marked important). Changing the mode never touches the client, the AI side or MQTT | A site that already owns an NVR will not throw it away, and at a large site our own 24/7 volume runs to hundreds of TB. Recording ourselves stays the default because stream copy costs almost no CPU and keeps playback and clips under our control | [[Recorder]], [[NVR Adapter]] |
| D5 | Two storage targets: a recording volume and an object store. No separate pre-event buffer | Pre- and post-event clips are cut backwards out of the 24/7 segments, so a second buffer would duplicate data | [[Clip Store]] |
| D5h | **Added 2026-12-10, for Hybrid.** A Hybrid camera that is not marked important still runs our Recorder, with a retention age of minutes instead of days: a short ring of the same fMP4 segments. Clips are cut out of that ring exactly as in VMS mode and promoted to the object store; the ring itself is never kept. When the NVR's stream limit leaves no room for that pull, the clip is fetched from the NVR by time instead (ONVIF Profile G replay or the vendor SDK) | Hybrid has no 24/7 segments of our own, so D5's "cut backwards" has nothing to cut from. A ring reuses the Recorder, the retention pass and the measured clip cutter (D5v) unchanged, so it is not the second buffer D5 rejects. Fetching from the NVR alone would make every pre-event clip depend on Profile G support that varies by model and firmware | [[Clip Store]], [[Recorder]], [[NVR Adapter]] |
| D5v | D5 is MEASURED, 2026-12-08. Cutting backwards out of on-disk segments was never late in 44 cuts; worst case is bounded at `-(keyframe interval - 1 frame)`. Settings: keyframe interval 2 s, segment length 60 s, cut with `-c copy` asking for `event_time - 2 s`. **Caveat:** the 2.5 % storage saving of a 2 s over an 8 s keyframe interval was measured on synthetic high-motion content, so it is a LOWER bound; one measurement on real footage is needed before the keyframe interval is frozen. Accuracy is content-independent and does not need redoing. **Condition:** never resolve an event time through the `segment` muxer's `segment_list`, which carries a measured constant two-frame bias | [[Spike clip cut accuracy]], [[Recorder and segment index]] |
| D6 | MQTT (Mosquitto) is the event bus, between the rules engine and every consumer. **Amended 2026-12-10:** an HTTPS webhook into VMS Service is accepted as the fallback path for an AI server that cannot publish to MQTT (JSON in our event schema, optionally with a snapshot). It enters the same ingest as MQTT, is idempotent on `event_id` the same way, and VMS Service republishes every webhook event onto the bus | The notification service must be a consumer, never a router. If it sits on the path, losing it makes the VMS blind while AI is still running. Republishing keeps the bus the one place every other consumer (notifications, BMS) listens to, whichever way the event came in | [[Event Bus]], [[Integration Contract]] |
| D7 | The VMS database is the single source of truth for cameras, zones, rules and thresholds | Config is edited in the client, pushed to AI with a versioned `POST /config`, and the AI reports the version it runs | [[Local Config]], [[Rules Engine]] |
| D8 | Geometry is stored in a normalised 0–1 space | Changing a stream's resolution must not move a zone. Dahua analytics use 0–8192 and models use pixels; convert at the edges | [[Local Config]] |
| D9 | The analysis FPS is per-camera config: 5 fps for presence, 12–15 fps for counting and dwell | Below about 10 fps a tracker loses IDs on fast movement, and counts go wrong in a way customers notice | [[Frame Ingest]], [[Object Tracking]] |
| D10 | SQLite via EF Core for v1, PostgreSQL as the documented upgrade path | One machine, one database file. EF Core makes the provider swap cheap when a site outgrows it | [[VMS Service]] |
| D11 | gRPC server streaming between client and service; one client application, two screens | The same API still works when the client later runs on another machine. Named Pipes would not | [[VMS Client]] |
| D12 | The client never reads the recording volume; VMS Service serves segments over HTTP range. **Amended 2026-12-10:** a playback router in VMS Service picks the source per camera and time range: our segments (VMS), the NVR (NVR), or both stitched by time (Hybrid). NVR footage is fetched by the service (Profile G replay or vendor SDK, `-c copy`) into a short-lived fMP4 cache and served over the same HTTP range endpoint. The client never talks to the NVR | Disk permissions and user authorisation stay in one place, and the client keeps one playback path whatever the Recording Mode | [[VMS Client]], [[Security and Network]], [[NVR Adapter]] |
| D13 | Notification service is Python, FastAPI + Celery + Redis, on the AI server | Retry and dead-letter without blocking the bus | [[Notification Service]] |
| D14 | Cameras have no internet; MQTT uses TLS with an account per service; only the notification service reaches the WAN | A compromised connector must not be able to publish as the rules engine | [[Security and Network]] |
| D15 | Prometheus and Grafana collect from VMS Service, MediaMTX and the AI workers | A 24/7 system without measurement finds out it is broken when a customer phones | [[Observability]] |
| D16 | NTP across cameras, VMS PC and AI server; the overlay draws by frame timestamp / PTS | Without common time the overlay drifts and playback lands on the wrong moment | [[VMS Client]] |
| D17 | The AI server software is bought from a provider, not built. We build the VMS and own the boundary only. **Kept by `<OWNER>` on 2026-12-10** although the Miro board draws the AI server's internals (YOLO, ByteTrack, rule engine, FastAPI): read those boxes as what the provider's product must do, not as our build plan | Detection and tracking are a commodity; the VMS, the recording and the operator experience are the product | [[Integration Contract]] |
| D18 | A thin adapter sits at the AI boundary and translates the provider's output into our event schema | Without it the provider's field names reach the database, the gRPC contract and the client, and the provider stops being replaceable | [[Integration Contract]] |
| D20 | **Added 2026-12-10.** An NVR Adapter inside VMS Service talks to an existing NVR: discovery, channel import and mapping to our cameras, live RTSP URI per channel, recording search and playback, disk and channel health, clock offset. ONVIF Profile S/G is the default; the Dahua and Hikvision SDKs are optional per-vendor plugins, enabled only where the customer has that vendor's NVR. A channel beyond the NVR's stream limit is pulled by MediaMTX straight from the camera (per-camera setting) | ONVIF works across vendors but its Profile G support differs by model and firmware; the vendor SDKs do more, but carry redistribution terms that must be checked before they ship inside an installer, so they cannot be the default | [[NVR Adapter]], [[Media Server]] |
| D19 | The backend never runs inside the VMS Client process, not even for the POC. It is a Windows service that can also be started as a console for development | Recording has to survive a closed window, a logged-off user, a crashed UI and a client update. A desktop application only lives inside an interactive Windows session | [[VMS Service]], [[VMS Client]] |

## Superseded

Earlier notes in this vault described a different shape. These statements are no longer the design:

- A single on-prem Docker Compose stack per site. Superseded by D1.
- Two streams per camera, main for recording and sub for AI. Superseded by D2.
- Ingest connecting to each camera's RTSP URL directly. Superseded by D3.
- Continuous recording left to an existing NVR. Superseded by D4 on 2026-12-07, then brought back on
  2026-12-10 as one of three Recording Modes (D4 revised). It is an option per site, not the design.
- A short rolling buffer per camera for pre-event footage. Superseded by D5.
- "MQTT or NATS, choose one." Superseded by D6.
- Local Config as a standalone module with its own file or database store. Superseded by D7.
- The open question on coordinate space. Closed by D8.
- Building the AI edge server ourselves. Superseded by D17 on 2026-12-08. [[Frame Ingest]],
  [[Rules Engine]] and the whole of `gpu_inference_workers/` stay in the vault as reference
  knowledge — they describe how this kind of system works, and they are what the provider is
  judged against — but they are no longer a build plan. Where a rule or a threshold in those notes
  cannot be expressed in the provider's product, that gap is a procurement question, not a backlog
  item.

## Open questions

- MQTT topic layout, retention and QoS per topic
- Event schema versioning: how a consumer handles a field it does not know
- Segment length on the recording volume, traded against how precisely a clip can be cut
- How many cameras one VMS PC can carry, measured rather than estimated
- Which AI provider, and whether their rule engine is strong enough to keep rules on their side. If
  it is not, the rule engine moves to us and they deliver raw detections — a different product shape
  ([[Integration Contract]])
- Whether the vendor SDK can sit behind the same model interface as YOLO, which is still unanswered
- Whether built-in camera analytics events are worth ingesting alongside the core engine
- Retention defaults and disk sizing for the first hardware SKU
- Legal confirmation of the Decree 13/2023/NĐ-CP handling for faces and plates
- Which NVR models actually answer ONVIF Profile G search and replay well enough for D12's playback
  router, measured on the hardware rather than read from a datasheet
- Whether the Dahua and Hikvision SDKs may be redistributed inside our installer (D20)
- How "important camera" is chosen in Hybrid: by hand in the client, or by a rule
- WS-Discovery is multicast and does not cross the camera VLAN (D14) without a relay; discovery may
  need a manual IP list instead

## Links

- Related: [[Customer Site Overview]], [[Security and Network]], [[Observability]]
- Reference knowledge this design draws on: [[Model Lifecycle]], [[Choosing a Task]]
