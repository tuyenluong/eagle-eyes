---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[done]]"
  - "[[vms_database_model]]"
---

----
## Goal

The smallest database the POC needs, with migrations that can be applied on a machine with no SDK
installed.

## Acceptance criteria

- [x] Entities for the POC subset only: Site, Camera, CameraStream, RecordingSegment, Event, Clip,
      Snapshot, RetentionPolicy
- [x] `events(event_id)` is unique, so an at-least-once delivery cannot create a duplicate row
- [x] `recording_segments(camera_id, started_at)` and `events(camera_id, ts_utc)` indexed, and a
      playback lookup proven against a table seeded with a realistic row count
- [x] WAL on, and a write under concurrent read does not throw "database is locked" in a test
- [x] `dotnet ef migrations bundle` produces an executable that migrates a machine with no SDK
- [x] Timestamps stored in a form that survives the move to PostgreSQL

## As delivered

**8 tables, 18 tests, all green.** `src/EagleEyes.Data`: `Entities.cs`, `EagleEyesDbContext.cs`,
`EagleEyesDb.cs`, `DesignTimeFactory.cs`, `Migrations/20261208052938_InitialPocSchema`, `README.md`.
Tests in `tests/EagleEyes.Data.Tests`. `dotnet-ef` 11.0.0 pinned in `.config/dotnet-tools.json`.

**Playback lookup, measured on a seeded table.** The query is the last segment with
`started_at <= T` for one camera. 500 indexed lookups and 100 unindexed, random camera and instant,
each result checked to actually cover the instant.

| Scale | Rows | With index, median / p99 / max | Without index, median / p99 / max |
|---|---|---|---|
| 72 h | 34,560 segments | 0.035 / 0.044 / 1.041 ms | 1.468 / 3.309 / 3.309 ms |
| 30 days | 345,600 segments | ~0.07 / ~0.09 ms | 15.381 / 20.907 / 20.907 ms |

The plans are asserted, not eyeballed: `SEARCH recording_segments USING INDEX
ix_recording_segments_camera_id_started_at` with the index, and `SCAN recording_segments | USE TEMP
B-TREE FOR ORDER BY` after dropping it. The row count is the Recorder note's own example: 8 cameras,
72 h, 60 s segments. The numbers above are from the session owner's own test run, not from the
agent's report.

**`events(event_id)` is unique** as an alternate key, `ux_events_event_id`, so an at-least-once
delivery cannot create a duplicate row.

**Timestamps.** TEXT, fixed-width UTC, `yyyy-MM-ddTHH:mm:ss.ffffffZ`, 27 characters, microseconds.
EF's default SQLite text was rejected because it trims trailing zeros and therefore does not sort
chronologically; a test checks the stored text sorts correctly. Integer microseconds were rejected
because PostgreSQL can cast this text to `timestamptz` without changing a value. `received_at` is
kept separate from frame time, per D16.

**Geometry.** Four normalised 0-1 double columns with a CHECK constraint, and a test confirms an
out-of-range bbox is refused. No JSON blob, no SQLite-specific type.

**What WAL does and does not fix, measured.** A control in rollback-journal mode with
`busy_timeout=0` fails with "database is locked", which proves the test shape can fail. The same
shape under WAL commits. 4 readers polling while 1 writer commits 2,000 events: no exception, final
count 2000, and each reader is required to have seen more than 5 distinct counts so the reads
provably landed mid-write. **But two writers still queue:** with writer A holding `BEGIN IMMEDIATE`
and `busy_timeout=0`, writer B fails immediately; with the 5000 ms timeout it waits and succeeds.
WAL removes reader-versus-writer blocking only, so the busy timeout is required and the service sets
it on every connection.

**The bundle runs with no SDK.** `dotnet ef migrations bundle --self-contained -r osx-arm64` gave a
118,986,915-byte executable, run under `env -i PATH=/usr/bin:/bin` where `which dotnet` reports "not
found": first run applied the migration and exited 0, second run reported "already up to date". The
migrated file has all 8 tables and `__EFMigrationsHistory`. `-r win-x64` also built, 114,732,372
bytes, and `file` confirms a Windows PE32+ console executable, but **it was not executed, because
there is no Windows machine here.** The mechanism is proven; running that one file on the target is
a deployment check, written into the carry-over.

