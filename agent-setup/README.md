# Agent setup for Eagle-Eyes

This folder is everything an AI coding agent needs to work on Eagle-Eyes the way the team works on
it. Hand the agent this folder and it can configure itself: standing instructions, the two working
shifts and their full schedule, the role it plays, and the machine facts it has to fill in.

It is **shared**. It contains no personal data, no credentials, no customer names and no absolute
paths belonging to any one developer. Every machine-specific or person-specific value is a
placeholder in angle brackets, listed in `MACHINE.md`.

A fresh clone has `CLAUDE.md` at the repo root, and it points at `AGENTS.md` in this folder. An
agent that opens the checkout reads that file first. This folder is the full set.

## Set up an agent in four steps

1. **Clone both repos.** This repo is the vault: the Kanban board, the notes and the run logs. The
   code repo is separate; its location and remote are in `MACHINE.md`.
2. **Fill in `MACHINE.md`** with your own paths and toolchain facts. Keep your filled copy **outside
   this folder** — it is yours, not the team's. Do not commit it over the template.
3. **Copy `AGENTS.md` and `RULES.md` into your agent's workspace.** `AGENTS.md` (or `CLAUDE.md`,
   whichever your tool reads) is the instruction file. `RULES.md` sits beside it, and the instruction
   file must say that `RULES.md` overrides it. Replace every `<PLACEHOLDER>` in both with your values
   from step 2. Set the agent's profile from `AGENT-PROFILE.md`.
4. **Create the two routines from `ROUTINES.md`**, in your own timezone, if you want the unattended
   shifts. They are optional; the instructions work the same in a hand-driven session.

## The one prompt that does it

Give a fresh agent this, and nothing else:

> Read every file in `agent-setup/` in this repo. Then: ask me for the values of the placeholders
> listed in `MACHINE.md`, write your own instruction file from `AGENTS.md` with those values filled
> in, copy `RULES.md` beside it with the same values filled in, and make the instruction file say
> that `RULES.md` overrides it. Set your profile from `AGENT-PROFILE.md`, and create the two routines
> described in `ROUTINES.md` in my timezone. Do not start any project work until I say so.

## What is in here

| File | What it is | When you need it |
| --- | --- | --- |
| `README.md` | This page | First |
| `RULES.md` | The laws. They override a weaker line in every other file here | Before the first commit |
| `AGENTS.md` | The standing instructions: repos, board, logging. The laws live in `RULES.md` | Always |
| `ROUTINES.md` | Both shifts in full: times, policies, and the complete instruction text of each | Setting up unattended runs |
| `AGENT-PROFILE.md` | The role the agent plays, and the model policy for delegation | Always |
| `MACHINE.md` | Template of the per-developer facts the instructions depend on | Before the first run |

The code repo has its own short `agent-setup/AGENTS.md`, and its root `CLAUDE.md` points there.
It points at `RULES.md` in this folder.
Where the two disagree, `RULES.md` wins. Do not copy this folder into the code repo.

## Rules that are not negotiable

The laws are in `RULES.md`. Read that file before the first commit. It overrides every other file
in this folder.
