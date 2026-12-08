---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
Priority: 3
---

----
## Goal

An event produces a clip and a snapshot, cut backwards out of the 24/7 segments, written behind an
S3-shaped interface, and linked from the event row.

## Acceptance criteria

- [ ] A clip covering the configured seconds before and after the event, cut from the segments, with
      the accuracy measured in [[Spike clip cut accuracy]]
- [ ] A cut spanning two segment files works
- [ ] A snapshot at the event timestamp lands on the right frame
- [ ] `clip_ref` on the event row resolves, and a missing artefact is visible as missing
- [ ] An event whose footage has already been deleted by retention fails cleanly and says why
- [ ] The object store is used only through its interface, with the filesystem behind it for the POC

## Scope

**In:** the extraction job, the queue in front of it, the object store interface and its filesystem
implementation.

**Out:** MinIO. Swapped in once the interface has proved stable.

## Where the work happens

`backend/EagleEyes.Service`, behind the object store interface from `Core`

## Plan

- [ ] Queue the work; do not cut on the MQTT thread. A burst of events must not stall the consumer
- [ ] Reuse the exact approach the spike validated, not a second implementation of it
- [ ] Decide what happens when extraction fails: retry how often, then what. Write it down

## Model

Sonnet, on top of the Opus spike result.

## Session log

-

## Blocked by

Depends on [[MQTT consumer and AI adapter]], [[Recorder and segment index]] and
[[Spike clip cut accuracy]].

## Links

- Related: [[POC scope]], [[Integration Contract]]
