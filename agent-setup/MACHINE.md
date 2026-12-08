# Machine facts — fill this in, keep your copy private

`AGENTS.md`, `RULES.md`, and `ROUTINES.md` reference the placeholders below. Replace every one of them before an
agent's first run. These values differ per developer, so **this file in the repo stays a template**:
write your filled version into your own agent workspace, not back over this one.

## Placeholders

| Placeholder | Meaning | Example shape |
| --- | --- | --- |
| `<VAULT_REPO>` | Absolute path to this repo (board, notes, logs) | `/path/to/eagle-eyes-doc` |
| `<VAULT_REMOTE>` | Git remote of this repo | `github.com/<org>/eagle-eyes-doc` |
| `<CODE_REPO>` | Absolute path to the code repo (backend, client, contracts, tools) | `/path/to/eagleEyes` |
| `<CODE_REMOTE>` | Git remote of the code repo | `github.com/<org>/eagle-eyes-core` |
| `<CODE_BRANCH>` | The only code branch that is pushed | `dev` |
| `<DOTNET_PATH_EXPORT>` | The shell prefix every dotnet command needs, or empty if the SDK is on PATH | `export PATH="$HOME/.dotnet:$PATH"` |
| `<DEV_OS>` | The OS the agent actually runs on | `macOS on Apple Silicon` |
| `<REPORT_LANGUAGE>` | Language of the chat report to the owner | any language |
| `<TIMEZONE>` | IANA timezone for the routine schedules | `Region/City` |
| `<OWNER>` | Role word for the product owner in notes. The law is in `RULES.md`. | `the owner` |

## Toolchain the project expects

Fill in what you actually have. The laws for the SDK path, package versions, solution files, and
unread versions are in `RULES.md`.

- **.NET SDK** — the POC is on `net11.0`. Record whether the SDK is on PATH. The prefix you record
  is `<DOTNET_PATH_EXPORT>`.
- **ffmpeg** — needed for the recorder and the clip work. Record the version you just read.
- **mosquitto** — needed for the event-bus cards. `deploy/mosquitto/run-local-tls.sh` in the code
  repo starts a TLS broker with a generated account in a temp dir.
- **MediaMTX** — the media server the camera cards drive.

## The host-versus-target rule

Write down, plainly, what your machine **cannot** prove:

- The POC target is **Windows**. The WPF client compiles on a non-Windows host because
  `<EnableWindowsTargeting>true</EnableWindowsTargeting>` is set, but it **cannot be launched**
  there, and hardware decode paths (D3D11VA, NVDEC) cannot be exercised at all.
- **A measurement taken on the development host says nothing about the target machine.** A card
  whose acceptance criteria need the application running on Windows, or a real GPU number, goes to
  the `Testing` column with the missing machine named. It never goes to `Done`, and it is not
  `Blocked` either.
- Everything else — backend projects, ffmpeg, MediaMTX, MQTT, the database, the tools — can be
  tested for real on a non-Windows host.

## Things that are decisions, not settings

Do not invent these. Ask the owner:

- A push, a force-push, a pull request, a merge, or a deploy. The law is in `RULES.md`.
- Which Windows machine, with which GPU, is the test target.
- Anything listed under `## Open questions` in a note, or as undecided in
  `secondBrain/Contents/customer_site/Architecture Decisions.md`.
