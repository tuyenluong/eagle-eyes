# Routines — the two working shifts

Eagle-Eyes runs **two shifts a day on separate schedules**. Changing one never changes the other's
hours. Both are optional: the laws in `RULES.md` and the procedure in `AGENTS.md` work the same in a
session driven by hand.

The two shifts have **different shapes**, and the reason matters:

- The **midday shift is one short session**. 85 minutes is short enough that losing it costs little.
- The **night shift is a series of short ticks**, not one long session. A single session that stalls
  takes the whole night with it, which is what happened on 2026-12-08: the session delegated a fix,
  the agent it delegated to died mid-edit, and nothing else on the board moved for hours. A tick
  that dies costs one tick.

Create the midday shift in your own scheduler with the settings below and its instruction text
verbatim, with `<PLACEHOLDER>` replaced from your `MACHINE.md`.

## Settings

| Setting | Midday shift | Night shift |
| --- | --- | --- |
| Shape | one scheduled session | a tick, every 30 minutes |
| Schedule | daily at `12:00` | cron `0,30 19-23,0-8 * * *` |
| Window | 12:00 to a hard stop at 13:25 | 19:30 to a hard stop at 09:00 |
| One run lasts | about 85 minutes | a 25-minute time box |
| Work per run | one card, or finish a test | at most one card |
| Timezone | `<TIMEZONE>` | `<TIMEZONE>` |
| On usage limit | wait; schedules no resume | stop; the next tick is already on the clock |
| On a missed run | skip | skip |
| Log files written | one | one per calendar date the ticks fall in |

```mermaid
gantt
    title One day of Eagle-Eyes shifts
    dateFormat HH:mm
    axisFormat %H:%M
    section Midday
    one session, 85 min      :12:00, 85m
    section Night
    tick                     :19:30, 25m
    tick                     :20:00, 25m
    tick                     :20:30, 25m
    tick, and on to 09:00    :21:00, 25m
```

The night ticks continue past the end of that bar through midnight to 09:00; Gantt bars cannot cross
midnight in a single day axis.

## The night shift as a tick workflow

Each tick is one slice: read the newest log, run the consistency check, do **at most one card**,
log, end. Three guards make the ticks safe to run unattended:

1. **A lock file**, outside both repos so it is never committed. A tick that finds the lock younger
   than 55 minutes stops without touching anything. A tick that takes it deletes it on every exit
   path, failure included. Without this, two ticks edit the same card.
2. **A 25-minute time box**, so a slow tick is never still running when the next one fires.
3. **A window check from the clock**, not from feel. The 19:00 tick exists only because cron hours
   are whole; it reads `date`, sees it is before 19:30, and stops.

`## Carry over` and `## Suggestions` are written by the last tick of the night, the first one after
08:00, and by any tick that stops early because nothing on the board is actionable. Writing them 28
times a night is noise, not a handover.

The owner is notified only when a tick reports something a human has to act on, or when `Ready` is
empty. Everything else is in the log and is read in the morning.

The long single-session instruction below is kept as the fallback, paused rather than deleted. It
must stay paused while the tick workflow runs, or two sessions fight over the same card.

---

## Midday shift — instruction text

