# STATUS.md — <PROJECT NAME> Continuity Log

## How this file is used — read this first

This file is the **single source of truth for project continuity**
across sessions, tools, and resets (Claude.ai, Claude Code, or a fresh
person picking this up cold). If you're starting a new session, **read
the Active Threads table below before doing anything else** — do not
assume you know current state from memory, training data, or a prior
conversation's summary.

**When this file gets updated — not optional, not "when convenient":**
- As part of finishing any real unit of work (a fix, a migration, a
  decision) — updating Active Threads and appending a session-log entry
  is part of what "done" means for that task, not a separate step to
  remember afterward.
- On demand, via the `/update` skill, or by typing `/update` in a chat
  session in this project.

---

## Active Threads

| Item | Status | Notes |
|---|---|---|
| <example: initial setup> | <Done / In progress / Blocked / Not started> | <verification note — how do we know this status is accurate, not assumed?> |

*(Delete the example row and populate for real once the project starts.
Keep this table short — one row per genuinely active or recently-closed
thread, not a full task list. If a status can't be verified, say so
explicitly rather than guessing — e.g. "believed done, not re-checked
since <date>.")*

---

## Known Issues / Lessons Learned

*(Append here whenever a drift incident, repeated mistake, or
non-obvious gotcha is discovered. For issues specifically about a
stated fact going stale, mirror `CLAUDE.md`'s Documentation Drift Log
format so the two stay consistent; use free-form entries for anything
else — tooling quirks, environment surprises, third-party constraints,
etc.)*

---

## Session Log

*(Append a dated entry each time `/update` runs or a session finishes
real work. Keep entries factual and specific — what changed, what's
still open — not a narrative of the conversation.)*

**Template:**
> ## Updates — <date>
> ### <short heading>
> - <what was done/decided, specifically>
> - <what's still open going into the next session>
