# Wiki page conventions — frontmatter, types, format

Read before creating a page, editing frontmatter, or revising the rules.

## Frontmatter

```yaml
---
type: decision | discovery | synthesis | principles | entities | architecture
status: active | superseded | draft   # + domain values as needed (open/validated/invalidated, inactive…)
updated: YYYY-MM-DD
sources:                  # mandatory
  - ../../raw/<concern>/2026-05-18-slug.md
  - https://...
supersedes: [adr-0007]    # optional
superseded_by: [adr-0014] # optional
part_of: [<overview>]     # optional: a part of a split knowledge area
parts: [<part>, <part>]   # optional: on the overview page
not_same: [<page>]        # optional: definitely different despite a similar name
tags: [topic1, topic2]
---
```

**`sources:` is mandatory.** A claim without a source is a hallucination dressed up as fact; lint rejects pages without sources.

**Link fields** (`part_of`, `parts`, `not_same`) — page names without `.md`, as a list like `supersedes`; set in pairs, on both pages.

**A citation carries a location.** A source link comes with the specific place (page / paragraph / timecode); without it, it's a paraphrase, not a citation. The location format depends on the kind of source. On a knowledge area page — for each claim on its own line, with its date; `sources:` is the summary list. This is a write-side rule: it governs new pages; no retroactive cleanup of old ones is required.

## Atomicity

One knowledge area per page (a knowledge area is what the project will be asked about: [ingest.md](ingest.md), step 3). Soft limit — 400 lines or 40 KB, hard limit — 800 lines: past it, split first. The limit is for wiki pages; `wiki/index.md` and `wiki/log.md` are not pages, it doesn't apply to them. A split needs the human's "yes": an overview page (`parts:`, links to the parts), the parts (`part_of:`), each with its own `## Current`. `principles/` are split by applicability, numbers are kept. A part of a split knowledge area is not a parallel page. Any single read stays within the context window.

## Current and types

A knowledge area page where a value has changed opens with **one** `## Current` section:

```
## Current
- <what>: <value> — from DD.MM.YYYY → [entry](#anchor)
- <what>: conflict — <A> (DD.MM.YYYY, [source](…)) / <B> (DD.MM.YYYY, [source](…))
```

The "from" date — when the value took effect; unknown — no "from …". The page's main text — below, unchanged; the previous entry stays in place with the mark `superseded DD.MM.YYYY → <new>` (the date — when the new one took effect; unknown — the date of writing); the page's `status:` does not change. The section is created at the first change of a value; never a second one. A value not yet in effect — the line "(not yet in effect, from DD.MM.YYYY)" in the entry, not in `## Current`.

By type:
- `entities/` — no `## Current` section: a changing value is a header field (fields may be added), the previous one — the line `- DD.MM.YYYY: <field> was <value> → <new>` in `## History`.
- `decisions/` are not edited in place: a new decision — a new ADR ([decision-lifecycle.md](decision-lifecycle.md)); an ADR made under the previous value is left untouched. The decision's text doesn't change; service edits — the replacement mark per [decision-lifecycle.md](decision-lifecycle.md), the rest — per [lint.md](lint.md).
- `principles/` — a replaced rule gets a new number; the old entry gets the line `superseded DD.MM.YYYY → P-YY`, the file's `status:` is not touched.
- `synthesis/` is rewritten; `architecture/` — per [software-engineering.md](software-engineering.md) (the code is the truth); measurement series — a journal page; a hypothesis status — `status:`.

The line "possibly not the same: <basis>" — right under the page heading, with the same mark on its line in `wiki/index.md` ([ingest.md](ingest.md), step 3.2).

## Cross-links

Markdown links with relative paths: `[Title](../type/slug.md)` for wiki, `[Description](../../raw/.../file.md)` for raw sources, `[Title](https://...)` for URLs. Anchor text is mandatory and human-readable.

## History is the last section

The section where new material goes by time (`## History`, the `## [YYYY-MM-DD]` entries of a journal page) is the last on the page, new entries in it at the bottom; service sections ("Links", `## Implementation`) are above it. So for new pages and for pages assembled by a merge or a split; old pages are not rebuilt — where the last section is another one, new material goes in by an edit ([ingest.md](ingest.md), "Write without retyping").

## Journal pages

A page that accumulates observations: each entry starts with `## [YYYY-MM-DD] Title` — freshness is visible at a glance; new entries go at the bottom.

