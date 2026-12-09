---
Creation_date: 2026-12-08 01:15
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[vms_database_model]]"
Priority: 7
---

----

## Goal

The VMS database has a written model — tables, columns, keys and relations — recorded in
`secondBrain/Contents/techstack/VMS Database Model.md` and drawn as an entity diagram on a live
Excalidraw collab board whose share link is kept in the note.

## Acceptance criteria

- [ ] Every entity in `## Plan` is either in the model or listed with a reason it was left out
- [ ] Every table has a primary key, and every foreign key names the table it points at
- [ ] `events` is idempotent on `event_id` by a unique index, not by application code (D7, [[Event Bus]])
- [ ] All geometry is stored in normalised 0–1 space (D8), and the note says in which format
- [ ] All timestamps are UTC, and the note says which column type SQLite uses for them
- [ ] The diagram is on a live Excalidraw collab room, and the full share link including the room key is written in the note
- [ ] The diagram and the note agree; where they differ, the note wins and the diagram is fixed
- [ ] Follows the vault note format and is written in English

## A schema now exists, and this note does not

Read this before writing the full model. [[POC database and migrations]] is Done, and the POC subset
is implemented in `backend/EagleEyes.Data/Entities.cs` and `EagleEyesDbContext.cs` with a migration and
18 tests behind it. The agent that built it looked for this note, did not find it, and took names
from the Integration Contract, `vms.proto`, the VMS Service note, the Clip Store note, D2 and D16
instead.

So the 8 POC tables are now the de facto model. When the full 16-entity model is written, **align
this note to that schema rather than the other way round**, unless there is a reason to change it,
because code and migrations already depend on it. The card's own open points list the places where a
name or a nullability was a judgement call: `module_id_version`, the `pts` timebase, a nullable
`clip_ref`, the foreign key that refuses an event from an unregistered camera, clips and snapshots
pointing at the provider's `event_id` rather than the surrogate key, and the absence of any
`analysis_fps` column even though D9 makes it per-camera config.

## The POC schema as it is in code, 2026-12-08

Read from `backend/EagleEyes.Data/Entities.cs` and `EagleEyesDbContext.cs`, not from memory. Tables are
snake_case plural; only the keys and the columns that carry a decision are shown.

```mermaid
erDiagram
  SITES ||--o{ CAMERAS : has
  SITES ||--o{ RETENTION_POLICIES : has
  CAMERAS ||--o{ CAMERA_STREAMS : "main, sub, third"
  CAMERAS ||--o{ RECORDING_SEGMENTS : records
  CAMERAS ||--o{ EVENTS : "FK refuses an unknown camera"
  EVENTS ||--o{ CLIPS : "by event_id, not by id"
  EVENTS ||--o{ SNAPSHOTS : "by event_id, not by id"

  SITES {
    string site_id PK
    string name
    text created_at "UTC text, microseconds"
  }
  CAMERAS {
    string camera_id PK
    string site_id FK
    string endpoint_uuid "unique, nullable"
    string mac_address "nullable"
    string serial_number "nullable"
    bool enabled
  }
  CAMERA_STREAMS {
    long camera_stream_id PK
    string camera_id FK
    string kind "main|sub|third, unique per camera"
    string rtsp_url
    int width
    int height
  }
  RECORDING_SEGMENTS {
    long recording_segment_id PK
    string camera_id FK
    string path
    text started_at "indexed with camera_id"
    text ended_at "nullable until the segment closes"
    long size_bytes
  }
  EVENTS {
    long id PK "surrogate"
    string event_id UK "ux_events_event_id"
    string camera_id FK
    string rule_id "nullable"
    string module_id_version "the @ lives in the value"
    string event_class
    string zone_id "nullable"
    text ts_utc "indexed with camera_id"
    long pts "nullable, whole microseconds, timebase still open"
    double confidence
    double bbox_left "0-1, CHECK constrained"
    double bbox_top "0-1"
    double bbox_right "0-1"
    double bbox_bottom "0-1"
    string clip_ref "nullable"
    uint schema_version
    text received_at "arrival, kept apart from frame time per D16"
  }
  CLIPS {
    long clip_id PK
    string event_id FK
    string camera_id
    string object_key UK
    text started_at
    text ended_at
    long size_bytes
  }
  SNAPSHOTS {
    long snapshot_id PK
    string event_id FK
    string object_key UK
    text captured_at
    long size_bytes
  }
  RETENTION_POLICIES {
    long retention_policy_id PK
    string site_id FK
    string target "unique per site"
    int max_age_days
    long max_size_bytes "nullable"
  }
```

