---
Creation_date: 2026-11-30 00:30
Modification_date: Monday 30th November 2026 00:30:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Module card template

One card per model module, kept up to date through the whole lifecycle ([[model_module_lifecycle_content]]). It combines a requirement spec and a model card. Copy the block below for each new module.

```markdown
# Module: <module_id>

## Identity
- Module id / current version: <module_id>@<MAJOR.MINOR.PATCH>
- Status: proposed | in development | shadow | pilot | production | deprecated | retired
- Module owner (role):
- Client / sites in scope:

## Problem
- One-sentence event definition:
- Objects (model) + conditions (rules):
- Action on alert, who receives it, reaction time:
- Cost of a false alarm / cost of a miss:
- Out of scope:

## Acceptance criteria
- Event-level recall / precision targets:
- False alarms per camera per day (max):
- Latency (event → alert):
- Per-slice targets (day / night / crowded / ...):
- Speed budget (streams × FPS per edge box):

## Data
- Cameras and periods collected:
- Dataset version(s) + manifest location:
- Split method (by camera / time):
- Annotation guide version:
- Privacy: legal basis, blurring, retention, access:

## Model
- Approach: rules only | pretrained | open-vocabulary | vendor SDK | fine-tuned | new
- Base model + version:
- Training config / seed / code version:
- Classes and their definitions (link to guide):

## Evaluation (latest)
- Test set version:
- Per-class metrics:
- Per-camera / per-slice metrics:
- Event-level results on test pack:
- Speed on target hardware:
- Known failure modes / limitations:

## Thresholds & rule defaults
- Per class thresholds:
- Scene template defaults:
- Known per-camera overrides:

## Deployment
- Shadow period + result:
- Pilot period + client sign-off:
- Sites / cameras in production:
- Rollback target version:

## Monitoring
- Signals and alert thresholds:
- Feedback channel:
- Retraining trigger / schedule:

## Vendor SDK notes
- Which parts the SDK covers for this module (confirmed, not assumed):

## Changelog
| Version | Date | Type | Change | Approved by (role) |
|---|---|---|---|---|
```

## Related

- [[module_intake_content]]
- [[module_change_management_content]]