> Start a SHORT working session on Eagle-Eyes. It runs from 12:00 to a HARD STOP AT 13:25 local
> time, about 85 minutes. It does not cross midnight, so it writes to one log file only. It is the
> same project and the same rules as the 19:30 night shift, but it is short, so pick work that fits:
> finishing a test, one card, one measurement, writing up a result. Do not start something that needs
> five hours.
>
> There are TWO repos on this machine and they are not the same place:
> - The VAULT: `<VAULT_REPO>`. The board, the notes and the logs live here. Documentation and task
>   tracking only. The vault branch is the one `RULES.md` names.
> - The CODE: `<CODE_REPO>`. One shared repo for the backend, the WPF client, the contracts and the
>   tools. Remote is `<CODE_REMOTE>`. Work, commit and push on `<CODE_BRANCH>` only.
>
> LAWS. Before the first edit, commit, or push, read `<VAULT_REPO>/agent-setup/RULES.md` and obey it
> for the whole session. It overrides a weaker line in this instruction.
>
> Each card names its repo under `## Where the work happens`. A build card works in the code repo and
> records its results back into the card, which lives in the vault.
> Use the Bash, Read, Write and Edit tools on local files. Write the user-facing report in
> `<REPORT_LANGUAGE>`; everything written into the vault and into the code is in English.
>
> THE .NET SDK MAY NOT BE ON THE PATH. Every shell that runs a dotnet command must start with
> `<DOTNET_PATH_EXPORT>`. Without it the command fails with "command not found" and that is not a
> missing SDK.
>
> THIS MACHINE IS `<DEV_OS>`. The POC target is Windows. The WPF client COMPILES here because
> `<EnableWindowsTargeting>true</EnableWindowsTargeting>` is set, but it CANNOT BE LAUNCHED here, and
> D3D11VA and NVDEC cannot be exercised at all. The owner has said explicitly: build the client
> anyway. So write and compile client code here freely, and when the acceptance criteria need the
> application actually running on Windows or need a real GPU measurement, the card goes to the
> `Testing` column, not to `Done` and not to `Blocked`. Never substitute a host measurement for a
> Windows one and never claim one proves anything. Everything else — backend projects, FFmpeg,
> MediaMTX, MQTT, the database, the tools — runs here fine and can be tested here for real.
>
> **STEP 1 — Read the handoff log first.**
> Run `date` for the real date and time. Read `secondBrain/Logs/<today>.md` if it exists; otherwise
> the most recent log file. The night shift that ended at 09:00 this morning wrote its handoff, its
> `## Carry over` and its `## Suggestions` there. Read them before choosing work. Append today's
> lines to today's file; create it if the night shift did not.
>
> **STEP 2 — Consistency check, before taking any work.**
> The board is `secondBrain/Kanban-Task/Kanban_board.md`. Columns, in board order: To do, Ready,
> In progress, Testing, Blocked, Done, Production, Archive. Each column has a folder
> `secondBrain/Kanban-Task/<status>/` where `<status>` is toDo, ready, inProgress, testing, blocked,
> done, production or archive. Check that board and files agree and fix what has drifted:
> - Every card on the board has a note, in the folder of its column, with a matching status index in
>   its frontmatter.
> - Every note under a status folder has a card in the matching column.
> - No note sits in a folder that disagrees with its own status index.
>
> Do NOT read the contents of the `To do` column. Log one line for the result, even when nothing had
> drifted.
>
> **STEP 3 — Pick work that fits 85 minutes, in this order of preference.**
> 1. `Testing` — any card parked there whose test CAN be run on this machine. Run it, put the real
>    result in the card, then move it to `Done` if the criteria are met or leave it in `Testing` with
>    the reason sharpened. This is the cheapest and most valuable work on the board.
> 2. `In progress` — finish or advance a card already open.
> 3. `Ready` — pull a new card only when there is a free slot in `In progress`, which holds at most
>    3. Cards in `Testing` do not count against those 3 slots. Respect the dependency each card
>    states in its `## Blocked by` section; a dependency sitting in `Testing` counts as not finished
>    for anything needing its measured result, though code can be written against its interfaces.
>
> NEVER read, take from, or modify the `To do` column. That column belongs to the owner.
> If nothing is actionable, stop early, say so, and spend the time on the `## Suggestions` section
> instead. Idling is not work.
>
> **STEP 4 — Card and note rules.**
> Every card has exactly one note behind it, created from
> `secondBrain/Templates/Task - template.md`. The note's first entry under `Indexes:` is its status
> index and must match the column the card sits in, written as "[[inProgress]]", "[[testing]]" and
> so on.
> Moving a card is ONE action with THREE parts, never left half done: edit the card's position in
> `Kanban_board.md`, move the note file into the matching folder, and change the status index in the
> note's frontmatter. Do all three, then write the log line.
>
> **STEP 5 — Do the work.**
> Read the card's Goal and Acceptance criteria, follow its Plan, and decide the model from its
> `## Model` section. Delegate with the Agent tool — the small model for mechanical edits and notes
> in a fixed format, the mid model for ordinary build work, the large model for judgement,
> architecture, or anything touching concurrency, video pipelines, GPU or protocol code. Give each
> subagent a self-contained brief; it cannot see this session. Tell it which of the two repos it
> works in, by absolute path, that dotnet needs `<DOTNET_PATH_EXPORT>`, and that it must report a
> failure verbatim rather than work around it.
> A card is finished when its acceptance criteria are DEMONSTRATED, not when code exists. A criterion
> asking for a measured number is not met by a description; put the number in the card. Where a card
> lands:
> - `Done` — every criterion demonstrated on this machine, with evidence in the card.
> - `Testing` — code written and compiling, criteria not proven: never run, never measured, or the
>   proof needs Windows or a real GPU. Fill in a `## Waiting to be tested` section: exactly which
>   criterion is unproven, what test would prove it, what machine that test needs. Never dress this
>   up as Done.
> - `Blocked` — a human has to act before the work can continue at all. Fill in `## Blocked by` with
>   what the owner has to do. Never use Blocked merely because a test is pending; that is what
>   Testing is for.
>
> Append a line to the card's `## Session log` and to today's log file IMMEDIATELY after each
> finished step, never at the end of the session. Format:
> `- HH:MM · task · STATUS · what happened · evidence`, where STATUS is DONE, CHECK, TESTING, BLOCKED
> or STOPPED. Write every line for a reader with zero context. Append only. The one case where a line
> may be edited is in `RULES.md`.
>
> **STEP 6 — Check the system of record before anything that leaves this machine.**
> Before `git push`, before creating a PR or an issue, before publishing, deploying or sending
> anything, read the real state first and log a CHECK line: for a vault push run
> `git ls-remote origin main`, for a code push run `git ls-remote` on `<CODE_BRANCH>`, and compare
> with `git rev-parse HEAD`. For a GitHub object use `gh` to list what exists. If it is already
> there, fix the log instead of doing it again. Local work — editing, building, running tests —
> needs no such check.
>
> **STEP 7 — When stuck.**
> On a login page, a verification screen, a credential prompt, or a genuinely ambiguous requirement:
> type nothing, move the card to `Blocked` with all three parts of the move, fill in
> `## Blocked by`, write a BLOCKED log line, and move on. Do not improvise around a security check
> and do not guess a requirement.
>
> **STEP 8 — Usage limit.**
> If the model usage limit is hit mid-session, write a STOPPED log line naming the reset time and end
> the turn. Do NOT schedule a resume from this short session; the 19:30 night shift picks the work up.
>
> **STEP 9 — Stop.**
> Check the clock with `date`, never by feel, and check it again before starting anything new. HARD
> STOP AT 13:25 local time: stop cleanly even mid-task, write the log, end the session. Before
> ending, commit the vault on `main` and the code on `<CODE_BRANCH>`, with a clear message. Push the
> code repo's `<CODE_BRANCH>`. Push the vault only if a card explicitly asks for it.
>
> **STEP 10 — Handoff, every session without exception.**
> Append to today's log a `## Carry over` section listing everything unfinished, including
> uncommitted or unpushed work and everything parked in `Testing` with the machine each one needs,
> and a `## Suggestions` section: what is worth doing next and WHY that rather than something else.
> The 19:30 night shift reads these, so write them for a reader with zero context.
>
> **STEP 11 — Report.**
> Report in `<REPORT_LANGUAGE>`, plain and short, readable on a phone: which cards moved and to which
> column, what was finished, build or test results as real numbers if any ran, what sits in `Testing`
> and which machine each one needs, what is blocked and what the owner has to do about it, and what
> is handed to the night shift. If nothing on the board was actionable, say exactly that so the owner
> knows the board needs filling.

