---
Creation_date: 2026-12-10 00:34
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[architecture_decisions]]"
Priority: 15
---

----
## Goal

Each camera has an effective Recording Mode, VMS, NVR or Hybrid, from a site default and a
per-camera override, and the Recorder records only the cameras whose mode asks for it (D4, revised
2026-12-10).

## Acceptance criteria

- [ ] The site default and the per-camera override live in the database (D7), not in appsettings;
      a migration adds them and an existing database upgrades with every camera on VMS
- [ ] The effective mode is one function with tests: override wins, else site default, else VMS
- [ ] The Recorder supervisor starts FFmpeg for VMS cameras, for Hybrid cameras (important: 24/7;
      others: the short ring of [[Hybrid clip ring]]), and stops it for NVR cameras, proven by a
      test that flips a camera's mode while the service runs
- [ ] The mode is readable and settable over gRPC (`CameraService`), with the contract version check
- [ ] Nothing in the client, the AI adapter or MQTT changes when a mode changes

## Scope

- In: the setting, the migration, the effective-mode rule, the supervisor change, the gRPC field
- Out: talking to an NVR ([[NVR adapter over ONVIF]]), playback ([[Playback router for NVR and Hybrid]])

## Where the work happens

- Repo or vault path: `backend/EagleEyes.Data`, `backend/EagleEyes.Service`, `backend/EagleEyes.Contracts/Protos/camera.proto`
- Related notes: [[Architecture Decisions]] D4, [[Recorder]], [[NVR Adapter]]
- Anything outside this machine this touches (push, publish, deploy, send): no

## Plan

- [ ] Add the setting and the override, plus the migration
- [ ] Effective-mode function and its tests
- [ ] Supervisor reconciles processes against the effective mode
- [ ] gRPC field and contract test

## Model

Sonnet. The rule is small; the supervisor change needs care but follows the existing pattern.

## Session log

- 2026-12-10 00:50 · DONE · card written from the Miro board drift review; `<OWNER>` ruled that the board is the new standard on this point and set the priority low · [[Architecture Decisions]]

## Blocked by

Nothing. Lower priority than the POC cards by `<OWNER>`'s choice. The open To do card on how the
service meets its database schema decides how the migration is applied, not whether it is written.

## Links

- Related: [[NVR Adapter]], [[Recorder and segment index]]
