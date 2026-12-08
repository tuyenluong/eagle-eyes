---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
  - "[[integration_contract]]"
---

----
## Goal

Events arrive from outside, are translated by the adapter, and are stored exactly once even though
delivery is at-least-once. This is the seam that keeps the provider replaceable.

## Acceptance criteria

- [ ] Subscribes over TLS with its own account and reconnects after the broker restarts, without
      losing a subscription
- [x] The same `event_id` delivered five times produces one row, proven against the unique index
      rather than by a lookup-then-insert race
- [x] A malformed event is rejected, logged with enough detail to chase, and does not stop the
      consumer
- [x] The provider's field names appear only inside the adapter; nothing downstream knows them
- [x] Rejected and dropped events are counted and visible, not silently discarded

## Scope

**In:** the MQTT client, the adapter, validation, idempotent persistence, backpressure when the
database is slower than the stream.

**Out:** clip cutting, which is the next card. Rules; the POC's rules live with the provider or in a
config file.

## Where the work happens

`src/EagleEyes.Service`, behind the AI adapter interface from `Core`

## Plan

- [x] Lean on the database for idempotency: insert and handle the unique violation. Do not check
      first and then insert
- [ ] Decide and record the QoS and the topic layout, and add them to [[Integration Contract]]
- [x] Every failure path emits something countable. An integration that fails quietly is the failure
      mode we said we would not accept

## Model

Opus. Idempotency and reconnect are easy to get subtly wrong and hard to notice.

## As delivered

Nine files under `src/EagleEyes.Service/Events/`: `EventBusOptions`, `AiEventPayloadCodec` (the wire
half of the adapter), `MqttAiEventSource` (`IAiEventSource` over MQTTnet, with the reconnect loop),
`EventRowMapper`, `EventStore`, `EventIngestor`, `EventCounters`, `EventConsumerService`
(`BackgroundService`) and `EventsRegistration`. `Program.cs` gained two lines and a
`GET /health/events`. `appsettings.json` gained an `EventBus` section with no credential keys of any
kind; the broker login comes from `EventBus__Username` / `EventBus__Password` or user-secrets.

`EventBus:Enabled` defaults to **false**, so a build with no broker starts clean and `/health` keeps
answering. Turning the consumer on is a config change, not a code change.

16 new tests in `tests/EagleEyes.Service.Tests` (`EventConsumerTests`, `EventBusReconnectTests`).
I re-ran the whole suite myself rather than take the agent's word for it:

| Project | Tests |
| --- | --- |
| EagleEyes.Core.Tests | 98 |
| EagleEyes.Service.Tests | 28 |
| EagleEyes.FakeAiPublisher.Tests | 17 |
| EagleEyes.Data.Tests | 18 |
| **total** | **161 passed, 0 failed, 0 skipped** |

145 was the baseline before this card, so the 16 are additive and nothing regressed.

## Two design answers worth keeping

**Out-of-order events are all stored.** Frame time travels inside the event, the table is indexed
`(camera_id, ts_utc)`, and D16 places the overlay by frame time and never by arrival time. On an
at-least-once bus arrival order carries no information, so ordering is a read-side concern. Nothing
is dropped and no clock comparison is made: the service has no basis to call an event "too late"
until a retention or clip-cutting window exists, which is the next card.

**The same `event_id` with different content: the first row wins.** The later copy is dropped,
counted as `duplicate_conflict`, and logged at warning with the exact fields that differ. `event_id`
*is* the identity of the detection (D6), so two different stories under one id is a producer fault.
Overwriting would let a late, wrong copy silently replace a right one; storing both would break the
dedupe key every other consumer relies on. The distinction between a harmless replay and a conflict
is only ever made *after* the index refuses the insert.

## Waiting to be tested

