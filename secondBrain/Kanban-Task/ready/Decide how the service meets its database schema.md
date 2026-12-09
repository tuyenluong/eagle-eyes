---
Creation_date: 2026-12-08
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
Priority: 14
---

----

## Goal

The service's behaviour against a database whose schema is absent or out of date is decided and
implemented, so a fresh deployment cannot accept events and lose them.

## Why this card exists

Found by running the live event path on 2026-12-08, not by reading code. The MQTT consumer opens the
database but never applies migrations. Against a fresh database file it subscribes, receives every
event over TLS, and loses all of them: `SQLite Error 1: 'no such table: events'`, counted as
`store_failed`, a status whose own message calls the failure retryable. It is not retryable; it will
fail forever. Nothing in the 161 tests catches it, because every test migrates its own context
first.

This is a decision about deployment behaviour, so it wants a human answer rather than the first patch
that makes the symptom go away. That is why it sits here and was not quietly fixed.

## The three options, with a recommendation

1. **Refuse to start.** The service checks the schema at startup and exits with a message naming the
   missing migration, and migration is an explicit deployment step. Recommended. A site operator
   finds out in the first minute, in front of the machine, instead of discovering a week of missing
   events later.
2. **Migrate on startup, always.** Convenient in the POC, and the standard way to lose data on a
   site: an automatic schema change on a service restart has no human watching it, and a partial
   migration on a 460 GB recording volume is not recoverable by a restart.
3. **Migrate on startup behind a flag** that the POC sets and a site never does. This is the
   recommendation's companion, not a third path: option 1 for the default, option 3 for the bench.

The suggested answer is therefore 1 plus 3: refuse by default, auto-migrate only when a flag asks
for it, and never silently.

## Acceptance criteria

- [ ] The owner has picked the behaviour, and the choice is written into [[Architecture Decisions]]
      as a numbered decision, because it changes what a deployment has to do
- [ ] The service's startup behaviour against an absent or outdated schema matches that choice, and
      a test proves it against a real empty database file, not a mocked context
- [ ] A `store_failed` that cannot succeed on a retry is no longer reported as retryable
- [ ] [[POC ops and run scripts]] names the migration step if the choice makes it a deployment step

## Scope

- In: startup schema check, the exit or migrate behaviour, the retryability of the store failure, and
  the decision record.
- Out: the migration contents themselves, which are [[POC database and migrations]] and Done. Also
  out: whether a camera row is auto-created for an unknown `camera_id`, which is its own open
  question in [[Integration Contract]].

## Where the work happens

- Repo or vault path: code repo, `backend/EagleEyes.Service/Events/` and the host in `Program.cs`;
  the decision goes into the vault at `Contents/customer_site/Architecture Decisions.md`.
- Related notes: [[MQTT consumer and AI adapter]], [[POC database and migrations]],
  [[Integration Contract]]
- Anything outside this machine this touches: a later push of `dev`.

## Plan

- [ ] Owner picks 1, 2 or 3
- [ ] Record it as a decision in the vault first, then implement it
- [ ] Add the test that would have caught the original defect: a service started against an empty
      database file must not report a lost event as retryable

## Model

Sonnet once the behaviour is chosen. The judgement is the owner's, not a model's.

## Session log

- 2026-12-08 19:52 · DONE · Card written into To do as a proposal during the night shift, from the
  defect the midday shift found in the live run. No code was changed for it. · log line 13:06 on
  2026-12-08, `## Waiting to be tested` in [[MQTT consumer and AI adapter]]

## Blocked by

The owner has to pick one of the three options. Nothing else blocks it.

## Links

- Related: [[MQTT consumer and AI adapter]], [[POC database and migrations]], [[POC ops and run scripts]]
