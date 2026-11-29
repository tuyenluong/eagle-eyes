---
Creation_date: 2026-11-30 00:30
Modification_date: Monday 30th November 2026 00:30:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Module data, privacy & annotation (stages 3–4)

Data-centric rule of thumb: once a reasonable model architecture is chosen, improving the data (coverage, label consistency) usually helps more than changing the model.

## Stage 3: data collection from cameras

### What to collect

- Footage from the **actual cameras in scope**, at the resolution and stream the workers will see (usually the substream), not phone photos or internet images only
- Variety that matches deployment: every camera angle, day / night / IR mode, weather, crowd levels, seasons, uniforms, typical clutter
- **Hard negatives**: things that look like the target but are not (a backpack worn by a person vs a bag on the floor, a cap vs a helmet)
- **Rare events**: if they almost never happen, stage them with consenting staff, replay recorded incidents, or use synthetic data, and mark them as such in the manifest
- Start small: roughly 100–200 well-chosen images per class is enough for a proof of concept; grow in rounds driven by error analysis rather than collecting everything up front

### Sampling

- Sample frames from clips at a low rate (consecutive frames are near-duplicates and inflate the dataset without adding information)
- Sample across time of day and across cameras on purpose; record the camera id, timestamp and conditions for each frame
- Keep raw clips separate from sampled frames so sampling can be redone

### Privacy

- Collect only from cameras and periods approved in the module card
- Minimise: blur faces / plates in stored training data when the class does not need them
- Record legal basis, consent, retention period and who has access; delete when the retention period ends
- Keep training data on infrastructure the client approved; note it in the privacy record

### Gate G3

- [ ] Every in-scope camera and condition represented
- [ ] Hard negatives included
- [ ] Privacy record complete
- [ ] Dataset manifest created (source, camera, time, conditions)

## Stage 4: annotation

### Annotation guide (written before labelling starts)

For each class:

- Definition in one sentence, plus what is *not* included
- 3–5 positive examples, 3–5 negative examples, and edge cases with the decision (partly occluded, very small, reflection in glass, person on a poster)
- Box rules: tight box around the visible part, or the estimated full extent? Minimum size to label? Label every instance in the frame, always
- What to do when unsure: an `ignore` / `unsure` tag, never a guess

### Label QA

- Pilot round: 2+ annotators label the same small batch; compare, measure agreement, and fix the guide where they disagree
- Ongoing: a reviewer checks a random sample of each batch (e.g. 5–10 %), plus all frames the model disagrees with strongly
- Track common errors (missed small objects, loose boxes, wrong class) and feed them back into the guide
- Model-assisted labelling (pre-labels from a baseline model) speeds things up but must still be reviewed by a human

### Dataset versioning and splits

- Freeze each labelled set as `dataset vN` with a manifest (frames, label version, guide version)
- **Split by camera and by time, not by random frame.** Random frame splits put near-identical frames in train and test and overstate accuracy. Hold out whole clips, whole days, and ideally some whole cameras
- Three splits: train, validation (for tuning), and a **test set that is never used for tuning**; the client acceptance test pack is separate again and fixed
- Never edit a frozen version; fixes create `vN+1` with a changelog

### Gate G4

- [ ] Annotation guide vN approved
- [ ] Agreement between annotators at the agreed level on the pilot batch
- [ ] QA sample error rate below target
- [ ] Splits created by camera / time; test set locked

## Vendor SDK checkpoints

- Does the SDK include an annotation or data tool, and which label format does it accept?
- If we can fine-tune vendor models: does our labelled data leave the site or the company? Who owns the resulting model?

## Related

- [[module_intake_content]]
- [[module_training_and_evaluation_content]]
- [[model_module_lifecycle_content]]
