# 01 — Claude Code Setup

## Installation

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:
```bash
claude --version
```

## First Launch

Run `claude` in any directory. On first launch you'll be prompted to:
1. Authenticate with your Anthropic account
2. Choose a default model
3. Set permission mode (recommended: `default` with manual approval for destructive ops)

## Configuration Files

Claude Code stores config in `~/.claude/`:

```
~/.claude/
├── settings.json          # Main configuration
├── CLAUDE.md              # Global instructions (applied to ALL sessions)
├── keybindings.json       # Custom keyboard shortcuts
└── credentials.json       # Auth tokens (auto-managed)
```

## settings.json — Key Settings

```json
{
  "model": "claude-sonnet-4-6",
  "theme": "dark",
  "permissions": {
    "allow": [
      "Bash(curl:*)",
      "Bash(git:status,diff,log,add,commit,branch,checkout)",
      "Bash(npm:*)",
      "Bash(pnpm:*)",
      "Bash(mvn:*)",
      "Bash(python:*)",
      "Read(*)",
      "Write(*.md)",
      "Write(*.java)",
      "Write(*.vue)",
      "Write(*.js)",
      "Write(*.xml)",
      "Write(*.yml)",
      "Write(*.properties)",
      "Write(templates/**)",
      "Edit(*)"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(git push --force origin main)",
      "Bash(git push --force origin master)",
      "Bash(git reset --hard)",
      "Bash(docker:rm -f)",
      "Write(*.env)",
      "Write(*credentials*)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "echo 'File changed — consider committing'"
      }
    ]
  }
}
```

## Model Selection

| Model | Use Case | Speed |
|-------|----------|-------|
| `claude-opus-4-7` | Complex architecture, deep debugging, thesis writing | Slow |
| `claude-sonnet-4-6` | Daily coding, code review, refactoring | Medium |
| `claude-haiku-4-5` | Quick lookups, simple fixes, sub-agent tasks | Fast |

Evan's default: `claude-sonnet-4-6` for daily work; switch to Opus for complex tasks via `/model`.

## Global CLAUDE.md

The global `~/.claude/CLAUDE.md` applies to every session. Key sections:

- **Agent workflow rules** — how to handle concurrent sub-agent tasks
- **Mistake correction protocol** — ask before fixing config to prevent recurrence
- **Tool preferences** — use dedicated tools (Read, Edit, Grep) over Bash equivalents
- **gstack integration** — skill availability list, browse tool routing
- **`/compact` behavior** — extract constraints from context before compaction

See [07-behavioral-rules.md](07-behavioral-rules.md) for the full global CLAUDE.md content and rationale.

## Project-Level CLAUDE.md

Each project gets its own `CLAUDE.md` in the repo root. This file tells Claude:
- Tech stack (languages, frameworks, versions)
- Build & run commands
- Package/directory layout
- Key files for common tasks
- Project-specific behavioral rules
- Environment variables

See [05-project-setup.md](05-project-setup.md) for templates and examples.

## Verification

After setup, run Claude in a test directory:
```bash
cd /tmp && claude
```

Inside Claude:
```
> What model am I using?
> Show me my current permissions.
```

Both should reflect your settings.json values.
