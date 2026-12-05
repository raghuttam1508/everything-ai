# Decisions

Append-only, newest at bottom.

Format:

    ## YYYY-MM-DD · <decision>
    Why:
    Rejected:
    Revisit if:

---

## 2026-12-06 · Framework scoped to this folder only
Why: user's choice.
Rejected: pointer block in `~/.claude/CLAUDE.md` (would apply to every project).
Revisit if: rules here prove useful in other projects.

## 2026-12-06 · Logging triggered by user corrections, plus /retro sweep
Why: assistant can't reliably detect its own errors; corrections are the real signal.
Rejected: assistant self-logging everything (noisy, still misses real errors).

## 2026-12-06 · Mistakes become rules only after repeating
Why: rules load every session, so they must earn their place; one-offs add noise.
Rejected: every mistake → rule.

## 2026-12-06 · Wiki follows Karpathy's LLM Wiki pattern
Why: user's call: it's an established pattern, so there's no need to reinvent one.
Rejected: custom wiki layout.
Gaps the gist leaves open, filled here: `index.md` and `log.md` live in `wiki/`; flat folder; kebab-case filenames; standard markdown links.
Revisit if: the wiki outgrows a flat folder plus index (then add search, e.g. qmd).

## 2026-12-06 · Everything saved to auto-memory is also copied into meta/
Why: user wants meta/ to hold all memory in one place.
How: CLAUDE.md rule (copy in the same turn, sorted into the right file) plus a /retro sync step as a backstop.
Not done: a hook that copies automatically. A plain copy can't sort entries into the right file.
Revisit if: copies get missed in practice → add a PostToolUse hook on writes to the memory folder.

## 2026-12-06 · Framework published as a public GitHub repo
Why: user's call.
Note: everything committed is public, including `meta/me.md` and `meta/mistakes.md`. Keep private notes out of this folder or add them to `.gitignore`.
