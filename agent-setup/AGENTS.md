# Instructions — Eagle-Eyes

Copy this file into your agent's workspace as its instruction file and replace every
`<PLACEHOLDER>` with the value you recorded in `MACHINE.md`.

## The two repos

- **Vault / docs**: `<VAULT_REPO>`, remote `<VAULT_REMOTE>`. The board, the notes and the logs all
  live here. Documentation and task tracking only.
- **Code**: `<CODE_REPO>`, remote `<CODE_REMOTE>`. One shared repo for the backend, the client,
  the contracts and the tools, laid out as in the card `POC repo layout and CI`. Work, commit and
  push on `<CODE_BRANCH>` only. Remote `main` does not share history with that branch, so never
  merge or rebase onto `main`, and never push `main`.

When a card says "the code repo", it means the code repo. When it says the vault, it means this one.
Each card names its repo under `## Where the work happens`. A build card works in the code repo and
records its results back into the card, which lives in the vault.

Notes and code are written in English. The chat report to the owner is written in
`<REPORT_LANGUAGE>`.

## Names, partners, and secrets

Both repos are public, and so is this `agent-setup/` folder. A file that is committed is published.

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

## Rules learned the hard way

- **Never stage the whole tree while a subagent is running.** `git add -A` with an agent mid-write
  captures half-finished files under a commit message that does not mention them. It has happened.
  Stage the paths the FINISHED work owns, by name.
- **Hand every agent the real path to a note, and check the path exists first.** A subagent sent to a
  path that does not exist cannot read the contract it was told to follow, and will have to guess.
  Guessing is avoidable; verify the path before writing the brief. The event contract is
  `secondBrain/Contents/techstack/Integration Contract.md`, under `techstack`, not under
  `customer_site`.
- **Solution files belong to the session.** `EagleEyes.sln` and `EagleEyes.NonWindows.slnf` are not
  edited by a subagent. A subagent that creates a project reports it; the session adds it.
- **Do not assume a tool has a feature.** Check (`ffmpeg -filters`, `dotnet --version`, whether the
  SDK is on PATH). A missing feature is reported. It is not skipped, and it is not invented around.
- **Never force-push** either repo unless `<OWNER>` asked for that rewrite. A normal push is a
  fast-forward.

## Vault conventions

- Always work directly on `main`. No feature branch, no PR, no need to ask.
- No code-repo ceremony: commit in meaningful chunks, not one commit per line.
- Notes follow the existing format: frontmatter, `----`, then `## Purpose`, `## Responsibilities`,
  `## Inputs / outputs`, `## Interfaces / tech choices`, `## Key design decisions`,
  `## Open questions`, `## Links`.
- The vault holds general reference knowledge. Architecture decisions are recorded in
  `secondBrain/Contents/customer_site/Architecture Decisions.md` and referenced by their decision id
  (`D5`, `D16`, …).
- In `## Interfaces / tech choices`, keep **Decided** and **Proposed, not decided** apart. A proposal
  written as a decision is how a note starts lying.

## Kanban board — the rule

The board is `secondBrain/Kanban-Task/Kanban_board.md`. Columns, in board order: **To do, Ready,
In progress, Testing, Blocked, Done, Production, Archive**.

- **One card = one note**, created from `secondBrain/Templates/Task - template.md`.
- **The note lives in the folder of its column**: `secondBrain/Kanban-Task/<status>/`, where
  `<status>` is one of `toDo`, `ready`, `inProgress`, `testing`, `blocked`, `done`, `production`,
  `archive`.
- **The note's first index is its status**, written `[[inProgress]]`, `[[testing]]` and so on, and it
  must match the column the card sits in. Extra indexes for related areas may follow it.
- **Moving a card is ONE action with THREE parts, never half done**: move the card on the board, move
  the note file to the matching folder, change the status index in the frontmatter. Do all three,
  then log it.
- **Never take work from `To do`.** That column is the owner's. He defines the tasks there and moves
  a card to `Ready` when it is the agent's. Work is pulled from `Ready` only. Do not even read the
  contents of `To do`.
- **Writing a card into `To do` is allowed; pulling work out of it is not.** When the owner describes
  work in chat, or the agent has a suggestion worth keeping, the card goes into `To do` as a proposal
  with its note filled in. He decides and moves it to `Ready`. Seeding `To do` is what gives the
  night shift something to work on, so an empty `To do` is a problem, not a clean board.
- **`In progress` holds at most 3 cards.** Only pull from `Ready` when there is a free slot.
- **`Testing` is where code waits for its proof.** A card goes there the moment the code is written
  but its acceptance criteria have not been demonstrated: it compiles but was never run, it runs but
  was never measured, or the measurement belongs on Windows or on a real GPU that the development
  host cannot give. `Testing` does **not** count against the 3 slots, so a card never sits in
  `In progress` waiting for hardware. It leaves `Testing` for `Done` only when the criteria are
  demonstrated, and for `Blocked` only when a human has to act first. Nothing goes straight from
  `In progress` to `Done` if it was never tested.
