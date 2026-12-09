---
Creation_date: 2026-12-10 00:34
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[nvr_adapter]]"
Priority: 16
---

----
## Goal

VMS Service can import an NVR's channels, map them to cameras, give MediaMTX each channel's RTSP URI,
search recordings and fetch a time window, over ONVIF Profile S and G (D20).

## Acceptance criteria

- [ ] `INvrAdapter` in `Core` as described in [[NVR Adapter]], with an ONVIF implementation in the service
- [ ] Channel import maps NVR channels to cameras and survives a re-import without duplicates
- [ ] For an NVR-mode camera, MediaMTX's path source is the NVR channel; a camera marked as beyond
      the NVR's stream limit is pulled from the camera directly
- [ ] `FindRecordingsAsync` and `FetchWindowAsync` work against a fake ONVIF NVR in tests, and the
      fetched window is a `-c copy` fMP4
- [ ] Health reports disks, channels online and the clock offset to the VMS PC
- [ ] Proven against one real NVR, model written down; until then the card waits in Testing

## Scope

- In: the interface, the ONVIF implementation, channel mapping, MediaMTX source selection, health
- Out: vendor SDK plugins (a later card, after the redistribution question is answered), playback
  serving ([[Playback router for NVR and Hybrid]])

## Where the work happens

- Repo or vault path: `backend/EagleEyes.Core`, `backend/EagleEyes.Service`
- Related notes: [[NVR Adapter]], [[Media Server]], [[Architecture Decisions]] D20
- Anything outside this machine this touches (push, publish, deploy, send): no

## Plan

- [ ] Interface and a fake NVR for tests
- [ ] ONVIF Profile S live URI and channel import
- [ ] ONVIF Profile G search and replay fetch
- [ ] Health and clock offset

## Model

Opus for the Profile G part, which is where NVRs differ; Sonnet for the rest.

## Session log

- 2026-12-10 00:50 · DONE · card written from the Miro board drift review; `<OWNER>` ruled that the board is the new standard on this point and set the priority low · [[Architecture Decisions]]

## Blocked by

Nothing to start. The real-NVR criterion needs a Dahua or Hikvision NVR on the network, which is
`<OWNER>`'s to supply. Depends on [[Recording Mode per site and camera]].

## Links

- Related: [[NVR Adapter]], [[MediaMTX deployment and path control]]
