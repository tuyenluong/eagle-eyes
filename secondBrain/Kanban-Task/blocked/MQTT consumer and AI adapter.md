---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[blocked]]"
  - "[[integration_contract]]"
---

----
## Goal

Events arrive from outside, are translated by the adapter, and are stored exactly once even though
delivery is at-least-once. This is the seam that keeps the provider replaceable.

## Acceptance criteria

- [x] Subscribes over TLS with its own account and reconnects after the broker restarts, without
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

`backend/EagleEyes.Service`, behind the AI adapter interface from `Core`

## Plan

- [x] Lean on the database for idempotency: insert and handle the unique violation. Do not check
      first and then insert
- [ ] Decide and record the QoS and the topic layout, and add them to [[Integration Contract]]
- [x] Every failure path emits something countable. An integration that fails quietly is the failure
      mode we said we would not accept

## Model

Opus. Idempotency and reconnect are easy to get subtly wrong and hard to notice.

## As delivered

Nine files under `backend/EagleEyes.Service/Events/`: `EventBusOptions`, `AiEventPayloadCodec` (the wire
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

## Live TLS run, 13:06, and the defect it found

I added a second account to `deploy/mosquitto/run-local-tls.sh` — `vms-consumer` with
`topic read eagleeyes/events/#`, generated at run time into the same temp dir, alongside the
publisher's `topic write`. Each account has exactly one direction, so a test that passes cannot be
passing by using the wrong one. Then I ran the real thing: mosquitto 2.1.4 on 8883, the service with
`EventBus__Enabled=true`, the publisher sending 5 events on `cam-1`.

**Criterion 1 is now demonstrated.** Evidence from the broker's own log, not from the service:

| Broker log line | What it proves |
| --- | --- |
| `New client connected from 127.0.0.1:60534 as eagleeyes-vms-consumer (p5, c1, k15, u'vms-consumer')` | the consumer's own account, MQTT 5, clean session |
| `Client eagleeyes-vms-consumer negotiated TLSv1.2 cipher ECDHE-RSA-AES256-GCM-SHA384` | a real TLS session, not a plaintext fallback |
| service log: `Subscribed to 'eagleeyes/events/+' at QoS 1 on 127.0.0.1:8883 (TLS on). Subscription number 1 since start.` | the subscription, with the counter that the reconnect test asserts on |

**`GET /health/events` is now demonstrated too** — it answers on the REST port, 5081, not 5080, which
is HTTP/2 only:

```
{"enabled":true,"broker":"127.0.0.1:8883","tls":true,"topicFilter":"eagleeyes/events/+","qos":1,
 "counters":{"received":5,"stored":0,"unparseable":0,"rejected_invalid":0,"duplicate_ignored":0,
 "duplicate_conflict":0,"store_refused":0,"store_failed":5,"not_stored":5}}
```

**And that is the defect.** `received: 5` with `stored: 0`. The service log says why:

```
Could not store event 'fake-1-00000002' from camera 'cam-1': the write failed and may succeed on a
retry: SqliteException: SQLite Error 1: 'no such table: events'. Not-stored total: 2.
```

**The consumer opens the database but never applies the migrations.** Point it at a database path
that does not exist yet and it creates the file, subscribes happily, receives everything and loses
every event, reporting each one as `store_failed`, which its own message describes as "may succeed on
a retry". It will not succeed on a retry: there is no table to retry into.

Nothing in the 161 tests catches this, because every test builds its own context and migrates it
first. Only a live run against a fresh path shows it.

Three ways to close it, and the choice is a real one rather than a detail:

1. Migrate on startup in `AddAiEventConsumer`. Simplest, and the POC probably wants it, but
   migrating automatically on startup is exactly the habit that bites a production deployment.
2. Refuse to start the consumer when the schema is absent or behind, with a clear message. Safe, and
   it makes the deployment step explicit.
3. A separate `migrate` command in the service, run once by whoever deploys.

My recommendation is **2 for the service and 3 as the deployment step**, with 1 allowed only behind an
explicit `EventBus:MigrateOnStart` flag that the POC may set and a site never does. Not my decision
to make alone, so it is written here rather than implemented.

Also found, and trivial: `FakeAiPublisher --help` is not handled. It tries to connect and fails on
certificate validation, which is a confusing first experience of the tool.

## Waiting to be tested

Criterion 1 and `GET /health/events` were both unproven when the card arrived here; the live run
above closed both. What remains unproven on this card:

1. ~~**A stored row from a live broker run.** The counters prove the event arrived over TLS and reached
   the store; no event has ever been written to a table by the live path, because of the migration
   defect above.~~ Closed at 22:46 by the live run in `## Live end-to-end run, 22:45` below: 30 rows
   written by the live path, every counter path exercised, nothing left in `store_failed`.
2. ~~**`--rate` on the publisher is still unmeasured**, carried over from [[Fake AI publisher]].~~
   Closed at 22:33 on that card, and it was a defect and not just a gap: the old pacing delivered
   90.9/s for a requested 100/s and 14.1/s for 20/s under load, so any load figure measured against
   this consumer before commit `19f46e8` was taken at a lower rate than it claimed.

Nothing on this card is now waiting for a machine. Both items are closed, and what is left is two
decisions only `<OWNER>` makes, which is why the card sits in `Blocked` and not in `Done`.

## Live end-to-end run, 22:45, the one that stores rows

Run by the night tick of 22:40. The migration question was **worked around, not answered**: the
database was migrated out of band first, with the path the data README already documents
(`dotnet tool restore`, then `dotnet ef database update --project backend/EagleEyes.Data
--connection "Data Source=<db>"`), and one site plus the camera `cam-1` were inserted by hand
because the service seeds neither. Then: real Mosquitto on 8883 with the two one-direction accounts
from `run-local-tls.sh`, the service with `EventBus__Enabled=true`, and five publisher runs, each
with its **own `--seed`**.

Both configured endpoints bound this time, `5080` and `5081`, and `GET /health/events` answered
after every phase. Counters read from that endpoint, not from the service's own log:

| Phase | Scenario | Published | Rows after | What the counters said |
| --- | --- | --- | --- | --- |
| start | none | 0 | 0 | all zero |
| 1 | `valid-steady` | 20 | 20 | `received 20, stored 20` |
| 2 | `replay-same-id` | 4 | 21 | `duplicate_ignored 3` |
| 3 | `duplicate-id-different-content` | 2 | 22 | `duplicate_conflict 1` |
| 4 | `malformed` | 9 | 24 | `rejected_invalid 6, unparseable 1` |
| 5 | `out-of-order` | 6 | 30 | `stored 30`, nothing dropped |

Final: 30 rows, 30 distinct `event_id`, `store_failed 0`, `store_refused 0`, and the service process
still alive after every scenario. Broker log: `Client eagleeyes-vms-consumer negotiated TLSv1.2
cipher ECDHE-RSA-AES256-GCM-SHA384`, and the publisher the same under its own account.

**What this adds over the 13:06 run.** Three paths had never run live: the harmless replay
(`duplicate_ignored`), the conflicting duplicate, and storage itself. The replay path matters most,
because every test of it is an in-process test, and it is the one behaviour the whole at-least-once
design rests on. The out-of-order phase stored its three six-hours-old events, with
`MIN(ts_utc)` six hours below `MAX(ts_utc)`, which is the design answer above made visible: arrival
order is not used.

**One thing an operator needs to know, found by getting it wrong first.** The first attempt reused
the default `--seed` for every publisher run against one database, and every event of the second run
came back as `duplicate_conflict` with `duplicate_ignored 0`. The id is `fake-<seed>-<counter>` and
the counter restarts with the process, so two runs on one seed replay the first run's ids with new
frame times. That is the consumer behaving correctly, but it reads as a producer fault in the log.
A repeat run or a load test needs a distinct `--seed`, or a fresh database. Nothing in the tool says
so yet.

The harness also ran the service with the wrong content root at first, so Kestrel ignored
`appsettings.json` and bound only port 5000 while the consumer worked normally. Worth knowing before
somebody reads the same symptom as a product fault: the service has to be started from the directory
that holds its `appsettings.json`.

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
   criterion 4 walks every `.cs` under `backend/EagleEyes.Service`, skips comment lines, and fails if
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
- 13:06 · live TLS round trip · DONE · added a `vms-consumer` read-only account to `run-local-tls.sh`, ran broker + service + publisher; broker log shows TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384 as `vms-consumer`, service received 5 of 5 · criterion 1 and `/health/events` both demonstrated
- 13:06 · migration defect found · TESTING · `stored: 0` with `received: 5`: the consumer opens the database but never applies migrations, so a fresh path loses every event as `store_failed` · `SQLite Error 1: 'no such table: events'` in the service log; no unit test catches it
- 22:46 · live end-to-end run · DONE · 30 rows written by the live path over TLS, every counter path exercised including the harmless replay, `store_failed 0`, service alive after malformed and garbage payloads. The database was migrated out of band first, so the migration defect is worked around and not fixed · `## Live end-to-end run, 22:45`, `/health/events` after each phase
- 22:47 · card moved Testing to Blocked · BLOCKED · all five acceptance criteria are now demonstrated live and nothing is waiting for a machine, so `Testing` is the wrong column; what is left is two decisions only `<OWNER>` makes · `## Blocked by`

## Blocked by

Two decisions, both `<OWNER>`'s, and no code work left on this card:

1. **How the service meets its database schema**, the card already waiting in `To do`. Until it is
   answered, the live path works only when somebody migrates the database first by hand. A service
   pointed at a fresh path still subscribes, still receives, and still loses every event as
   `store_failed`. The 22:45 run proves the rest of the path is sound, which makes this the only
   real data-loss hole left in it.
2. **Topic layout, QoS and the replay window, recorded in [[Integration Contract]]**, the one plan
   item still open. What is built is `eagleeyes/events/+` at QoS 1, clean session, no retention, and
   it is a proposal until the contract says it is a decision. Also waiting there: whether a camera
   id the database does not hold is auto-created or refused, and which camera ids the POC ships,
   since the publisher defaults to `cam-1` while `appsettings.json` ships `cam01`.

When either is answered the card goes back to `Ready`. [[POC database and migrations]] is Done and
is not in the way; `ux_events_event_id` and the busy timeout are both already in the schema.

## Links

- Related: [[Integration Contract]], [[POC scope]]
