---
Creation_date: 2026-11-29 23:59
Modification_date: Sunday 29th November 2026 23:59:00
Indexes:
  - "[[local_config]]"
---

----

Index: [[local_config]]

## Purpose

Hold versioned scene templates and per-camera geometry, and feed them to the rules engine.

## Responsibilities

- Store niche / scene templates: object classes, default rules, test pack, acceptance criteria
- Store per-camera geometry: zones, lines, ignore areas, calibration
- Allow per-camera overrides of template rules
- Version every change

## Inputs / outputs

- In: installer or operator edits; later, config pulled by [[edge_agent]]
- Out: effective config to [[rules_engine]] (and stream / FPS settings used by [[ingest]])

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

- Index: [[local_config]]
- Downstream: [[rules_engine]]
- Related: [[ingest]], [[edge_agent]], [[cctv_cameras]]
