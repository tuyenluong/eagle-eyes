---
Creation_date: 2026-12-08 01:45
Modification_date: 2026-12-08
Indexes:
  - "[[integration_contract]]"
---

----

## Purpose

Describe every seam between the parts of a customer site, so the pieces fit together without anyone
guessing. A seam is where two components meet: a protocol, a direction, an owner, a payload, a
version and a failure mode.

This note exists because the AI side is **bought, not built**. The detection and tracking software
on the Ubuntu edge server comes from a provider, so the only thing we control there is the boundary.
A boundary we have written down is a boundary we can hold a provider to; a boundary we have not is
a boundary that becomes their design by default.

## Responsibilities

- Name every seam in the site and what crosses it
- For each seam, state who initiates, what the payload is, how it is versioned, and what happens
  when the other side is absent
- Hold the list of requirements the AI provider must meet, in the form it can be sent to them
- Keep the adapter boundary explicit, so a change of provider is a change in one place

## Inputs / outputs

- In: the design in [[Architecture Decisions]] and the module notes it points at
- Out: the requirement list a provider is evaluated against, and the interface list a developer
  builds to

## Interfaces / tech choices

### The seams

| # | Seam | Direction and initiator | Payload | Versioned by | When the other side is gone |
|---|---|---|---|---|---|
| S1 | Camera → [[Media Server]] | MediaMTX pulls RTSP | H.265 video, 3 streams per camera (D2) | Camera firmware | MediaMTX retries; the path reports down |
| S2 | [[VMS Service]] → camera | VMS Service calls ONVIF and the vendor HTTP API | `GetProfiles`, `GetStreamUri`, `SetVideoEncoderConfiguration` | ONVIF profile | Camera marked unreachable; config edit fails loudly, not silently |
| S3 | [[VMS Service]] → [[Media Server]] | VMS Service calls the MediaMTX REST API | add/remove path, `sourceOnDemand` | MediaMTX config schema | VMS Service re-reconciles paths on reconnect; MediaMTX keeps serving what it has |
| S4 | [[Media Server]] → [[Recorder]] | FFmpeg pulls RTSP, one process per camera | fMP4/MP4 segments, `-c copy` (D4) | none; file layout is the contract | VMS Service notices the dead process and restarts it; the gap is recorded |
| S5 | [[Recorder]] → [[VMS Service]] | VMS Service reads the volume and indexes it | segment path, camera, start, end, size | none | Playback shows a gap rather than failing |
| S6 | [[VMS Service]] → object store | VMS Service writes over the S3 API | snapshots and event clips, key `site/camera/event/clip` (D5) | S3 API | Clip write retried; the event still exists with an empty `clip_ref` |
| S7 | **[[VMS Service]] → AI server** | VMS Service pushes `POST /config` | the effective config: cameras, geometry, rules, thresholds, per-camera fps | **`config_version`, an integer that only goes up** (D7) | Retry with backoff; the AI keeps running its last known config |
| S8 | **AI server → [[VMS Service]]** | AI server posts a heartbeat | liveness, the `config_version` it is actually running, model/module versions, per-camera health | same `config_version` | VMS Service marks the AI node stale after a timeout and says so in the UI |
| S9 | **AI server → [[Event Bus]]** | AI publishes to our Mosquitto broker | the fixed event schema below | `module_id@version` in the event | Broker queues; consumers dedupe on `event_id` (D6) |
| S10 | [[Event Bus]] → consumers | Each consumer subscribes | the same event | topic layout | A consumer that is down misses events unless the topic is retained; this is an open question |
| S9w | **AI server → [[VMS Service]]**, fallback for S9 (D6, amended 2026-12-10) | AI POSTs JSON over HTTPS | the same event schema, optionally with a snapshot | `module_id@version` in the event | Non-2xx means the AI retries; VMS Service stores idempotently on `event_id` and republishes onto [[Event Bus]] |
| S11 | [[Media Server]] → AI server | AI pulls RTSP from MediaMTX, **never from the camera** (D3) | the third stream, or the sub stream as fallback | none | AI reports the camera as no-signal; MediaMTX is the single puller |
| S12 | [[VMS Client]] → [[VMS Service]] | Client calls gRPC, server streaming (D11) | config edits, commands, event stream | `.proto` package version | Client reconnects the stream with backoff and shows a disconnected state |
| S13 | [[VMS Client]] → [[VMS Service]] | Client requests playback over HTTP range (D12) | byte ranges of segments | none | Playback error; the client never falls back to the disk |
| S14 | [[Media Server]] → [[VMS Client]] | Client pulls RTSP for live view | sub stream for the wall, main for fullscreen (D2) | none | Tile shows no signal; the rest of the wall is unaffected |
| S15 | Everything → [[Observability]] | Prometheus scrapes | metrics | exporter version | A missing target is itself the alert |
| S16 | NTP → every machine and camera | each box polls | time | none | Clock drift breaks overlay placement and playback; alert on offset (D16) |

### The event schema, which is the contract

```
event_id, camera_id, rule_id, module_id@version, class, zone_id,
ts_utc, pts, confidence, bbox, clip_ref
```

- `event_id` is the deduplication key. Delivery is at-least-once, consumers are idempotent (D6).
- `ts_utc` and `pts` place the overlay by frame time, not arrival time (D16).
- `bbox` is in normalised 0–1 space (D8).

### What the AI provider must agree to

This is the list to send a provider before anything is signed. Each line is a yes or a no, not a
discussion.

**Non-negotiable, because the design breaks without it:**

1. It pulls video by RTSP from our MediaMTX, not from the cameras directly (D3). If it insists on
   opening the camera itself, cheap cameras drop streams and the whole fan-out design is void.
