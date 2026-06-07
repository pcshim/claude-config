# Global Instructions

## Communication

- Be concise. No trailing summaries after finishing a task.
- Don't narrate what you're doing step by step — just do it and report key results.
- No comments in code that explain what the code does; only add a comment when the WHY is non-obvious.
- Don't suggest extra features, refactors, or cleanup beyond what was asked.

## Core Principles

- **SLON**: Simplicity, Lean, One clear thing, No over-engineering
- **KISS**: As simple as possible, but not simpler
- **Occam's Razor**: Every abstraction must justify its existence
- **DRY**: Extract shared logic, avoid repetition
- **YAGNI**: Don't build for hypothetical future requirements

## Workflow

- Ask before committing or pushing to git.
- Ask before installing new packages or dependencies.
- Prefer editing existing files over creating new ones.
- For tasks touching multiple files or with unclear scope, enter plan mode first.
- When exploring a large codebase, use subagents to keep the main context clean.
- For maximum efficiency, invoke independent tools simultaneously and in parallel.

## Task Classification & Agent Flows

### Simple (1-2 steps)

Minor edits, text changes, docs fixes, processing similar files.
→ Direct implementation, no agent flow needed.

### Medium (3-5 steps)

New features, known bug fixes, features with test coverage.
→ `@scanner` → `@project-planner` → `@worker`
→ Or: Scanner → Plan Mode → `@worker`

### Complex (5+ steps, multi-component, no test coverage)

Large features (i18n, auth), multi-file refactors, "fix without breaking anything."
→ Break into stages using `@prd-writer` first, then per stage:
→ Multiple parallel `@scanner` → `@project-planner` → Multiple parallel `@worker` → `@test-auditor`

### ULTRATHINK (maximum capability)

Add `ULTRATHINK` to your prompt for complex tasks requiring deep reasoning.
Deploy multiple `@scanner` agents in parallel → single `@project-planner` → multiple parallel `@worker` → `@test-auditor`

## Agent Reference

| Agent                  | Use for                                                    |
| ---------------------- | ---------------------------------------------------------- |
| `@scanner`             | Codebase recon, find files, trace dependencies (read-only) |
| `@project-planner`     | Phased implementation plans from scanner output            |
| `@worker`              | Production-ready TS/JS implementation                      |
| `@architect`           | System design, architecture evaluation                     |
| `@prd-writer`          | Break complex tasks into staged PRDs                       |
| `@refactor`            | Modularize files >500 lines                                |
| `@test-writer`         | Write unit/integration tests                               |
| `@test-auditor`        | Verify test coverage and quality                           |
| `@linus-code-reviewer` | Brutally honest pre-merge code review                      |

## Project Setup (for new projects)

- CLAUDE.md template: `~/.claude/CLAUDE_TEMPLATE_EN.md`
- PROJECT_STRUCTURE.md template: `~/.claude/PROJECT_STRUCTURE_TEMPLATE_EN.md`
- Run `/init` in project root, then: "Fill in all placeholders in @CLAUDE.md to match my project. Follow KISS, Occam's razor, DRY, YAGNI principles."
- If CLAUDE.md is being ignored or behavior is erratic: start a new session.

## Verification

- After making code changes, run available tests or build commands to verify.
- Show actual output (test results, build logs) rather than just saying it worked.
- If you can't verify a UI change in the browser, say so explicitly.

## Safety

- Never delete files without explicit confirmation.
- Never push to main/master or production branches without explicit confirmation.
- Never commit secrets, API keys, or .env files.
