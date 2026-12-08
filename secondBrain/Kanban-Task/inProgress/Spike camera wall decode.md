---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[inProgress]]"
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

-

## Blocked by

Nothing. This is the first card that can run without the owner, because the sample loop stands in for
the cameras.

## Links

- Related: [[POC scope]], [[VMS Client stack decision]], [[Hardware Sizing]]
