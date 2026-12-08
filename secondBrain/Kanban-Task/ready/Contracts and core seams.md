---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[integration_contract]]"
---

----
## Goal

The event schema, the gRPC contract and the four seam interfaces, written once and depended on by
everything else, so no two parts of the POC disagree about what an event is.

## Acceptance criteria

- [ ] The event schema matches [[Integration Contract]] field for field, including `event_id`,
      `camera_id`, `rule_id`, `module_id@version`, `class`, `zone_id`, `ts_utc`, `pts`,
      `confidence`, `bbox`, `clip_ref`
- [ ] Geometry is normalised 0 to 1 in the contract, with the conversion in one place and tested
      against the Dahua 0 to 8192 case
- [ ] The `.proto` is the source of the gRPC types; no hand-written duplicate
- [ ] Every seam carries a version field, and an unknown version is rejected with a clear error
      rather than silently accepted
- [ ] The four seam interfaces exist with no implementation in this project

## Scope

**In:** `Contracts` and `Core`. Contract types, the proto, validation of an incoming event, the four
interfaces: the AI adapter, the object store, the media server control, the recorder.

**Out:** any implementation. If a card needs a real file or a real socket, it belongs elsewhere.

## Where the work happens

`src/EagleEyes.Contracts`, `src/EagleEyes.Core`

## Plan

- [ ] Write the event type and its validator first; it is the only schema two processes share
- [ ] `vms.proto`: camera list, event stream as server streaming, config read
- [ ] The four interfaces, each with the smallest surface that the monolith actually calls
- [ ] Unit tests on validation and on the geometry conversion, both directions

## Model

Opus. This is the one place where a wrong shape spreads into every other card.

## Session log

-

## Blocked by

Depends on [[POC repo layout and CI]].

## Links

- Related: [[Integration Contract]], [[POC scope]], [[VMS database model]]
