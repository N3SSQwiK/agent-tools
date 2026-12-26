# Nexus-AI

```
███╗   ██╗███████╗██╗  ██╗██╗   ██╗███████╗
████╗  ██║██╔════╝╚██╗██╔╝██║   ██║██╔════╝
██╔██╗ ██║█████╗   ╚███╔╝ ██║   ██║███████╗
██║╚██╗██║██╔══╝   ██╔██╗ ██║   ██║╚════██║
██║ ╚████║███████╗██╔╝ ██╗╚██████╔╝███████║
╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

Configuration and commands for AI coding assistants.

## Install

### Homebrew (Recommended)

```bash
brew install N3SSQwiK/nexus-ai/nexus-ai
```

Or add the tap first:
```bash
brew tap N3SSQwiK/nexus-ai
brew install nexus-ai
```

Then run:
```bash
nexus-ai
```

### From Source

```bash
git clone https://github.com/N3SSQwiK/agent-tools.git ~/agent-tools
cd ~/agent-tools
./install.sh
```

The installer provides an interactive TUI for selecting tools and features.

**Requirements:** Python 3.9+

## Repo Structure

```
agent-tools/
├── installer/
│   └── python/
│       ├── nexus.py             # TUI application
│       └── features/            # Feature modules (bundled with package)
│           ├── continuity/      # Session continuity feature
│           │   ├── claude/      # Claude Code global instructions
│           │   ├── gemini/      # Gemini CLI global instructions
│           │   ├── codex/       # Codex CLI global instructions
│           │   └── skills/      # Unified skills (all tools)
│           └── maestro/         # Multi-agent orchestration
│               ├── claude/      # Claude Code global instructions
│               ├── gemini/      # Gemini CLI global instructions
│               ├── codex/       # Codex CLI global instructions
│               ├── skills/      # Unified skills (6 maestro skills)
│               └── docs/        # Maestro documentation
├── pyproject.toml               # Python package configuration
├── install.sh                   # Bootstrap script (creates venv, runs TUI)
└── docs/                        # Documentation
```

## Features

### Continuity

Session continuity tracking across projects with seamless tool switching.

**How it works:**
1. **Run `/continuity`** → Agent reads `.ai/CONTINUITY.md`, checks it against the project, then presents the summary and suggested prompt
2. **Update** → Confirm to update with current session state
3. **Next session** → Run `/continuity` again to resume context

**Unified location:** All tools read/write to `.ai/CONTINUITY.md` in your project root. This enables switching between Claude, Gemini, and Codex without losing context.

**Format:** A handoff that complements `git log` instead of repeating it. There's no length limit.
```markdown
# Continuity

## Orientation
[Where this sits in the broader work]

## Why we're here, not somewhere else
[Decisions, constraints and rejected alternatives that git doesn't show]

## Open threads
[Work in flight with no commit yet, and what would close it]

## Pitfalls for the next session
[Gotchas not yet stable enough for CLAUDE.md]

## Suggested Prompt
> [Copy-pasteable prompt that resumes the work cold]

## Source
[Tool Name] | [YYYY-MM-DD HH:MM UTC] | [git HEAD short sha]
```

**Migration:** Tools automatically detect legacy files (`.claude/CONTINUITY.md`, `.gemini/CONTINUITY.md`, `.codex/CONTINUITY.md`) and offer to migrate them to the unified location.

### Maestro

Multi-agent orchestration system enabling any AI tool to coordinate complex tasks across Claude Code, Gemini CLI, and Codex CLI.

**Commands:**
| Command | Purpose |
|---------|---------|
| `/maestro-01-plan <goal>` | Decompose goal into atomic tasks |
| `/maestro-02-challenge` | Have spokes challenge the plan |
| `/maestro-03-run [task-id]` | Execute plan or specific task |
| `/maestro-04-review [task-id]` | Cross-tool review of completed work |
| `/maestro-05-status` | Display current orchestration state |
| `/maestro-06-report` | Generate execution walkthrough |

**How it works:**
1. **Plan** → Hub analyzes codebase, creates task breakdown with specialist assignments
2. **Approve** → Select from structured menu (Approve/Modify/Reject)
3. **Logging** → Choose logging level (None/Summary/Detailed) via interactive menu
4. **Challenge** (optional) → Different tool challenges plan assumptions
5. **Run** → Hub dispatches tasks to spokes with guardrails, collects and validates results
6. **Review** (optional) → Cross-tool review before accepting work

**Interactive menus:** All decision points use structured numbered menus for consistency. Select options by number or choose "Other" for custom responses.

**State files:**
- `.ai/MAESTRO.md` - Orchestration state (tasks, status, dependencies)
- `.ai/MAESTRO-LOG.md` - Execution log (opt-in via menu or `--log=summary`)

**Documentation:** See [installer/python/features/maestro/docs/](installer/python/features/maestro/docs/) for the full user guide, spoke contract, and troubleshooting.

## Adding Features

1. Create directory: `installer/python/features/<feature-name>/`
2. Add `skills/<skill-name>/SKILL.md` with YAML frontmatter
3. Optionally add global instruction files per tool (`claude/CLAUDE.md`, etc.)
4. Run `nexus-ai` (or `./install.sh`) to install

### Structure for a new feature:

```
installer/python/features/<feature-name>/
├── claude/
│   └── CLAUDE.md              # Global instructions (merged, optional)
├── gemini/
│   └── GEMINI.md              # Global instructions (merged, optional)
├── codex/
│   └── AGENTS.md              # Global instructions (merged, optional)
└── skills/                    # Unified skills (all tools)
    └── <skill-name>/
        ├── SKILL.md           # Skill with YAML frontmatter
        └── templates/         # Optional supporting files
```

**Single vs. multi-skill features:**
- Single skill: `skills/continuity/SKILL.md`
- Multiple skills: `skills/maestro-01-plan/SKILL.md`, `skills/maestro-03-run/SKILL.md`, etc.

## Managed Blocks

Config files use managed blocks to preserve your existing configuration:

```markdown
<!-- Nexus-AI:START -->
[Installer-managed content]
<!-- Nexus-AI:END -->
```

Your content outside these markers is preserved during updates.

## Development

For contributors working on the codebase:

```bash
# Clone the repo
git clone https://github.com/N3SSQwiK/agent-tools.git
cd agent-tools

# Install in editable mode
pip install -e .

# Run the TUI
nexus-ai
```

### Releasing

To release a new version:

1. Update version in `installer/__init__.py` and `pyproject.toml`, plus the fallbacks in `installer/python/__init__.py` and `installer/python/nexus.py`
2. Commit and push to main
3. Create and push a tag:
   ```bash
   git tag v2.x.x
   git push origin v2.x.x
   ```

The release workflow will automatically:
- Create a GitHub Release with auto-generated notes
- Update the Homebrew tap formula with the new version and SHA256

## Documentation

- [Agent Skills Reference](docs/AGENT-SKILLS.md) — Unified skill format for all tools
- [Maestro User Guide](installer/python/features/maestro/docs/USER-GUIDE.md) — Multi-agent orchestration
