---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[vms_service]]"
---

----

## Purpose

Run the site's core logic on the VMS PC as a .NET Worker Service. It owns cameras, recording control, configuration, event storage and clip cutting. It keeps running when the VMS Client is closed.

## Responsibilities

- Discover cameras with WS-Discovery (UDP 3702, Hello and Bye messages). When multicast is blocked, fall back to an IP range scan.
- Match devices by endpoint UUID, MAC address or serial number. Never match by IP address, because IPs change.
- Configure cameras over ONVIF: `GetProfiles`, `GetStreamUri`, `SetVideoEncoderConfiguration`.
- Control [[Media Server]] (MediaMTX) over its REST API: add and remove paths, set `sourceOnDemand`.
- Own the VMS database: cameras, zones, lines, ignore areas, rules and thresholds. This is the single source of truth (D7).
- Push effective config to the AI server with `POST /config`, versioned. Read the `config_version` the AI server reports back in its heartbeat.
- Subscribe to the MQTT bus, persist every event and link it to its recording and clip.
- Cut pre-event and post-event clips out of the 24/7 segments in [[Recorder]] and write them to the object store (D5).
- Serve host-side API calls to the VMS Client over gRPC server streaming (D11).
- Serve recorded segments to the VMS Client over HTTP range requests (D12).
- Run BackgroundService jobs: health checks, retention, clip export.

## Inputs / outputs

- In: ONVIF and WS-Discovery responses from cameras; MQTT events from the rule engine; requests from [[VMS Client]] over gRPC; heartbeats from the AI server.
- Out: MediaMTX paths and REST calls; `POST /config` to the AI server; event rows and clip files in the object store (MinIO); segment streams over HTTP range; gRPC stream updates to [[VMS Client]].

## Interfaces / tech choices

- .NET Worker Service, installed as a Windows Service
- Database: SQLite via EF Core for v1 (D10). PostgreSQL is the upgrade path when a site needs more than one machine.
- Client API: gRPC server streaming
- Event bus: MQTT with Mosquitto, TLS, one account for this service ([[Event Bus]])
- Object store: MinIO (S3 API) for snapshots and clips
- Coordinates stored normalised 0–1 (D8)

## Key design decisions

- VMS Service is the only writer of the VMS database. The AI server keeps a copy of config, never the source.
- Config is versioned. The AI server reports the version it runs, so drift is visible without logging in.
- Pre-event and post-event footage is cut backwards from the 24/7 segments. There is no separate pre-event buffer.
- Event storage is at-least-once and idempotent on `event_id`. A redelivered event must not create a second row.
- Playback uses HTTP range requests, so disk access and user authorisation stay in this service.
- Timestamps use NTP-synced clocks, so the client overlay and playback align (D16).

## Open questions

- Retention policy defaults: how many days of 24/7 main stream a typical site needs at 4 MP and H.265 on the chosen disk size.
- Clip cut precision when segments are long: how much pre-roll and post-roll to cut from a segment boundary.
- Behaviour on VMS PC reboot: how the service resumes the MediaMTX paths and the FFmpeg jobs without losing a segment.
- SQLite write contention at the expected event rate across many cameras.
- Whether the ONVIF SetVideoEncoderConfiguration calls need a camera reboot on all target models.

## Links

- Upstream: [[CCTV Cameras]] (ONVIF, Dahua HTTP API), [[Event Bus]] (rule events), [[Local Config]]
- Downstream: [[Media Server]], [[Recorder]], [[VMS Client]], [[Clip Store]], [[Frame Ingest]] (config push), [[Notification Service]] (via the bus only)
- Related: [[Rules Engine]], [[System Connectors]], [[Security and Network]], [[Observability]], [[Customer Site Overview]]
