---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[inProgress]]"
  - "[[vms_client_stack]]"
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
      (logic done at `3030210` behind a decoder seam: each slot creates its decoder once and reopens
      it; a real decoder and its memory are not shown)
- [x] Each tile owns its own state machine: connecting, playing, stalled, failed. Nine of these are
      not nine booleans (`3030210`, `client/EagleEyes.Client.Core/Wall/TileStateMachine.cs`)
- [ ] Repeat the spike measurement inside the real client, because the real client has a UI thread
      that the spike did not

## Model

Opus. This is where the client fails first, and the failure is slow and hard to attribute.

## Session log

- 2026-12-09 23:17 · DONE · Pulled from Ready by the 23:15 night tick (Priority 5); no Testing card could be proven on the Mac and the gRPC card had no Mac slice left that needs no owner decision.
- 2026-12-09 23:21 · DONE · First slice, the logic that needs no GPU and no Windows, in a new `net11.0` library `client/EagleEyes.Client.Core` (may not reference WPF, Windows-only APIs or a decoder package; the WPF client references it) with `tests/EagleEyes.Client.Core.Tests`, both added to `EagleEyes.sln` and `EagleEyes.NonWindows.slnf` by the session. `TileStateMachine`: Idle, Connecting, Playing, Stalled, Failed; an invalid transition returns false and changes nothing, because a decoder callback can arrive late from another thread; stall (3 s without a frame) and connect timeout (10 s) are checked in `Tick()` on an injected `TimeProvider`; retry backoff 1 s doubling to a 30 s cap, reset on Playing. `ITileDecoder` and `ITileDecoderFactory` are the decoder seam, since the decode spike is still unproven. `CameraWall`: layouts 1, 4 and 9 only, paging, a slot creates its decoder once ever and reopens it on a new camera; a slot outside the layout or page is closed and Idle but keeps its decoder; fullscreen reopens that tile on the main stream and releases the others, exit puts the page back on sub streams. 50 new tests with a fake decoder and a hand-written clock: every valid and invalid transition, stall and recovery, one tile failed while eight keep playing with zero state changes over 30 simulated seconds, 50 layout switches plus 50 page flips create 9 decoders in total, 50 fullscreen round trips create none. `dotnet test --solution EagleEyes.NonWindows.slnf` 492 to 542 passed, 0 failed, 0 skipped; `dotnet build EagleEyes.sln --no-incremental` 0 errors, 3 older analyzer warnings in `tests/EagleEyes.Data.Tests`; both re-run by the session. No acceptance criterion ticked: they all need a real decoder on Windows. Commit `3030210` on dev, not pushed.

## Next slices

1. Wire `CameraWall` into `CameraWallViewModel` with a dispatcher timer calling `Tick()`, map `CameraInfo` to the camera id, and show the tile state in each tile. Compiles on this Mac, runs only on Windows.
2. Open points for a real decoder, from the first slice: a per-open token so a late frame from the previous camera is not counted for the new one; whether `Close` may be called from inside the decoder's own error callback; whether a tile stalled for a long time should go to Failed.
3. The real decoder behind `ITileDecoder`, after [[Spike camera wall decode]] has its Windows verdict, then the 50-switch memory and 12-hour measurements on Windows.

## Blocked by

Depends on [[WPF client shell]] and [[Spike camera wall decode]].

## Links

- Related: [[VMS Client stack decision]], [[POC scope]], [[Hardware Sizing]]
