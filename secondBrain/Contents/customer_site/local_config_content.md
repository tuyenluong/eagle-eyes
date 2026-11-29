---
Creation_date: 2026-11-29 23:59
Modification_date: Monday 30th November 2026 00:18:02
Indexes:
  - "[[local_config]]"
---

----

## Purpose

Hold versioned scene templates and per-camera geometry, and feed them to the rules engine.

## Responsibilities

- Store niche / scene templates: object classes, default rules, test pack, acceptance criteria
- Store per-camera geometry: zones, lines, ignore areas, calibration
- Allow per-camera overrides of template rules
- Version every change

## Inputs / outputs

- In: installer or operator edits; later, config pulled by [[edge_agent_content]]
- Out: effective config to [[rules_engine_content]] (and stream / FPS settings used by [[ingest_content]])

## Interfaces / tech choices

- Versioned config as data (files or a local database)
- Template plus overlay, not a full copy per camera unless overridden
- Reload without restarting the whole stack where possible

## Key design decisions

- Templates are the reusable unit; cameras only add geometry and overrides
- Config is versioned and auditable
- Open-vocabulary models do not remove this per-camera setup

## Open questions

- Coordinate space: model pixels vs a normalized space (camera analytics use 0–8192)
- Who can edit templates vs camera overrides on site
- How config versions roll forward and back with OTA

## Links

- Downstream: [[rules_engine_content]]
- Related: [[ingest_content]], [[edge_agent_content]], [[cctv_cameras_content]]
