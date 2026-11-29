---
Creation_date: 2026-11-29 23:56
Modification_date: Sunday 29th November 2026 23:59:00
Indexes:
  - "[[customer_site]]"
---

----

Pull frames from cameras and feed inference with the latest picture only, not a backlog of stale video.

## Content

- [[ingest_content]]

## Related

- Upstream: [[cctv_cameras]]
- Downstream: [[gpu_inference_workers]]
- Related: [[clip_store]], [[local_config]]

```dataview
table Creation_date, Modification_date
from [[ingest]]  sort Creation_date DESC
```

---
## Flash cards section
