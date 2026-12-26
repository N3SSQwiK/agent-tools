# Continuity Skill — Redesign Proposal

**Status:** Proposed
**Target:** superpowers plugin (new skill)
**Replaces:** `~/.claude/commands/continuity.md` (global slash command)
**Date:** 2026-03-29

## Problem

The current `/continuity` command works but has friction and waste:

1. **Unnecessary confirmation** — When invoked explicitly, it reads the file, shows it, then asks "Update continuity?" Every time the answer is yes. Wasted turn.
2. **Rigid ~500 token budget** — Some handoffs need interview context, architecture decisions, or nuanced state. Others need two sentences. A fixed budget forces awkward compression or padding.
3. **Completed section is noise** — `git log --oneline -10` tells the next session what was done better than a curated list. The value is in what ISN'T derivable from git.
4. **Context and Suggested Prompt overlap** — The same information often appears in both. They should be unified.
5. **No automatic triggering** — User has to remember to invoke it. Should trigger after milestones (PR merge, deploy, archive) or on session end.
6. **Seven sections is too many** — Summary, Completed, In Progress, Blocked, Key Files, Context, Suggested Prompt, Source. Most are either derivable from project state or redundant with each other.
7. **Legacy migration ceremony** — First-run legacy check logic is 40+ lines of instruction for a one-time migration that most users will never hit.

## Design

### New Format

```markdown
# Continuity

## Where things stand
[1-2 sentences on current project state — what it is and where it's at]

## What's not in git
[Decisions made, interview context captured, user preferences discovered,
domain knowledge shared — things the next session can't derive from code,
git history, or filesystem. This is the section that earns its keep.]

## Next step
> [Actionable, copy-pasteable prompt for the next session. This is the
> primary handoff mechanism. As long as necessary, as short as possible.]

---
*Claude Code | YYYY-MM-DD HH:MM UTC*
```

Three sections instead of seven. Everything derivable from git/filesystem is dropped. The "Next step" prompt is the hero — it's what the next session copy-pastes to resume.

### Behavior

1. Read `.ai/CONTINUITY.md` if it exists
2. Check current project state (git status, recent commits, branch)
3. Write updated continuity — no confirmation prompt
4. Show a brief diff summary of what changed

No legacy migration logic. If old files exist at `.claude/CONTINUITY.md` etc., the session-start behavior in global CLAUDE.md already handles reading them. The skill just writes to `.ai/CONTINUITY.md`.

### Triggering

**Explicit:** `/continuity` — user invokes directly

**Automatic (via skill description):** The description should match phrases like:
- "save context", "update continuity", "save session state"
- "wrap up", "end of session", "stopping for now"
- "save progress", "bookmark this"

**Milestone suggestion (via global CLAUDE.md):** After PR merge, deploy, or archive, Claude should suggest updating continuity. Not forced — just a nudge.

### Update Rules

When updating an existing file:

1. **"Where things stand"** — Reflect current reality. If the PR was merged, don't say it's open.
2. **"What's not in git"** — Prune stale items. Add new non-obvious context. This section should only contain things that would be lost if the conversation disappeared.
3. **"Next step"** — Must be actionable RIGHT NOW. Test: "If I started a fresh session and copy-pasted this prompt, would it make sense and lead to productive work?"

### What NOT to Write

- Completed work items (use `git log`)
- File paths that can be found by searching (use `grep`/`glob`)
- Architecture that's documented in CLAUDE.md or specs
- Blocked items with no actionable next step
- Empty sections ("None")

## Migration

1. Create skill at `skills/continuity/SKILL.md` in superpowers plugin
2. Update global CLAUDE.md to reference the skill instead of the command
3. Delete `~/.claude/commands/continuity.md`
4. Existing `.ai/CONTINUITY.md` files work as-is — the new format is backwards compatible (old files are still readable, new writes use the new format)

## Implementation Notes

- The skill should be `user_invocable: true` so it registers as `/continuity`
- Description should cover both explicit invocation and natural language triggers
- The skill reads project state (git, filesystem) to validate before writing — don't parrot stale info from the previous version
- No token budget in the skill instructions — trust the LLM to be concise. The format itself constrains length.
- The `date -u` command gets the UTC timestamp for the footer

## Open Questions

- Should the skill auto-run on `/compact` events? (Context is about to be lost — good time to save state)
- Should there be a `--dry-run` flag that shows what would be written without writing?
- Should the "What's not in git" section have sub-categories (decisions, domain knowledge, preferences) or stay freeform?
