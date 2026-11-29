---
Creation_date: 2026-11-30 00:30
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# 01 Intake

Goal: turn a vague client wish ("we want AI to catch bags left in the lobby") into a measurable, testable module definition before anyone labels a single frame. Most failed CV projects fail here, not in training.

## Stage 0: intake & framing

Ask the client, and write the answers into the module card ([[Model Card Template]]):

1. **What decision or action follows an alert?** Who receives it, how fast must they react, what does a false alarm cost them, what does a miss cost them?
2. **What exactly must be seen?** Reduce it to *objects* (what the model detects) + *conditions* (what the rules engine checks). Example: "unattended bag" = model detects `bag` and `person`; rules engine checks "bag in zone, no person within 2 m, for more than 60 s".
3. **Where and when?** Which cameras, which zones, which hours, indoor / outdoor, day / night.
4. **How often does it happen?** Rare events (a fall, a fight) need a different data strategy than frequent ones (people in a queue).
5. **Is ML even needed?** Some requests are solved by a rule on existing classes (e.g. person count in a zone) or a non-ML sensor. Launching without new ML is a valid outcome.

### Choose the vision task

Decide which output the rule needs (box, mask, keypoints, rotated box, scene label, track id) and pick the cheapest task that gives it. Default: detection + tracking. See [[Choosing a Task]].

### Split model vs rules

Keep the model generic and the business logic in the rules engine ([[Rules Engine]]):

| Belongs to the model | Belongs to rules / config |
|---|---|
| Object classes (person, bag, helmet, forklift) | Zones, lines, ignore areas |
| Attributes that need pixels (wearing helmet yes / no) | Dwell time, schedules, counts |
| Tracking ids | Escalation, who is notified |

This split means many "new modules" are only a new scene template plus rules on existing classes, with no training at all.

### Gate G0

- The event is visible at the camera's resolution and angle (check sample snapshots, roughly: the object should cover enough pixels to be recognisable by a human looking at the substream)
- The event can be described as classes + rules
- There is a named client owner for the alert

## Stage 1: requirements & acceptance criteria

Write targets that can be measured on the client's own footage:

- **Detection quality**: precision and recall on the event (not just per frame), e.g. "recall ≥ 90 % of bags left > 60 s; ≤ 2 false alarms per camera per day"
- **Latency**: time from event to alert, e.g. "alert within 10 s after the dwell threshold"
- **Coverage**: which cameras / scenes / lighting conditions are in scope, and which are explicitly out of scope
- **Throughput**: number of streams and FPS per edge box the module may use
- **Privacy**: what is stored, for how long, who can see it (faces, plates)
- **Test pack plan**: which recorded clips will be used for acceptance, how many positive and negative examples, how they are chosen

### Acceptance criteria checklist

- [ ] Event defined in one sentence with objects + conditions
- [ ] Positive, negative and "ambiguous" examples agreed with the client
- [ ] Metric chosen at **event level** (what operators experience), plus frame-level metrics for the ML team
- [ ] Numeric targets per scene condition (day / night / crowded)
- [ ] False-alarm budget per camera per day
- [ ] Out-of-scope list written down
- [ ] Test pack ownership: who records it, who labels it, who signs off
- [ ] Privacy and retention approved

### Gate G1

The client signs the acceptance criteria and the out-of-scope list. Changes after this point go through change management ([[05 Change Management]]).

## Vendor SDK checkpoints at intake

- Does the vendor SDK already list this use case? If yes, ask for its definition: does "unattended object" there mean the same thing as the client's definition?
- What metric and test conditions does the vendor quote? Vendor numbers on vendor data do not replace the client test pack.

## Related

- [[Choosing a Task]]: which vision task fits the rule
- [[Instance Segmentation]]: when a box is not enough (masks, area, exact overlap)
- [[Model Lifecycle]]
- [[02 Data and Labeling]]
