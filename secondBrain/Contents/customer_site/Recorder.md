---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[recorder]]"
---

----

## Purpose

Record every camera's main stream 24/7 to a dedicated disk. The product is a VMS that records itself, not an AI layer on top of someone else's NVR (D4).

## Responsibilities

- Read the main stream of each camera from [[Media Server]] over RTSP.
- Write fMP4 or MP4 segments continuously with FFmpeg `-c copy`. No re-encode.
- Write to a surveillance HDD or RAID volume that is separate from the OS disk.
- Enforce retention by age and by total size. Delete the oldest segments first.
- Keep segment index data so [[VMS Service]] can find the segment for a given time.
- Report free space on the recording volume to [[Observability]].

## Inputs / outputs

- In: main stream RTSP from [[Media Server]], one FFmpeg process per camera.
- Out: segment files on the recording volume. Segment index and metadata to [[VMS Service]].
- Read path: segments are served to the [[VMS Client]] by VMS Service over HTTP range requests (D12). The client never opens this volume.
- Clip source: [[VMS Service]] cuts pre-event and post-event clips from these segments (D5).

## Interfaces / tech choices

- FFmpeg, stream copy (`-c copy`), so CPU use is close to zero
- Container: fMP4 or MP4 segments
- Storage: filesystem on a dedicated HDD or RAID volume
- Retention: by age and by size, applied by a [[VMS Service]] background job
- Licensing: FFmpeg is LGPL when built without GPL components. A closed-source product that bundles FFmpeg must use an LGPL-compliant build, link dynamically, and ship the licence notice. Check the exact build flags before shipping.

## Key design decisions

- Stream copy only. Re-encoding 24/7 video for many cameras would load the VMS PC for no benefit.
- The recording volume is separate from the OS disk, so a full or failing recording disk does not stop the OS.
- Segment length is a trade-off. Short segments (for example 1 minute) make clip cuts precise and give small loss on a crash. Long segments reduce file count and index size, but a pre-event clip may start earlier than needed.
- The same segments serve both continuous playback and event clips. There is no separate pre-event buffer (D5).
- Recording continues when the VMS Client is closed.

## Open questions

- Segment length to choose for v1. This needs a test on the target disks: clip precision against file count and index size.
- Behaviour on power loss: how many seconds of the last segment are lost and whether the file is playable.
- Disk sizing: expected bitrate per main stream at 4 MP and H.265, and the days of retention that gives on the chosen RAID layout.
- Whether to use RAID or a single disk per site, and how a failed disk is reported.
- Licence review: whether the shipped FFmpeg build can be closed-source under its LGPL terms, confirmed by counsel.

## Links

- Upstream: [[Media Server]] (main stream), [[CCTV Cameras]]
- Downstream: [[VMS Service]] (segment index, clip cuts, playback), [[Clip Store]]
- Related: [[Observability]] (free space), [[Security and Network]] (personal data on disk, Decree 13/2023/NĐ-CP), [[Customer Site Overview]]
