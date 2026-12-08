# Agent setup for Eagle-Eyes

This folder is everything an AI coding agent needs to work on Eagle-Eyes the way the team works on
it. Hand the agent this folder and it can configure itself: standing instructions, the two working
shifts and their full schedule, the role it plays, and the machine facts it has to fill in.

It is **shared**. It contains no personal data, no credentials, no customer names and no absolute
paths belonging to any one developer. Every machine-specific or person-specific value is a
placeholder in angle brackets, listed in `MACHINE.md`.

## Set up an agent in four steps

1. **Clone both repos.** This repo is the vault: the Kanban board, the notes and the run logs. The
   code repo is separate; its location and remote are in `MACHINE.md`.
2. **Fill in `MACHINE.md`** with your own paths and toolchain facts. Keep your filled copy **outside
   this folder** — it is yours, not the team's. Do not commit it over the template.
3. **Copy `AGENTS.md` into your agent's workspace** as its instruction file (`AGENTS.md` or
   `CLAUDE.md`, whichever your tool reads), replacing every `<PLACEHOLDER>` with your values from
   step 2. Set the agent's profile from `AGENT-PROFILE.md`.
4. **Create the two routines from `ROUTINES.md`**, in your own timezone, if you want the unattended
   shifts. They are optional; the instructions work the same in a hand-driven session.

## The one prompt that does it

Give a fresh agent this, and nothing else:

> Read every file in `agent-setup/` in this repo. Then: ask me for the values of the placeholders
> listed in `MACHINE.md`, write your own instruction file from `AGENTS.md` with those values filled
> in, set your profile from `AGENT-PROFILE.md`, and create the two routines described in
> `ROUTINES.md` in my timezone. Do not start any project work until I say so.

## What is in here

| File | What it is | When you need it |
| --- | --- | --- |
| `README.md` | This page | First |
| `AGENTS.md` | The standing instructions: repos, board rules, logging, the two shifts | Always |
| `ROUTINES.md` | Both shifts in full: times, policies, and the complete instruction text of each | Setting up unattended runs |
| `AGENT-PROFILE.md` | The role the agent plays, and the model policy for delegation | Always |
| `MACHINE.md` | Template of the per-developer facts the instructions depend on | Before the first run |

## Rules that are not negotiable

- **No person's name and no partner company's name in either repo.** The vault and the code repo are
  public, and so is this folder. Say `<OWNER>`, "the customer", "the partner's VMS". Camera makers
  stay. Do not spell a forbidden name inside an example or a search command, and do not commit a
  home-directory path that contains an account name. The full rule is `## Names, partners, and
  secrets` in `AGENTS.md`.
- **No secret in a committed file.** Camera and broker logins come from environment variables or
  `dotnet user-secrets`. No credential-shaped placeholder, and never a real-looking invented one.
- **The code repo is pushed on `<CODE_BRANCH>` only.** Never push another branch, never merge onto
  `main`, and never force-push unless `<OWNER>` asked for that rewrite.
