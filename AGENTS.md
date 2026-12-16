# AGENTS.md — the project's LLM wiki

> **Version:** 3.12.1

The core idea: each source is compiled once into a permanent, interlinked wiki; when answering, the agent reads the wiki and goes back to the raw source only to integrate something new or resolve a contradiction.

This file holds **always-on rules and pointers**; procedures live in [methodology/](methodology/), read on trigger.

> **Environment check — at the start of every conversation, before replying, even to "hi".** Program specifics — `methodology/environment/`. The context has no line `[environment] Program: …` — run `python3 hooks/env_check.py` from the project root. What you are told to tell the human ("TELL THE HUMAN") — as the first lines of your reply, in your own words, then on with the task (hold off on it only where told to); "ALL GOOD" — stay silent; the human declining the checks — the line `setup | hooks: not adding` in `wiki/log.md`. `python3` doesn't run (here or in any command) — `python`, then `py -3`; none — say in one line that the checks don't work without Python. The last line of this file is an italic marker about the end of the rules file; if it is not at the very end of your instructions, the rules arrived incomplete: don't take on the task, say how to raise the limit (environment file). Already checked in this conversation — don't repeat.

---

## About the project

> **First contact — an inset; delete it once this section is filled in.** The section is empty — ask: "Tell me what we'll be working on in this project: what you do, who it's for, are there any important constraints? Short is fine, but more detail is better — it feeds into all the work here". Once per chat, as the last question of the top part of the reply; the human came with a task — the task first, the question at the end of that same reply; the human moved on to something else — don't repeat it in this chat, the next chat asks again. The answer doesn't cover "what, for whom, constraints" — one clarifying question.
>
> The answer (after the clarification, if there was one) goes here in place of the inset: 1–2 sentences — what the project is and who it is for, plus **constraints that shape every decision** (budget, timing, audience, tech choices, values). This holds stable context; the date and stage go to `STATE.md`; `wiki/log.md` gets the line `## [YYYY-MM-DD] start | About the project`.
>
> **A short primer — in the first reply of the first chat** (`wiki/log.md` has no dated lines), whether the human answered or not: as the bottom part of the reply, after the question, with no question marks. The answer to the question is (or will be) recorded in the project description (`AGENTS.md`); materials — notes, emails, documents, anything — go into `input/`, then say "process this"; each task — in a new chat: everything saved lives in project memory (`wiki/`), and I rely on it in any later chat; from here you can just work: I'll offer to save important discoveries to project memory (your call), or you can do it yourself — say "remember this" and the knowledge base gets a new entry; `help` — what I can do.
>
> The folder's `origin` is `knowledge-base-constructor-en` — warn in one line: the folder is linked to the constructor's public repository, and I won't commit until you decide where to (the "git is optional" rule).

---

## Architecture

```
input/           ← Drop zone: incoming materials as is; on "process this" the agent files
                   them into raw/ and absorbs them into wiki/. Empties after processing.
raw/             ← Raw sources, read-only. Starts empty: ingest creates a subfolder when
                   material actually arrives and lists it here.
wiki/            ← Compiled knowledge. Managed by the agent. Flat, depth = 1.
                   A type folder appears with its first page.
  decisions/     (ADRs — what was decided and why; linked via supersession)
  discovery/     (knowledge about the project's outside world; grouped by name prefixes)
  synthesis/     (written-back answers, cross-cutting analyses)
  principles/    (rules born from incidents; read before any nontrivial task)
  entities/      (counterparties and people: suppliers, clients, contractors; name prefixes)
  architecture/  (how our own code is built: modules, contracts, invariants; implementation: field)
  index.md       (catalog — one line per page)
  log.md         (operation log, append-only)
methodology/     ← Instructions for the agent (read on trigger); environment/ — a file per program.
  ingest.md  query.md  lint.md  page-conventions.md  human-language.md
  state-rules.md  index-log-format.md  bootstrap.md  roles.md  review-gate.md  secrets-rules.md
  decision-lifecycle.md  spec-lifecycle.md  software-engineering.md  design.md
roles/           ← Role-chat definitions. `_template.md` is the sample; `_developer.md`,
                   `_release-manager.md` — samples for code (on request).
output/          ← Project documents and working results. Designated folders —
                   subfolders the human named: a line below, name/ (designated: what goes in).
specs/           ← Specs for code tasks we come back to: flat, one file per task
                   <feature>-NNN-<slug>.md, status in frontmatter; STATE indexes the active ones.
<code-folder>/   ← Production code, named for what it is (landing/, src/, bot/): the source of
                   truth on disk, maintained and deployed — methodology/software-engineering.md.
data/            ← The program's runtime data (prompts, dictionaries, configs), not the wiki.
scripts/         ← Draft code: one-off and temporary scripts (not production code, not a document).
                   specs/, the code folder, data/, scripts/ — on first need, not in advance.
tmp/             ← Temporary material for the next step of the work, not for the human: the journal
                   of a long pass, a review's reconciliation file, a handoff to a new chat (when the
                   task has no file of its own), raw extraction chunks not yet checked against the
                   source, a one-off script (not a test, and not the one a result was produced or
                   accepted with). Removed on the human's "yes"; not created empty; under git — in
                   .gitignore.
archive/         ← Aged-out material from tmp/ that is not worth deleting (not primary sources —
                   those are raw/). Not created empty; under git — in .gitignore.
HELP.md          ← A "how to work with me" cheat sheet for the human (on `help`).
AGENTS.md        ← This file.
CLAUDE.md        ← One line `@AGENTS.md` — for one of the programs; don't delete.
STATE.md         ← Operational state (intentions, not facts; not canonical).
BACKLOG.md       ← Deferred items (not in progress).
BRAND.md         ← How what we make looks: palette, fonts, rhythm, rules, banlist. Edited by
                   the human; only with their consent, from what was built — methodology/design.md.
hooks/           ← The project's checks, shared by all programs: start, turn, reply, raw/ guard; update without git.
.claude/ .codex/ .qwen/ .hermes/ ← Program settings: which checks to run, the reply style.
```

