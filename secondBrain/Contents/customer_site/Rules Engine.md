---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[rules_engine]]"
---

----

## Purpose

Turn detections into events by applying versioned rules: zone + class + time + dwell + action.

## Responsibilities

- Run the config that [[VMS Service]] pushes, using the version it was given
- Evaluate detections against zones or lines, class, time window, and dwell
- Apply the analysis FPS budget per camera: detection-only rules run at 5 fps, rules that need tracking run at 12–15 fps
- Emit events with the fixed schema defined in [[Event Bus]] when a rule fires, including a clip reference
- Report the `config_version` it is running in its heartbeat, so a restart or drift is visible
- Keep rule and template versions explicit so a change is auditable

## Inputs / outputs

- In: detections from [[GPU Workers Overview]]; effective config (cameras, zones, lines, ignore areas, rules, thresholds, scene templates) pushed by [[VMS Service]] via `POST /config`
- Out: events to [[Event Bus]] (MQTT); heartbeat with `config_version` to [[VMS Service]]

## Interfaces / tech choices

- Rule = zone + class + time + dwell + action
- Templates hold context, object classes, default rules, a test pack, and acceptance criteria
- Per camera: zones, lines, ignore areas, calibration, thresholds, and overrides
- Config source of truth is the VMS database on the VMS PC (see [[VMS Service]]). The rule engine keeps only a local, versioned copy and is never the source of truth
- Geometry (zones, lines, ignore areas) is stored in a normalised 0–1 space, independent of stream resolution. The engine converts at the edges: Dahua built-in analytics use 0–8192, model output is in model pixels
- Dwell and line-crossing rules need tracking, so they require the 12–15 fps budget. Below about 10 fps the tracker loses IDs on fast-moving people and vehicles, which produces wrong counts

## Key design decisions

- Business logic lives here, not in the model and not in the camera's built-in analytics
- Templates set the defaults for a niche; each camera adds geometry and overrides
- Config is data, versioned, and reloadable without rebuilding the engine
- The VMS database is the single source of truth for config. The AI server holds a copy and reports the version it runs
- Geometry is normalised (0–1), so changing a stream resolution does not move a zone
- The analysis FPS is a per-camera config value, not a global constant

## Open questions

- Re-identification beyond tracker IDs: needed for cross-camera or long-gap dwell, or is per-camera tracking enough?
- How "normal for this camera" baselines are learned, if at all
- Test packs and acceptance criteria per niche: format, and how they run on the AI server
- Behaviour when the pushed config version is missing or the copy on the AI server is stale at startup

## Links

- Upstream: [[GPU Workers Overview]], [[VMS Service]]
- Downstream: [[Event Bus]]
- Related: [[Local Config]] (superseded as a standalone module; its responsibilities now sit with [[VMS Service]] and its database)
