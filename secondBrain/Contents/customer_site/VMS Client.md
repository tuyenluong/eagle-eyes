---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[vms_client]]"
---

----

## Purpose

Give operators the user interface for the site: live video, recorded playback and alarms. It is one WPF desktop application with two screens. It holds no recordings and no source of truth; it asks [[VMS Service]] for everything.

## Responsibilities

- Camera Wall: live grid on the sub stream, many tiles at once.
- Fullscreen view: one camera on the main stream.
- Playback: browse and play recorded segments by camera and time.
- Alarm list: show events from VMS Service, open the related clip and snapshot.
- Draw the AI overlay: detection boxes from event metadata, placed by frame timestamp / PTS.
- Edit cameras, zones, lines, ignore areas, rules and thresholds (written through VMS Service).
- User login and role-based access control (D14).

## Inputs / outputs

- In: live stream URLs and metadata from [[VMS Service]] over gRPC; recorded segments from VMS Service over HTTP range; events from VMS Service over gRPC streaming.
- Out: operator commands and configuration edits to VMS Service over gRPC.
- Video in: RTSP from [[Media Server]] (MediaMTX) on the same PC for live view.

## Interfaces / tech choices

- WPF (.NET), one application, two screens (D11)
- LibVLCSharp for RTSP playback
- GPU decode: D3D11VA or NVDEC, so a many-tile grid does not load the CPU
- Transparent overlay window on top of the video surface for AI boxes
- gRPC client to VMS Service. The client talks to no other process.
- Avalonia is the option only if a Linux client is ever needed. It is not planned for v1.

## Key design decisions

- The client never reads the recording volume. Playback video comes from VMS Service over HTTP range requests (D12).
- The client talks to VMS Service over gRPC only (D11). This keeps the same API usable if the client moves to another machine.
- Live wall uses the sub stream. Fullscreen and playback use the main stream (D2).
- The overlay is drawn from `ts_utc` and `pts` in the event, not from arrival time. Without NTP across cameras, the VMS PC and the AI server, boxes drift (D16).
- Closing the client does not stop recording. Recording belongs to [[Recorder]] and VMS Service.
- Access rules are enforced by VMS Service. The client hides controls the user cannot use, but it is not the enforcement point.

## Open questions

- Maximum tiles per GPU on the target VMS PC at sub-stream resolution, measured with D3D11VA and NVDEC.
- Overlay latency budget: how far the boxes may lag the video before operators notice.
- How the playback timeline behaves when a segment is missing or a gap exists after a power loss.
- Role model: the exact roles (for example operator, administrator, viewer) and which actions each may take.
- Whether the WPF app needs an auto-update channel for the v1 deployment.

## Links

- Upstream: [[VMS Service]] (gRPC and HTTP range), [[Media Server]] (live RTSP)
- Downstream: none. Operators are the end users.
- Related: [[Security and Network]], [[Observability]], [[Customer Site Overview]], [[Clip Store]]
