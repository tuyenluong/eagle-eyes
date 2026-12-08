---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[done]]"
  - "[[vms_service_stack]]"
---

----
## Goal

Prove or break D5. Cut a clip backwards out of 24/7 segments and measure how far off the start lands,
in seconds. If it cannot be cut cleanly, the no-pre-buffer decision is wrong and we need to know now
rather than after the recorder is built.

## Acceptance criteria

- [x] Written down: the measured error between the requested clip start and the real first frame,
      over at least 20 cuts at random offsets
- [x] The same measured at two keyframe intervals, so the relationship is visible rather than guessed
- [x] A cut that spans two segment files works and has no visible seam
- [x] A stated verdict on D5, with the numbers behind it

## Verdict on D5

**D5 survives, with one stated caveat and one condition.**

Cutting a clip backwards out of segments already on disk works. No pre-event buffer is needed. Across
44 copy cuts the stored data was **never late, not once** — it was early in all 44 — and in the common
single-file case the clip a player actually presents starts within one frame interval of the requested
instant, for 0.018 s of work and no re-encoding.

**The numbers.** 960x540, 15 fps, libx264 crf 23, 600 s recording, 60 s target segments, 10 s clips,
22 offsets per configuration: 8 random, 5 just after a keyframe, 4 just before one, 5 crossing a
segment boundary. 88 rows in `results.csv`.

| keyint | segments | method | reading | n | min | median | max | late | early | exact |
|---|---|---|---|---|---|---|---|---|---|---|
| 2.0 s | 60.0 s | copy | stored | 22 | -1.9930 | -0.9215 | -0.0667 | 0 | 22 | 0 |
| 2.0 s | 60.0 s | copy | played | 22 | -1.7520 | +0.0000 | +0.0533 | 7 | 8 | 7 |
| 2.0 s | 60.0 s | reenc | both | 22 | +0.0000 | +0.0098 | +0.0600 | 13 | 0 | 9 |
| 8.0 s | 56/64 s | copy | stored | 22 | -7.9333 | -2.8240 | -0.0667 | 0 | 22 | 0 |
| 8.0 s | 56/64 s | copy | played | 22 | -7.9333 | +0.0000 | +0.0557 | 7 | 9 | 6 |
| 8.0 s | 56/64 s | reenc | both | 22 | -0.0000 | +0.0102 | +0.0650 | 13 | 0 | 9 |

The bound on the copy method is exact rather than statistical: `-(keyint - 1 frame)`. The
just-before-keyframe offsets hit it precisely, -1.9333 s and -7.9333 s.

**Caveat:** the storage saving from a longer keyframe interval was measured on synthetic high-motion
`testsrc2`: 2.0 s keyint gives 969.6 kbps, 8.0 s gives 945.5 kbps, so **four times the keyframe
interval bought 2.5 %** and quadrupled the worst-case error. Real CCTV is mostly static, where
I-frames dominate and a long interval saves more, so **2.5 % is a lower bound** and one measurement on
real footage is needed before the keyframe interval is frozen. The accuracy numbers are
content-independent and do not need redoing.

**Condition:** the recorder must NOT resolve event times through the segment muxer's `segment_list`
timestamps. See trap 3 below. It must stamp each segment with its own wall-clock open time and frame
count.

## Recommendations carried into the recorder

- **Keyframe interval 2 s.** It bounds the worst case at 1.99 s, it keeps segments exactly 60.0 s, and
  it costs 2.5 % over an 8 s interval on this content.
- **Segment length 60 s.** It never appeared in the error distribution at all, so choose it for index
  size and crash-loss window instead, but keep it a whole multiple of the keyframe interval. With an
  8 s keyframe interval a 60 s target produced 64/56/64/56 s files, because the segmenter can only cut
  at a keyframe.
- **Default to `copy`, requesting `event_time - 2 s`**, and record the clip's true stored start rather
  than the requested one. Do not rely on the mp4 edit list to hide the snap-back: it does not apply on
  the boundary-spanning path, and some players ignore edit lists.
- **Use the re-encoded head only when the start must be exact regardless of player.** It costs
  4.2 to 5.9 times as much as copy, which is still only 0.139 s at this resolution.

## Three traps, every one of which exits 0 and produces a playable file

1. **`-ss` before a `-f concat` input with `-c copy` silently ignores the seek.** Asking for 55.752 s
   produced a clip starting at 2.000 s. Reproduced on every run.
2. **Concat `inpoint`/`outpoint` are ABSOLUTE file timestamps**, not offsets from the file's
   `start_time`. Segment files do not all start at pts 0 here: `seg_00000.mp4` starts at 0.133008 s
   and the rest at 0.0.
3. **The `segment` muxer writes `segment_list` on the output pts timeline, not seconds since the first
   recorded frame.** Measured bias `[0.0, 0.1333 x9]`: a constant two-frame offset on every segment
   after the first, identical in both configurations. This is the reason for the condition on D5 above.

## Scope

**In:** a script. FFmpeg writing segments from a looped sample, then cutting clips out with
`-c copy` and with a re-encoded head, comparing both.

**Out:** the object store, the database, events. Those come in
`[[Event clip and snapshot extraction]]`.

## Where the work happens

`tools/Bench`

## Plan