1. **Criterion 1, the TLS half.** Reconnect IS proven:
   `EventBusReconnectTests.The_subscription_comes_back_after_the_broker_restarts` runs a real
   in-process MQTTnet broker, delivers an event, stops and restarts the broker on the same port, and
   waits for `SubscribeCount >= 2` before asserting a second delivery, so it proves the subscription
   came back and not merely the connection. The TLS half is **code-complete and never run**: no live
   TLS session was opened at all. The blocker is not the machine, mosquitto 2.1.4 is installed; it is
   that `deploy/mosquitto/run-local-tls.sh` issues only the publisher account, with
   `topic write eagleeyes/events/#`. A consumer needs a second generated account with
   `topic read eagleeyes/events/#`. That is a small change to a script, and it is the single missing
   piece for the only criterion this card cannot claim.
2. **`GET /health/events` has no test.** It is wired in `Program.cs` and was never hit. The counters
   behind it ARE tested (`Every_outcome_is_counted_and_readable` asserts every snapshot key).

Both are runnable on this Mac. Neither needs Windows or a GPU.

## Four things that contradict the card, the contract or the schema

1. **`events.camera_id` is a restricted foreign key to `cameras`.** An event for a camera not in the
   database cannot be stored at all; SQLite refuses it. Neither this card nor [[Integration Contract]]
   mentions it, and it is a real integration failure mode: the provider sending an id we do not hold
   means permanent loss, not a retry. It is classified `store_refused` and logged with the camera id.
   The contract needs a line, and somebody has to decide whether a camera is auto-created.
2. **Camera id mismatch between the pieces already built.** `FakeAiPublisher` defaults to `cam-1`;
   `appsettings.json` ships `cam01` / `cam02` / `cam03`. With point 1, the publisher's default stream
   is unstorable against a database seeded from appsettings. The tests seed `cam-1` to match the
   publisher. One of the two has to give.
3. **The replay window is narrower than S10 leaves open.** The consumer uses a clean MQTT session and
   subscribes fresh on every connect, so events published while it is down are lost unless the topic
   is retained. Consistent with S10, but it is a choice, not a decision, and it needs recording.
4. **A test was weakened on purpose, and it is a judgement call to review.** The test that proves
   criterion 4 walks every `.cs` under `src/EagleEyes.Service`, skips comment lines, and fails if
   anything outside the three adapter files contains `module_id_version`, `ts_utc`, `clip_ref`,
   `zone_id`, `rule_id`, `schema_version`, `eagleeyes/events`, `MQTTnet`, `JsonParser` or
   `InvalidProtocolBuffer`. Its first version also listed `event_id` and `camera_id` and failed on our
   own operator log lines; those two were removed from the list rather than from the logs, because
   they are our own `events` column names and the contract's own words, not provider vocabulary. Say
   so if you disagree.

## Topic and QoS, as built

Subscribe `eagleeyes/events/+` at QoS 1, payload protobuf canonical JSON of `AiEvent` with proto
field names, clean session, dedupe on `event_id` via `ux_events_event_id`, no retention and no replay
window yet. That matches [[Fake AI publisher]] exactly and matches the proposal already appended to
[[Event Bus]]. Still a proposal, not a decision: topic layout, QoS and the replay window are open in
[[Integration Contract]] and only the owner closes them.

## Session log

- 12:48 · card pulled from Ready to In progress · DONE · Opus agent briefed with a 13:12 deadline, the contract path and the list of files it does not own · brief named `Directory.Packages.props` and the two solution files as off-limits
- 13:02 · consumer and adapter built · TESTING · 9 service files, 16 tests, suite 145 to 161 passing, 0 failing; I re-ran the suite myself · `dotnet test EagleEyes.NonWindows.slnf` total 161 failed 0
- 13:02 · card moved to Testing · TESTING · criteria 2, 3, 4, 5 demonstrated; criterion 1 TLS half never run and `/health/events` never hit, both runnable on this Mac · see `## Waiting to be tested`

## Blocked by

Nothing. [[POC database and migrations]] is Done, with `ux_events_event_id` already in the schema and
the busy timeout already set on every connection. [[Fake AI publisher]] sits in Testing, and its
three unproven items, the unmeasured `--rate`, the missing automated TLS test and "does not crash the
consumer", none of which this card needs; in fact this card is what closes the third one.

## Links

- Related: [[Integration Contract]], [[POC scope]]
