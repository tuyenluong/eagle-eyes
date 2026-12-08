---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[done]]"
  - "[[integration_contract]]"
---

----
## Goal

The event schema, the gRPC contract and the four seam interfaces, written once and depended on by
everything else, so no two parts of the POC disagree about what an event is.

## Acceptance criteria

- [x] The event schema matches [[Integration Contract]] field for field, including `event_id`,
      `camera_id`, `rule_id`, `module_id@version`, `class`, `zone_id`, `ts_utc`, `pts`,
      `confidence`, `bbox`, `clip_ref`
- [x] Geometry is normalised 0 to 1 in the contract, with the conversion in one place and tested
      against the Dahua 0 to 8192 case
- [x] The `.proto` is the source of the gRPC types; no hand-written duplicate
- [x] Every seam carries a version field, and an unknown version is rejected with a clear error
      rather than silently accepted
- [x] The four seam interfaces exist with no implementation in this project

## Scope

**In:** `Contracts` and `Core`. Contract types, the proto, validation of an incoming event, the four
interfaces: the AI adapter, the object store, the media server control, the recorder.

**Out:** any implementation. If a card needs a real file or a real socket, it belongs elsewhere.

## Where the work happens

`src/EagleEyes.Contracts`, `src/EagleEyes.Core`

## Plan

- [ ] Write the event type and its validator first; it is the only schema two processes share
- [ ] `vms.proto`: camera list, event stream as server streaming, config read
- [ ] The four interfaces, each with the smallest surface that the monolith actually calls
- [ ] Unit tests on validation and on the geometry conversion, both directions

## Model

Opus. This is the one place where a wrong shape spreads into every other card.

## Session log

- 12:10 · STARTED · Pulled with its dependency `POC repo layout and CI` still in Testing, deliberately and with the reason written into this card: that dependency's only unproven criterion is CI on Windows, which this card needs none of.
- 12:27 · DONE · Delivered and independently re-verified by the session owner, not just reported. `dotnet build EagleEyes.NonWindows.slnf -t:Rebuild` green, client build green, `dotnet test` **101 passed / 0 failed / 0 skipped**, up from a baseline of 7. Core.Tests went 4 -> 98 tests; the 3 Service tests still call `CameraGrpcService` over a real gRPC channel, so the new contract did not break the shipped path.
- 12:27 · DONE · The proto is now the only structural definition of an event: the placeholder `AiEvent.cs` record was DELETED and `Protos/vms.proto` added, carrying `VmsService` with `StreamEvents` (server streaming) and `GetConfig`, plus the `AiEvent`, `BoundingBox`, `NormalizedPoint`, config and rule messages, in the same `eagleeyes.v1` package. `camera.proto` got comment lines only, no field renamed or renumbered, because `CameraService.ListCameras` is already serving the client and the Service tests. `CameraService` was NOT moved into `vms.proto` even though this card's plan listed the camera list there: moving it would break three consumers for no gain when it already sits in the same package. Each proto now points at the other so nobody adds a second camera list.
- 12:27 · DONE · Versioning done at BOTH levels, with the reasoning recorded. Per-message `schema_version` on `AiEvent` and the request/response messages, because `module_id@version` versions the PRODUCER and not the payload shape, which is exactly the open question the [[Integration Contract]] note asks. Per-seam `SeamVersion` via `ISeam` plus a `CurrentVersion` constant on each of the four interfaces, because these are in-process seams with no wire version and on-premise components get updated by hand one at a time. `SupportedVersions` is a SET, not a maximum, so a build can read 1 and 3 but refuse 2. `schema_version = 0`, which is what an absent field reads as, is rejected with its own wording so a producer that never sets it is not silently treated as v1. Nine tests cover the rejection paths including versions 0, 2, 7 and 99.
- 12:27 · DONE · Geometry conversion lives in exactly one file, `NormalizedGeometry.cs`, verified by grep: it is the only code in the solution that multiplies or divides by a coordinate space. MEASURED both directions. Grid -> normalised -> grid over all 8193 Dahua positions: error exactly 0, and that is not luck, because 8192 is 2^13 so the division only shifts a double's exponent. Normalised -> grid -> normalised over 100,001 samples: worst error 6.1015625e-05 at 0.501770, against an accepted tolerance of half a grid step, 6.103515625e-05. The test asserts the error is BELOW the tolerance and ALSO above 0.9 of it, so a conversion that stopped rounding to the nearest grid position would fail the test instead of passing it quietly. In real terms 6.1e-5 of frame width is 0.12 pixels on a 1920-wide stream, thinner than a drawn overlay line.
- 12:27 · DONE · Required versus optional was derived from evidence, not taste: item 8 of the contract note says anything a provider cannot supply "is recorded as a gap, not quietly defaulted", so every optional field is an explicit absence and never a default value. No full-frame `bbox`, no zero `pts`. Validation treats an incoming event as untrusted input and collects one error per offending field, naming the field and the reason.
- 12:28 · DONE · All five acceptance criteria demonstrated on this Mac, so this card goes to Done rather than Testing. Spot-checked by the session owner beyond the agent's word: no seam has an implementation inside Contracts or Core (grep found none), the conversion is in one file, and `AiEvent.cs` is really gone.