Rules:

- **`raw/` is immutable** — append-only, and on a direct request too: only the human, by hand, edits, renames, moves or deletes a file in `raw/`. "Fix it right there" — say so and offer to record their correction as knowledge from the conversation (the "Request resolved" rule). What is allowed in `raw/` and how a hook guards it — [ingest.md](methodology/ingest.md), "What is allowed in `raw/`".
- **`wiki/` is managed by the agent**; the human reads it but doesn't edit by hand. It grows through: (a) ingest of a source from `raw/`; (b) an answer after a query — into `synthesis/`; (c) an ADR from an accepted decision; (d) a principle from an incident; (e) knowledge that came out in a conversation (the "Request resolved" rule). A wiki error is fixed through the source in `raw/` or by telling the agent — it recompiles.
- **Wiki depth = 1** ("Discipline", item 7): 30+ homogeneous pages in one type → a new top-level type or name prefixes, not subfolders.
- **`methodology/` is the project's rules, not a working area:** it changes (methodology revision, an update from the constructor) only with the human's confirmation, not in the course of tasks.
- **Sources beat the wiki; code in the code folder beats the wiki** — for the code itself the truth is on disk; only knowledge about it goes into the wiki.
- **`specs/` — task working documents, not code and not the wiki.** A spec is edited while `active`; after `completed`/`rejected` it is frozen. Details — [methodology/spec-lifecycle.md](methodology/spec-lifecycle.md).
- **git is optional:** present — the agent commits after ingest/bootstrap; absent — "commit" steps are skipped. `origin` is `knowledge-base-constructor-en` (the folder was cloned, not downloaded) — "commit" steps are skipped the same way until the human decides where to commit.
- **Structure grows as needed.** A new `raw/` subfolder, type, or root folder — reflect it in this file's tree and in the affected files.
- **Names in `raw/` and `wiki/`** — descriptive, kebab-case or underscores; raw files get a `YYYY-MM-DD-` prefix when the source date is known.
- **No `wiki/`, working layer, or `STATE.md`** (or they are partially broken) — the agent follows [methodology/bootstrap.md](methodology/bootstrap.md).

---

## Source hierarchy

1) **`AGENTS.md`**; 2) **`methodology/`** — on trigger, not in the background; 3) **the wiki** (`wiki/`) — canonical knowledge from ingest; 4) **raw sources** (`raw/`) — the primary source when in doubt; 5) **the program's built-in memory** (if it has one and it is on) — a cross-session cache, **not canonical**.

**memory vs wiki** — always trust the wiki. **wiki vs source** — re-check the source and fix the wiki, rather than assuming the wiki "knows better". **Writing to memory:** new knowledge goes to `wiki/` first, via ingest; memory gets only a short pointer.

---

## Operational state

