---
Creation_date: 2026-12-10 00:34
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[architecture_decisions]]"
Priority: 17
---

----
## Goal

Playback works the same for the client in every Recording Mode: the service picks our segments, the
NVR, or both stitched by time, and serves all of it over the existing HTTP range endpoint (D12,
amended 2026-12-10).

## Acceptance criteria

- [ ] A router resolves a camera and time range to sources: our segment index (VMS), the NVR
      (NVR), or both in time order (Hybrid), with gaps reported as gaps
- [ ] NVR footage is fetched through `INvrAdapter.FetchWindowAsync` into a short-lived fMP4 cache
      with a size cap and expiry, and served by the same HTTP range endpoint
- [ ] The client code does not change; a test proves the same request shape works for a VMS and an
      NVR camera
- [ ] The cache never fills the recording volume: proven by a test at the cap

## Scope

- In: the router, the cache, wiring into the playback endpoint
- Out: the NVR protocol itself ([[NVR adapter over ONVIF]])

## Where the work happens

- Repo or vault path: `backend/EagleEyes.Service`
- Related notes: [[Architecture Decisions]] D12, [[NVR Adapter]], [[VMS Client]]
- Anything outside this machine this touches (push, publish, deploy, send): no

## Plan

- [ ] Source resolution and its tests with a fake adapter
- [ ] Cache with cap and expiry
- [ ] Hook into the existing playback endpoint

## Model

Sonnet.

## Session log

- 2026-12-10 00:50 · DONE · card written from the Miro board drift review; `<OWNER>` ruled that the board is the new standard on this point and set the priority low · [[Architecture Decisions]]

## Blocked by

Nothing to start. Depends on [[NVR adapter over ONVIF]] for the real source; it can be built against
the fake adapter first.

## Links

- Related: [[gRPC API and playback endpoint]], [[Playback, overlay and alarm list]]
