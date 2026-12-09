---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[vms_service_stack]]"
Priority: 10
---

----
## Goal

One command starts the POC, the backend runs as a Windows service when it matters, time is the same
on every box, and when something breaks there is a log that says what.

## Acceptance criteria

- [ ] One script starts MediaMTX, the backend and the client for development
- [ ] The same backend binary installs and runs as a Windows service, and recording survives a
      log-off and a reboot, per D19
- [ ] NTP configured and verified on the VMS PC and the cameras, with the measured offset written down
- [ ] Structured logs to file with rotation, and a health endpoint that reports each camera's
      recording state
- [ ] A deliberate failure, a camera pulled and FFmpeg killed, is findable in the log by someone who
      was not there

## Scope

**In:** run and install scripts, service installation, NTP, Serilog configuration, the health
endpoint, a short runbook.

**Out:** Prometheus and Grafana. Not at this size, per [[POC scope]].

## Where the work happens

`deploy/scripts`, plus host configuration in `backend/EagleEyes.Service`

## Plan

- [ ] `Microsoft.Extensions.Hosting.WindowsServices`, so console in development and service in
      production is one line, not two code paths
- [ ] Health that answers the real question, "is every camera recording right now", not "is the
      process alive"
- [ ] Runbook: start, stop, where the logs are, where the footage is, how to add a camera

## Model

Sonnet.

## Session log

-

## Blocked by

Depends on [[Recorder and segment index]]. Needs the machine the POC will run on, which is the owner's
to supply.

## Links

- Related: [[POC scope]], [[Architecture Decisions]], [[Observability]]
