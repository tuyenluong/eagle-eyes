# Agent instructions for this repo

This file sits at the repo root so an agent that just cloned the vault reads it before
anything else. Read it before the first edit.

The laws are in `agent-setup/RULES.md`. Read that file before the first edit, commit, or
push. Where this file and `RULES.md` disagree, `RULES.md` wins. The board, the log, and
the shifts are in `agent-setup/AGENTS.md`.

Notes in this repo are written in English. The vault branch is `main`.

## Commit messages

Both repos use [Conventional Commits](https://www.conventionalcommits.org/). This file
carries the same text as the code repo's `AGENTS.md`, so an agent that opens only one
repo still has it. Commits already on a branch stay as written. This does not ask for a
history rewrite.

- **Subject:** `type(scope): subject`
- **`type`** is one of `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, `chore`.
- **`scope`** is the area when the change sits in one: `client`, `service`, `data`, `core`,
  `contracts`, `events`, `ci`, `docs`. Leave the scope out when the change spans several.
- **`subject`** is imperative, lowercase, with no trailing period.
- A body is a blank line later, and it says why. Skip it when the subject is the whole story.
- No person's name, no partner, no customer, no site address, and no secret in the subject
  or the body. Write `~/`, not a home path.

### Enforcement

Setup "No-coding-agent for Co-authored-by by any coding Agent". After a clone, run
`git config core.hooksPath .githooks`. The `commit-msg` hook rejects a new commit whose
`Co-authored-by` line credits a coding agent. No bot credit in the commit message.
Commits that already have the line stay as written.

```
fix(events): compare stored timestamps at microsecond precision

The Windows job kept six digits and the assertion compared seven.
```
