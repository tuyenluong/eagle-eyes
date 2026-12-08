---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
  - "[[vms_client_stack]]"
---

----
## Goal

Answer one question with a measurement: can this machine decode and draw 9 sub streams at once,
and at what cost. Throwaway code, deleted when the number is written down.

## Acceptance criteria

- [ ] 9 tiles decoding at once for 30 minutes without a crash or a growing memory curve
- [ ] CPU, GPU and RAM written into this note as numbers, with the machine named
- [ ] The same measured with GPU decode off, so the gain is known rather than assumed
- [ ] A stated answer to "how many tiles before it falls over on this machine"

## Scope

**In:** one small WPF window, 9 hardcoded RTSP URLs, LibVLCSharp 3.x, a timer that logs
`PerformanceCounter` and `nvidia-smi` output.

**Out:** MVVM, DI, configuration, tile recycling, anything reusable. This code is not kept.

## Where the work happens

`tools/Bench`, deleted or archived after the number lands in this note.

## Plan

- [ ] **No real cameras needed.** Loop one sample recording into MediaMTX nine times with FFmpeg
      `-stream_loop -1 -re -c copy`, publishing to nine paths. Nine readers, nine decodes, same load
      on the client as nine cameras
- [ ] Match the sub stream profile from [[Hardware Sizing]]: D1 or 720p, 10 to 15 fps, H.265
- [ ] Measure with hardware decode on, then off
- [ ] Write the numbers here, then say whether LibVLCSharp 3.x stays

## Model

Sonnet. Small and self-contained, but the measurement has to be honest.

## Session log

- 2026-12-08 09:03 · DONE · Built and proved the 9-stream test rig on a Mac (MediaMTX v1.22.1 pinned, SHA-256 verified for darwin_arm64 and windows_amd64; 9 per-camera H.265 720p12 samples; start/stop scripts; README) · tools/Bench/stream-rig/ and deploy/mediamtx/README.md in the eagleEyes repo; ffprobe of all 9 URLs, API showed 9 ready publishers, 11.5 min soak with no process death, stop.sh left zero ffmpeg/mediamtx processes
- 2026-12-08 09:03 · BLOCKED · The decode measurement needs a Windows machine with the target GPU; no number was taken on the Mac · see Results and Blocked by

## Results

Rig only. No decode result yet.

**Stream properties** (ffprobe of rtsp://127.0.0.1:8554/cam01 .. cam09 over TCP, all nine identical): codec hevc (H.265), 1280x720, yuv420p, r_frame_rate = avg_frame_rate = 12/1 (12 fps). Sample files: 120.0 s each, 1.016 to 1.018 Mbps (container bit_rate), keyframe every 24 frames. MediaMTX API listed each path with track H265.

**Rig held for 10 minutes** (macOS, Apple M4 Pro, MediaMTX v1.22.1, ffmpeg 8.1.2): run from 08:50:48 to 09:02:20 (11.5 min, about 5 loop wraps of the 120 s sample), nine ffmpeg readers attached the whole time (`-c copy -f null /dev/null`). Sampled every 30 s: MediaMTX plus 9 publisher processes all alive (10/10) at every sample, API showed 9 paths, 9 ready publishers, 9 readers at every sample until the readers' own 660 s limit ended. No errors in the readers' or publishers' logs. Earlier check: 18 simultaneous readers (9 copy + 9 decoding to /dev/null) showed reader count 18 and all stayed up for 40 s; reader count was 0 before and after. Readers that decode from their first packet log "Could not find ref with POC" for about 2 s until the first keyframe, then run clean. `stop.sh` was run three times, including once with a reader attached; `pgrep -fl "ffmpeg|mediamtx"` found nothing each time.

**No decode performance number was taken.** This machine is a Mac (Apple M4 Pro). Its GPU, hardware decoder (VideoToolbox) and UI framework (no WPF) all differ from the Windows target, so any CPU, GPU or fps figure from it would be misleading and none is recorded. The rig was only checked for correctness.

## Waiting to be tested

**Unproven criterion:** the CPU and GPU cost of 9 tiles, with hardware decode on and then off.
**Test that would prove it:** the 30 minute measurement described below.
**What that test needs:** a Windows PC with the target GPU. A number measured on this Mac would be
meaningless for the target machine, so none is offered.

The rig is done. The measurement itself needs:

- A Windows PC with the target GPU (the machine the answer is for), named in the result.
- The .NET SDK on that PC (the same major version as the repo's global baseline) to build the WPF spike in `tools/Bench`.
- The WPF spike on that PC: one window, 9 hardcoded URLs rtsp://127.0.0.1:8554/cam01..cam09 (or the rig PC's address), LibVLCSharp 3.x, a timer logging `PerformanceCounter` and `nvidia-smi`. It is not written yet.
- Run `tools/Bench/stream-rig` there (ffmpeg on PATH; samples copied from the Mac's `.tools/media/` or regenerated), measure 30 minutes with hardware decode on and then off, then fill in the acceptance criteria. The `.ps1` scripts have not been tried on Windows.

## Links

- Related: [[POC scope]], [[VMS Client stack decision]], [[Hardware Sizing]]
