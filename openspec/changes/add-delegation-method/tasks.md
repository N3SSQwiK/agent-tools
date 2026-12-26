# Tasks: Add Explicit Task Delegation Method to Maestro

## 1. Update Claude Code Run Command

- [ ] 1.1 Update `skills/maestro-03-run/SKILL.md` to specify delegation method selection
  - Add decision logic: same-tool → Task tool, cross-tool → CLI spawn
  - Document Task tool invocation pattern for self-delegation
  - Preserve existing CLI spawn patterns for cross-tool delegation
  - Document that Gemini/Codex always use CLI spawn (no Task tool equivalent)

## 4. Update Spoke Contract Documentation

- [ ] 4.1 Update `SPOKE-CONTRACT.md`
  - Add "Delegation Method Selection" section
  - Document Task tool vs CLI spawn decision matrix
  - Clarify that Task tool provides same isolation guarantees as CLI spawn

## 5. Validation

- [ ] 5.1 Verify Claude Code self-delegation uses Task tool
- [ ] 5.2 Verify Claude Code cross-tool delegation uses CLI spawn
- [ ] 5.3 Verify Gemini/Codex always use CLI spawn
