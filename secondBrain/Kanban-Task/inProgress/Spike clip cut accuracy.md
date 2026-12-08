---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[inProgress]]"
  - "[[vms_service_stack]]"
---

----
## Goal

Prove or break D5. Cut a clip backwards out of 24/7 segments and measure how far off the start lands,
in seconds. If it cannot be cut cleanly, the no-pre-buffer decision is wrong and we need to know now
rather than after the recorder is built.

## Acceptance criteria

- [ ] Written down: the measured error between the requested clip start and the real first frame,
      over at least 20 cuts at random offsets
- [ ] The same measured at two keyframe intervals, so the relationship is visible rather than guessed
- [ ] A cut that spans two segment files works and has no visible seam
- [ ] A stated verdict on D5, with the numbers behind it

## Scope

**In:** a script. FFmpeg writing segments from a looped sample, then cutting clips out with
`-c copy` and with a re-encoded head, comparing both.

**Out:** the object store, the database, events. Those come in
`[[Event clip and snapshot extraction]]`.

## Where the work happens

`tools/Bench`

## Plan

- [ ] Generate segments from a looped sample with timestamps burned into the frames, so the real
      start frame can be read off the picture
- [ ] Cut with `-ss` before the input and `-c copy`; measure where it actually starts
- [ ] Repeat with a short re-encoded head followed by a copied tail, and compare accuracy against
      cost
- [ ] Vary the keyframe interval; record the trade-off against storage

## Model

Opus. This card decides whether a published architecture decision survives.

## Session log

-

## Blocked by

Nothing. A sample recording is enough; no cameras required.

## Links

- Related: [[POC scope]], [[Architecture Decisions]], [[Recorder and segment index]]
