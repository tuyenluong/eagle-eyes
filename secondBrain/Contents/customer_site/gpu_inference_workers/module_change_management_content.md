---
Creation_date: 2026-11-30 00:30
Modification_date: Monday 30th November 2026 00:30:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Module change management: modify, update, delete (stages 9–10)

Every change to a live module starts with a **change request**, is classified, and goes back through the gates that the change can affect. The classification decides the version bump (see the scheme in [[model_module_lifecycle_content]]).

## Classify the change

| Change | Example | Type | What to re-run |
|---|---|---|---|
| Per-camera tuning | New ignore zone, threshold override on camera 7 | Config (PATCH) | Test pack for that camera + short shadow |
| Rule change | Dwell 60 s → 90 s, new schedule | Config (PATCH, in rules engine) | Event-level test pack |
| Post-processing | Different NMS / smoothing | PATCH | Test pack + shadow |
| Retrain on more data | Feedback loop data, new cameras of the same type | Model (MINOR) | G5 evaluation + G6 shadow + staged rollout |
| New site with new conditions | Outdoor site for an indoor-trained module | MINOR, or MAJOR if scope changes | Data collection for the new site first |
| New / redefined class | Add "trolley" to unattended objects; split "helmet" into "helmet" and "cap" | Model (MAJOR) | Back to requirements G1, guide update, relabel, full gates |
| Base model swap | Move to a different architecture or to the vendor SDK model | MAJOR | Full evaluation + shadow side by side; downstream rules re-checked |

## Modify / update procedure

1. Write the change request: what, why, which cameras / sites, expected effect on metrics
2. Classify (table above) and pick the version bump
3. Update artifacts: annotation guide vN+1 and dataset vN+1 if labels change; never edit frozen versions
4. Re-run the required gates; for MAJOR changes also notify every consumer of the module's output (rules, connectors, dashboards), since class names and meanings may change
5. Release with a release record and a rollback target
6. Update the module card changelog

### Relabelling when a class definition changes

- Update the annotation guide first, then relabel affected frames in **all** dataset splits, including the test set, otherwise old and new metrics are not comparable
- Keep the old dataset version so the previous model can still be reproduced

## Rollback

- Keep at least the previous production version (weights + thresholds + config) on each edge box
- Rollback is one action, tested before each release, and is allowed without a new gate if production quality drops
- After a rollback, open a change request explaining the cause before trying again

## Delete / retire (deprecation)

Retire a module when the client no longer needs it, a newer module replaces it, or it cannot meet its criteria.

1. **Announce**: mark the module card `deprecated`, with a retire date and the replacement (if any)
2. **Find dependants**: rules, connectors, dashboards, reports and contracts that use its events
3. **Migrate**: move dependants to the replacement module, run both in parallel for a short overlap if needed
4. **Disable**: stop the module on all sites; keep weights and config available for a quick restore during a grace period
5. **Archive**: archive module card, guide, dataset manifests, evaluation reports and release records
6. **Data**: delete or keep training data and clips according to the retention agreement in the privacy record; record the deletion
7. **Close**: module card status `retired`, with the date

## Module card status values

`proposed` → `in development` → `shadow` → `pilot` → `production` → `deprecated` → `retired`

## Vendor SDK checkpoints

- How are vendor model updates delivered: automatically, or pinned versions we choose?
- Can a vendor model version be rolled back on site, offline?
- If a vendor-provided module is discontinued, what notice and replacement path is given?

## Related

- [[model_module_lifecycle_content]]
- [[module_deployment_and_monitoring_content]]
- [[module_card_template_content]]
