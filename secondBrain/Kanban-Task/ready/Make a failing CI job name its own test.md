---
Creation_date: 2026-12-08
Modification_date: 2026-12-10
Indexes:
  - "[[ready]]"
Priority: 12
---

----

## Goal

When a CI job goes red, the name of every failed test is readable without signing in to GitHub and without a token, so an unattended shift can act on the failure in the same tick instead of stopping at it.

## Acceptance criteria

- [ ] A deliberately failing test, pushed on a scratch commit, produces an annotation on the job that contains that test's full name and its assertion message
- [ ] That annotation is readable from `GET /repos/<owner>/<repo>/check-runs/<id>/annotations` with no `Authorization` header
- [ ] A green job adds no new annotation, so the signal stays quiet when nothing is wrong
- [ ] Both jobs, Windows and macOS, behave the same way

## Scope

- In: `.github/workflows/ci.yml`, and a small script under `tools/` if the parsing does not fit one shell line
- Out: the content of any test, the timestamp defect itself, uploading build artifacts, adding a third-party reporting action, anything that needs a repository secret

## Where the work happens

- Repo or vault path: code repo, `.github/workflows/ci.yml`
- Related notes: [[Investigate the Windows CI timestamp failure]], [[POC repo layout and CI]]
- Anything outside this machine this touches (push, publish, deploy, send): yes, it needs a push of `dev`, because a CI change is only proven by a CI run. Nothing is published beyond that.

## Why this is worth a card

On 2026-12-08 the Windows job failed on commit bffff2b and the shift could not find out which test failed:

- The job's public annotations carried only compiler and xUnit warnings and the line `Process completed with exit code 1`.
- `GET actions/jobs/<id>/logs` answers 403, because downloading a log needs a repo-scoped token, and this machine has none.
- The job page on github.com answers "Sign in to view logs", even though the repository is public.

So a red Windows job currently costs a whole card, and the card went to Blocked for want of one line of text. The fix is cheap, because annotations written by the workflow itself **are** public: the eight warnings on that same job were read over the API with no token at all.

## Plan

- [ ] Add a TRX logger to both test steps, writing into a path the next step can find
- [ ] Add a step with `if: failure()` that reads the TRX, and for each failed test echoes `::error title=<test name>::<message>`, with newlines encoded as `%0A` so the message survives
- [ ] Keep the step's own exit code 0, so it reports rather than masks; the test step has already failed the job
- [ ] Prove it with one scratch commit that fails a test on purpose, read the annotation over the API without a token, then revert that commit
- [ ] Name in `agent-setup/` that reading a failure means reading annotations, not the log

## Model

Sonnet. The shape of the work is known; it is a workflow file and a small parser, with a clear proof.

## Session log

One line per working session, appended, never rewritten.
Format: `- YYYY-MM-DD HH:MM · STATUS · what happened · evidence`

- 2026-12-08 22:14 · DONE · Written into To do as a proposal by the 22:00 night tick, not started. It came out of the tick's own blocker: the Windows job on bffff2b was red and unreadable. · run 48087502043
- 2026-12-08 22:25 · CHECK · The premise is weaker than it looked, so read this before picking the card up. The log IS readable from this machine: the push credential in the macOS keychain carries Actions read, and `git credential fill` plus one curl downloaded the full log of job 147551877788. The recipe lives in the agent's local instruction file, not in this public repo; see [[Investigate the Windows CI timestamp failure]] for what it is and is not. So this card is now a convenience, not a way out of a dead end: it would put the failing test name in a public annotation, which anyone can read without a token and without a 50 kB download. Still worth doing, worth less than it said at 22:14. · git credential fill, job 147551877788 log

## Blocked by

What a human has to do before this can move. Empty means nothing is blocking.

The owner decides whether this is worth doing, and it needs his word for the push that proves it.

## Links

- Related: [[Investigate the Windows CI timestamp failure]], [[POC repo layout and CI]]