Three things in that diagram are decisions rather than shapes, and they are the ones to argue with
first: `events.camera_id` is a foreign key, so an event from an unregistered camera is **refused**
rather than stored; clips and snapshots hang off the provider's `event_id` rather than the surrogate
`id`; and every instant is fixed-width UTC **text** to microseconds, chosen so it sorts
chronologically in SQLite and casts straight to `timestamptz` in PostgreSQL.

## Scope

- In: the schema of the VMS database on the Windows VMS PC — the single source of truth for cameras,
  zones, rules, config versions, events, the segment index, clips and users
- Out: the AI server's local copy of config (it is a copy, never the source, see [[Local Config]]);
  the notification service's own state; anything in the object store beyond the keys the VMS records

## Where the work happens

- Repo or vault path: `secondBrain/Contents/techstack/VMS Database Model.md`
- Excalidraw: a new live collab room, created in the browser with `openbot_browser`
- Related notes: [[VMS Service]], [[Local Config]], [[Event Bus]], [[Rules Engine]], [[Recorder]], [[Clip Store]], [[Security and Network]], [[Architecture Decisions]]
- Anything outside this machine this touches: **yes — the Excalidraw collab room is a public URL.**
  Anyone holding the link can read and edit the board. Put no credentials, no customer names and no
  site addresses on it. Before creating a second room, check the note for a room that already
  exists; a duplicate board is how two versions of a schema start.

## Plan

Start from this entity list, taken from the design notes. Do not invent entities before these are
placed.

- [ ] **Site** — one row in v1, kept so a second site does not need a migration of every table
- [ ] **Camera** — identity by endpoint UUID, MAC or serial, never by IP ([[VMS Service]])
- [ ] **CameraStream** — one row per stream kind: main, sub, third (D2), with resolution, fps, codec and the MediaMTX path
- [ ] **Credential** — ONVIF accounts, encrypted at rest, never in the camera row ([[Security and Network]])
- [ ] **Geometry** — zones, lines and ignore areas. Decide: one table with a kind column, or three tables. Normalised 0–1 (D8)
- [ ] **SceneTemplate** — object classes, default rules, test pack, acceptance criteria ([[Rules Engine]])
- [ ] **Rule** — zone + class + time window + dwell + action + threshold + analysis fps (D9). Decide how a per-camera override is stored: a nullable template link, or a separate override table
- [ ] **ConfigVersion** — an immutable snapshot of the effective config plus its version number, so `POST /config` and the heartbeat can be compared (D7)
- [ ] **AiNode** — the AI server's hostname, last heartbeat, and the `config_version` it reports running
- [ ] **Event** — the full bus schema: `event_id, camera_id, rule_id, module_id, module_version, class, zone_id, ts_utc, pts, confidence, bbox, clip_ref`, plus acknowledgement columns. `event_id` is the dedupe key
- [ ] **RecordingSegment** — the segment index: camera, file path, start, end, size. This is what a playback request searches, so its index on (camera, start) decides whether playback is usable
- [ ] **Clip** and **Snapshot** — object keys in MinIO, linked to the event, with the pre/post window actually used
- [ ] **RetentionPolicy** — separate rows for the recording volume and the object store (D5), by age and by size
- [ ] **User**, **Role** — login and role-based access, enforced in the service (D14)
- [ ] **AuditLog** — who changed which config and when. [[Local Config]] requires an audit trail, so this is not optional

Then decide and write down:

- [ ] How geometry is stored: a JSON column of normalised points, or a point table per vertex. Say which, and why
- [ ] Which columns carry money-and-blood indexes: `events(event_id)` unique, `events(camera_id, ts_utc)`, `recording_segments(camera_id, started_at)`
- [ ] How timestamps are stored in SQLite so that PostgreSQL later reads them the same way (D10)
- [ ] Whether events and the segment index belong in the same SQLite file as config. They have very different write rates, and SQLite has one writer — this is the open question in [[VMS Service]] about write contention
- [ ] Soft delete or hard delete for cameras that are removed but still have events pointing at them

Then draw it:

- [ ] Open a new Excalidraw live collab room and draw the entity diagram: one box per table with its
      columns, keys marked, relations as arrows with cardinality
- [ ] Back the board up to a local `.excalidraw.json` file before and after drawing, and reload the
      room afterwards to confirm the edits really reached the server, not just the local canvas
- [ ] Write the share link into the note

## Model

Opus. This is schema design under constraints that are already fixed — idempotency, config
versioning, normalised geometry, one SQLite writer — and a wrong key or a missing index here is
expensive to undo once a site is recording. The Excalidraw drawing itself is mechanical once the
model is settled and can go to Sonnet.

## Session log

Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

-

## Blocked by

Nothing. Where a choice needs the owner, record both options and the trade-off in the note rather than
guessing.

## Links

- Related: [[Stack Version Baseline]], [[VMS Service stack decision]], [[VMS Client stack decision]]
