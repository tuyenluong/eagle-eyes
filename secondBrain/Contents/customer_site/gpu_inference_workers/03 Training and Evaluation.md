---
Creation_date: 2026-11-30 00:30
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# 03 Training and Evaluation

## Stage 2: try existing models first (baseline ladder)

Climb the ladder only as far as needed. Each step is cheaper than the next. Confirm the task type first ([[Choosing a Task]]); the metric depends on it (box mAP, mask mAP, pose mAP, mIoU, accuracy, ID switches).

1. **Rules on existing classes**: the current model already detects `person` / `car`; the module is just zones + dwell + count in the rules engine
2. **Pretrained model with a matching class** (e.g. a standard detector already knows "backpack", "handbag", "suitcase")
3. **Open-vocabulary / prompt-based detector**: describe the classes as text ("helmet", "safety vest") and test on client footage. Fast to try, no training; watch for overlapping or confused prompts (e.g. "glass" vs "drinking glass") and for lower speed and accuracy than a trained model
4. **Vendor SDK model**, if it ships one for the use case
5. **Fine-tune a pretrained model** on client data (the usual path)
6. **Train a new model / architecture**: only when the above clearly fail

Run each candidate on a small labelled sample of the client's own footage and write a one-page baseline report: metric vs acceptance criteria, speed on the target edge GPU, typical errors. Open-vocabulary results are also a good source of pre-labels for stage 4.

## Stage 5: training

Process, not tools:

- Choose the **smallest model that meets the speed budget** on the target edge hardware, then check accuracy; a larger model or more data are the levers if accuracy is short
- Start from pretrained weights (transfer learning) rather than from scratch
- Keep input resolution consistent with what the workers receive; small objects may need higher resolution or tiling
- Record everything needed to reproduce: dataset version, base model id, config, seed, code version
- Watch validation metrics per epoch; stop when they flatten
- Change one thing at a time between runs, and log why

## Evaluation

### Offline evaluation (on the locked test set)

- Standard detection metrics (precision, recall, mAP) **per class**
- **Sliced metrics**: per camera, per scene condition (day / night / IR / crowded / rain); a good average can hide a camera where the module is useless
- **Event-level metrics**: replay test clips through model + rules and count true alerts, missed events and false alarms per camera per day; this is what the client signed
- Speed: FPS and latency on the target edge GPU with the expected number of streams

### Error analysis loop

1. Look at false positives and false negatives, grouped by cause (small object, occlusion, night, look-alike, label error)
2. Fix label errors first (often a big share of "model errors")
3. Collect more data for the biggest error group, label, retrain
4. Repeat until the gate passes or the gap is shown to be unfixable (then go back to requirements)

### Thresholds

- Pick confidence thresholds from the precision–recall curve on validation data against the false-alarm budget, not a default value
- Thresholds may differ per class and per scene template; per-camera overrides live in [[Local Config]] and are a PATCH-level change
- Higher threshold = fewer false alarms but more misses; temporal smoothing in the rules engine (dwell, N of M frames) often reduces false alarms more cheaply than raising the threshold

### Gate G5

- [ ] Meets acceptance criteria on the locked test set, overall and per in-scope slice
- [ ] Passes the module test pack
- [ ] Meets speed budget on target hardware
- [ ] Evaluation report and module card updated
- [ ] No regression on other modules sharing the same worker / GPU

## Vendor SDK checkpoints

- Does it return raw confidence scores and boxes, so thresholds and event-level evaluation can be done by us?
- Does it publish speed on our target GPU and stream count?
- Can its models be evaluated offline on recorded clips (needed for the test pack)?

## Related

- [[Choosing a Task]]: task types, metrics and costs
- [[Instance Segmentation]]: when a box is not enough (masks, area, exact overlap)
- [[02 Data and Labeling]]
- [[04 Deployment and Monitoring]]
- [[Model Lifecycle]]
