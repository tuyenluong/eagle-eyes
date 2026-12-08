---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-08
Indexes:
  - "[[testing]]"
  - "[[integration_contract]]"
---

----
## Goal

A small tool that publishes events in our schema onto our broker, so the entire event path can be
built and tested before a provider is chosen. The cheapest card on the board and the one that
unblocks the most.

## Acceptance criteria

- [x] Publishes valid events against the schema in [[Contracts and core seams]], rejected by our own
      validator if invalid
- [x] Configurable: cameras, classes, rate, and a burst mode
- [x] Can replay the same `event_id` deliberately, to prove the consumer is idempotent
- [ ] Can publish malformed and out-of-order events on purpose, to prove the consumer does not crash
- [ ] Runs against the real Mosquitto with TLS and its own account, not a plaintext local broker

## As delivered

**17 new tests, suite now 145 passing and 0 failing.** `tools/FakeAiPublisher`: `Generation.cs`
(events built from the real `AiEvent`, 13 named mutations, the scenario loader, JSON encode/decode),
`Program.cs` (the command line), and `scenarios/` with 8 files. Tests in
`tests/EagleEyes.FakeAiPublisher.Tests`, added to `EagleEyes.sln` and `EagleEyes.NonWindows.slnf` by
hand afterwards because the agent was not allowed to touch them. `deploy/mosquitto/` holds a
credential-free config template and `run-local-tls.sh`. `MQTTnet.Server` 5.2.0.1603 added to
`Directory.Packages.props`, add-only, for the in-process broker the tests use.

**The scenarios, which are the point of the card:** `valid-steady`, `burst`, `replay-same-id`,
`duplicate-id-different-content`, `out-of-order`, `missing-pts`, `confidence-out-of-range`,
`malformed`. Each file declares the verdict it expects, and a test checks that **every message in
every scenario gets exactly the verdict the file claims** when it is run through the real
`AiEventValidator`. So the nasty cases cannot silently become valid as the validator changes.

Flags: `--scenario`, `--list`, `--host`, `--port`, `--cameras`, `--classes`, `--rate`, `--burst`,
`--count`, `--seed`. Credentials come only from `FAKEAI_MQTT_USER`, `FAKEAI_MQTT_PASSWORD`,
`FAKEAI_MQTT_CA_FILE`, with `FAKEAI_MQTT_TLS=0` for a local plaintext broker.

**Real Mosquitto 2.1.4 with TLS, verified by the session owner, not taken on the agent's word.**
`run-local-tls.sh` generates a throwaway CA, a server certificate, a random password and an ACL that
lets the one account write only `eagleeyes/events/#`, all in a temp directory, nothing in git. Three
runs, with the evidence read from the BROKER's log rather than from the publisher's own output:

| Run | Result | Evidence |
|---|---|---|
| Correct account and CA | 9 messages published, exit 0 | broker: `New client connected ... as fake-ai-publisher`, `negotiated TLSv1.2 cipher ECDHE-RSA-AES256-GCM-SHA384` |
| Wrong password | `broker refused the connection: NotAuthorized`, exit 2 | broker logged no TLS session for it at all |
| No CA file | `connect failed: the remote certificate was rejected`, exit 2 | never reached the broker |

## Three defects found and fixed after the agent handed over

1. **`mosquitto_passwd` 2.1.4 prints "Adding password for user" on stdout**, which corrupted the
   export line the script emits, so sourcing it produced a shell error. Its stdout is now discarded.
2. **The tool stack-traced on a wrong password** instead of reporting it. Now it prints one line and
   exits 2 on a connect failure, 3 on a publish failure, naming how many messages got through.
3. **MQTTnet does NOT throw on a refused login; it returns a result code.** Without checking it, a
   wrong password fell through to the first publish and reported as a *publish* failure, which sends
   whoever is debugging the broker in the wrong direction. The result code is now checked, which is
   what turns the second row of that table from `exit 3` into `NotAuthorized, exit 2`.

The ACL and password files are also `chmod 600` now; Mosquitto had warned the ACL was world-readable.

## Waiting to be tested

**Proven here:** valid events accepted and invalid rejected by the real validator, with the field
named; cameras, classes and burst configurable; the same `event_id` replayed with identical bytes,
and a duplicate id with *different* bytes as a separate scenario; every malformed case generated and
delivered intact through a real broker.

