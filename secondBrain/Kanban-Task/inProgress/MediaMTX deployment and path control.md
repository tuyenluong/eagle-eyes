---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[inProgress]]"
  - "[[vms_service_stack]]"
---

----
## Goal

MediaMTX running as a service with a known configuration, and the backend able to add and remove a
camera path over its REST API, so one puller per camera is a fact rather than an intention.

## Acceptance criteria

- [ ] MediaMTX starts with the machine and survives a reboot
- [ ] Adding a camera in the backend creates its paths; removing it removes them, with no orphan left
      after a backend restart
- [ ] Proven with the camera's own connection count that only one session reaches the camera no
      matter how many clients watch
- [ ] A camera that is unplugged and plugged back in reconnects without a backend restart
- [ ] Credentials for the camera RTSP URL are not written into a file that lands in git

## Scope

**In:** the MediaMTX configuration, the REST client behind `IMediaServerControl`, reconnect and
health checks.

**Out:** ONVIF discovery and setting encoder parameters. Cameras are configured by hand for the POC.

## Where the work happens

`deploy/mediamtx`, and the `IMediaServerControl` implementation in `src/EagleEyes.Service`

## Plan

- [ ] Pin MediaMTX to the version in [[Stack Version Baseline]] and keep the config in the repo
- [ ] Implement add, remove, list and health against the REST API; no shelling out
- [ ] Reconcile on startup: what the config says versus what MediaMTX has, and fix the difference
- [ ] Verify the single-puller claim from the camera side, not from our own logs

## Model

Sonnet.

## Session log

-

## Blocked by

Depends on [[POC repo layout and CI]]. Needs at least one real camera to finish the single-puller
check, which is the owner's to supply; everything else can be done against a looped sample.

## Links

- Related: [[POC scope]], [[Architecture Decisions]], [[Hardware Sizing]]