## File-name prefixes

Inside a flat type folder, pages are grouped by **name prefix** — the leading token of the file name (`<prefix>-<slug>.md`). The prefix replaces subfolders (depth = 1) and serves as a filter key: visible in `index.md` links and via `ls <type>/<prefix>-*`. That is how a role/query finds its slice without reading the whole wiki.

## ADR and principle numbers

A number is the next after the largest, with the same digit count as its neighbours. For ADRs it runs across the whole wiki. For principles — within a series: the series is the letter part of the ID (`P-D52` — series `D`); for IDs with no letters (`P-01`) — as the project has it: across the wiki, or from the start in each file. Look for the largest not only in the branch that is open:

- among the files of the working folder, including those not committed yet;
- under git — in all branches, local and remote. From the project root: `GIT_TERMINAL_PROMPT=0 git fetch --all` (it failed — count by what there is and tell the human), then for each branch from `git for-each-ref --format='%(refname)' refs/heads refs/remotes` — `git -c core.quotePath=false ls-tree --name-only <branch> wiki/decisions/` (ADRs) and `git grep -h -E '^#+ P-' <branch> -- wiki/principles` (principles). There are more branches on the server than you can see (`git ls-remote --heads origin`) — say so: the survey is incomplete.

Before merging your branch into the shared one — check once more: the number has been taken meanwhile — renumber before the merge, not after. Repeats that happen anyway are found by maintenance ([lint.md](lint.md), "Numbers issued twice").

## Page types — format

### decisions/ — ADR (universal)

```
# ADR-0012 — <the decision in one phrase>

Status: active
Date: 2026-05-18
Context: <the problem and constraints>
Decision: <what was decided>
Consequences: <what gets easier, what gets harder>
Alternatives considered: <briefly, with the reason for rejection>
Sources: <citations/links>
```
Decisions are marked `superseded`, never deleted. Number — the "ADR and principle numbers" section above. The flow leading up to an ADR — [decision-lifecycle.md](decision-lifecycle.md); from a spec — [spec-lifecycle.md](spec-lifecycle.md).

### synthesis/ — written-back answers

Comparisons, retrospectives, cross-cutting analyses, briefings. Required: an introduction (what the question was) and links to the sources/pages it is built on. Synthesis gets rewritten (edit the existing page rather than spawning a new one; the meaning gets rewritten, not the whole page — one edit per changed section).

### principles/ — rules extracted from work

A rule "always X / never Y" from an incident → a page per applicability (`process.md`, `domain.md`, …). Entry format: `## P-XX — name` (the number — the "ADR and principle numbers" section above), **Rule / Why / When to apply / Precedent / Source**. Without a source a principle is not recorded. Read before a nontrivial task (the "think" phase).

### discovery/ — knowledge about the outside world

A segment, a competitor, a fact, a regulation, an insight. Grouped by prefixes, e.g. `market-` `competitor-` `norm-` `price-`. Hypotheses carry a status: `open`/`validated`/`invalidated`.

### entities/ — counterparties and people

A card of a counterparty or a person — one per them. Grouped by prefixes: `supplier-` `client-` `contractor-` `staff-` `landlord-` `partner-`.

```
# <Counterparty name>

Status: <active | chosen | rejected | archived>
Who: <role in the project>
Contacts: <phone/email/channel>
Terms: <rate, commission, term, etc. — with a source>
Identity key: <a number they have only one of: tax ID, customer number; none — empty>

## Links
<links to ADRs, deals, other cards>

## History
<the timeline of dealings, new at the bottom; a previous field value — `- DD.MM.YYYY: <field> was <value> → <new>`>
```

### architecture/ — how our own code is built

Modules, services, screens, contracts (APIs, data formats, import/export), invariants, multi-step product scenarios, and the **runtime-data contract** (`data/`: the schema + how it's updated — not the data itself). One page — one module, contract, or scenario; grouped by name prefixes.

The frontmatter additionally carries an `implementation:` field listing the paths to the code that implements the page (no code yet — `implementation: []`). A mandatory section:

```markdown
## Implementation

- `<code-folder>/<path>` — what is implemented here
```

The field is a path check (lint catches a missing field and broken paths), not a detector of semantic divergence: when the code changes, the execution cycle updates the page ([software-engineering.md](software-engineering.md)). The truth about behavior is the code — the "code in the code folder beats the wiki" rule in `AGENTS.md`.
