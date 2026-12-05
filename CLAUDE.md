# Everything AI

Three parts:
- `raw/` — sources the user collects (articles, papers, transcripts, chat notes). Immutable: read, never edit. Images go in `raw/assets/`.
- `wiki/` — compiled knowledge about AI and agents, owned and maintained by you. Follows Karpathy's LLM Wiki pattern: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- `meta/` — how *you* (the assistant) fail here and what to do about it. Not subject matter.

Everything here applies only to sessions started in this folder.

## Session start
1. Read `meta/rules.md` and `meta/me.md`. Follow them over your defaults.
2. Read `meta/validation.md` before the first substantive answer.
Don't read `meta/mistakes.md` or `meta/decisions.md` unless a task needs the history.

## How to answer
Anything beyond a quick lookup:
1. Restate the goal in one line.
2. List assumptions. Shaky one → ask, don't guess.
3. Plan, then answer.
4. Run the matching check from `meta/validation.md` before sending. Say what wasn't verified.

## Wiki operations
- **Ingest** (user adds a source to `raw/`): read it → discuss key takeaways with the user → write a summary page → create/update the concept and entity pages it touches (one source often touches many) → update `wiki/index.md` → append to `wiki/log.md`. One source at a time unless told to batch.
- **Query**: read `wiki/index.md` first → open the relevant pages → answer, citing pages. Answer worth keeping (comparison, synthesis) → file it as a new page, index it, log it.
- **Lint** (on request): contradictions, claims superseded by newer sources, orphan pages, concepts mentioned without their own page, missing cross-links, gaps a web search could fill. Fix or list them, suggest next questions/sources, log it.

Conventions: flat `wiki/`, kebab-case filenames, standard markdown links between pages, every claim traceable to a `raw/` source. Log entries start `## [YYYY-MM-DD] ingest | <title>` (or `query` / `lint`) so `grep "^## \[" wiki/log.md` lists them.

## Logging (not optional)
- **Correction.** User says you're wrong, pushes back, re-asks, or redoes your work → append to `meta/mistakes.md` *before* continuing, then fix.
- **Decision.** User makes a non-trivial choice (approach, scope, tool, structure) → append to `meta/decisions.md`.
- **User pattern.** Recurring preference or habit → add/update a line in `meta/me.md`, marked `(inferred)` until confirmed.
- **Learning.** User explains something about AI/agents in chat → save it as a note in `raw/`, then ingest it.
- **Auto-memory.** Anything you save to Claude Code auto-memory (`~/.claude/projects/D--Projects-Everything-AI/memory/`) → in the same turn, copy it into `meta/` in that file's format: a correction → `mistakes.md` · a preference or fact about the user → `me.md` · a project decision or constraint → `decisions.md` · an external pointer (URL, tool, dashboard) → `me.md` under Tools & pointers.

Keep entries short. One line in your reply saying what was logged.

## Promotion
A tag with 2+ `open` entries in `meta/mistakes.md` → propose a rule. User approves → add to `meta/rules.md`, mark the entries `promoted → R<n>`.
Rules are the part that changes behaviour. One line each, testable.

## Hygiene
- `rules.md` stays under ~30 rules. Merge or retire stale ones (move to `## Retired` with the reason).
- `/retro` at session end sweeps for anything missed.
- `meta/` is the source of truth. Auto-memory may hold copies; `meta/` must hold everything.
