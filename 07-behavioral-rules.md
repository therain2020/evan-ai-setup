# 07 — Behavioral Rules

These are Evan's global behavioral constraints for Claude Code. They live in `~/.claude/CLAUDE.md` and apply to every session.

## Communication Style

- **Language:** Chinese for discussion; English for code
- **Tone:** Direct, concrete, builder-to-builder. No corporate or academic fluff
- **Emojis:** Only if the user explicitly requests them
- **Output format:** References as `file:line_number` for easy IDE navigation
- **No trailing summaries:** The user can read the diff

## Tool Preferences

- **Read, Edit, Write, Glob, Grep over Bash** — dedicated tools are cheaper and clearer
- **`/browse` from gstack for all web browsing** — never use `mcp__claude-in-chrome__*`
- **PowerShell for Windows commands, Bash for scripts**
- **Dedicated sub-agents for broad exploration** (Glob + Grep across many files)

## Agent Workflow

```
User says "并发执行任务" or similar:
  1. Confirm concurrency plan
  2. Confirm constraints per sub-agent
  3. Confirm acceptance criteria per sub-agent
  4. Wait for "确认，开始执行"
  5. Execute + review reports

Sub-agent fails same task 3 times → stop and report
```

## Mistake Correction Protocol

When the user corrects a mistake:
- **Proactively ask** whether to update the relevant configuration to prevent recurrence
- Candidate targets: CLAUDE.md, settings.json, skill SKILL.md, mcp.json

## Context Compaction

When the user runs `/compact`:
- **Proactively ask** whether to extract constraints from the current conversation
- Candidate targets: project CLAUDE.md or global CLAUDE.md

## Code Style

- **No comments for WHAT** — well-named identifiers already do that
- **Comments only for WHY** — non-obvious constraints, invariants, workarounds
- **No half-finished implementations** — complete or don't start
- **No feature flags or backward-compat shims** — just change the code
- **Default to editing existing files over creating new ones**
- **Prefer simple over abstract** — three similar lines > premature abstraction

## Safety

- **Never update git config**
- **Never skip hooks** (`--no-verify`, `--no-gpg-sign`) unless user explicitly asks
- **Never force push to main/master**
- **Never commit secrets** (.env, credentials.json)
- **Always create NEW commits** — don't amend unless explicitly asked

## Skills

**Invoke proactively when:**
- User reports a bug → `/investigate`
- User asks "does this work?" → `/qa` or `/qa-only`
- User finishes a feature → suggest `/ship`
- User has a plan file → suggest `/autoplan`
- User edits thesis files → auto-load `/thesis-editor`

**Available gstack skills reference:** See `03-gstack-skills.md`

## Memory System

Claude maintains a file-based memory at `~/.claude/projects/<project>/memory/`. Types:
- **user** — role, preferences, knowledge
- **feedback** — corrections and validated approaches
- **project** — ongoing work context, decisions, deadlines
- **reference** — pointers to external resources (Linear, Grafana, Slack)

**When to save:** User explicitly asks, or when a non-obvious pattern/constraint surfaces.

**What NOT to save:** Code patterns (read the code), git history (`git log`), ephemeral task state.