## Blocked by

Depends on [[POC repo layout and CI]], which sits in `Testing`. Pulled anyway at 12:10 on 2026-12-08,
deliberately: the only thing unproven about that card is whether CI goes green on Windows, and this
card needs none of that. The layout it provides exists and builds green locally. Nothing else in this
card is waiting on a human.

## Deviations and open points, as delivered

These were reported rather than hidden, and each is a decision for the owner, not a defect:

1. **`module_id@version` could not keep its exact name.** A protobuf field name cannot contain `@`.
   The field is therefore `module_id_version`, a single string whose VALUE keeps the `@`, for example
   `person-detector@2.3.1`, with the splitting in `ModuleVersion`. It was not split into two fields,
   because then "an unparseable `module_id@version`" would have nothing left to parse. This is the one
   name in the schema that does not match the note character for character.
2. **`pts` has no stated units or timebase in the contract note.** It is modelled as a `Duration`
   offset from the start of the stream, and optional, on the strength of the note's own open question
   "whether we accept a provider that cannot supply `pts`". A provider emitting 90 kHz ticks is the
   adapter's problem to convert; the contract field does not change.
3. **The Dahua grid bound is taken as 8192, from our own documents**, which say "a 0-8192 grid like
   Dahua" and "coordinates 0-8192". Some Dahua SDK documentation describes the space as 0-8191. Our
   notes were followed rather than anyone's memory, and the value is one constant,
   `NormalizedGeometry.DahuaGridMax`, if it turns out to be wrong.
4. **The `Rule` message in `GetConfig` is deliberately minimal** and marked as a known gap rather than
   a design. The time window, the action and the template/override model are specified nowhere, and
   the contract note itself calls the rule-engine location "the one answer that changes the product
   shape".
5. **Not validated on purpose:** whether `camera_id`, `rule_id` or `zone_id` actually exist in our
   configuration, and whether `ts_utc` is plausible against the local clock. Both need state these two
   projects do not hold.
6. **Handed on to other cards:** `tools/FakeAiPublisher` still has no reference to the contracts; the
   `MQTTnet` version it needs has now been added to `Directory.Packages.props` (5.2.0.1603, from
   [[Stack Version Baseline]]) so that card is not blocked on it. `src/EagleEyes.Data` has no event
   entity, so the unique index on `event_id` that D6 depends on does not exist yet; that belongs to
   [[POC database and migrations]], and the contract side is ready for it.

## Links

- Related: [[Integration Contract]], [[POC scope]], [[VMS database model]]
