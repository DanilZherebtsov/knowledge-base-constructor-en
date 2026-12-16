# Hermes — program specifics

The environment file: what works differently in this project when it is open in Hermes. The project's rules are in [AGENTS.md](../../AGENTS.md); here is only how Hermes differs from other programs. Observations carry a date and a version: a program's behavior may change. Most facts come from the local-llm project, where Hermes v1.0.0 runs on a separate device: "source" — checked against Hermes's code, "run" — checked by running it there, "not checked" — exactly that. On an ordinary computer with default settings this project has not been run in Hermes; on Windows — neither.

## How the rules are connected

Hermes reads one project rules file — the first non-empty one: `.hermes.md` or `HERMES.md` → `AGENTS.override.md` → `AGENTS.md` → `CLAUDE.md` (source; an empty file it skips — that is how the local-llm device closes these names with empty files, so the agent can't create them). So it reads `AGENTS.md` itself and does not load `CLAUDE.md` next to it — no need to delete that line. A non-empty `HERMES.md`, `.hermes.md` or `AGENTS.override.md` in the project folder or above it shadows `AGENTS.md` — if such a file appeared not on purpose, tell the human. `AGENTS.md` files from folders above, up to the git repository root, Hermes joins with ours (source).

- **Length limit.** Without a setting Hermes does not read the whole rules file: the limit is the model's window × 0.24 characters, but no less than 20,000; a longer file keeps 70% of its start and 20% of its end, and the middle becomes a mark "[...truncated AGENTS.md: kept … The middle is omitted …]" (source). The end marker of the rules file survives — truncation can't be seen by it. If you see such a mark in your instructions, the rules did not arrive in full: don't take on the task, tell the human how to raise the limit (below). Hermes tells the human in the chat "⚠️ Context file … TRUNCATED …" (source).
- **Raising the limit** — the line `context_file_max_chars: 100000` in Hermes's settings file `config.yaml`: in the `HERMES_HOME` folder if it is set, otherwise `~/.hermes/config.yaml`; for a Hermes profile — `~/.hermes/profiles/<name>/config.yaml`. The line is top-level: at the start of the line, no indent, not inside another section (like `model:`). Then restart Hermes and check with the `/context` command: `AGENTS.md` should show `loaded`, not `truncated` (source; on the local-llm device the rules arrive in full with this line — run). The environment check at start reads this file itself and tells the human if the limit is too small.
- **The "injected instructions" scanner.** Hermes checks the rules file against its own patterns and, on a match, does not load it at all — instead of the rules your instructions hold "[BLOCKED: AGENTS.md contained potential prompt injection …]", with no separate warning to the human; it can't be turned off (source). If you see such a line, you have no project rules: tell the human, don't start working. `/context` shows the file as `blocked`.
- **Writing to `AGENTS.md`** (the "About the project" section, an update) in Hermes always waits for the human's consent in its window, up to 300 s (the setting `security.protected_instruction_files`, on by default; source). No answer — the write didn't happen: tell the human.

## First setup

Once per computer, done by the human — these are Hermes's personal settings outside the project:

1. In Hermes's settings file (`~/.hermes/config.yaml`; the path as in "Raising the limit" above) — two top-level entries:
   ```yaml
   context_file_max_chars: 100000
   plugins:
     enabled:
       - konstruktor-hooks
   ```
   If a `plugins:` section with `enabled:` is already there, add the line `- konstruktor-hooks` to its list; don't start a second `plugins:`.
2. The environment variable `HERMES_ENABLE_PROJECT_PLUGINS=1` when starting Hermes: without it Hermes does not load plugins from the project folder. Set it **when starting in this project** (`HERMES_ENABLE_PROJECT_PLUGINS=1 hermes` in the project folder), not in the shell profile for good: with it Hermes runs a `konstruktor-hooks` plugin from any folder it is started in — someone else's downloaded one too.
3. Start Hermes in the project folder (for the gateway and scheduled runs the folder is `terminal.cwd` in `config.yaml`; source).
4. Restart Hermes; check `/context` (above).

Until the checks are connected, the conversation does not start with the line `[environment] Program: …` — by the project's rules the agent runs `python3 hooks/env_check.py --program hermes`, and it tells the human what to turn on. `python3` is needed (Hermes runs the checks with its own Python — run).

## Settings and the project's checks

- **Files:** the plugin `.hermes/plugins/konstruktor-hooks/` (`plugin.yaml`, `__init__.py`) is the project's "settings file" for Hermes: it turns Hermes's events into events of the `hooks/` scripts. These are check files, not entries: they are kept byte for byte with the constructor. Switching on is in Hermes's personal `config.yaml` (first setup); the human edits it, maintenance doesn't touch it.
- **What is wired:** before each of the human's messages → `hooks/consent.py`; in the first message of a conversation and the first after compaction → `hooks/start.py` first (run, local-llm device, 14.12.2026). Hermes appends the checks' lines to the human's message and keeps them in the conversation.
- **What is not wired:** the `raw/` guard (`hooks/raw_guard.py`, and with it the wiki hint `hooks/wiki_hint.py`) and the reply reviewer (`hooks/judge.py`) — the "`raw/` is immutable" rule and the "Request resolved" rule work without them. The environment check doesn't nag about them.
- **Differences from other programs** (run, local-llm device): a resumed conversation does not get the start note — after resuming, reread `STATE.md` yourself; a message sent while you are answering comes without the checks' lines; after compaction the note comes with the human's next message, not at once (not checked through the plugin).
- **The plugin is code run inside Hermes.** An agent of any program working in this folder can rewrite it — by mistake or on a command from someone else's material; Hermes has no approval by content like other programs. Don't edit `.hermes/` yourself; maintenance compares the plugin with the constructor and tells the human if it changed. A deliberate substitution may slip past this.
- **Service files.** Hermes may leave a `__pycache__` folder next to the plugin — that's not an error, it can be deleted.
- **Turning all checks off at once** — remove `konstruktor-hooks` from `plugins.enabled` or don't set the variable; if the human confirmed they aren't needed — the line `setup | hooks: not adding` in `wiki/log.md`.

## Reply style

Hermes has no reply styles: read the style file `.claude/output-styles/plain.md` at the start of a chat and after context compaction and follow it (the "In the human's language" rule in `AGENTS.md`). Nothing needs writing.

## Subagents without the conversation's history

A helper (`delegate_task`) gets only the task: it has no conversation history, the rules file is not given to it — only a hint to read `AGENTS.md`; it gets no checks' lines (source; run — helpers without lines). The helper's write access is not closed: in a reviewer's task write plainly "create and change nothing". Everything it needs goes into the task text.

## A run without a window

Scheduled runs and runs through the gateway: no human in the conversation, ask no questions; scheduled runs get no checks' lines (the plugin skips them). A windowless run from the terminal — not checked.

## Network during an update

Hermes's terminal is by default not isolated and has network (source): the update check steps as usual, `git` or `hooks/update.py`. No network — tell the human the update has to be run where there is network access.

## The reply reviewer and its cost

Not wired: `hooks/judge.py` asks the model with its program's command, and Hermes has no such command. The offer to record what matters rests only on the "Request resolved" rule. No cost.

## The program's built-in memory

Hermes's built-in memory is on by default: without asking it writes to its own `MEMORY.md` and `USER.md` and to skills, and every few turns runs a background review (source). That is not the project's memory: the project's knowledge goes only to `wiki/` via ingest; don't use Hermes's memory tool for it. It is turned off in Hermes's settings (the `memory:` section — `memory_enabled: false`, `user_profile_enabled: false`; set so on the local-llm device — run); tell the human once if they ask about memory.

## Deletion when the program blocks it

The general order — [lint.md](../lint.md), "Deletion when the environment blocks it". Hermes may show dangerous commands to the human for approval; a refusal — item 4 of the general order. Not checked by running.

## Writing settings when the program blocks it

The general order — [lint.md](../lint.md), "Writing the checks and program settings". The plugin's files in the project are written as check files (from the mirror, byte for byte). Don't write Hermes's personal `config.yaml` — give the human the exact lines and the place from "First setup".

## Write without retyping

Appending by command ([ingest.md](../ingest.md), "Write without retyping") is not checked in Hermes — write by editing.
