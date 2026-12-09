# Rules

These are the laws. They apply to both repos and to this `agent-setup/` folder. They override a
weaker line in `AGENTS.md`, `ROUTINES.md`, `AGENT-PROFILE.md`, `MACHINE.md`, or a shift instruction.

Copy this file into the agent workspace beside the instruction file, and replace every
`<PLACEHOLDER>` from `MACHINE.md`. An agent that loads only one instruction file still has to be
told that this file is binding.

Both repos are public. A file that is committed is published.

## Names, partners, and secrets

- **No person's name, no partner company's name, no customer name, and no site address.** Not in a
  note, a card, a log line, a comment, a commit message, an example, or the text of a search command
  kept as evidence. A command that spells the name in order to prove the name is gone publishes it
  again.
- Say `<OWNER>`, "the customer", and "the partner's VMS". `<OWNER>` is a role word. It is never a
  real name.
- **Camera makers stay.** Dahua and Hikvision are product facts. Naming them says nothing about who
  the customer is.
- **A third-party license header stays.** Do not edit a vendored copyright to satisfy this rule.
- **A home-directory path carries an account name.** In anything committed, write `~/`.
- **No secret.** Never commit a private key, a certificate, a password, or a token, including a
  self-signed test key. Camera and broker logins come from environment variables or
  `dotnet user-secrets`. No credential-shaped placeholder, and never an invented real-looking one.

## Repos and history

- **The vault is worked on `main`.** No feature branch and no pull request.
- **The code repo is worked, committed, and pushed on `<CODE_BRANCH>` only.** Remote `main` does not
  share history with that branch. Never merge or rebase onto it, and never push it.
- **Never force-push** either repo unless `<OWNER>` asked for that rewrite. A normal push is a
  fast-forward.
- **Read the remote before a push.** Compare `git ls-remote` with `HEAD`. If the remote has moved,
  stop and fix the log instead of pushing.
- **Never stage the whole tree while a subagent is running.** `git add -A` captures half-finished
  files under a commit message that does not mention them. Stage the paths the finished work owns,
  by name.
- **Subagents do not run `git commit`, `push`, `checkout`, or `branch`.** The session commits.
- **An unattended shift pushes the vault only when a card asks for it.** A session the owner is
  driving pushes the vault when he asked for the change.

## Commit messages

Both repos use [Conventional Commits](https://www.conventionalcommits.org/). The code repo's
`agent-setup/AGENTS.md` carries this same text, so an agent that opens only that repo still has
it. Commits already on a branch stay as written. This does not ask for a history rewrite.

- **Subject:** `type(scope): subject`
- **`type`** is one of `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, `chore`.
- **`scope`** is the area when the change sits in one: `client`, `service`, `data`, `core`,
  `contracts`, `events`, `ci`, `docs`. Leave the scope out when the change spans several.
- **`subject`** is imperative, lowercase, with no trailing period.
- A body is a blank line later, and it says why. Skip it when the subject is the whole story.
- The name, secret, and path laws above apply to the subject and the body.

### Enforcement

Setup "No-coding-agent for Co-authored-by by any coding Agent". After a clone, run
`git config core.hooksPath .githooks`. The `commit-msg` hook rejects a new commit whose
`Co-authored-by` line credits a coding agent. No bot credit in the commit message.
Commits that already have the line stay as written.

```
fix(events): compare stored timestamps at microsecond precision

The Windows job kept six digits and the assertion compared seven.
```

## Hands and tools

- **Hand every agent the real path to a note, and check the path exists first.** The event contract
  is `secondBrain/Contents/techstack/Integration Contract.md`, under `techstack`, not under
  `customer_site`.
- **Solution files belong to the session.** `EagleEyes.sln` and `EagleEyes.NonWindows.slnf` are not
  edited by a subagent. A subagent that creates a project reports it; the session adds it.
- **Do not assume a tool has a feature.** Check (`ffmpeg -filters`, `dotnet --version`, whether the
  SDK is on PATH). A missing feature is reported. It is not skipped, and it is not invented around.
- **Never record a tool version that was not just read from the tool.**
- **The .NET SDK may not be on PATH.** Every shell that runs `dotnet` starts with
  `<DOTNET_PATH_EXPORT>`. A "command not found" is a missing prefix, not a missing SDK.
- **Central package management is on.** A `PackageReference` carries no `Version` attribute. Versions
  live in `Directory.Packages.props`.
- **A measurement on `<DEV_OS>` does not prove the Windows target.** What this host cannot prove is
  in `MACHINE.md`. The card goes to `Testing` with the missing machine named.

## Comments

- **Keep a comment that states a constraint.** The repo is small, and that comment is how the next
  agent learns why the code is shaped that way. Two that stay: gRPC and health do not share one
  plaintext port, and the WPF project compiles on the development host but does not run there.
- **Do not ban comments.** A near-total ban fits a large codebase where agents used comments to
  justify a workaround and the next agent copied both the workaround and the excuse. It does not
  fit this repo.
- **Remove a comment that excuses a workaround.** A note that the real fix is larger, so the
  shortcut stays, gets copied. Delete the shortcut, or replace the excuse with a test that fails
  if the shortcut comes back.

## Priority

- **Ready is a numbered queue.** Each card in `Ready` has `Priority:` in its frontmatter, a whole
  number. 1 is first. The Ready column lists the cards in that order. The board line is only the
  card link. The number is not part of the title.
- **The next card pulled from Ready is the smallest number.** In progress still holds at most 3.
- **A CI investigation card enters Ready at 1.** Every other Ready card's number goes up by one,
  and the board list is rewritten to match. If a Ready card for the same failing test already
  exists, do not add another.
- **The number lives only in Ready.** Taking a card out of Ready removes `Priority:`. To do,
  In progress, Testing, Blocked, Done, Production, and Archive are not numbered.
- **To do stays the owner's list.** This number does not pull a card out of To do.

## The log

- **Append only.** The one exception is a line that itself publishes a forbidden name or a secret:
  edit that line to remove it, and do not spell the name or the secret in the replacement.
- **The clock time on a log line comes from `date` in the same command that writes the line.**
