---
Creation_date: 2026-12-08 01:50
Modification_date: 2026-12-08
Indexes:
  - "[[toDo]]"
  - "[[integration_contract]]"
---

----

## Goal

The AI provider is named, and their answers to the 17 requirements in [[Integration Contract]] are
written down next to their name, so the boundary stops being a guess.

## Acceptance criteria

- [ ] At least two providers evaluated against the same list, not one evaluated alone
- [ ] Every one of the six non-negotiable items answered yes or no for each candidate, in writing
- [ ] The rule-engine question answered: do rules run on their side or ours
- [ ] Licensing answered: does anything phone home, and what happens at renewal on a site with no internet
- [ ] Hardware requirements captured and checked against [[Hardware Sizing]]
- [ ] A recommendation with the reason, not just a table

## Scope

- In: evaluating providers against the written boundary; recording their answers
- Out: signing anything, pricing negotiation, building the adapter

## Where the work happens

- Repo or vault path: a new note `secondBrain/Contents/techstack/AI Provider Evaluation.md`
- Related notes: [[Integration Contract]], [[Architecture Decisions]] (D17, D18), [[Rules Engine]], [[Hardware Sizing]]
- Anything outside this machine this touches: **yes — this involves contacting vendors.** No message
  goes to any provider without the owner approving the exact text first. Nothing about the customer,
  the site or the commercial terms goes into a vendor enquiry.

## Plan

- [ ] Draft the enquiry: the six non-negotiable items plus questions 12 to 17, in a form a vendor can answer without a call
- [ ] Shortlist candidates and record what each one publishes before asking them anything
- [ ] Fill the comparison table from their published material first, and mark every cell that is a claim rather than a verified fact
- [ ] Only then send the enquiry, and only after the owner approves the text
- [ ] Record answers verbatim, with the date and who said it
- [ ] Write the recommendation, with what would change it

## Model

Opus. This decides the product shape: if the provider's rule engine is weak, the rule engine comes
back to us and the build is a different size. Sonnet can fill the comparison table once the
questions are fixed.

## Session log

Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

-

## Blocked by

The owner. The shortlist of providers is his to set, and no vendor is contacted without his approval of
the message.

## Links

- Related: [[Integration Contract]], [[Hardware Sizing]], [[VMS Service stack decision]]
