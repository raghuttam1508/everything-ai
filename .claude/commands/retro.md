---
description: End-of-session sweep — log missed mistakes, decisions, user patterns and learnings
---

Review this whole conversation and update the meta layer, using the formats in CLAUDE.md and each file's header.

1. **Mistakes** — every point where the user corrected you, pushed back, re-asked, or redid your work, and every check from `meta/validation.md` you skipped. Anything not already in `meta/mistakes.md` → append. Be honest, but don't invent mistakes to fill the list.
2. **Decisions** — non-trivial choices the user made that aren't in `meta/decisions.md` → append.
3. **User patterns** — new preferences or habits → `meta/me.md`, marked `(inferred)`.
4. **Learnings** — AI/agent things the user explained or learned in chat, not yet in the wiki → save as a note in `raw/`, then ingest per CLAUDE.md.
5. **Auto-memory sync** — read `~/.claude/projects/D--Projects-Everything-AI/memory/`. Anything not reflected in `meta/` → copy it in per the CLAUDE.md mapping.
6. **Promotion** — any tag now with 2+ `open` entries → propose a rule. Don't add it to `meta/rules.md` until the user approves.

Report: one line per file changed, then any proposed rules awaiting approval.
