# Proposal: Update Continuity Format

## Why

The `/continuity` skill now writes a handoff that complements `git log`: why things were done, what is still in flight, and what to watch out for. The spec still requires the January format (about 500 tokens, with Completed, In Progress and Key Files), which repeats what git already records. Following the spec would undo the skill.

## What Changes

- Replace the required sections with Orientation, Why we're here, Open threads, Pitfalls, Suggested Prompt and Source
- Remove the 500-token budget
- Record the git HEAD short sha in Source, and compare against it on each update
- Require tools to verify continuity claims against the project before presenting them
- Update the format shown in `README.md`

## Impact

- Affected specs: `continuity`
- Affected docs: `README.md`
- The skill and the global instructions already behave this way (commit 4e15ac2)
- Existing `.ai/CONTINUITY.md` files stay readable and take the new format on their next update
