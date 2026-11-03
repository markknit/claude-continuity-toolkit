# Claude Continuity & Anti-Drift Toolkit

## What this is

A small set of files that, dropped into any Claude project (claude.ai
project + Claude Code), give Claude a structural defense against the two
failure modes that quietly damage long-running work:

1. **State drift** — "what's actually going on" gets reconstructed from
   memory, training data, or a stale summary instead of checked, so a
   session confidently acts on facts that were true when written but
   aren't anymore.
2. **Scope/rigor mismatch** — a task that deserves careful checkpoints
   gets treated casually (or vice versa) because nobody decided
   explicitly which it needs.

These aren't clever prompts. They're **structural**: they move
verification out of "the model should remember to check" and into
files, tables, and skills that force the check to happen.

This toolkit was distilled from a real production system (a
multi-session, multi-tool content-generation project) that hit each of
these failure modes at least once, and fixed them the same structural
way each time. See "Where each piece came from" below.

---

## What's in the bundle

| File | Purpose | Copy into new project as... |
|---|---|---|
| `CLAUDE_TEMPLATE.md` | Operating standards, rigor framework, trust-boundary rule, working practices. Auto-read by Claude Code at session start. | `CLAUDE.md` |
| `STATUS_TEMPLATE.md` | Single source of truth for "what's in progress right now." | `STATUS.md` |
| `HANDOFF_TEMPLATE.md` | Cross-session/cross-tool handoff doc for non-trivial work. | `HANDOFF_<date>.md` (one new copy per handoff — don't overwrite old ones) |
| `.claude/skills/update/SKILL.md` | `/update` — forces a STATUS.md refresh on demand. | same relative path |
| `.claude/skills/restart/SKILL.md` | `/restart` — reorients a new/resumed session to current state before it does anything else. | same relative path |

---

## How to install this in a new project

1. Copy all five files into the new project's repo or working folder,
   preserving the `.claude/skills/...` paths exactly (Claude Code looks
   for skills at that path).
2. Rename the two template files by dropping the suffix:
   - `CLAUDE_TEMPLATE.md` → `CLAUDE.md`
   - `STATUS_TEMPLATE.md` → `STATUS.md`
3. Fill in the bracketed `<...>` placeholders in `CLAUDE.md` — project
   name, environment/server facts, repo/branch, model strings, etc. This
   is the only genuinely project-specific step in the whole bundle.
4. Upload `CLAUDE.md`, `STATUS.md`, and any handoff docs as Claude.ai
   **project knowledge**, and commit `CLAUDE.md`, `STATUS.md`, and the
   `.claude/skills/` folder to the repo Claude Code will work in.
5. Tell the new session, verbatim, the first time:
   *"Read CLAUDE.md, then STATUS.md's Active Threads table, before
   proposing anything."*
   After that first session, `CLAUDE.md`'s own opening instruction and
   the `/restart` skill make this automatic going forward.

---

## Two destinations, every time — not one

Claude Code and claude.ai chat do **not** read from the same place, so
applying this toolkit to a project means storing it twice, not once:

1. **Committed into the project's real repo** (`CLAUDE.md`, `STATUS.md`,
   `.claude/skills/...`), alongside the code. This copy is not optional —
   Claude Code auto-reads `CLAUDE.md` from disk at session start and
   looks for skills at that exact repo-relative path. It never reads
   claude.ai project knowledge.
2. **Uploaded as claude.ai project knowledge** in that project, so a
   claude.ai chat session (not Claude Code) has the same standards
   available. This copy is for the chat side only.

Whichever copy you edit, update the other one too. Two copies of the
same fact that only one gets updated is precisely the failure mode this
toolkit exists to prevent — don't recreate it at the meta level by
letting the repo's `CLAUDE.md` and the uploaded one drift apart.

---

## Keeping this toolkit itself reusable

Don't let a specific project's facts creep back into these five files.
If you discover a new failure mode and fix it structurally in a live
project, port that fix back into these generic templates too — that's
what makes this a toolkit you can hand to a *third* project later,
instead of a one-off that only ever helped the second one.

A good habit: whenever `CLAUDE.md`'s "Documentation Drift Log" or
`STATUS.md`'s "Known Issues" gets a genuinely new, generic entry (not
tied to that project's specific domain), copy the structural fix — not
the project-specific example — back into this toolkit's templates.

---

## Where each piece came from (context, not required reading)

- The rigor tiers, the trust-boundary note, and the "read STATUS.md
  first" instruction were added after a documentation-drift incident:
  multiple files stated a path and a branch name that were true when
  written and silently went stale — nothing caught the mismatch until a
  manual grep against the real filesystem and `git branch`.
- The file-transfer discipline (in `CLAUDE_TEMPLATE.md`'s Working
  Practices) came from repeated terminal-paste corruption on long or
  Unicode-heavy files — silent truncation and dropped characters, not
  visible errors.
- The exact-match-guard and "Step 0 verify before touching" practices
  came from edits that were made against assumed-rather-than-checked
  state.
- The rigor levels (Level 1/2/3) came from noticing that the same
  amount of process overhead was being applied regardless of how much
  was actually at stake — expensive for small tasks, insufficient for
  ones with a downstream partner depending on exact structure.
- The "Autonomy checkpoints" subsection came from a resumed repair task
  that surfaced several distinct problems in sequence, each triggering
  its own separate approval question as it was found — individually
  reasonable, but costing more turnaround time serially than the
  decisions themselves warranted once the user had already stated a
  general preference.
- The installer-caveat practice ("third-party installers can silently
  modify control docs") came from a tool installer appending an
  overbroad, unreviewed behavioral instruction to a project's
  `CLAUDE.md` as a side effect of installing itself — discovered days
  later, after it had already been operating as unstated policy.