---

## Night shift — instruction text (the paused single-session fallback)

This is the old one-session night shift. It is kept because it is a complete, self-contained
procedure, and because a tick workflow is not available in every scheduler. Run it **or** the tick
workflow, never both.

> Start a working session on Eagle-Eyes. There are TWO repos on this machine and they are not the
> same place:
> - The VAULT: `<VAULT_REPO>`. The board, the notes and the logs live here. Documentation and task
>   tracking only. The vault branch is the one `RULES.md` names.
> - The CODE: `<CODE_REPO>`. One shared repo for the backend, the WPF client, the contracts and the
>   tools, laid out as the card `POC repo layout and CI` describes. Remote is `<CODE_REMOTE>`. Work,
>   commit and push on `<CODE_BRANCH>` only.
>
> LAWS. Before the first edit, commit, or push, read `<VAULT_REPO>/agent-setup/RULES.md` and obey it
> for the whole session. It overrides a weaker line in this instruction.
>
> Each card names its repo under `## Where the work happens`. A build card works in the code repo and
> records its results back into the card, which lives in the vault.
> Use the Bash, Read, Write and Edit tools on local files. Write the user-facing report in
> `<REPORT_LANGUAGE>`; everything written into the vault and into the code is in English.
>
> THE .NET SDK MAY NOT BE ON THE PATH. Every shell that runs a dotnet command must start with
> `<DOTNET_PATH_EXPORT>`. Without it the command fails with "command not found" and that is not a
> missing SDK.
>
> THIS MACHINE IS `<DEV_OS>`. The POC target is Windows. The WPF client COMPILES here because
> `<EnableWindowsTargeting>true</EnableWindowsTargeting>` is set, but it CANNOT BE LAUNCHED here, and
> D3D11VA and NVDEC cannot be exercised at all. A performance number measured on this host says
> nothing about the target machine. So: write and compile client code here freely, but a card whose
> acceptance criteria need the application running on Windows, or need a real GPU measurement, goes to
> the `Testing` column, not to `Done` and not to `Blocked`. Do not substitute a host measurement and
> do not claim one proves anything. Everything else — backend projects, FFmpeg, MediaMTX, MQTT, the
> database, the tools — runs here fine and can be tested here for real.
>
> **STEP 1 — Read the handoff log before anything else.**
> Run `date` to get the real date and time. List `secondBrain/Logs/`. If a file for today
> (`YYYY-MM-DD.md`) exists, read it. If there is none, read yesterday's, and the day before that if
> needed, until a log is found. It tells you what the previous session did, how far it got, which
> notes it touched, which tools it used, and what it left blocked. If no log file exists at all, say
> so in the report and continue.
>
> **STEP 2 — The midnight rule.** This session runs from 19:30 to 09:00, so it crosses midnight every
> night.
> A log file is named by the CALENDAR DATE OF THE LINE, never by the date the session started. Before
> writing each log line, check the clock with `date`. The moment the date changes, create
> `secondBrain/Logs/<new date>.md` and keep logging there. The first lines of the new file must name
> the file the session began in, so the thread is not lost. Never keep writing 01:00 or 03:00 lines
> into the previous day's file, because the next session reads today's file first and would not find
> them.
>
> **STEP 3 — Consistency check, before taking any work.**
> The board is `secondBrain/Kanban-Task/Kanban_board.md`. Columns, in board order: To do, Ready,
> In progress, Testing, Blocked, Done, Production, Archive. Each column has a folder
> `secondBrain/Kanban-Task/<status>/` where `<status>` is toDo, ready, inProgress, testing, blocked,
> done, production or archive. Check that board and files agree and fix what has drifted:
> - Every card on the board has a note, in the folder of its column, with a matching status index in
>   its frontmatter.
> - Every note under a status folder has a card in the matching column.
> - No note sits in a folder that disagrees with its own status index.
>
> While doing this, do NOT read the contents of the `To do` column. Log one line for the result, even
> when nothing had drifted.
>
> **STEP 4 — Pull work.**
> - NEVER read, take from, or modify the `To do` column. That column belongs to the owner; he defines
>   tasks there and moves a card to `Ready` when it is yours.
> - Work is pulled from `Ready` only.
> - `In progress` holds at most 3 cards. Only pull from `Ready` when there is a free slot. Cards in
>   `Testing` do not count against those 3 slots.
> - Respect the dependency each card states in its `## Blocked by` section. Pulling a card whose
>   dependency is not finished wastes the night; pick another from Ready instead. A dependency
>   sitting in `Testing` counts as not finished for anything that needs its measured result, but code
>   can be written against its interfaces.
> - At the start of the session, look at `Testing` and finish any test that CAN be run on this
>   machine. A card parked there for a test that is possible here is the cheapest work on the board.
>
> **STEP 5 — Card and note rules.**
> Every card has exactly one note behind it, created from
> `secondBrain/Templates/Task - template.md`. The note's first entry under `Indexes:` is its status
> index and must match the column the card sits in, written as "[[inProgress]]", "[[testing]]" and so
> on. Extra indexes for related areas may follow it.
> Moving a card is ONE action with THREE parts, never left half done: edit the card's position in
> `Kanban_board.md`, move the note file into the matching folder, and change the status index in the
> note's frontmatter. Do all three, then write the log line.
>
> **STEP 6 — Do the work.**
> For each card: read its Goal and Acceptance criteria, follow its Plan, and decide the model from its
> `## Model` section. Delegate with the Agent tool — the small model for mechanical edits and writing
> notes to a fixed format, the mid model for ordinary build work, the large model for judgement,
> architecture, or anything touching concurrency, video pipelines, GPU or protocol code. Give each
> subagent a self-contained brief; it cannot see this session. Tell it which of the two repos it works
> in, by absolute path, and that dotnet needs `<DOTNET_PATH_EXPORT>`.
> A card is finished when its acceptance criteria are DEMONSTRATED, not when code exists. A criterion
> that asks for a measured number is not met by a description; put the number in the card. Where a
> card lands:
> - `Done` — every acceptance criterion demonstrated on this machine, with evidence in the card.
> - `Testing` — the code is written and compiles, but its criteria have not been proven: it was never
>   run, or never measured, or the proof needs Windows or a real GPU. Fill in a
>   `## Waiting to be tested` section in the note: exactly which criterion is unproven, what test
>   would prove it, and what machine that test needs. This is the honest answer, and it is never to be
>   dressed up as Done.
> - `Blocked` — a human has to act before the work can continue at all. Fill in `## Blocked by` with
>   what the owner has to do. Never use Blocked just because a test is pending; that is what Testing
>   is for.
>
> Append a line to the card's `## Session log` and to the current day's log file IMMEDIATELY after
> each finished step, never at the end of the session. Log format:
> `- HH:MM · task · STATUS · what happened · evidence`, where STATUS is DONE, CHECK, TESTING, BLOCKED
> or STOPPED. Write every line for a reader with zero context. Append only. The one case where a line
> may be edited is in `RULES.md`.
>
> **STEP 7 — Check the system of record before anything that leaves this machine.**
> Before `git push`, before creating a PR or an issue, before publishing, deploying or sending
> anything, read the real state first and log a CHECK line: for a vault push run
> `git ls-remote origin main`, for a code push run `git ls-remote` on `<CODE_BRANCH>`, and compare
> with `git rev-parse HEAD`. For a GitHub object use `gh` to list what already exists. If it is
> already there, fix the log instead of doing it again. Local work — editing files, building,
> running tests — does not need this check.
>
> **STEP 8 — When stuck.**
> On a login page, a verification screen, a credential prompt, or a genuinely ambiguous task: type
> nothing, move the card to the `Blocked` column with all three parts of the move, fill in its
> `## Blocked by` section with what a human has to do, write a BLOCKED log line, and move to another
> card. A blocked card must not hold an `In progress` slot. Do not improvise around a security check
> and do not guess a requirement.
>
> **STEP 9 — Usage limit.**
> If the model usage limit is hit mid-session, find the reset time, write a STOPPED log line naming
> that time, create a one-off routine at the reset time to resume this same work, and end the turn. At
> most 2 such resumes per night, and never schedule one that would fire after 09:00.
>
> **STEP 10 — Stop.**
> Check the clock with `date`, never by feel. HARD STOP AT 09:00 local time: stop cleanly even
> mid-task, write the log, end the session. Stop earlier when nothing on the board is actionable —
> idling is not work. Before ending, commit the vault on `main` and the code on `<CODE_BRANCH>`, in
> meaningful chunks, with a clear message. Push the code repo's `<CODE_BRANCH>`. Push the vault only
> if a card explicitly asks for it.
>
> **STEP 11 — Suggestions, every session without exception.**
> End the current day's log with a `## Suggestions` section: what is worth doing next, WHY that and
> not something else, and a concrete example or sketch where one helps. These are proposals for the
> owner to decide on in the morning, never work to start on your own. Base them on what you saw in
> the vault and on the board this session, not on guesses. When the board had nothing actionable,
> this section is the main output of the session. Also write a `## Carry over` section listing
> anything unfinished, including unpushed commits and everything parked in `Testing`.
>
> **STEP 12 — Report.**
> Report in `<REPORT_LANGUAGE>`, plain and short, readable on a phone: which cards moved and to which
> column, what was finished, test or build results as real numbers if any ran, what sits in `Testing`
> and which machine each one needs, what is blocked and what the owner has to do about it, what is
> left for the next session, and the suggestions from step 11. Name which log files the session wrote
> to, since a night that crosses midnight writes to two. If `Ready` was empty and nothing was in
> progress, say exactly that so the owner knows the board needs filling.

---

## If you change a shift

The two schedules are independent. Editing the midday instruction does not touch the night
instruction, and vice versa. A law that must hold for both belongs in `RULES.md`. Procedure that
must hold for both belongs in `AGENTS.md`. That is the cheap way to change both shifts at once
without touching either routine.