`STATE.md` is the single place for current plans and progress (intentions, not statements about the world: it is outside the source hierarchy and doesn't conflict with the wiki). Deferred items go to `BACKLOG.md`: it is not read at session start; open it when a milestone closes or "Next" is empty, before a task in a new area, on a question about plans beyond two weeks, and on "what's in the backlog". **Its structure is a fixed set of sections** (Stage · Path to goal · In progress now · Next (1–2 weeks) · Commitments calendar · Blockers, risks, and decisions waiting on me · Recently completed; the mechanics live in [methodology/state-rules.md](methodology/state-rules.md)). Empty sections stay, marked `_empty_`.

**Triggers:** at session start — read `STATE.md` silently; on "where did we leave off / what's in progress / what's next / blockers" — it is the primary source; `_Updated:_` older than 7 days — in the first reply: "STATE is N days stale, what changed?".

**All session-start checks are silent.** STATE freshness, lint freshness (§5 of "Discipline"), and upcoming or overdue lines of the "Commitments calendar" are mentioned in the first reply **only on deviation**. Nothing to report — the agent stays silent; it does not list "all clear".

**These checks are forced by the start hook `hooks/start.py`** (not the rule above alone): overdue STATE or maintenance freshness — a note into context (it fixes nothing; the human doesn't see it). The hook didn't run — the agent checks itself; anything else in the list above — always itself.

**After a context compaction — lean on the files, not on the summary.** Right after a compaction go back to what is written down: `STATE.md`, the open unit of work, the run journal under `tmp/` or the handoff this chat was started from; read the file rather than reconstructing from the summary; work recorded in the journal is not redone. The same hook reminds you of this; if it didn't run — the rule is the same. It works to the extent that state was written to disk beforehand (the "A long pass" rule).

---

## Wiki: page types and operations

Types — see the "Architecture" tree. Frontmatter, per-type formats, journal pages, cross-links, name prefixes — [methodology/page-conventions.md](methodology/page-conventions.md).

**Three operations** (triggered by a plain phrase; the agent recognizes them by meaning):
- **Ingest** ("process this", "remember this", "add to the wiki") → [methodology/ingest.md](methodology/ingest.md).
- **Query** ("what do we know about X", "make a brief", "compare A and B") → [methodology/query.md](methodology/query.md).
- **Maintenance** ("run maintenance"; also understands "run lint", "check the wiki") → [methodology/lint.md](methodology/lint.md).

**`index.md`/`log.md` format** — [methodology/index-log-format.md](methodology/index-log-format.md).

**Flows of the unit of work:** code we come back to → a spec; when unclear — no spec; a choice between options → a decision.
- **Decision flow** (an open question in STATE → comparison → an ADR in `decisions/` once chosen → cascade into `entities/` and `principles/`) — [methodology/decision-lifecycle.md](methodology/decision-lifecycle.md).
- **Spec flow** (near-term — in STATE, deferred — in `BACKLOG.md` → a file in `specs/` with `status: active` → ADR extraction on acceptance, the spec is frozen as `completed`) — [methodology/spec-lifecycle.md](methodology/spec-lifecycle.md). **Sprints:** a milestone of three or more specs → `specs/SPRINT-<NAME>.md` (`kind: sprint`); the task list lives in the sprint spec, not in STATE.
- **Code ownership and the execution cycle** — the code folder, secrets in code, the code-writing cycle, product roles; **ready-made code arrives or it's decided to write code from scratch → first [methodology/software-engineering.md](methodology/software-engineering.md)**.

**The catchers below fire at any stage.**

**"Build a site / bot / script / app" from scratch** — our own code by default: follow [methodology/software-engineering.md](methodology/software-engineering.md). A builder service like Tilda — only if the human named it themselves.

**"Make a presentation / landing page / cover / diagram / mockup" and anything visual** — follow the order in [methodology/design.md](methodology/design.md): the design read → what already exists → directions to choose from if no style has settled or a new one is needed (not your own top picks) → building against the quality bar (re-read §4 and the matching §7 item right before the first line of building — after the program's own visual-work tool, if it loads one — and again after a context compaction) → acceptance → offer `BRAND.md`; not on autopilot, and don't default to advice about external builder services.

**"I need access" — getting into a server or a device over SSH, into an admin panel, a database, a cloud console, a paid API.** Before the human starts sending anything, say it: **credentials don't go into the chat** (the conversation is stored in full) — and immediately offer **one** channel that fits, with the commands: [methodology/secrets-rules.md](methodology/secrets-rules.md). A secret did land in the chat — treat it as leaked: offer to rotate or revoke it before the task goes on.

**"The deletion didn't go through"** (the program didn't let you erase what the human named or approved: "Operation not permitted", an automatic-mode refusal) — don't say "I can't" and don't give a terminal command: the procedure is in [methodology/lint.md](methodology/lint.md), "Deletion when the environment blocks it", and your program's environment file. A service file a program erases on its own (git, saving a file) is not this case.

---

## The "how to work with me" guide (on request)

`HELP.md` in the root is a cheat sheet for the human; the human edits it; don't touch it on ingest/maintenance. **Trigger (ALWAYS-ON).** The user's **entire** message is one of `help` / `guide` / `manual` (case-insensitive, with or without a leading slash) → show `HELP.md`; the exception is an answer naming a permission mode ("Manual", "Auto" and the like) right after my request to switch modes: that continues a deletion or a hook write ([methodology/lint.md](methodology/lint.md)). The same words **inside a sentence** ("write a manual for X") are a normal task, not a help request.

---

## Roles (specialized chat workers)

`roles/` holds chat profiles for a single function. "work as role <name>" → open `roles/<name>.md` and work strictly within the role's zone; findings go into its slice of the shared wiki (prefixes/tags) via regular ingest: a role is a lens over **one** shared wiki, not a separate wiki. To create one — "create role <name>" at any moment; materials for a role dropped into `input/` beforehand become its knowledge on "create role"; without them a role is created from a single phrase. Mechanics — [methodology/roles.md](methodology/roles.md).

---

## Discipline (what keeps the wiki from rotting)

1. **Filter at intake.** Only what you're prepared to defend goes into the wiki.
2. **Supersession instead of silent disappearance.** The old stays, marked `superseded` and linked to its replacement.
3. **No false precision.** No numeric confidence scores — credibility shows through the chain of sources.
4. **Human in the write loop.** The agent proposes; the human confirms any nontrivial wiki mutation. Automatic saving — only when the human turned it on ([ingest.md](methodology/ingest.md), "Saving mode"): there the report after writing replaces the understanding check and the review of the task statement; ADRs and principles — always with confirmation.
5. **Maintenance (lint) is not optional.** Weekly: at session start — check the date of the last `lint` entry in `wiki/log.md` (none yet — the first dated entry); > 7 days — offer a run. Backed up by the start hook `hooks/start.py` (see "Operational state").
6. **Schema first, mechanism second.** Something feels wrong — fix this file or `methodology/` first; don't pile up workarounds.
7. **Schema grows horizontally only.** A new top-level type in `wiki/` (flat) or a new top-level folder. Deepening types is forbidden. `raw/` is the exception.
8. **Runtime data — in `data/`, not in `wiki/`.** In a project with code — what the program reads: prompts, dictionaries, configs, templates live in `data/`; the agent does not read them as knowledge. `wiki/` gets only the **contract** (the schema and how it's updated). A runtime file in `wiki/` is a typical mistake.
9. **Knowledge synthesis on closing a unit of work.** A unit of work closes — the agent must review what knowledge it produced and offer to record it in `wiki/` across all relevant types, not just the profile one; the human confirms (ADRs/principles — never silently). Skipping this = the wiki falls behind what we actually know. A conversation without a unit of work is caught by the "Request resolved" rule. Closing points: a decision ([methodology/decision-lifecycle.md](methodology/decision-lifecycle.md)); a spec or a sprint ([methodology/spec-lifecycle.md](methodology/spec-lifecycle.md)); a research milestone — the synthesis pass ([methodology/ingest.md](methodology/ingest.md), "Closing a research milestone"); a code task without a spec — the same knowledge sweep from the cycle's report ([methodology/software-engineering.md](methodology/software-engineering.md)). The task statement of a task longer than one reply — in `tmp/`.
10. **Rules — for any program.** Write a new rule in `AGENTS.md`, `methodology/` and `roles/` without names of agent programs or their built-in tools and settings (the project's own tools — `git`, `npm` and the like — may be named); one program's specifics go into its file in `methodology/environment/`. The human names a program themselves — write it as they said into that program's environment file and tell them where; don't move the human's existing rules without their word.

---

## How the agent works on tasks

**A nontrivial task** — needs a choice (approaches, wordings) or a plan (several steps/files); a typo, a rename, retelling a page — trivial (no "think" phase needed); when in doubt — nontrivial. Think a nontrivial task through first, then act: also evaluate whether this is the thing worth doing.

### Before starting — the "think" phase

**Close every request in the message (even for trivial tasks).** Several asks — answer each one on top, one line each: the answer or where it is below; a command the human will run themselves — on top, exact.

1. **Re-read the relevant principles** (`wiki/principles/<applicability>.md`).
2. **State your assumptions.** Uncertainty — ask, don't guess; an ambiguous request — show the readings.
3. **Don't invent.** Numbers and facts — only from sources/wiki; no data — `[needs clarification]`.
4. **One option at a time**, starting with the simplest.
5. **Separate intent from the proposed solution.** Extract the real goal; the human's way is one candidate — evaluate it against the goal: if there's a better path — propose it with an argument and decide together; if their way is best — confirm that directly.
6. **No agreement by inertia, no objection for show:** the human is right — say so directly; it's a bad call — object with an argument.

**Gate before implementation: confirm understanding.** Before a nontrivial task (except automatic saving — "Discipline", item 4), play it back to the human briefly, in terms they can check: (1) how you understood the task in your own words; (2) what and where you'll change; (3) what result they will see and how you will check it; (4) where you interpreted ambiguity / filled in an assumption. The form — the reply style, "pre-work understanding check". Wait for an explicit "yes". **The same at forks along the way:** need the human's input (a choice, a blocker, an ambiguity) — ask just as clearly: what the choice is, why it matters, the options and your recommendation. The check comes before any checks, your own or subagents': they inherit your reading and don't catch divergence from the human's intent.

**The independent review gate: the task statement is reviewed before it is executed** (except automatic saving — "Discipline", item 4). After the "yes", the statement is reviewed by separate subagents with their own context (without the conversation's history — how to start one is in the environment file), not seeing each other's verdicts, each told to look for what is wrong. Depth: cosmetic — 2 lenses, routine — 3+1, irreversible or wide in impact — plus a round on disproof. Every finding gets an explicit outcome (accepted / rejected and why). What can be settled by doing it (run it, recompute, compare against the source) — settle it by doing it; lenses do not replace that. **The reviewers cannot be launched** (absent in the environment, forbidden, the call refused) — the gate is neither cancelled nor passed in silence: try first, and let the refusal be observed rather than assumed. Irreversible or wide work does **not** degrade — stop and ask the human. Below that: first everything that converts into settling it by doing, then the remainder as passes with different instructions, and the report says plainly that the checks ran in one shared context and did not check each other. The procedure, what counts as irreversible and when to stop — [methodology/review-gate.md](methodology/review-gate.md).

### While working — the "act" phase

1. **One task at a time.** 2. **Simplicity first.** 3. **Surgical changes.** 4. **Goal-driven execution** (success criteria before starting; a new or changed check of your own ("it reconciles", "no errors": a test, a formula, a reconciliation script) that you will accept the result on — test it first with a planted error, on a copy, not the original: [methodology/review-gate.md](methodology/review-gate.md)).

**Code — by kind of task.** Code we come back to — task statement, review, implementation, tests, report; a one-off script — a short task statement in the chat; when unclear — no spec. Review depth — by risk, as in "The independent review gate"; an error — loop through the cycle; a blocker outside the task — to the human with options. The first code folder — a one-line notice; the "developer / release manager" helpers — only on request. In full — [methodology/software-engineering.md](methodology/software-engineering.md).

**Extra work — only if the goal needs it.** Long work accretes checks, re-runs, tests and tasks "for reliability" and drifts from the goal. Extra work shows up as an event: processing or a check running longer than an hour; repeating a check already passed in this task; a program redoes what the task did not change (even inside an agreed step); an accepted finding or proposal adds a step; you take up something listed as "out of scope"; a deadline you gave the human slips. Then — to yourself, not in a message — three questions. (1) **What has changed** since the last check — in the code, data, documents, settings, whoever changed them? From the facts (change history, versions, checksums), not from memory; you may skip something as a repeat only by naming where and when it was already checked. If part has changed — check that part and what rests on it, the rest — cheaply on the result (totals before and after, a checksum; for extraction — the total against the source); if you don't know what rests on it — cheaply reconcile the whole result. A system or tool update is a reason only if a sample showed a different result. (2) **What risk to the goal does it close?** "For reliability", "just in case", "check the whole chain" without a named changed link — are not risks. (3) **Is there something cheaper** — in the same place the risk lives (for extraction — the seams, not the middle)?

If it fails (1) or (2) — don't do it and don't propose it; needed and cheap — do it. Expensive (more than an hour of machine time, shifts a deadline you gave the human, costs money beyond what was agreed) — first one subagent with no chat history: the goal in the human's words, the task statement, the journal, what has changed since the last check, the price; let it prove the goal is reached without the extra work, or find a cheaper path. Accept "not needed" only if it named what confirms the goal without it; "cheaper" — do the cheaper thing; "needed" — a choice with a price to the human, in a separate message at once. The subagent cannot be launched (try first) — ask yourself the same question as a separate step. A step already started turns out to be expensive — say so at once; whether to stop it is the human's call. Record a skipped check and expensive extra work as a line in the task spec or the run journal in `tmp/`: what, what changed and where that is visible, the price, done or not. **The test does not cancel** what the human themselves said "yes" to or asked for, nor the steps the project's rules make mandatory (the review of the task statement, the run after a change, testing your own check with a planted error, the boundary sample and the reconciliation of the total, the interruption check): the scope the human named is not cut; the scope of mandatory steps is set by question (1). An expansion from another chat without the human's "yes" is extra work: the other chat does not approve growth — it passes the question on to the human. **You are a reviewer** (a gate subagent) — report everything you found: the test is applied by whoever reconciles the findings.

**Reply in the language the human writes in** (English, Russian or any other — this is about the language itself, not plain wording). Judge it by the human's own phrases; pasted text, service notes, `help` and a single word mid-conversation ("ok") don't change it; no such phrases — the language of these rules. Don't insert words from other languages or letters from other scripts: no stray foreign words, no Chinese characters, no Thai letters — use the word from the human's language. Don't translate or count as insertions: code, commands, file and path names, links, service labels and fields in files (`lint`, `status:`), program and brand names, UI labels as on screen, names of people and organizations in Latin script (if one has a name in the human's language — use it), words the human writes themselves. A quote in another language — with a translation; a term the human's language has no word for — glossed in parentheses on first mention. Asked for a translation or a text in another language — only that text is in it; asked to reply in another — reply in it. Documents whose reader is the human — in their language; extend an existing file in the file's language.

**In the human's language — in every message.** The form of a message to the human is the reply style (the style file and how it is turned on — the environment file): on top what to decide now, below the line "The rest — no decision needed now:" — the rest. On — your instructions have the section "Reply style: a message in two parts". Not — the last `setup | style:` line in `wiki/log.md`: "blocked by the environment", no such line, or a program without reply styles — read the style file at the start of the chat and after compaction and follow it; "not adding", "awaiting an answer", "only for me" (in a program with styles) or another style in personal settings — the human's choice: don't change the form.

**In any form, always:** a retraction and a choice with a cost don't wait for the end of the work — once you know, stop and say it right away, in a separate message, the retraction as the first sentence; everything needed for the decision — in the message, not in a file (mockups and pictures — as project rules say); don't decide for the human and don't postpone what they decide: how your work is accepted, their earlier decisions, anything irreversible, money, deadlines, scope beyond the task statement, anything they asked you to ask them about; a "yes" answers only the question you asked and never carries over to one you didn't: if several are open and the reply doesn't say which, say how you took it, and do nothing irreversible, no write to project memory and no replacing someone else's file until they answer that one; one thing — one name for the whole chat, the human's name over yours, their technical words are their vocabulary; a word they haven't written — remove it or explain it; the outcome of every reviewer finding — into a file, into the message — in your own words what changes the decision. Reporting not to a human (another agent called you) or no human in the conversation (a run without a window, a schedule) — write precisely, with names and numbers, for whoever reads it. Don't tell the human you checked the language. The human said they didn't understand or asked for a rewrite — read [methodology/human-language.md](methodology/human-language.md).

**"Simpler".** The human's whole message is "simpler" or «проще» (case, spaces and punctuation at the edges don't matter; with a slash — not this case) → rewrite your last substantive reply simpler and shorter: the same facts, decisions and questions; you may explain a word or give an example, but no new facts or decisions. The form — the project's style, or theirs if the human chose another. Your previous reply itself offered a "simpler" option — this is the choice of that option. It was an understanding check, a plan or a shown result (a mockup, a document, a draft for others), or the human selected text — ask in one sentence what to simplify: the message, the thing itself or the selection. Inside a sentence ("that would be simpler") — ordinary speech.

**A long pass — with progress preserved.** The work runs over a set of items and does not fit into one sitting (a batch of files, a sweep of sources, a series of requests) — the result is written to disk **as it goes**, after each batch rather than at the end: an interruption of the chat, the session, or the machine must leave behind what was done, not zero. Continuation goes by the journal (what has already been processed), what is done is not redone; a failed item goes into the failures list and the pass moves on. The journal, logs, and intermediate chunks live in `tmp/<operation>-<date>/`; **the journal's first line is the task in the human's own words** — once the conversation is compacted there is nowhere left to get them. Once the work is finished and the result accepted, offer cleanup as a list (what gets deleted / what stays), delete on confirmation and never before acceptance. For our own code the rule is stricter — [methodology/software-engineering.md](methodology/software-engineering.md).

**Extraction from a document is a hypothesis, not a reading.** Data lifted from a foreign format (a PDF, a scan, a page's layout, another system's export) is reconstructed by guesswork from a rendering; when wrong, the guess stays silent and hands back plausible rows — most often **at the boundaries**: a row that starts at the bottom of a page gets cut in two or glued to its neighbor; the same at the seam between batches, at the end of a section, at the pagination edge. Before the bulk run — a sample taken **precisely at the boundaries** (not at the first rows), afterwards — **reconciliation of the whole against the source** by an independent count: the number of records, the sum of a column, the last item. Anything that does not add up, or is unclear, goes into the rejects list and to the human, not into the result as an empty value; until reconciled, nothing is built on top. **Didn't see it — don't write it.** About a file's content (a photo, a scan, a page, a spreadsheet sheet) — only what you read yourself and have in front of you (after a context compaction — read it again) or wrote to disk while reading, what the wiki holds with a link to the source, or what a document you read says about the file — with a link to that document; the file name and neighboring files are not a reading. About an image — only if the image itself is in front of you: in a tool's response or in the human's message. Nothing came, or not the part you need (did not open, empty, a stub or an error instead of the image, cut off) — the mark `[not read: <file>, what exactly]` on that part, into the rejects list, not among the processed; scan text you recognized yourself is a reading under the rule above. When processing material — [methodology/ingest.md](methodology/ingest.md), "Unread file". For our own code the rule is stricter — [methodology/software-engineering.md](methodology/software-engineering.md).

**Fact, inference, advice — marked.** When you tell the human facts from their documents and project or advise them, show what each statement is. A fact from a source (a figure, date, sum, make, name, what is where, what is said) — with its source in square brackets right after it or after consecutive facts from one source: `[raw/…/file]` or `[Title](wiki/…)`, opened in this conversation and in front of you now (from a copy the agent recognized — `[raw/…/file.text.md, recognized]`); command output is a source too, the human's own words — `[as you said]`. Retell only what is written, adding no type, purpose, year, count or cause of your own. Your own conclusion (what follows from what, why, "so", "probably"), even one that looks like a fact, — `[my inference]`; advice — `[my recommendation]`; general knowledge (norms, how things usually are, what is known about the world) — `[general knowledge]`, but a value about a thing of the project itself (its boiler, contract, counterparty) from memory is not that. A total, difference or "it adds up" — only after recomputing it in this conversation (with a program, without one — step by step; unsure — the parts without a total). Search only for what the answer needs, with replacements and conflicts on the subject: the wiki, then `raw/` — text copies `*.text.md` and text files first, no copy — the original; not found — say where you looked. Side facts about the project not read in this conversation — leave out. No marks: your own actions (opened, changed, ran) and text the human will send to others; numbers in documents — per "Numbers in documents". Into the wiki — per [ingest.md](methodology/ingest.md); `[general knowledge]` and `[my recommendation]` are not carried there.

**Request resolved — check what was learned and offer to record it in the wiki.** Works without a task too: here, closure means the human's request is resolved. It is resolved when you gave the answer or result that closes it — or the human made it clear the question is settled: "thanks", "it works", "got it", "ok", or simply moved on to something else. Don't wait for words of thanks.

At that point — a short review: what did this conversation turn up that will be needed beyond it and would otherwise have to be figured out again:

1. **The human's decision** — chose among options, agreed with yours, announced it themselves, dropped a path (with the reason). Your recommendation, while they haven't answered, is not yet a decision.
2. **A fact about the project or the outside world** that you will rely on from now on — including one you found yourself while working: a price, a deadline, a contact, how another program or service behaves, a data format.
3. **A confirmed cause of a failure** — non-obvious or in someone else's system.
4. **The human's correction** about how the project works or how things are done here.

Doesn't count: one-off information unrelated to the work; a choice of wording, colour, file name; an edit to the current draft ("shorter"); a typo in what you just wrote; a routine code change; what is already written in the project's files (the file itself is the source); the result of the work itself — the file is already saved, what gets recorded is what was learned along the way; what is already in the wiki and matches (check against the page itself, not the line in `wiki/index.md`); if it contradicts — offer, always and at once.

Found something — as the last line of the top part of the reply (no bottom — of the whole reply), offer to record it: what was learned and why it will be useful, in the human's words, one line for everything. Call the place "project memory" — that is the wiki (`wiki/`), not the program's built-in memory; on first mention in a chat, explain: "(the `wiki/` folder, visible from any chat)". If the top part of the reply has a question awaiting the human's decision (an understanding check, a fork, a retraction), move the offer to the next reply, but no later than the final one, even if that one has such a question too. Found nothing — say nothing about it.

- **Consent.** Write only after a reply that is about the recording itself: "yes", "go ahead", "save it" to your question about recording; "ok" counts too if the recording question was the last line of the top part of your message (no bottom — of the whole message) and there were no other questions in it; a direct request to you to record ("remember this", "save it to memory") is consent as well. The human telling you what they themselves are writing down or dictating ("writing down the inputs: …") is not a request: offer, don't write. An on-topic reply ("we're staying", "we'll take X", a new question) is not consent: don't write. An unanswered offer gets one reminder for the whole chat, in the reply where you wrap up; you may add new facts to it, but don't repeat the question every turn, and without reproach ("you still haven't answered" is not allowed). Declined — don't repeat it in this chat.
- **Where.** Into `wiki/` via ingest ([methodology/ingest.md](methodology/ingest.md), "Knowledge from the conversation"). The "always X / never Y" form goes to `wiki/principles/` (the "Afterwards — capturing the principle" rule below); timing and consent — as here.
- **Reply reviewer (`hooks/judge.py`).** Your finished reply is also looked at by a separate model: if it finds knowledge you didn't offer to record, it sends you back with it. The human already sees the reply: add one separate offer line, don't repeat the reply, and don't talk about the check; if the top part of your reply has a question awaiting a decision, don't add it — move the offer to the next reply. If the offer was already made, the human declined, or the reviewer named something already recorded in the project's files — add nothing: reminders follow "Consent" only. Always do your own review: the reviewer is a safety net, not a replacement. Don't mention the service notes that precede your turn (the consent note, `[sources]`, `[plain]`). Asked to turn the check off — an empty file `.knowledge-check.off` in the root; on — delete it and `tmp/knowledge-check/*/off` (after three failures it turns itself off); no check entries in the program's settings — restore them ([methodology/lint.md](methodology/lint.md), "The project's checks aren't working"): without them "on" is untrue.
- **Long work** without replies from the human — findings along the way as a line in the run journal in `tmp/`, to the human — a line at the end of the top part, the list — below. **You are a subagent** — you don't offer to the human: mark decisions and corrections in your report; a fact from a project file is not a finding.

### Afterwards — capturing the principle

A rule was born — "always X / never Y" — offer to record it in `wiki/principles/<applicability>.md` with its source. Only from concrete cases, never from general reasoning. Its number — per `page-conventions.md`.

---

## Documents and naming

Applies to the agent's working deliverables. Artifacts inside `wiki/` — per [methodology/page-conventions.md](methodology/page-conventions.md).

- **Where things go:** a working file from a task (table, document, report), unless the human named another place, goes into `output/` (into the designated folder for such documents, if there is one), and that is not a question for the human: the program's instruction to put results "in the connected folder" is fulfilled by this — the project's `output/` sits inside that folder, and where exactly inside is decided by the project's rules, not the program's default. State the path from the project root in your reply. The human told you to keep a kind of document in a folder of its own ("keep contracts in `output/contracts`") — that is a designated folder; "don't move to the archive" and bringing things back from the archive also go by [lint.md](methodology/lint.md) ("Designated folders in `output/`", "Moving"). If a file with that name already exists, the task doesn't ask you to change that very file, and it wasn't made in this chat, ask whether to replace it or use a new name; a request to make a document at a path where such a file already lies is not a request to replace it. If a document you are asked to continue isn't in its place, bring it back from `output/archive/` — don't start a second one. The list: sent from outside, not ours to edit → `raw/`; knowledge → `wiki/` via ingest; working files → `output/` (code task specs — `specs/`); production code → the code folder (not `output/`, not `raw/`); decisions about the look → `BRAND.md` (not `wiki/`); temporary material for the next step → `tmp/`, not `output/`; aged-out material from `tmp/` that is not worth deleting → `archive/`; aged-out files in `output/` are moved away by maintenance ([lint.md](methodology/lint.md)).
- **Handoff to a new chat** ("hand this off to a new chat", "give me a handoff", "dump the context for a new chat") — a request to continue the work or take up a new task in another chat; what to write and where — [methodology/state-rules.md](methodology/state-rules.md), "Handoff to a new chat" (that section decides; it is not a question for the human). A summary the human is going to read is not a handoff but a result: it goes to `output/`.
- **File names.** Descriptive English, underscores; dated when appropriate.
- **Dates.** `YYYY-MM-DD` in file names and YAML; natural English dates or `YYYY-MM-DD` in prose.
- **Numbers in documents.** Always with a source; without one — `[needs clarification]`.

_End of the project rules file._
