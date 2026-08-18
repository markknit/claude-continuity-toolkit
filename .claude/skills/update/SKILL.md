---
name: update
description: Force a STATUS.md continuity update right now — updates the Active Threads table and appends a dated session-log entry summarizing this session's work. Use whenever the user types /update, at the end of a work session, before a risky operation, or before switching tools or accounts.
---

# /update

When invoked:

1. Read the current `STATUS.md` in full — don't assume its content from
   earlier in this session; it may have changed since then.
2. Identify what changed this session: files touched, decisions made,
   tasks completed, tasks newly blocked or discovered.
3. Update the **Active Threads** table:
   - Mark completed items as Done, with a verification note (how do we
     know — not just "should be done").
   - Add any newly-active threads.
   - Update status/notes on anything that changed state.
4. Append a new dated entry to the **Session Log**, following the
   existing format in the file. Be factual and specific — what changed,
   what's still open. Do not narrate the conversation; summarize
   outcomes.
5. If a genuinely new drift incident or gotcha was discovered this
   session, add it to **Known Issues / Lessons Learned** (or
   `CLAUDE.md`'s Documentation Drift Log if it's specifically about a
   stale fact) — including the structural fix, not just what was wrong.
6. Do not silently skip this because "nothing much happened." If truly
   nothing changed, say so in the session-log entry rather than
   omitting it, so a future reader knows the update ran and found no
   changes, rather than not knowing whether it ran at all.
7. If write access to the repo is available, commit the updated
   `STATUS.md` (and `CLAUDE.md` if touched) as part of running this
   skill — don't leave it staged. If working without repo write access,
   present the updated content for the user to paste in themselves.