## Open points, as delivered

1. **[[VMS database model]] does not exist.** It is an unchecked card with no note behind it, so
   names came from the notes that do exist: the Integration Contract, `vms.proto`, the VMS Service
   note, the Clip Store note, D2 and D16. When the full 16-entity model is written it may disagree
   on the entities the event schema does not cover. Fix the model note to this schema, not the other
   way round, unless there is a reason.
2. **`pts` has no stated timebase** anywhere in the contract. Stored as whole microseconds. Same
   open decision as the one already recorded in [[Contracts and core seams]].
3. **`events.clip_ref` is nullable.** The Clip Store note says every event carries one; the VMS
   Service note and seam S6 allow it to be empty. The looser reading won.
4. **`events.camera_id` has a foreign key to `cameras`**, so an event from an unregistered camera is
   REFUSED rather than stored. That is a deliberate choice with a consequence: the MQTT consumer
   must register a camera before its events can land.
5. **Clips and snapshots reference `events.event_id`**, the provider's key, not the surrogate `id`.
6. **No `analysis_fps` column**, despite D9 making it per-camera config, because no note states where
   it lives. Left out rather than guessed.
7. **The service must open the database only through `EagleEyesDb.Options(path)`.** A raw
   `DbConnection.Open()` bypasses the interceptor and gets `busy_timeout=0`. That mistake already
   cost one test failure during this session.
8. **PostgreSQL move is documented, not done**, in `src/EagleEyes.Data/README.md`: swap the provider,
   generate a fresh Npgsql migration set because the SQLite migrations are not portable as written,
   cast each timestamp column, drop the pragmas and the interceptor, copy the data, reset the
   sequences, re-test the enum-as-text and boolean columns, and rewrite the `PRAGMA index_list`,
   `EXPLAIN QUERY PLAN` and lock tests.

## Scope

**In:** the EF Core model, migrations, the bundle, seeding for tests.

**Out:** the full 16-entity model in [[VMS database model]]. Rules, templates, config versions,
users and audit are not in the POC.

## Where the work happens

`src/EagleEyes.Data`

## Plan

- [x] Model the POC subset, taking names from [[VMS database model]] so the two do not drift
- [x] Decide and record how geometry is stored, and how timestamps are stored
- [x] Add the three indexes above, then measure the playback lookup on a seeded table
- [x] Produce the migration bundle and write down the command that applies it

## Model

Sonnet, with the index and timestamp decisions reviewed on Opus.

## Session log

- 12:06 · STARTED · Sonnet, with the index and timestamp decisions to be reasoned rather than defaulted. Owned `src/EagleEyes.Data` and `tests/EagleEyes.Data.Tests` only, and was told to stop and report rather than edit `EagleEyes.sln`.
- 12:35 · DONE · 18 tests, 0 failed. Two traps found and fixed rather than worked around: Microsoft.Data.Sqlite retries a busy command for its `Default Timeout`, 30 s by default, which hung the first control run and killed the test host with exit 134; and a raw `DbConnection.Open()` bypasses the EF interceptor so `busy_timeout` reads 0, which made a WAL test fail for the wrong reason.
- 12:37 · DONE · VERIFIED by the session owner, independently of the agent's report: `tests/EagleEyes.Data.Tests` added to `EagleEyes.sln` and `EagleEyes.NonWindows.slnf` by hand, then the whole suite re-run from the filter: **total 128, failed 0** (Core 98, Service 12, Data 18). The migration has 8 `CreateTable` calls, `HasAlternateKey(EventId)` named `ux_events_event_id` gives the unique constraint, `ix_recording_segments_camera_id_started_at` and `ix_events_camera_id_ts_utc` are both in the model, and the playback measurements in the table above are from the owner's own run.
- 12:39 · DONE · Card goes to Done, not Testing. Every criterion was demonstrated on this machine, including a bundle executed in an environment with no dotnet on PATH. The only unexecuted artefact is the `win-x64` bundle, which is a deployment step on the target rather than an unproven criterion, and it is in the carry-over.

## Blocked by

Nothing. Both dependencies cleared: [[Contracts and core seams]] is Done, and the only unproven part
of [[POC repo layout and CI]] is Windows CI, which this card never needed.

## Links

- Related: [[VMS database model]], [[POC scope]], [[Stack Version Baseline]]
