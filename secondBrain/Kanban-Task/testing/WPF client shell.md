---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
  - "[[vms_client_stack]]"
---

----
## Goal

The client application that everything else in the UI lives inside: host, DI, MVVM, navigation, and
a gRPC connection that recovers on its own.

## Acceptance criteria

- [ ] Starts, connects, and shows the camera list from the backend
- [ ] The backend restarting does not require restarting the client; the connection comes back and
      says so in the UI
- [ ] The backend being down shows a clear state instead of a frozen window or a crash
- [ ] Two windows across two screens, as the design calls for
- [ ] No view model talks to gRPC types directly; the generated types stop at a client service

## Scope

**In:** the host, DI, MVVM wiring, the gRPC client service, reconnect, the shell and navigation,
settings.

**Out:** the camera wall and playback, which are their own cards. Login, which the POC does not build.

## Where the work happens

`client/EagleEyes.Client`

## Plan

- [ ] `Microsoft.Extensions.Hosting` inside WPF, so the client gets the same DI and logging as the
      service
- [ ] CommunityToolkit.Mvvm; no hand-rolled MVVM base classes
- [ ] Reconnect with backoff, and a visible connection state. An operator has to know what they are
      looking at
- [ ] Decide where the video control lives, because `[[Camera wall]]` and
      `[[Playback, overlay and alarm list]]` both need it

## Model

Sonnet.

## Session log

- 12:04 · DONE · Shared contract built first, by hand, so two parallel agents could not collide on it: `src/EagleEyes.Contracts/Protos/camera.proto` with `service CameraService { rpc ListCameras }` and a `Camera` message (id, display_name, stream_path, enabled), `GrpcServices="Both"`. Codegen verified on macOS; it emits Camera.cs and CameraGrpc.cs. Playback and events were deliberately left out of the proto; they belong to [[gRPC API and playback endpoint]].
- 12:07 · DONE · Client written in `src/EagleEyes.Client`: `Microsoft.Extensions.Hosting` host built in App.xaml.cs with DI, configuration and logging, `StartupUri` removed so the window comes from DI; `ClientSettings` bound from the `Client` section so `Client__BackendAddress` works as an environment override; `ICameraCatalog`/`CameraCatalog` as the single place the generated gRPC types appear, translating `RpcException` into `CatalogUnavailableException`; `ConnectionMonitor` background service polling while healthy and retrying with exponential backoff plus jitter, capped, catching everything so a stray task cannot kill the process; CommunityToolkit.Mvvm view models with `[RelayCommand]`, no hand-rolled MVVM base; shell window with navigation and a bound connection indicator; a second window for the second screen; placeholder camera wall and playback views, each with a TODO naming the card that fills it. Criterion 5 checked by grep: `EagleEyes.Contracts.V1` appears only in CameraCatalog.cs and in the `AddGrpcClient` registration in App.xaml.cs, in no view model, model or XAML.
- 12:07 · DONE · Backend side of the same contract built in parallel in `src/EagleEyes.Service/Cameras/`: `ICameraSource` with `CameraInfo`, `ConfigurationCameraSource` reading bound options, and `CameraGrpcService` doing nothing but mapping and logging. Cameras now come from `appsettings.json` (cam01 Front Door enabled, cam02 Parking Lot enabled, cam03 Warehouse disabled). `Program.cs` refactored to `EagleEyesHost.Build(args, configureServices?)` so tests can swap registrations. The database card replaces one `AddSingleton<ICameraSource, ...>` line and nothing else.
- 12:07 · DONE · MEASURED, not assumed: gRPC and `/health` CANNOT share one plaintext port. A single `Http1AndHttp2` plaintext endpoint failed with `Grpc.Core.RpcException : Status(StatusCode="Internal", Detail="Error starting gRPC call. HttpRequestException: The HTTP/2 server closed the connection. HTTP/2 error code 'HTTP_1_1_REQUIRED' (0xd). (HttpProtocolError)`. Without TLS Kestrel treats a mixed endpoint as HTTP/1.1 only. So the POC uses two ports: gRPC on `http://localhost:5080` (Http2) and health on `http://localhost:5081` (Http1). `/health` is also reachable on 5080 over HTTP/2 only. Both confirmed with curl against a running service.
- 12:08 · DONE · Real automated proof on this Mac: new `tests/EagleEyes.Service.Tests` (xunit.v3) starts the real host on free localhost ports and calls `ListCameras` through a real gRPC client over the wire. 3 tests: field mapping through a fake source, the exact three cameras from appsettings, and `/health` returning `{"status":"ok"}`. Full repo: `dotnet build EagleEyes.NonWindows.slnf -t:Rebuild` compiled all 7 projects green, `dotnet build src/EagleEyes.Client` green, `dotnet test` **7 passed, 0 failed, 0 skipped**.
- 12:08 · TESTING · Card moved In progress -> Testing. The code compiles and the backend half is genuinely tested here, but FOUR of the five acceptance criteria are about the application RUNNING, and a WPF application cannot be launched on macOS. They are unproven, and calling this card Done would hide that.

## Waiting to be tested

**Proven on this Mac:**
- Criterion 5, no view model talking to gRPC types: verified by grep, the generated namespace appears
  in two files only, neither a view model.
- The backend half of criterion 1: `ListCameras` really serves three configured cameras over the wire,
  proved by 3 automated tests out of 7 passing.
- Both halves compile. `-t:Rebuild` on all 7 non-Windows projects and a client build, both green,
  0 warnings.

**Unproven, and not provable on this machine:**
- Criterion 1, starts and shows the camera list. The client has never been launched anywhere, and has
  never talked to the live backend.
- Criterion 2, surviving a backend restart with the UI saying so. The backoff is written, never run.
- Criterion 3, a clear state instead of a frozen window when the backend is down. Written, never run.
- Criterion 4, two windows across two screens. The second window is placed at the primary screen's
  right edge when the virtual desktop is wider. That assumes the second monitor sits to the right, it
  is not DPI-aware, and it has never met real hardware.

**Test that would prove them:** run the client on Windows against the service, with the service stopped
at startup, then started, then killed and restarted, on a two-monitor desk.
**What that test needs:** a Windows machine. Nothing on this Mac substitutes for it.

Dependency note: this card was built ahead of [[gRPC API and playback endpoint]] on the owner's explicit
instruction to build the client anyway. It defined only the slice of the contract it needed,
`ListCameras`; playback, events and alarms are untouched and still belong to that card. The verdict
from [[Spike camera wall decode]] is still outstanding, which is why no video rendering was built here.

## Links

- Related: [[VMS Client stack decision]], [[POC scope]]
