# continuity Specification Delta

## RENAMED Requirements

- FROM: `### Requirement: Expanded Format Structure`
- TO: `### Requirement: Handoff Format Structure`

## MODIFIED Requirements

### Requirement: Handoff Format Structure
The continuity file MUST be a session-to-session handoff that complements `git log`, with the following sections: Orientation, Why we're here (not somewhere else), Open threads, Pitfalls for the next session, Suggested Prompt, and Source. It MUST NOT have a fixed length limit.

#### Scenario: Full format structure on update
- **Given** a user runs `/continuity` and confirms an update
- **When** the tool writes the continuity file
- **Then** the file includes all required sections:
  - Orientation (where this sits in the broader work)
  - Why we're here, not somewhere else (decisions, constraints and rejected alternatives)
  - Open threads (work in flight with no commit yet, or a plain statement that there is none)
  - Pitfalls for the next session (gotchas not yet stable enough for CLAUDE.md)
  - Suggested Prompt (actionable continuation)
  - Source (tool name, UTC timestamp and git HEAD short sha)

#### Scenario: Content already in the repo is left out
- **Given** information that can be derived from `git log`, the file tree or the plan document
- **When** the tool writes the continuity file
- **Then** it leaves that information out or replaces it with a pointer

## ADDED Requirements

### Requirement: Update Discipline
When updating an existing continuity file, the tool MUST compare it with the commits made since the sha in Source, and remove what those commits now record.

#### Scenario: Shipped work leaves the file
- **Given** a continuity file whose Source sha is older than the current HEAD
- **When** the user confirms an update
- **Then** the tool reviews `git log <last-sha>..HEAD`
- **And** removes open threads that have shipped
- **And** refreshes the Suggested Prompt, the timestamp and the sha

### Requirement: Verify Before Presenting
Before presenting continuity state, the tool MUST verify its claims against the actual project state, including the filesystem and git log.

#### Scenario: Stale claim found at session start
- **Given** a continuity file that says a branch is unmerged
- **And** git log shows that the branch has been merged
- **When** the tool presents the continuity state
- **Then** it reports the actual state instead of repeating the stale claim
