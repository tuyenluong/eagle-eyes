---
Creation_date: 2026-11-29 23:59
Modification_date: Monday 30th November 2026 00:46:00
Indexes:
  - "[[rules_engine]]"
---

----

## Purpose

Turn detections into events by applying versioned rules: zone + class + time + dwell + action.

## Responsibilities

- Load scene / niche templates and per-camera overrides from [[local_config_content]]
- Evaluate detections against zones or lines, class, time window, and dwell
- Emit events (and clip requests) when a rule fires
- Keep rule and template versions explicit so a change is auditable

## Inputs / outputs

- In: detections from [[GPU Inference Workers Overview]]; templates, geometry, and overrides from [[local_config_content]]
- Out: events to [[local_event_bus_content]]

## Interfaces / tech choices

- Rule = zone + class + time + dwell + action
- Templates hold context, object classes, default rules, a test pack, and acceptance criteria
- Per camera: zones, lines, ignore areas, calibration, and overrides
- Versioned config as data

## Key design decisions

- Business logic lives here, not in the model and not in the camera's built-in analytics
- Templates set the defaults for a niche; each camera adds geometry and overrides
- Config is data, versioned, and reloadable without rebuilding the engine

## Open questions

- Tracking and re-identification: required for dwell and line-crossing, or is frame-level detection enough at first?
- How "normal for this camera" baselines are learned, if at all
- Test packs and acceptance criteria per niche: format, and how they run on the edge box

## Links

- Upstream: [[GPU Inference Workers Overview]], [[local_config_content]]
- Downstream: [[local_event_bus_content]]