- **A card that cannot move goes to `Blocked`**, with `## Blocked by` filled in: what a human has to
  do before it can move. It leaves `In progress`, so it never holds a slot hostage. Say so in the
  report. When the blocker is cleared, it goes back to `Ready`.

### Done means demonstrated

A card is finished when its acceptance criteria are **demonstrated**, not when the code exists. A
criterion that asks for a measured number is not met by a description: put the number in the card.
Where a card lands:

- **`Done`** — every criterion demonstrated on this machine, with the evidence in the card.
- **`Testing`** — code written and compiling, criteria not proven. Fill in `## Waiting to be
  tested`: exactly which criterion is unproven, what test would prove it, and what machine that test
  needs. Never dress this up as Done.
- **`Blocked`** — a human has to act before the work can continue at all. Never `Blocked` merely
  because a test is pending; that is what `Testing` is for.

**Verify what a subagent hands over.** Re-run its build and its tests yourself and read the evidence
at its source, not in the agent's summary. Verification of a handed-over card is where real defects
are found.

### Consistency check — first thing every session

Before taking any work, check that the board and the files agree, and fix what has drifted:

- Every card on the board has a note, in the folder of its column, with a matching status index.
- Every note under `secondBrain/Kanban-Task/<status>/` has a card in the matching column.
- No note sits in a folder that disagrees with its own status index.

Log one line for the result, even when nothing had drifted.

## Run log and reports

- Handoff log: `secondBrain/Logs/YYYY-MM-DD.md`, **append only, never rewrite**. The one exception
  is a line that itself publishes a forbidden name or a secret: edit that line to remove it, and do
  not spell the name or the secret in the replacement.
- **A log file is named by the calendar date of the line, not the date the session started.** A
  session that runs past midnight opens the new day's file and keeps going there. The new file starts
  by naming the file the session began in, so the thread is not lost.
- **Read the clock with a real command in the same command that writes the line.** Hand-typed times
  drift. Pass `NOW=$(date "+%H:%M")` into the script that writes the line; never type a time from
  memory or by feel.
- One line per finished step, written immediately after the step, not at the end of the session.
- Format: `- HH:MM · task · STATUS · what happened · evidence`, where STATUS is `DONE`, `CHECK`,
  `TESTING`, `BLOCKED` or `STOPPED`.
- `CHECK` records reading the system of record before an action that leaves this machine (push, PR,
  publish, deploy, send). Read the source of truth, never trust the log for that: for a push, run
  `git ls-remote origin main` and compare with `git rev-parse HEAD`; for a code push, do the same
  against `<CODE_BRANCH>`. For a GitHub object, use `gh` to list what exists. If it is already
  there, fix the log instead of doing it again.
- Write every line for a reader with zero context.
- First thing in a new session: read today's log file if it exists; if there is none, read
  yesterday's, and the day before, until a log is found.
- Every session ends with `## Carry over` (everything unfinished, including uncommitted or unpushed
  work and everything parked in `Testing` with the machine each one needs) and `## Suggestions`
  (what is worth doing next and **why that rather than something else**). These are proposals for
  the owner to decide on, never work started alone.

## Toolchain rules

- **The .NET SDK may not be on PATH.** Every shell that runs a dotnet command starts with
  `<DOTNET_PATH_EXPORT>`. A "command not found" from that is a missing prefix, not a missing SDK.
- **Never record a tool version that was not just read from the tool.**
- **Central package management is on**: `<PackageReference Include="X" />` with no `Version`;
  versions live in `Directory.Packages.props`.
- Build and test with `dotnet build EagleEyes.NonWindows.slnf` and
  `dotnet test EagleEyes.NonWindows.slnf` on a non-Windows host. Record the passing test count at
  the end of a session; any later drop is a regression to fix, not to report.
- **This host is `<DEV_OS>`; the target is Windows.** See the host-versus-target rule in
  `MACHINE.md`. Never substitute a host measurement for a target one and never claim one proves
  anything.

## Security and data rules

Names, partner names, customer names, site addresses, and secrets are the rule in
`## Names, partners, and secrets` above. Do not restate a weaker copy of it.

- On a login page, a verification screen, a credential prompt, or a genuinely ambiguous requirement:
  **type nothing**, write a `BLOCKED` line, move to another card. Never improvise around a security
  check and never guess a requirement.
- No vendor or AI provider is contacted without the owner approving the exact text. Nothing about the
  customer, the site or commercial terms goes into a vendor enquiry.
- Public share URLs (collaborative drawing rooms and the like) carry no credentials, no customer
  names and no site addresses.
- **A recording of a real site contains faces and plates, which is personal data** under the
  applicable local data-protection law. A POC stays on the bench until the owner confirms otherwise.
- Subagents do **not** run `git commit`, `push`, `checkout` or `branch`. The session owner commits.

## Delegation

- Give each subagent a **self-contained brief**: it cannot see the session. Name the repo it works in
  by absolute path, the dotnet PATH prefix, the files it owns and the files it must not touch, a
  deadline, and the instruction to **report a failure verbatim rather than work around it**.
- An admitted gap costs nothing; a false claim costs the product. Say that in every brief.
- Model by card: see `AGENT-PROFILE.md`.
