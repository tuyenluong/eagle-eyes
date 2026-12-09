---
Creation_date: 2026-12-08 08:35
Modification_date: 2026-12-09
Indexes:
  - "[[done]]"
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
- [x] Can publish malformed and out-of-order events on purpose, to prove the consumer does not crash
- [x] Runs against the real Mosquitto with TLS and its own account, not a plaintext local broker

Criteria 4 and 5 were demonstrated at 22:45 by the live run on
[[MQTT consumer and AI adapter]], not by a test on this card. See
`## Criteria 4 and 5, demonstrated live` below before moving this card.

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

- ~~**`--rate` pacing is implemented but never measured.** No test times it. Cheap to fix, just not
  done.~~ Measured and fixed at 22:33, see **The rate measurement** below. It was not just unmeasured;
  it was wrong.
- **"Does not crash the consumer" cannot be proven yet, because no consumer exists.** That half of
  criterion 4 belongs to [[MQTT consumer and AI adapter]], which is the next card to pull. The
  publisher's side of it is done and tested.
- **Criterion 5 has no automated test.** The TLS round trip is verified by hand, repeatably, with the
  script in the repo, but nothing in CI starts Mosquitto. The tests use an in-process MQTTnet broker.

## The rate measurement, 22:33, and the defect it found

`--rate` was the one unproven item on this card that this machine can settle, so the night tick
settled it. Measuring it first was the right order: the pacing was not merely untimed, it was wrong,
and no amount of reading the line would have said so.

**What it did.** Published message `i` at the fixed interval `1/rate` *after* the previous publish.
That adds the publish time and the timer's own overshoot to every single interval, so the error is
not a one-off, it accumulates over the run. The faster the rate or the heavier the publish, the
further the real rate falls below the one that was asked for.

**What it does now.** Message `i` is due at `start + i/rate`, an absolute deadline from the start of
the loop, and the loop waits only for the remainder. A slow publish is absorbed instead of pushing
every later message back, and nothing is owed back afterwards. The trailing sleep after the last
message is gone too, so a run of `n` messages takes `(n-1)/rate` and not `n/rate`.

**The numbers,** same loop, same machine, the development Mac, work per message simulated by spinning
so the measurement is not two timers deep:

| Requested | Messages | Work per message | Deadline pacing | Sleep-after-publish |
|---|---|---|---|---|
| 5/s | 20 | none | **5.00/s** | 4.98/s |
| 20/s | 40 | none | **20.00/s** | 19.64/s |
| 20/s | 40 | 20 ms | **19.80/s** | 14.10/s |
| 100/s | 100 | none | **99.96/s** | 90.90/s |

So at a leisurely 5/s nobody would ever have noticed. At 100/s the old shape delivered 91% of the
stated rate, and with 20 ms of work per message it delivered 70%. A load test that reports "40
messages at 20/s" while actually sending at 14/s does not just measure the wrong number, it hides
whatever the consumer would have done at the real rate.

**Proof:** `tests/.../PacingTests.cs`, 7 tests. Five are arithmetic on the deadline, including the
one that matters, that a late loop carries no debt forward. Two run a real loop against a real clock,
and the second one's upper bound sits below what the old shape costs, so the drift cannot come back
unnoticed. Suite after the change: **177 passed, 0 failed, 0 skipped**, up from 170; `dotnet build
EagleEyes.sln` 0 errors. Commit `19f46e8` on `dev`, not pushed.

**One caveat, and it is the reason this card does not move.** A timing assertion is the most likely
test on the board to be flaky on a shared CI runner, whose timer is coarser than this host's and
whose CPU is shared. The tolerances are deliberately wide, and the Windows job has never run them.
Until it has, this measurement is proven on one platform only.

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
- 22:33 · `--rate` measured · TESTING · The night tick took the one unproven item this machine can settle, and the measurement found a real defect rather than a missing test: sleeping `1/rate` after each publish accumulates the publish time and the timer overshoot, so a requested 100/s delivered 90.9/s and a requested 20/s with 20 ms of work per message delivered 14.1/s. Pacing is now by absolute deadline: 99.96/s and 19.8/s on the same loop. 7 new tests, suite 170 to 177 passing, 0 failed, 0 skipped, build 0 errors. Card stays in Testing: criterion 4 still needs a live consumer run, criterion 5 still has no automated test, and these timing tolerances have never run on the Windows runner · commit `19f46e8`, `dotnet test EagleEyes.NonWindows.slnf` total 177 failed 0
- 23:03 · Blocked · The 22:33 timing tests were run 60 times as a class, 30 idle and 30 with 24 busy processes on 12 cores: 420 test executions, 0 failed. Every criterion is now demonstrated and the only thing left is the Windows CI run of those tests, which needs `<OWNER>` to approve the push of `19f46e8`, so the card moves Testing to Blocked rather than sitting in Testing waiting for a human · test executable `-class ...PacingTests`, uptime load 24.85
- 08:43 · DONE · `19f46e8` pushed alone on `<OWNER>`'s word and Windows CI run 13 on it is green: 177 total, 176 passed, 0 failed, 1 skipped. The pacing tests pass on Windows, which was the last item, so the card moves Blocked to Done, all three parts · GitHub run 48206885529, job 147972909108
- 12:44 · CHECK · My own error, recorded because it cost the card a criterion: I gave the agent the wrong path for the Integration Contract. It lives at `secondBrain/Contents/techstack/Integration Contract.md`, and I sent it to `Contents/customer_site/`. The agent said plainly that it could not read the contract and that the payload encoding was therefore its own guess, which is the right thing to have done. Reading the real contract afterwards showed the guess collides with nothing, because the topic layout and QoS are listed there as still open, but that was luck and not design.

