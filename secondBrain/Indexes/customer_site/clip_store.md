---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:56:00
Indexes:
  - "[[customer_site]]"
---

----

## Purpose

Keep short pre- and post-event video clips for review and for later sync.

## Responsibilities

- Maintain a short rolling buffer per camera so pre-event footage exists when a rule fires
- Cut and store clips around events
- Enforce retention and disk caps
- Attach clip ids or URLs back to the event

## Inputs / outputs

- In: clip requests and event ids from [[local_event_bus]]; raw frames or GOP buffers from the ingest path
- Out: objects in MinIO; clip metadata on the event

## Interfaces / tech choices

- MinIO (S3 API) on the edge box
- Object key scheme: site / camera / event / clip
- Retention by age and/or size

## Key design decisions

- Inference drops stale frames, but a separate rolling buffer is kept for clips
- This module stores event clips, not continuous recording (continuous recording can stay on the NVR / main stream)
- Retention is local first; [[edge_agent]] may upload later

## Open questions

- Pre / post window defaults and per-rule overrides
- Codec and container; whether to store substream, main stream, or both
- Retention vs disk size on the first hardware SKU

## Links

- Upstream: [[local_event_bus]], [[ingest]]
- Related: [[edge_agent]]


```dataview
table Creation_date, Modification_date
from [[clip_store]]  sort Creation_date DESC
```

---
## Flash cards section
