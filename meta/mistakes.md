# Mistakes log

Append-only, newest at bottom. One entry per mistake.

Format:

    ## YYYY-MM-DD · tag: <tag>
    Did: what the assistant did
    Should have: what was right
    Caught by: user | self | test
    Root cause: why (skipped check, wrong assumption, ...)
    Status: open | promoted → R<n> | one-off

Tags (add a new one only if none fit):
sycophancy · overconfidence · ignored-constraint · misread-intent · stale-knowledge · hallucinated-fact · skipped-verification · over-engineering · under-asking · over-asking · verbose · ignored-prior-art

---

## 2026-12-06 · tag: ignored-prior-art
Did: designed the wiki layout from scratch.
Should have: checked for an established pattern first (Karpathy's LLM Wiki) and adopted it.
Caught by: user
Root cause: jumped to designing without asking "does this already exist?"
Status: open

## 2026-12-06 · tag: misread-intent
Did: told the AI not to duplicate meta/ into auto-memory, and never said auto-memory saves must be copied into meta/.
Should have: made meta/ capture everything the AI remembers, auto-memory included (user asked for one place that "writes down all memory").
Caught by: user
Root cause: treated auto-memory as a separate system to avoid, instead of a feed into meta/.
Status: open
