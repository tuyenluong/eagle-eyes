---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[observability]]"
---

----

## Purpose

Measure what the system does to itself, so faults show up on a dashboard before a customer reports them. The system records and analyses 24/7, so silent failure is the main risk.

## Responsibilities

- Collect metrics from [[VMS Service]], [[Media Server]] and the AI workers
- Show actual fps against the budgeted fps for each camera (see [[Frame Ingest]])
- Count RTSP disconnects and reconnects per camera
- Track decode errors, queue depth and inference latency
- Watch the recording volume for free space and write throughput (see [[Recorder]])
- Watch GPU VRAM and temperature on the AI edge server
- Track MQTT delivery lag and dead-letter counts (see [[Event Bus]] and [[Notification Service]])
- Count alerts per camera per day
- Raise alerts when any of these leave their expected range

## Inputs / outputs

- In: metrics endpoints on VMS Service, MediaMTX and each AI worker; node and GPU exporters on the AI edge server
- Out: Grafana dashboards and alert notifications to the operations team

## Interfaces / tech choices

- Prometheus on the AI edge server, scraping the three component groups
- Grafana on the same server, shared with the model-side dashboards
- GPU metrics from the NVIDIA exporter on the AI edge server
- Disk metrics from the Windows exporter on the VMS PC and the node exporter on the AI edge server
- Alerts routed through the same notification path as customer alerts, but to the operations team only

## Key design decisions

- Prometheus and Grafana run on the AI edge server, collecting from VMS Service, MediaMTX and the AI workers
- Actual fps is compared with the budgeted fps per camera (5 fps for presence, 12 to 15 fps for tracking; see [[Frame Ingest]])
- Free space and write throughput on the recording volume are first-class signals. A full disk stops recording silently
- Model-side signals (alert rate, confidence distribution, operator feedback, input health) are defined in [[Model Lifecycle]]. This note covers infrastructure. Both share one Grafana instance
- Many apparent model faults are camera faults. A dirty lens, an IR mode switch or a moved camera changes the image. Input-health checks come before any model investigation
- Monitoring is part of the v1 scope, not a later addition. A 24/7 system without measurement only learns it is broken when a customer phones

## Open questions

- Retention period for Prometheus and Grafana data on the AI edge server, and how long it must survive a reboot
- Threshold values for fps, reconnect counts and disk free space. These need field data from the first pilot site
- How operations staff are notified when the AI edge server or VMS PC is itself down, since the alerting host may be the failed host
- Whether the dashboard must be reachable from the VMS PC or only from the AI edge server, given the no-inbound-ports rule in [[Security and Network]]
- Who owns the response to an alert, and what the expected response time is

## Links

- Upstream: [[VMS Service]], [[Media Server]], [[GPU Workers Overview]]
- Downstream: [[04 Deployment and Monitoring]]
- Related: [[Model Lifecycle]], [[Frame Ingest]], [[Recorder]], [[Event Bus]], [[Security and Network]]