**Not proven, and honestly so:**

- **`--rate` pacing is implemented but never measured.** No test times it. Cheap to fix, just not done.
- **"Does not crash the consumer" cannot be proven yet, because no consumer exists.** That half of
  criterion 4 belongs to [[MQTT consumer and AI adapter]], which is the next card to pull. The
  publisher's side of it is done and tested.
- **Criterion 5 has no automated test.** The TLS round trip is verified by hand, repeatably, with the
  script in the repo, but nothing in CI starts Mosquitto. The tests use an in-process MQTTnet broker.

## Open decision for the owner, raised by this card

**The payload encoding and the topic layout are a guess, and they need deciding before the consumer
is built.** The publisher uses protobuf canonical JSON with proto field names, on topic
`eagleeyes/events/{camera_id}`, QoS 1. Nothing in the vault says otherwise: [[Integration Contract]]
lists "MQTT topic layout, QoS per topic, and the replay window for a consumer that was offline" as
**still open**, and seam S10 says a consumer that is down misses events unless the topic is retained,
also open. [[Event Bus]] has the same gap. So this is not a contradiction, it is an open question
that now has a working proposal attached to it. Decide it on the consumer card, and change both sides
together.

Second, smaller: **out-of-order events and duplicate ids are VALID** to the validator, because it has
no clock and no state. Rejecting them is the consumer's job. The scenarios mark them `Valid`
deliberately, which is the correct reading of the contract and worth knowing before someone "fixes"
the validator.

## Scope

**In:** the publisher tool and a handful of canned scenarios.

**Out:** any inference. It invents events; it does not look at video.

## Where the work happens

`tools/FakeAiPublisher`

## Plan

- [x] Mosquitto with TLS and per-service accounts first, because every later card needs it
- [x] Scenarios as files, so a test can name one
- [x] Include the nasty cases from day one: duplicate ids, late timestamps, missing `pts`, confidence
      out of range. The provider will send at least one of these eventually

## Model

Haiku for the tool, Sonnet for the nasty-case scenarios.

## Session log

- 12:38 · STARTED · Sonnet, with a 13:08 deadline, owning `tools/FakeAiPublisher`, a new test project, `deploy/mosquitto` and add-only access to `Directory.Packages.props`. Given the five criteria in priority order with real Mosquitto LAST, because it is the item most likely to eat the clock. Told that the schema and validator already exist and are Done, so it must use `AiEventValidator` rather than invent a schema.
- 12:43 · DONE · Reported 25 minutes inside its deadline: 17 tests, 8 scenario files, `brew install mosquitto` 2.1.4, and the TLS round trip done by hand. It did not round up: it said plainly that `--rate` is unmeasured, that "does not crash the consumer" needs a consumer that does not exist, and that criterion 5 has no automated test.
- 12:44 · TESTING · VERIFIED by the session owner, and the verification found three real defects, all now fixed and re-run: `mosquitto_passwd` polluting the script's export line, the tool stack-tracing on a wrong password, and MQTTnet returning a refused login as a RESULT CODE rather than throwing, which made a bad password report as a publish failure. The TLS evidence was then read from the broker's own log rather than the publisher's output: `negotiated TLSv1.2 cipher ECDHE-RSA-AES256-GCM-SHA384` and the account name, with no session logged at all for the wrong-password attempt. Full suite re-run after the fixes: **total 145, failed 0, skipped 0**. Card goes to Testing, not Done, for the three gaps listed above.
- 12:44 · CHECK · My own error, recorded because it cost the card a criterion: I gave the agent the wrong path for the Integration Contract. It lives at `secondBrain/Contents/techstack/Integration Contract.md`, and I sent it to `Contents/customer_site/`. The agent said plainly that it could not read the contract and that the payload encoding was therefore its own guess, which is the right thing to have done. Reading the real contract afterwards showed the guess collides with nothing, because the topic layout and QoS are listed there as still open, but that was luck and not design.

## Waiting to be tested

Nothing blocks it. What is left needs the consumer card, a timing test, and a decision on the topic
layout, all listed above.

## Links

- Related: [[Integration Contract]], [[POC scope]], [[Choose the AI provider]]
