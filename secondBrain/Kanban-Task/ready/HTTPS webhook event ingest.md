---
Creation_date: 2026-12-10 00:34
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
  - "[[integration_contract]]"
Priority: 19
---

----
## Goal

An AI server that cannot publish to MQTT can POST events over HTTPS to VMS Service, and they are
stored and republished exactly like MQTT events (D6 amended, seam S9w).

## Acceptance criteria

- [ ] An HTTPS endpoint accepts one event in our schema (the generated `AiEvent` shape), optionally
      with a snapshot, and feeds the existing `EventIngestor`; nothing new is written about validation
      or dedupe
- [ ] TLS only, and a credential issued per AI server; an unauthenticated POST is refused and counted
- [ ] The same `event_id` posted five times produces one row, as with MQTT
- [ ] Every accepted webhook event is republished onto the MQTT bus, proven by a subscriber in the test
- [ ] Answers 2xx only after the row is committed, so the AI's retry is the delivery guarantee

## Scope

- In: the endpoint, auth, snapshot handling into the object store, republish
- Out: changing the MQTT path

## Where the work happens

- Repo or vault path: `backend/EagleEyes.Service/Events`
- Related notes: [[Event Bus]], [[Integration Contract]] S9w, [[Architecture Decisions]] D6
- Anything outside this machine this touches (push, publish, deploy, send): no

## Plan

- [ ] Endpoint feeding `EventIngestor`
- [ ] Auth and TLS
- [ ] Republish to the bus

## Model

Sonnet. The ingest is already transport-neutral, so this is a thin door.

## Session log

- 2026-12-10 00:50 · DONE · card written from the Miro board drift review; `<OWNER>` ruled that the board is the new standard on this point and set the priority low · [[Architecture Decisions]]

## Blocked by

Nothing. Not part of the POC: the POC proves an event over MQTT, and the ingest it needs is already
transport-neutral, so the webhook adds nothing the POC must show. Priority low by `<OWNER>`'s rule.

## Links

- Related: [[MQTT consumer and AI adapter]]
