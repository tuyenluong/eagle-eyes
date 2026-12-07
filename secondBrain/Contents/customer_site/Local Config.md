---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[local_config]]"
---

----

## Purpose

Hold the versioned scene templates and per-camera geometry that the AI side uses. The VMS database is the single source of truth. [[VMS Service]] owns these responsibilities. The AI server keeps only a local copy.

## Responsibilities

- Store scene templates in the VMS database: object classes, default rules, test pack, acceptance criteria
- Store per-camera geometry in the VMS database: zones, lines, ignore areas, calibration
- Allow per-camera overrides of template rules
- Version every change and keep an audit trail
- Push effective config to the AI server with a versioned `POST /config` from VMS Service
- Confirm which `config_version` the AI server is running, through its heartbeat

## Inputs / outputs

- In: operator edits in [[VMS Client]], stored by [[VMS Service]] in the VMS database
- Out: effective config from VMS Service to the AI server (`POST /config`, versioned); the AI server reports the `config_version` it runs in its heartbeat
- The AI server applies the config to [[Rules Engine]] (and stream / FPS settings used by [[Frame Ingest]])

## Interfaces / tech choices

- Source of truth: the VMS database (SQLite via EF Core for v1; PostgreSQL is the upgrade path)
- Edit path: [[VMS Client]] to [[VMS Service]] over gRPC
- Push path: VMS Service to the AI server, `POST /config`, carrying a version number
- Heartbeat: the AI server reports the `config_version` it is actually running. A restart or a drift shows up without anyone logging in.
- Local copy on the AI server: kept for running, never edited there and never treated as the source of truth
- Geometry: normalised 0–1 space, independent of stream resolution. Conversions happen at the edges: Dahua built-in analytics use 0–8192, model output uses model pixels.
- Template plus overlay, not a full copy per camera unless overridden
- Reload without restarting the whole stack where possible

## Key design decisions

- The VMS database is the single source of truth. The AI server never is.
- Templates are the reusable unit. Cameras only add geometry and overrides.
- Config is versioned and auditable.
- Zone and line geometry is stored in normalised 0–1 space. Changing a stream's resolution does not move a zone.
- Open-vocabulary models do not remove this per-camera setup.
- Earlier design with a standalone config module (files or a local database on the AI side) is superseded.

## Open questions

- Who can edit templates vs camera overrides on site (role mapping in [[Security and Network]])
- How config versions roll forward and back with OTA (later phase)

## Links

- Upstream: [[VMS Service]], [[VMS Client]]
- Downstream: [[Rules Engine]]
- Related: [[Frame Ingest]], [[CCTV Cameras]], [[Security and Network]]
