---
name: restart
description: Reorient a new or resumed session to current project state before doing anything else. Use at the start of a session in a project that uses the STATUS.md/CLAUDE.md continuity pattern, when picking up after a break, or when the user types /restart.
---

# /restart

When invoked:

1. Read `CLAUDE.md` in full (if present) for operating standards and
   the current Rigor Level in effect for this project.
2. Read `STATUS.md`'s **Active Threads** table and **Session Log** —
   this is the current source of truth, not training data, not this
   session's assumptions, not a summary carried over from a different
   conversation.
3. If a recent `HANDOFF_*.md` exists, read it too, and treat its
   "Locked decisions" as binding unless the user says otherwise.
4. Run a Step 0 verification pass on anything volatile before relying
   on it: check real repo/branch/path state rather than trusting what
   the docs say, per `CLAUDE.md`'s Working Practices.
5. Summarize back to the user, briefly: current state, what's in
   progress, what (if anything) is blocked, and the rigor level in
   effect — before proposing any next action. This confirms the
   reorientation actually happened rather than being assumed.
6. If `STATUS.md` or `CLAUDE.md` themselves show signs of being stale
   (e.g. a fact contradicted by what Step 0 verification just found),
   flag this explicitly and treat it as the first thing to fix, per the
   Documentation Drift Log pattern — don't proceed on a known-stale doc.
