---
Creation_date: 2026-11-30 00:30
Modification_date: Monday 30th November 2026 00:30:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Model module lifecycle

A **model module** is one business use case packaged for the inference workers, for example "unattended bag in lobby", "people count in queue" or "helmet check at gate". A module is more than a model file: it is a bundle of problem definition, data, labels, model weights, thresholds, rule defaults, a test pack and a module card. This note is the end-to-end process; each stage has its own note.

The process is the same for every new module, so the 10th module should be faster than the 1st: reuse the templates, the test packs, the annotation guide skeleton and the evaluation report format.

## Lifecycle flow

```mermaid
flowchart TD
  REQ["Client request<br/>(business problem)"] --> S0
  S0["0. Intake & framing<br/>G0: problem is detectable?"] --> S1
  S1["1. Requirements & acceptance criteria<br/>G1: signed acceptance criteria"] --> S2
  S2["2. Feasibility with existing models<br/>(pretrained / open-vocabulary / vendor SDK)"] -->|"meets criteria"| S6
  S2 -->|"gap"| S3
  S3["3. Data collection & privacy<br/>G3: representative, consented data"] --> S4
  S4["4. Annotation & label QA<br/>G4: label agreement ok"] --> S5
  S5["5. Train & evaluate per camera/scene<br/>G5: offline metrics pass"] --> S6
  S6["6. Shadow run on live cameras<br/>G6: live precision/recall ok"] --> S7
  S7["7. Pilot with client sign-off<br/>G7: client accepts"] --> S8
  S8["8. Production & monitoring"] --> S9
  S9{"Drift, new camera,<br/>new requirement?"} -->|"data issue"| S3
  S9 -->|"threshold / rule only"| S8
  S9 -->|"requirement change"| S1
  S9 -->|"no longer needed"| S10["10. Deprecate & retire"]
  S8 -.->|"bad release"| RB["Rollback to previous version"]
  RB -.-> S8
```

## Stages, gates and exit criteria

| # | Stage | Main artifact | Gate / exit criteria | Detail |
|---|---|---|---|---|
| 0 | Intake & framing | Module request + problem statement | The event is visible in video, can be expressed as objects + zone + time, and has a clear action owner | [[module_intake_content]] |
| 1 | Requirements | Module card draft, acceptance criteria, test pack plan | Client signs measurable targets (precision, recall, latency, false alarms per camera per day) | [[module_intake_content]] |
| 2 | Feasibility | Baseline report on client footage | Decide: reuse existing model, prompt an open-vocabulary model, fine-tune, or train new | [[module_training_and_evaluation_content]] |
| 3 | Data collection | Raw clip inventory, privacy record | Covers every camera / scene / lighting / season in scope; consent and retention agreed | [[module_data_and_annotation_content]] |
| 4 | Annotation | Annotation guide, labelled dataset vN, QA report | Agreement between annotators above target; guide covers edge cases | [[module_data_and_annotation_content]] |
| 5 | Train & evaluate | Model vN, evaluation report per camera | Meets acceptance criteria on a held-out test set from the client's own cameras | [[module_training_and_evaluation_content]] |
| 6 | Shadow | Shadow log, live metrics | Runs on live streams without alerting anyone; live metrics close to offline metrics | [[module_deployment_and_monitoring_content]] |
| 7 | Pilot | Pilot report, client sign-off | Client operators accept alert quality over an agreed period | [[module_deployment_and_monitoring_content]] |
| 8 | Production | Release record, dashboards | Monitoring and feedback loop are live; rollback tested | [[module_deployment_and_monitoring_content]] |
| 9 | Change | Change request, new version | Change type classified (patch / minor / major) and re-gated | [[module_change_management_content]] |
| 10 | Retire | Deprecation notice, archive | Dependants migrated, data retention honoured, module archived | [[module_change_management_content]] |

A gate is a short review with a yes / no outcome. "No" means go back to the earlier stage named in the flow, not "ship anyway".

## Roles

| Role | Owns |
|---|---|
| Client (business owner + site operator) | The problem, the action taken on an alert, acceptance criteria, sign-off, access to cameras, privacy approval |
| Integrator (site / deployment engineer) | Camera access, stream quality, mounting and angles, per-camera zones and calibration, edge box rollout |
| Annotator (+ label reviewer) | Labels that follow the annotation guide, flagging unclear cases, QA sampling |
| ML engineer | Feasibility, dataset versions and splits, training, evaluation, thresholds, module card, monitoring, retraining |
| Module owner (one named role per module) | Keeps the module card current, approves releases and rollbacks, decides retirement |

## Artifacts per module (what is versioned)

- **Module card** (spec + model card): see [[module_card_template_content]]
- **Annotation guide**: class definitions with positive / negative / edge-case examples
- **Dataset manifest**: which clips and frames, from which cameras and dates, which split, which label version
- **Model weights** + training config + seed + base model id
- **Thresholds and rule defaults**: per class and per scene template, overridable per camera in [[local_config_content]]
- **Test pack**: fixed clips with expected outcomes, used as a regression test on every version
- **Evaluation report**: metrics overall, per camera, per scene condition (day / night / crowd)
- **Release record**: version, date, sites, who approved, rollback target

## Versioning scheme

Use `module_id@MAJOR.MINOR.PATCH`, for example `unattended_bag@2.1.0`, and pin it on every detection the workers emit (see [[gpu_inference_workers_content]]).

| Bump | When | Gate to re-run |
|---|---|---|
| PATCH | Threshold, per-camera override, post-processing change; same weights and classes | Test pack + shadow on affected cameras |
| MINOR | Retrained or fine-tuned on more data; same classes and output meaning | Full evaluation (G5) + shadow (G6) |
| MAJOR | Classes added / removed / redefined, output meaning changes, base model swapped | Back to requirements (G1); downstream rules re-validated |

Datasets and annotation guides get their own versions (`dataset vN`, `guide vN`), and the module card records which ones a model was trained on, so every model can be reproduced or explained.

## Where a vendor SDK may already cover parts

The content of the vendor SDK (e.g. the Taiwan SDK) is not known yet. Treat each item as a question, not an assumption:

- Stage 2: does it ship pretrained models for the requested use case? On what data, with what reported accuracy?
- Stage 4–5: can we fine-tune or load our own model, or only use fixed models?
- Stage 5: does it expose raw scores (needed to choose thresholds) or only final yes / no events?
- Stage 6–8: does it support running two model versions side by side (shadow), and does it report model version on output?
- Stage 9: how are vendor model updates delivered, and can we pin or roll back a version?

If the answer to "can we train or load our own models" is no, the SDK only covers modules it already ships, and every new module goes through the full open path.

## Related

- [[gpu_inference_workers_content]]
- [[rules_engine_content]]
- [[model_module_sources_content]]
