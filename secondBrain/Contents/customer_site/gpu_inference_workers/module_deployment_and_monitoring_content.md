---
Creation_date: 2026-11-30 00:30
Modification_date: Monday 30th November 2026 00:30:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Module deployment, monitoring & feedback (stages 6–8)

A model that passed offline evaluation has only proved itself on past data. Deployment is staged so that live problems are found before operators rely on alerts.

## Stage 6: shadow run

- Deploy the new module version next to production on the real edge boxes; it runs on live streams and writes events to a log, but **sends no alerts**
- For a new version of an existing module, run old and new side by side and compare their events on the same streams
- Review a sample of shadow events daily (true / false), and look for missed events in clips around known incidents
- Compare live metrics with offline metrics; a large gap means the test set did not represent the site (go back to data collection)

**Gate G6**: live precision and false-alarm rate within agreed margin of offline results, resource use within budget, no crashes.

## Stage 7: pilot

- Enable alerts on a few cameras or one site, with the client's operators informed that it is a pilot
- Operators mark each alert as correct / false / unsure: this is the start of the feedback loop
- Agree the pilot length up front (long enough to cover day / night and weekly patterns)

**Gate G7**: client signs off against the acceptance criteria.

## Stage 8: production rollout

- Roll out site by site or camera group by camera group, not everywhere at once
- Each release has a record: module version, sites, approver, and a **tested rollback target** (the previous version stays on the edge box)
- Pin the module version on every emitted event so any alert can be traced back to the model, dataset and thresholds that produced it

## Monitoring (what to watch)

| Signal | Why |
|---|---|
| Alerts per camera per day vs baseline | Sudden rise = false alarms or a real change; sudden drop = camera moved, blocked, or model failing silently |
| Operator feedback rate (false / correct) | Direct measure of precision in production |
| Confidence score distribution | Shift means the input changed (drift) |
| Input health: brightness, blur, frozen frames, resolution, FPS | Many "model problems" are camera problems (dirty lens, IR switched, angle moved) |
| Latency and GPU load | Capacity and stability |

### Drift sources typical for CCTV

- Camera moved, zoomed, refocused, or replaced with a different model
- Lighting changes: new lamps, seasons, IR night mode
- Scene changes: renovation, furniture, new uniforms, new types of bags or vehicles
- Behaviour changes: new queue layout, new operating hours

Define thresholds for each signal that trigger a review, not automatic retraining.

## Feedback loop & active learning

1. Operators' "false alarm" and "missed event" reports, plus low-confidence and disagreement cases, are collected as candidate frames
2. Candidates are prioritised: most uncertain, most frequent error pattern, new cameras, new conditions
3. They are labelled with the current annotation guide (updating the guide if a new edge case appears)
4. They are added to the next dataset version, with some also added to the test set so the test set keeps up with the site
5. Retrain on a schedule or when monitoring triggers, then go through G5 → G6 → rollout again as a MINOR version

Retraining is a normal, repeated step, not an emergency: plan labelling capacity for it in every module.

## Vendor SDK checkpoints

- Can two versions run side by side for shadow comparison?
- Does it expose per-detection scores and model version for monitoring?
- Does it provide health signals (stream lost, frozen frame), or must the ingest layer do it?

## Related

- [[module_training_and_evaluation_content]]
- [[module_change_management_content]]
- [[ingest_content]]
- [[edge_agent_content]]
- [[model_module_lifecycle_content]]
