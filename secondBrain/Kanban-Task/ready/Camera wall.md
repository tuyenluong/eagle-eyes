---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[ready]]"
  - "[[vms_client_stack]]"
Priority: 5
---

----
## Goal

Nine sub-stream tiles at once, with GPU decode, that can run for days without growing, and that
tears down cleanly when the layout changes.

## Acceptance criteria

- [ ] 9 tiles live, on the sub stream, with hardware decode confirmed rather than assumed
- [ ] Switching layout and paging through cameras recycles tiles; memory is flat after 50 switches
- [ ] A dead camera shows as dead in its tile and does not freeze the other eight
- [ ] 12 hours running with CPU, GPU and RAM measured at the start and the end, both written down
- [ ] Double-click to fullscreen on the main stream, and back, without leaking a decoder

## Scope

**In:** the tile control, the layout, tile recycling, per-tile state, fullscreen on the main stream.

**Out:** overlays, which belong with playback. Rule and zone drawing on the live view.

## Where the work happens

`client/EagleEyes.Client`

## Plan

- [ ] Recycle decoders rather than creating a control per camera. This is where the memory goes
- [ ] Each tile owns its own state machine: connecting, playing, stalled, failed. Nine of these are
      not nine booleans
- [ ] Repeat the spike measurement inside the real client, because the real client has a UI thread
      that the spike did not

## Model

Opus. This is where the client fails first, and the failure is slow and hard to attribute.

## Session log

-

## Blocked by

Depends on [[WPF client shell]] and [[Spike camera wall decode]].

## Links

- Related: [[VMS Client stack decision]], [[POC scope]], [[Hardware Sizing]]
