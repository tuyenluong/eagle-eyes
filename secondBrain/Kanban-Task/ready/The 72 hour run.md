---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
Priority: 11
---

----
## Goal

Run the POC for 72 hours on real cameras and come out with numbers, not impressions. This card is
where [[POC scope]] is either proved or not.

## Acceptance criteria

- [ ] 8 cameras recorded for 72 hours, with every gap in the index explained
- [ ] Each of the five acceptance criteria in [[POC scope]] marked pass or fail, with the measurement
      that decided it
- [ ] Disk growth per camera per day measured and compared against the 43.2 GB estimate in
      [[Hardware Sizing]], which is the single most expensive assumption we have made
- [ ] CPU, GPU, RAM and network sampled through the run, not only at the start
- [ ] Every defect found written up, including the ones that were worked around
- [ ] A written verdict: what the POC proved, what it did not, and what to build next

## Scope

**In:** the run, the measurement, the write-up, and correcting the vault notes the numbers disprove.

**Out:** fixing everything found. Defects become cards; the run is not held open for them.

## Where the work happens

The POC machine. Results come back into this note and into [[Hardware Sizing]].

## Plan

- [ ] Write the measurement plan before starting, so the numbers collected are the ones needed
- [ ] Sample on a schedule into a file; nobody will be awake for all of it
- [ ] Inject failures on purpose partway through: pull a camera, kill FFmpeg, restart the service,
      fill the disk. A 72-hour run where nothing goes wrong proves less than one where things do
- [ ] Update [[Hardware Sizing]] with the measured bitrate. Everything in the price tables moves with it

## Model

Opus for the plan and the verdict, Haiku for the sampling scripts.

## Session log

-

## Blocked by

The owner, for three things: 8 real cameras, a machine that can run 72 hours, and confirmation that the
POC stays on the bench rather than at a customer site, because recording a real site means faces and
plates, which are personal data under Decree 13/2023/ND-CP.

## Links

- Related: [[POC scope]], [[Hardware Sizing]], [[Security and Network]]
