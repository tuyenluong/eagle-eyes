---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-10
Indexes:
  - "[[blocked]]"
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
- 2026-12-09 23:36 · DONE · Second slice, a per-open token so a late callback from the previous camera is not credited to the new one. `ITileDecoder.Open` takes a `long openToken`; `FrameDecoded` now carries `TileFrameEventArgs` and `TileDecoderErrorEventArgs` gained `OpenToken`, so the decoder reports the token of the open that produced the callback. `WallTile` issues a fresh increasing token on every open, retry reopens included, clears it on close, release, failure and dispose, and drops any frame or error whose token is not current. 11 new tests in `tests/EagleEyes.Client.Core.Tests/StaleCallbackTests.cs`: a stale frame after reopen leaves the new camera Connecting and its 10 s connect timeout still fires; a stale error does not fail it; the current token still plays and still fails; late frames after a layout switch, a page flip and a retry reopen are ignored; a callback after close is ignored; stale callbacks during fullscreen do not touch the fullscreen tile. `dotnet test --solution EagleEyes.NonWindows.slnf` 542 to 553 passed, 0 failed, 0 skipped, twice, and `dotnet build EagleEyes.sln` 0 errors, both re-run by the session. One subagent run had 2 failures: one was its own wrong camera id in a new test, fixed; the other was not identified and did not come back in four later runs. Unproven: the token check and the state change are not one atomic step, so a callback racing a reopen on another thread could still slip through; that needs the real decoder's threading model. No acceptance criterion ticked. Commit `a72f864` on dev, not pushed.
- 2026-12-09 23:47 · DONE · Third slice, the wall wired into the client. `client/EagleEyes.Client.Core/Wall/CameraWallPresenter.cs` (platform-neutral, no dispatcher): owns a `CameraWall`, takes `WallCamera(Id, Label)`, exposes per-slot `WallSlotView` (camera id, label, `TileState`, state text), page and fullscreen state, `SetLayout`, `NextPage`, `PreviousPage`, `EnterFullscreen`, `ExitFullscreen`, `Tick`, and a `Changed` event raised only when the published view differs. 5 new tests in `tests/EagleEyes.Client.Core.Tests/CameraWallPresenterTests.cs`. `CameraWallViewModel` now maps the enabled cameras already fetched by `ConnectionStatusViewModel` into the presenter, ticks it on a 500 ms `DispatcherTimer`, and exposes tile view models and layout and page commands; `Pages.xaml` replaces the placeholder with layout buttons 1, 4, 9, previous and next page and a `UniformGrid` of tiles showing camera name and state. `NullTileDecoderFactory` stands in for the decoder (never produces a frame, so tiles reach Failed after the connect timeout and retry); no decoder package added. `dotnet test --solution EagleEyes.NonWindows.slnf` 553 to 558 passed, 0 failed, 0 skipped, and `dotnet build EagleEyes.sln` 0 errors, 0 warnings (incremental), both re-run by the session. Unproven: the WPF side only compiles here, so the bindings (the `UniformGrid` column binding, string command parameters) have never run; no fullscreen gesture in the XAML yet; tiles show text only; the view model is a singleton shared with the second window. No acceptance criterion ticked. Commit `467028c` on dev, not pushed.
- 2026-12-10 00:03 · DONE · Fourth slice, the fullscreen gesture and re-entrant callbacks. `CameraWallPresenter.ToggleFullscreen(int slot)` and `IsFullscreen`: exits when a slot is fullscreen, otherwise enters on that slot (main stream, other tiles released, as the wall already did), and ignores an empty or out-of-range slot. `CameraWallViewModel` gains a toggle command, an exit command and `IsFullscreen` (one column while fullscreen); `Pages.xaml` binds a `LeftDoubleClick` on the tile to the toggle and Escape on the page to exit. Re-entrancy decided safe with no code change: `TileStateMachine` raises `StateChanged` outside its lock and `WallTile` invalidates the open token before closing the decoder, so close, retry, layout switch, fullscreen or dispose called from inside a decoder frame or error callback leaves the wall consistent; 8 tests in `tests/EagleEyes.Client.Core.Tests/ReentrancyTests.cs` prove it with the fake decoder, plus 5 toggle test cases in `CameraWallPresenterTests.cs`. `dotnet test --solution EagleEyes.NonWindows.slnf` 558 to 571 passed, 0 failed, 0 skipped, and `dotnet build EagleEyes.sln` 0 errors, 0 warnings, both re-run by the session. Unproven: the double-click and Escape bindings only compile, and Escape on the page may need keyboard focus inside it; a `StateChanged` subscriber that releases a tile while `Show` is assigning it could leave an open decoder on an Idle tile (not tested). No acceptance criterion ticked. Commit `389c488` on dev, not pushed.
- 2026-12-10 00:12 · DONE · Fifth slice, re-entrant assign and long stalls. A real bug: `StateChanged` (Connecting) was raised before the decoder opened, so a subscriber that released the tile closed a decoder not yet open and the outer assign then opened it, leaving an Idle tile with an open decoder; a subscriber that reassigned the tile left the decoder on the old camera. `WallTile` now opens through one path that opens only if the tile is still connecting to the same camera and stream, is not disposed, and no nested call already opened it; `CameraWall` gains a view-version counter so an outer layout or page loop stops after a nested view change. A tile Stalled for 15 s (`TileTimings.DefaultStallToFailedLimit`) now goes to Failed with reason "stalled too long" and enters the normal backoff; one older test that asserted Stalled forever was rewritten to check the limit minus 1 ms. New tests: 7 in `tests/EagleEyes.Client.Core.Tests/AssignReentrancyTests.cs` (release, layout switch, reassign, fullscreen and dispose from inside the assign's Connecting event, release from inside a backoff retry; every test checks each decoder is open exactly when its tile is active, on its camera and stream; 5 failed before the fix), `StallToFailedTests.cs` on a 9-tile wall with an injected clock (14.9 s stays Stalled, past 15 s Failed and closed, reopened at 1 s backoff and plays, a frame at 10 s restarts the limit, tiles 1 to 8 untouched), and one state-machine test. `dotnet test --solution EagleEyes.NonWindows.slnf` 571 to 584 passed, 0 failed, 0 skipped, and `dotnet build EagleEyes.sln` 0 errors, 0 warnings, both re-run by the session. The subagent saw one `EagleEyes.Service.Tests` failure on its first run that passed on rerun and was not identified. Unproven: cross-thread view changes. No acceptance criterion ticked. Commit `04c2e1a` on dev, not pushed.
- 2026-12-10 00:31 · BLOCKED · Sixth slice, the wall across threads (`3371f28`). A real decoder may raise frames and errors on any thread while the UI thread changes the view; one re-entrant lock owned by `CameraWall` is now passed to every `WallTile` and taken by every public wall method and by both decoder callbacks, which check their open token under it, so the view counter and disposed flag are only touched under the lock. 3 new tests in `tests/EagleEyes.Client.Core.Tests/CrossThreadTests.cs`: 4 threads firing current and stale callbacks against 3000 page, layout, fullscreen and tick steps with the decoder invariants checked every 100 steps; Dispose racing callbacks for 40 rounds; Dispose waits for a callback already inside the wall (this one failed with the callback-side lock removed; the two random-race tests passed both ways). Suite 584 to 587 passed, 0 failed, 0 skipped, re-run by the session; build 0 errors, 0 warnings. The subagent saw one unnamed failure in 1 of 10 full-suite runs, not reproduced in the session run or 9 others. No Mac slice is left, so the card moves to Blocked on the Windows decode verdict.

## Next slices

1. ~~Wire `CameraWall` into `CameraWallViewModel`~~ done at `467028c`. Left from it: ~~a double-click gesture for fullscreen in the XAML~~ done at `389c488`; a `VideoView` inside each tile once a real decoder exists, and whether the second window should get its own wall instead of sharing the singleton.
2. Open points for a real decoder, from the first slice: ~~a per-open token so a late frame from the previous camera is not counted for the new one~~ done at `a72f864`; ~~whether `Close` may be called from inside the decoder's own error callback~~ safe, proven at `389c488`; ~~whether a `StateChanged` subscriber may release a tile while `Show` assigns it~~ it could not, fixed at `04c2e1a`; ~~whether a tile stalled for a long time should go to Failed~~ yes after 15 s, at `04c2e1a`. ~~the wall's view counter and disposed flag assume one thread~~ removed at `3371f28`: one re-entrant lock owned by the wall covers every public view change and every decoder callback, so the wall no longer depends on the real decoder's threading model. The rule this leaves for the real decoder: its `Open`, `Close` and `Dispose` must not wait for an in-flight callback, and a `StateChanged` handler must not block on another thread that calls into the wall (both written in the doc comments). Unproven: the two random-race stress tests passed before the fix as well, so only the Dispose-waits test proves the old code was wrong; `TileCount`, `PageIndex` and `FullscreenTile` are read without the lock.
3. The real decoder behind `ITileDecoder`, after [[Spike camera wall decode]] has its Windows verdict, then the 50-switch memory and 12-hour measurements on Windows.

## Blocked by

Depends on [[WPF client shell]] and [[Spike camera wall decode]].

Since 2026-12-10 00:31 the Mac has no slice left on this card: every remaining step needs the
real decoder, and the decoder is chosen by the Windows verdict of [[Spike camera wall decode]].
What a human has to do before this card can move: run the decode spike on a Windows PC with the
target GPU (`tools/Bench/stream-rig`, 30 minutes with hardware decode on and then off, as that
card's "Waiting to be tested" says) and record the verdict there. Then this card goes back to
Ready, and its next slice is the real decoder behind `ITileDecoder`, then the 50-switch memory
and 12-hour measurements on Windows.

## Links

- Related: [[VMS Client stack decision]], [[POC scope]], [[Hardware Sizing]]