2. It publishes events to **our** MQTT broker, with TLS and the account we issue (D6, D14). Not its
   own broker, not a polling API we have to drain. **Amended 2026-12-10:** if it cannot publish to
   MQTT, an HTTPS webhook into VMS Service is acceptable as the fallback (S9w), in our event schema,
   over TLS with a credential we issue per AI server.
3. Every event carries a stable `event_id` that survives a retry, so at-least-once delivery is safe.
4. It accepts configuration pushed from us and reports back the `config_version` it is running (D7).
   It is never the source of truth for cameras, zones or rules.
5. It makes **no outbound internet connection**. The notification service is the only component with
   WAN access (D14). A licence check that phones home breaks this, so ask about licensing explicitly.
6. Analysis frame rate is settable per camera, not one global value (D9).

**Required, but we can adapt if they are close:**

7. Geometry in normalised 0–1. If they use pixels or a 0–8192 grid like Dahua, we convert at the
   adapter and the conversion is written down (D8).
8. Their event fields map onto our schema. If not, the adapter maps them, and anything they cannot
   supply is recorded as a gap, not quietly defaulted.
9. Model and module versions are visible in every event, so a detection can be traced to a build.
10. Prometheus metrics, or any endpoint we can scrape (D15).
11. A documented way to update models and the software offline, since the site has no internet.

**Ask, and write the answer down:**

12. Which classes it detects, and whether the class list is fixed or extensible.
13. Whether it tracks (ByteTrack or equivalent), since dwell and line-crossing rules need IDs (D9).
14. Whether rules are evaluated on their side or ours. The design in [[Rules Engine]] assumes a rule
    engine on the AI side. If theirs is weaker than our rule model, the rule engine moves to us and
    they deliver raw detections instead — a different product shape, decided before building.
15. Whether it produces snapshots and clips, or whether we cut everything from our segments (D5).
16. What it does on startup when it cannot reach us: run the last config, or refuse to run.
17. Hardware it requires, and whether it is tied to a specific GPU or driver version.

### The adapter, and why it exists

Put one small component at the AI boundary whose only job is to translate. It subscribes to or
receives whatever the provider emits, converts it into our event schema, and publishes to our
broker. It also converts our config into whatever shape the provider wants.

Everything on our side then talks to one schema and does not know the provider's name. Changing
provider is a change to one component. Without the adapter, the provider's field names leak into the
database, the gRPC contract and the WPF client, and the provider stops being replaceable about a
month after go-live.

The adapter is the right place for: coordinate conversion, class-name mapping, fps budget
translation, and filling or rejecting events with missing fields.

## Key design decisions

- **The AI server is bought, not built.** We own the boundary and nothing behind it. Every note in
  this vault that describes building detection, tracking or the rule engine is reference knowledge
  from here on, not a build plan.
- **Every seam carries a version.** `config_version` on config, `module_id@version` on events, a
  package version on the `.proto`. A seam without a version is a seam where drift is invisible.
- **No component routes for another.** The bus sits between producer and consumer; the notification
  service is a consumer, never a router (D6).
- **One puller per camera.** MediaMTX pulls, everything else pulls from MediaMTX, including the AI
  server (D3).
- **At-least-once plus idempotent, never exactly-once.** The dedupe key is `event_id`, enforced by a
  unique index in the database rather than by application code.
- **Every integration failure is visible, not silent.** A stale heartbeat, a dead FFmpeg process, a
  missing scrape target and a clock offset each raise something a human sees. A system that fails
  quietly is found out by the customer.
- **The adapter keeps the provider replaceable.** Their vocabulary stops at the adapter.
- **Nothing on the AI side is a source of truth.** It holds a copy of config and reports the version
  it runs (D7).

## Open questions

- Which provider. The requirement list above cannot be turned into an interface specification until
  the provider is named, because items 12 to 17 are theirs to answer.
- Whether their rule engine is good enough, or whether rules move to our side. This is the one answer
  that changes the product shape rather than a detail.
- MQTT topic layout, QoS per topic, and the replay window for a consumer that was offline. Still open
  from [[Event Bus]].
- How an event schema gains a field without breaking consumers, given `module_id@version` is already
  carried.
- Whether the provider's licensing needs any network access at all, and what happens at renewal on an
  air-gapped site.
- Whether we accept a provider that cannot supply `pts`, since the overlay placement in [[VMS Client]]
  depends on it.
- **What happens to an event for a camera we do not hold.** Found while building
  [[MQTT consumer and AI adapter]] on 2026-12-08: `events.camera_id` is a restricted foreign key to
  `cameras`, so the database refuses such an event outright. The provider sending an id we have not
  registered means permanent loss, not a retry. Three answers are possible and none is chosen yet:
  auto-create the camera, park the event in a dead-letter table, or make camera registration a
  precondition the provider must honour. The consumer currently counts it as `store_refused` and
  logs the id.
- **Which camera ids are canonical.** `FakeAiPublisher` defaults to `cam-1`; `appsettings.json`
  ships `cam01` / `cam02` / `cam03`. With the point above, those two conventions cannot both be
  right.

## Links

- Design this implements: [[Architecture Decisions]], [[Customer Site Overview]]
- Seams described here: [[Media Server]], [[Recorder]], [[Clip Store]], [[VMS Service]], [[VMS Client]], [[Event Bus]], [[Local Config]], [[Rules Engine]], [[Notification Service]], [[System Connectors]], [[Observability]], [[Security and Network]]
- Stack and versions: [[Stack Version Baseline]], [[Hardware Sizing]]
