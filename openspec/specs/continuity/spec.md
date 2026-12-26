# continuity Specification

## Purpose
TBD - created by archiving change unify-continuity-file. Update Purpose after archive.
## Requirements
### Requirement: Unified Continuity File Location
All AI tools (Claude Code, Gemini CLI, Codex CLI) MUST read and write session continuity state to a single shared file at `.ai/CONTINUITY.md` in the project root.

#### Scenario: Session start with unified file
- **Given** a project with `.ai/CONTINUITY.md` containing previous session state
- **When** any supported AI tool starts a session in that project
- **Then** the tool reads and displays the continuity state from `.ai/CONTINUITY.md`

#### Scenario: Continuity update writes to unified location
- **Given** a user runs the `/continuity` command in any supported tool
- **When** the user confirms they want to update the continuity
- **Then** the tool writes the new state to `.ai/CONTINUITY.md`
- **And** the Source field includes the tool name that made the update

### Requirement: Legacy File Migration
When the unified file does not exist but a legacy per-tool file does, the tool MUST offer to migrate the content.

#### Scenario: Migration from Claude legacy path
- **Given** `.ai/CONTINUITY.md` does not exist
- **And** `.claude/CONTINUITY.md` exists with content
- **When** Claude Code starts a session
- **Then** it displays the legacy content and asks "Migrate to unified location?"
- **And** if user confirms, copies content to `.ai/CONTINUITY.md`

#### Scenario: Migration from Gemini legacy path
- **Given** `.ai/CONTINUITY.md` does not exist
- **And** `.gemini/CONTINUITY.md` exists with content
- **When** Gemini CLI starts a session
- **Then** it displays the legacy content and asks "Migrate to unified location?"
- **And** if user confirms, copies content to `.ai/CONTINUITY.md`

#### Scenario: Migration from Codex legacy path
- **Given** `.ai/CONTINUITY.md` does not exist
- **And** `.codex/CONTINUITY.md` exists with content
- **When** Codex CLI starts a session
- **Then** it displays the legacy content and asks "Migrate to unified location?"
- **And** if user confirms, copies content to `.ai/CONTINUITY.md`

### Requirement: Cross-Tool Continuity
Session state written by one tool MUST be readable by all other supported tools.

#### Scenario: Claude reads Gemini-created continuity
- **Given** Gemini CLI created `.ai/CONTINUITY.md` with Source "Gemini CLI"
- **When** Claude Code starts a session in the same project
- **Then** Claude displays the continuity state including the Gemini source attribution

#### Scenario: Tool switching preserves context
- **Given** a user completes work using Claude Code and updates continuity
- **When** the user starts a new session using Codex CLI
- **Then** Codex displays the work completed in the Claude session
- **And** the user can continue from where Claude left off

### Requirement: Suggested Prompt for Session Handoff
The continuity file MUST include an actionable Suggested Prompt that enables seamless session continuation.

#### Scenario: Suggested Prompt is actionable
- **Given** a continuity file with a Suggested Prompt section
- **When** a user starts a new session and views the continuity
- **Then** the Suggested Prompt contains specific next steps
- **And** the prompt can be copy-pasted to continue work immediately

#### Scenario: Suggested Prompt includes pending decisions
- **Given** work was paused with unresolved decisions
- **When** the tool writes the continuity file
- **Then** the Suggested Prompt explicitly mentions pending decisions
- **And** provides options or context needed to make the decision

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

