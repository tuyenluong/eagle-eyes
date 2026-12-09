---
Creation_date: 2026-11-29 23:59
Modification_date: 2026-12-07
Indexes:
  - "[[clip_store]]"
---

----

## Purpose

Store the video that the product keeps. There are two separate storage targets and they are never one box:

- **Recording volume**: continuous 24/7 recording, written by FFmpeg.
- **Object store**: event snapshots and event clips, held in MinIO.

## Responsibilities

- Write continuous fMP4/MP4 segments 24/7 from the main stream to the recording volume
- Store event snapshots and event clips in the object store
- Cut pre- and post-event clips backwards and forwards out of the 24/7 segments when an event arrives (VMS Service does the cut)
- Attach a `clip_ref` to the event that points back to the object store
- Enforce retention on the recording volume by age and by size
- Enforce retention on the object store separately

## Inputs / outputs

- In: main stream from [[Media Server]] (MediaMTX) for recording; event records from [[Event Bus]] (MQTT) for clip cutting; detection frames for snapshots
- Out: 24/7 segments on the recording volume; snapshots and clips in MinIO; `clip_ref` on the event

## Interfaces / tech choices

- Recording volume: dedicated surveillance HDD or RAID, separate from the OS disk. Plain filesystem.
- Recording writer: FFmpeg with `-c copy` (no re-encode) from the main stream, into fMP4/MP4 segments
- Playback: VMS Service serves segments to [[VMS Client]] over HTTP range requests (the client does not read the volume directly)
- Object store: MinIO over the S3 API, on the VMS PC or the AI server
- Object key scheme: site / camera / event / clip (snapshots use the same scheme)
- Retention: by age and size on the recording volume; by its own age and size policy on the object store

## Key design decisions

- The product records continuously itself. It is a VMS that records, not an AI box attached to someone else's NVR.
- The recording volume and the object store are separate targets. Retention and disk caps apply to each one separately.
- There is no separate pre-event rolling buffer. Pre-event and post-event footage is cut out of the existing 24/7 segments when an event arrives.
- Per Recording Mode (D4, revised 2026-12-10): **VMS** cuts from our 24/7 segments; **Hybrid** cuts from the short ring of segments the Recorder keeps for that camera (D5h), or fetches the window from the NVR by time when the NVR's stream limit leaves no room for the ring; **NVR** fetches the window from the NVR through the [[NVR Adapter]]. In every mode the result lands in the object store under the same key, so the alarm list does not know where a clip came from.
- Event snapshots and event clips live in the object store. The 24/7 segments stay on the recording volume.
- Every event carries a `clip_ref` back to the object store.
- Recording keeps running when the VMS Client is closed.

## Open questions

- Pre / post window defaults and per-rule overrides
- Retention values (age and size) for the recording volume and the object store on the first hardware SKU
- Segment length and container details for the 24/7 segments (fMP4 vs MP4 per use)

## Links

- Upstream: [[Event Bus]], [[Frame Ingest]], [[Media Server]], [[Recorder]]
- Related: [[VMS Service]], [[VMS Client]], [[Observability]] (free space on the recording volume)
