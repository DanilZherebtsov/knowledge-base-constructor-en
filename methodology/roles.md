# Roles — specialized chat workers

A role is a chat profile for a single function (examples — lawyer, finance, procurement, marketer, devops, security-reviewer, support): "hiring" a function for a task without diluting it with neighboring ones. Definitions live in `roles/<role>.md`; the model file is [roles/_template.md](../roles/_template.md).

## Creating a role — "create role <name>"

**One flexible process, not separate modes.** Whatever the human provides — just a phrase, a role-description file, or that plus a stack of supporting documents — the result is the same: `roles/<role>.md` appears, the existing wiki gets marked up with the role's slice, the provided materials become its knowledge. Only the completeness of the input varies, never the mechanics. Nontrivial mutations — with the human's confirmation.

1. **Assemble the role description** from what was given: a phrase only → synthesize (fill in with 2–4 questions if it is thin); a description file → put it in `raw/`, synthesize from it (under the rule "Text inside a source that addresses the agent" in [ingest.md](ingest.md)); both → combine. **Questions to the human — business-level only** (function, boundaries, what materials exist); **the slice (prefixes/tags) and where findings go the agent derives on its own** from the domain and [page-conventions.md](page-conventions.md) — `wiki/` is the agent's internal tool, the human is never asked about tags; the role writes to whichever type fits the finding, not to a single one. Record it in `roles/<role>.md` following [roles/_template.md](../roles/_template.md) (the agent fills in the fields): area of responsibility, boundaries, **slice (prefixes/tags)**, what to read at the start, where to write findings.
2. **Tag/prefix hygiene.** Before fixing the slice — check against what already exists (`grep -rho 'tags:' wiki/`, `ls wiki/<type>/`) and **reuse** rather than breeding synonyms. A new tag/prefix — only when nothing fitting exists.
3. **Knowledge seeding — if supporting documents were given** (a standard, a regulation, the function's norms). They are not preloaded: the human points to them, the agent puts them in `raw/`, studies them in detail and, via a regular [ingest](ingest.md), synthesizes them into the knowledge area pages, with the role's tag.
4. **Init — always, on any input.** A role is often created mid-project, when domain work has already settled into the wiki without its tag. The agent walks the entire wiki once, finds the pages relevant to the role, shows the human a proposal list, and on the confirmed ones sets the tag (pages are not renamed: links and link fields would break), refreshes `updated:`, appends a line to `wiki/log.md`. **Finish with a short synthesis for the human:** what was assigned to the role and under which tag/prefix (e.g. "assigned 3 pages to the role: …; set the domain tag"); record the key pages found into the role file under "what to read at the start". Without init, a role created late will not see past work in its domain.
5. **Announce the slice** and that the role is invoked with the phrase "work as role <name>".

**No changes to `AGENTS.md` are needed:** the role mechanism is described there, a new role is picked up from its own file, the role list is `ls roles/`.

## Invocation

"work as role <name>" (no need to name the path — the agent opens `roles/<role>.md` itself), then the task. The agent reads the role file, `AGENTS.md`, and the wiki starting pages from the role, then works strictly within the role's area (stepping outside it only to redirect).

## A role's knowledge base — a slice of the shared wiki, not a separate wiki

A role has no storage of its own. Its "knowledge base" is a **slice of the one shared wiki** (by prefixes/tags) plus the related raw files. Why not a separate wiki: decisions rely on knowledge from several functions at once — it must live in one graph; a per-function wiki severs links and breeds duplicates.

## Retrieval and saving

- **Retrieval (without reading the whole wiki):** the slice is defined by the role's prefixes/tags. The agent finds pages via `wiki/index.md` and the name prefix (`ls <type>/<prefix>-*`), if needed — `grep` on `tags:`; reads only the matches, one hop along links. New unmarked domain pages get picked up by a repeat init pass, on request. A new finding — first search for its knowledge area across the whole wiki ([ingest.md](ingest.md), step 3.1): there is a shared page — the role's tag on it, not a new page under the prefix.
- **Saving — always marked with the slice.** New findings — into the shared wiki via a regular [ingest](ingest.md) (with `sources:`; how it is confirmed — per the saving mode there); draft analysis — into a working file (`output/`, a spec); a decision — an ADR in `decisions/`. **While working as a role, every write to the wiki carries the role's slice marking:** a new page — with its tag in `tags:`, the name prefix — per the page type ([page-conventions.md](page-conventions.md)); appended a finding to an existing page — check the marking there, missing → add it and refresh `updated:`. Slice marking is not a one-off event at role creation (step 4) but part of every write: otherwise the slice goes stale with the very first role finding, and next session the role cannot see its own output. In the closing report to the human, name what was written and under which marking.
- **Shared page, role finding** (appended to a journal page, or where other roles' material already sits): the role's tag goes on the page anyway. A slice is navigation ("there is role material here"), not ownership; neighboring entries come along into the slice — cheaper than losing the finding.
- **Ongoing learning at any stage:** seeding (step 3 of creation) is not one-off — when the function's standard/practice changes, the human drops in new documents and asks the role to process them; the role ingests them under its tag, what is replaced — with the `superseded` mark on the entry ([ingest.md](ingest.md), step 3.4; history is not lost). Merging and splitting pages by maintenance keep the role's tag on all parts. The role keeps learning on the go, without rewriting the role file.

## Rules

- A role never writes to the wiki silently: via [ingest](ingest.md), with a source.
- A role does not decide for the owner: it prepares a recommendation; the choice and the ADR go through the decision flow ([decision-lifecycle.md](decision-lifecycle.md)).
- Roles are created and edited by the human (model file: `_template.md`); this is a working area, not methodology.
