---
name: continuity
description: Check and update project continuity state in .ai/CONTINUITY.md
---

# Continuity Command

## Purpose

`.ai/CONTINUITY.md` is a **session-to-session handoff**, written so the next session (yours or a fresh one) can resume with full context cold. It **complements `git log`** — it does not rehash it.

Git captures: what changed, when, by whom, in what order.
CONTINUITY captures: **why** it changed that way, **what's in flight** with no commit yet, **what was almost done differently**, and **what you were about to do next**.

## Non-Goals

Do not write these — they duplicate what the repo already tells you:

- **A commit log.** `git log <branch> --oneline` has it. Any paragraph that reads like a commit message is rehash.
- **A file inventory or migration list.** `ls` / `ls supabase/migrations/` has it.
- **A phase-by-phase narrative.** The implementation plan + git log have it.
- **A checkpoint-review archive.** Checkpoint docs have it.
- **A duplicate of CLAUDE.md's Known Gotchas.** Stable gotchas migrate there and leave CONTINUITY.

Before writing a paragraph, ask: *is this derivable from `git log` + `ls` + the plan doc?* If yes, replace with a pointer or delete.

## Behavior

1. Check for `.ai/.legacy-checked` flag file
   - If exists, skip legacy scan and proceed to step 4
   - If not exists, proceed to step 2

2. Scan ALL legacy paths: `.claude/CONTINUITY.md`, `.gemini/CONTINUITY.md`, `.codex/CONTINUITY.md`

3. Handle legacy files based on whether `.ai/CONTINUITY.md` exists:
   - See "Legacy Check Logic" section below

4. If `.ai/CONTINUITY.md` exists, display contents

5. Ask user: "Update continuity?"

6. If yes, write new summary using the format below

## Legacy Check Logic

### Case A: `.ai/CONTINUITY.md` EXISTS + legacy files found
Display warning:
```
⚠️ Found legacy continuity files:
- .claude/CONTINUITY.md (Source line from file)
- .gemini/CONTINUITY.md (Source line from file)
[list all that exist]

These may be stale. Consider deleting them after verifying
.ai/CONTINUITY.md has the latest context.
```
After user acknowledges, create `.ai/.legacy-checked` with current UTC timestamp.

### Case B: `.ai/CONTINUITY.md` DOES NOT EXIST + ONE legacy file found
```
Found legacy continuity file at [path].
Migrate to unified location (.ai/CONTINUITY.md)?
```
If yes, migrate content (convert to new format if possible), then create `.ai/.legacy-checked`.

### Case C: `.ai/CONTINUITY.md` DOES NOT EXIST + MULTIPLE legacy files found
```
Found multiple legacy continuity files:
- .claude/CONTINUITY.md (Source line from file)
- .gemini/CONTINUITY.md (Source line from file)
[list all that exist with their Source timestamps]

Which would you like to migrate to .ai/CONTINUITY.md?
```
Let user choose, migrate selected file, then create `.ai/.legacy-checked`.

### Case D: No legacy files found
Proceed normally. Create `.ai/.legacy-checked` when first writing `.ai/CONTINUITY.md`.

## Format

No length cap. Write what the next session genuinely needs to resume; cut what git and the plan already capture.

```markdown
# Continuity

## Orientation
[Where this sits in the broader arc — capability, phase, spec, branch. One short paragraph, enough for a cold reader to know what world they're in.]

## Why we're here, not somewhere else
[The decisions and constraints that shaped the current state and that are NOT visible in the code or commit messages. Include alternatives considered and ruled out, and the reason they were ruled out. This is the section git cannot write for you — spend your words here.]

## Open threads
[Things in flight with no commit yet: debugging mid-stream, a pivot being weighed, an approach being validated. For each thread: what it is, what you were about to do next, what would close it. If there are no open threads (between phases, clean tree), say so plainly.]

## Pitfalls for the next session
[Gotchas specific to the in-flight work that aren't yet stable enough for CLAUDE.md Known Gotchas. When a pitfall stabilizes, migrate it there and remove it here.]

## Suggested Prompt
> [Copy-pasteable prompt that resumes work cold. Name the specific next action and the context needed to reason about it. Length as needed — this is the load-bearing handoff; err toward "enough" rather than "short".]

## Source
[Tool Name] | [YYYY-MM-DD HH:MM UTC] | [git HEAD short sha]
```

## Update Discipline

When updating an existing file:

1. **Diff against the last Source sha first.** Run `git log <last-sha>..HEAD --oneline` (and a full `git log <last-sha>..HEAD` if you need reasoning). Anything that's now in commits should leave the file — commits are the canonical record.

2. **Move stabilized context out.**
   - Pitfalls that survived a checkpoint review → CLAUDE.md Known Gotchas.
   - Decisions now encoded in code + tests → delete (the code is the record).
   - Open threads that shipped → delete.

3. **Refresh the Suggested Prompt.** Ask: "If a fresh session started and pasted this prompt with no other context, would it make sense?" If not, rewrite.

4. **Update the Source sha.** `git rev-parse --short HEAD` at write time. This is the diff anchor the next session uses.

5. **Timestamp in UTC.** `date -u "+%Y-%m-%d %H:%M UTC"`.
