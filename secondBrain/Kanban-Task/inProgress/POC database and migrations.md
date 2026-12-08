---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[inProgress]]"
  - "[[vms_database_model]]"
---

----
## Goal

The smallest database the POC needs, with migrations that can be applied on a machine with no SDK
installed.

## Acceptance criteria

- [ ] Entities for the POC subset only: Site, Camera, CameraStream, RecordingSegment, Event, Clip,
      Snapshot, RetentionPolicy
- [ ] `events(event_id)` is unique, so an at-least-once delivery cannot create a duplicate row
- [ ] `recording_segments(camera_id, started_at)` and `events(camera_id, ts_utc)` indexed, and a
      playback lookup proven against a table seeded with a realistic row count
- [ ] WAL on, and a write under concurrent read does not throw "database is locked" in a test
- [ ] `dotnet ef migrations bundle` produces an executable that migrates a machine with no SDK
- [ ] Timestamps stored in a form that survives the move to PostgreSQL

## Scope

**In:** the EF Core model, migrations, the bundle, seeding for tests.

**Out:** the full 16-entity model in [[VMS database model]]. Rules, templates, config versions,
users and audit are not in the POC.

## Where the work happens

`src/EagleEyes.Data`

## Plan

- [ ] Model the POC subset, taking names from [[VMS database model]] so the two do not drift
- [ ] Decide and record how geometry is stored, and how timestamps are stored
- [ ] Add the three indexes above, then measure the playback lookup on a seeded table
- [ ] Produce the migration bundle and write down the command that applies it

## Model

Sonnet, with the index and timestamp decisions reviewed on Opus.

## Session log

-

## Blocked by

Depends on [[POC repo layout and CI]] and [[Contracts and core seams]].

## Links

- Related: [[VMS database model]], [[POC scope]], [[Stack Version Baseline]]