## Criteria 4 and 5, demonstrated live

Written by the 22:40 night tick, which worked [[MQTT consumer and AI adapter]], not this card. The
evidence table is on that card under `## Live end-to-end run, 22:45`. What it settles here:

- **Criterion 4.** The `malformed` scenario sent 9 messages into the running consumer: 6 came back
  `rejected_invalid`, 1 `unparseable`, 2 stored, and the service process was alive afterwards and
  kept taking the next scenario. The `out-of-order` scenario then sent 6 and all 6 stored, with the
  oldest six hours below the newest in `ts_utc`.
- **Criterion 5.** Every one of the five publisher runs went through `run-local-tls.sh`, so through
  mosquitto on 8883 under the `fake-ai-publisher` account, and the broker log says
  `Client fake-ai-publisher negotiated TLSv1.2 cipher ECDHE-RSA-AES256-GCM-SHA384`. Still no
  automated test: the proof is a hand-run script, so it is demonstrated and not guarded.

**The `--seed` trap, which belongs to this tool.** Event ids are `fake-<seed>-<counter>` and the
counter restarts with the process, so two runs on one seed against one database replay the first
run's ids with new frame times and every event of the second run reads as `duplicate_conflict`. The
first attempt at the live run did exactly that and read as a producer fault for a minute. A repeat
run or a load test needs a distinct `--seed`, or a fresh database, and the tool's usage text does
not say so.

## Waiting to be tested

Nothing blocks it, and nothing is waiting for a machine any more. What is left before `Done` is a
judgement rather than a measurement: criterion 5 is demonstrated by hand and not by a test, and the
two timing tests from 22:33 have never run on the Windows runner, which needs the push of
`19f46e8`. The topic layout decision sits on [[Integration Contract]].

## The timing tests under load, 23:03

The 22:33 caveat was that a timing assertion is the most likely test on the board to flake on a
shared CI runner. The part of that this Mac can settle, it settled: the seven `PacingTests` were run
as a class through the built test executable, 30 times on an idle machine and then 30 times with
24 busy-loop processes on the 12 cores, so the CPU was oversubscribed two to one (load average 24.85
at the end of that phase).

| Phase | Runs | Test executions | Failed |
|---|---|---|---|
| Idle | 30 | 210 | 0 |
| 24 busy processes on 12 cores | 30 | 210 | 0 |

So the two real-clock tests passed 120 times out of 120, 60 of them on a starved CPU. What this does
NOT prove is the Windows timer. By reasoning, not measurement: the Windows default timer tick is
about 15.6 ms, and with absolute deadlines an overshoot is paid once on the last wait and not added
up, against a slack of about 237 ms under the tighter test's ceiling. The only proof that counts is
the Windows CI job running them, and that needs `19f46e8` pushed.

## Windows CI, 2026-12-09 08:43

`<OWNER>` approved the push in chat. `19f46e8` was pushed alone first, so this card's proof could not
be mixed up with the recorder commits, and Windows CI run 13 on it is **green**: every step success,
177 total, 176 passed, 0 failed, 1 skipped (the ffmpeg single-puller, which has no sample file on
the runner). The two real-clock pacing tests pass on the Windows timer too. That was the last item;
the card moves Blocked to Done.

Recorded, not blocking: criterion 5 is demonstrated by hand rather than guarded by a test, because
CI does not start Mosquitto. Guarding it would be its own card. The `--seed` trap above is still not
in the tool's usage text.

## Blocked by

Nothing. Cleared on 2026-12-09 by the push of `19f46e8` and green Windows CI run 13.

## Links

- Related: [[Integration Contract]], [[POC scope]], [[Choose the AI provider]]