- [ ] Generate segments from a looped sample with timestamps burned into the frames, so the real
      start frame can be read off the picture
- [ ] Cut with `-ss` before the input and `-c copy`; measure where it actually starts
- [ ] Repeat with a short re-encoded head followed by a copied tail, and compare accuracy against
      cost
- [ ] Vary the keyframe interval; record the trade-off against storage

## Model

Opus. This card decides whether a published architecture decision survives.

## Session log

- 09:00 · STOPPED · First attempt, killed mid-measurement on instruction. It left a harness and 110 MB of media but NO results, and two unconfirmed observations: anomalies at the clip tail, and a seam disorder in the re-encoded-head method. Both were passed to the second attempt as rumours, explicitly not as findings.
- 12:06 · STARTED · Second attempt, Opus, with a 13:15 deadline. Told that this ffmpeg build has no `drawtext`, that the inherited media must be regenerated rather than trusted, and that two independent measurement methods were required, one of them content-based, so that a wrong-frame bug could not hide behind correct-looking metadata.
- 12:29 · DONE · Both rumours traced to ground. The tail anomaly is REAL and confirmed independently: 12 of 34 spanning clips have a hole in the very last frame transition, 11 of one frame and one of two, never at the seam. Cause: B-frames are present, 221 of 840 frames per segment, and `-t`/`outpoint` truncate in DECODE order, so a B-frame displaying near the end is dropped while a later P-frame is kept. `ffmpeg -f null -` decodes it without complaint. The seam disorder was NOT a property of the method: it was a bug in the inherited harness, which passed concat `inpoint` as an offset from the file's `start_time` when it is an absolute file timestamp. Fixed, and then zero seam defects across all 34 spanning clips: no duplicate, no drop, no reorder, no non-monotonic pts at any join, and every clip contained frames from both files.
- 12:29 · DONE · The inherited `clipcut_bench.py` was replaced, with its reasons recorded: its ground truth was a nearest-neighbour SAD search over downscaled luma fingerprints in pure Python, which is approximate and only correct if frames happen to be mutually distinguishable; it built a source and then segmented it rather than recording continuously into segments as the product will; and it used libx265, which makes the parameter-set story harder. What was kept and credited: the cut-method structure, segment-list-based planning, the span check, and its two real concerns about mp4 concat losing parameter sets and about the `-ss`-plus-copy edit list, the second of which turned out to be the most important finding here.
- 12:29 · DONE · The two measurement methods AGREED EXACTLY. M1 reads metadata only: the ffprobe keyframe table and frame grid, no pixel ever read. M2 reads content only: every frame carries its global frame index painted into the picture as a 20-bit binary code, 20 cells of 24x24 px at luma 0 or 255, generated by `geq` on a 20x1 `nullsrc` scaled up nearest so that `geq` evaluates 20 pixels per frame instead of half a million, then read back by crop and area-average and threshold, with no timestamp consulted. Result: **0 disagreements across all 88 cuts, largest gap 0.000000 s**. The decoder was validated before being trusted: all 18,000 recorded frames read back strictly consecutive, covering 0..8999 exactly once per configuration, with 0 ambiguous pixel bytes, and the harness aborts without reporting if that check fails. Earlier iterations did NOT agree, and each disagreement was itself one of the three traps recorded in this card.
- 12:29 · DONE · The best result needed the pixel decoder to see at all. `-ss` before `-i` with `-c copy` writes an mp4 EDIT LIST. For all 27 single-file copy cuts the stored data starts up to a full GOP early, 153 to 271 frames stored for a 10 s clip, but a player that honours the edit list presents exactly 152 frames starting between +0.000000 and +0.055667 s of the requested instant, inside one frame interval. Lossless and on time, for 0.018 s and no re-encoding. It does NOT apply to the boundary-spanning path, where `inpoint` sits on a keyframe and there is nothing to trim, so stored equals played equals early there.
- 12:30 · DONE · REPRODUCIBLE: a clean re-run from scratch reproduced every accuracy field identically across all 88 rows, 0 differences in the stored error, the content error, the played error, the first frame index, the frames stored and the frames played.
- 12:33 · DONE · VERIFIED by the session owner against `results.csv` itself, not against the agent's summary: 88 rows, 44 copy cuts of which **0 are late**, stored error spanning -7.933333 to -0.066667 s, played error up to +0.055667 s, re-encoded head 0.0 to +0.065 s, metadata and content methods agreeing with a maximum difference of exactly 0.0, 34 boundary-spanning rows, two keyframe intervals, four offset kinds, copy worst wall clock 0.0229 s against the re-encoded head's 0.1387 s. Card goes to Done: all four acceptance criteria are demonstrated with measured numbers, on this machine, and the harness re-runs.

## Still not measured, stated plainly

Dropped for time or out of scope, and none of it changes the verdict:

- Only two keyframe intervals and one segment length.
- H.264 rather than HEVC, chosen because it is faster and has a cleaner concat story. If the product
  ships HEVC this is a deviation worth repeating the measurement for.
- Real camera footage, 1080p and above, audio, concurrent exports.
- Any fix for the tail-truncation hole, and whether an edit list could be added to the
  boundary-spanning path to make it frame-exact too.

## Links

- Related: [[POC scope]], [[Architecture Decisions]], [[Recorder and segment index]]
