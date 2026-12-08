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

The POC does not fill its own disk and stop. Oldest footage goes first, by age and by volume
occupancy, and the index never points at a file that is gone.

## Acceptance criteria

- [ ] Deletes by age and by volume high-water mark, whichever hits first
- [ ] The index row goes when the file goes; a playback request for deleted footage gets a clean
      "not available", not an exception
- [ ] A clip or snapshot referenced by an event is not deleted by segment retention
- [ ] Proven by filling a small test volume and watching it stabilise instead of stopping
- [ ] What was deleted and why is in the log

## Scope

**In:** the retention job, the policy, the deletion order, protection of event artefacts.

**Out:** per-camera and per-rule retention policies. One policy for the POC.

## Where the work happens

`backend/EagleEyes.Service`

## Plan

- [ ] Policy as options, not constants, so the 72-hour run can be tuned without a rebuild
- [ ] Delete file then row, or row then file, and write down which, because a crash between the two
      has to leave a recoverable state
- [ ] Test on a deliberately small volume. This is the only honest test

## Model

Sonnet.

## Session log

-

## Blocked by

Depends on [[Recorder and segment index]].

## Links

- Related: [[POC scope]], [[Hardware Sizing]]
