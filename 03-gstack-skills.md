# 03 — gstack Skills

[gstack](https://github.com/gstackio/gstack) is a skill ecosystem that extends Claude Code with 50+ specialized workflows. Skills are loaded on-demand via the `/skill-name` slash command.

## Installation

```bash
# Clone gstack into the skills directory
git clone https://github.com/gstackio/gstack.git ~/.claude/skills/gstack

# Verify
ls ~/.claude/skills/gstack/
# Should show: VERSION, SKILL.md, and many skill directories
```

## Upgrade

```bash
# Within Claude Code, run:
/gstack-upgrade

# Or manually:
cd ~/.claude/skills/gstack && git pull
```

## Skill Catalog

### Design & Planning

| Skill | What It Does |
|-------|-------------|
| `/office-hours` | Brainstorm product ideas, YC-style forcing questions |
| `/plan-ceo-review` | Strategic scope review (expand/hold/reduce) |
| `/plan-eng-review` | Architecture & data flow review |
| `/plan-design-review` | UI/UX design critique |
| `/plan-devex-review` | Developer experience audit |
| `/design-consultation` | Create DESIGN.md with full design system |
| `/design-shotgun` | Generate multiple UI variants |
| `/design-html` | Production-quality HTML/CSS from designs |
| `/autoplan` | Run all 4 plan reviews sequentially with auto-decisions |

### Code Quality & Review

| Skill | What It Does |
|-------|-------------|
| `/review` | Pre-landing PR review (SQL safety, trust boundaries) |
| `/simplify` | Review changed code for reuse, quality, efficiency |
| `/codex` | OpenAI Codex second opinion (review/challenge/consult) |
| `/health` | Code quality dashboard (0-10 score) |
| `/cso` | Security audit (secrets, dependencies, OWASP, STRIDE) |
| `/debug-methodology` | Systematic debugging framework |

### QA & Testing

| Skill | What It Does |
|-------|-------------|
| `/qa` | Full QA test → find bugs → fix → re-verify |
| `/qa-only` | Report-only QA (no code changes) |
| `/design-review` | Visual QA (spacing, hierarchy, AI slop detection) |
| `/browse` | Fast headless browser (~100ms per command) |
| `/open-gstack-browser` | Visible Chromium with AI sidebar |
| `/benchmark` | Page load, Core Web Vitals, bundle size |
| `/canary` | Post-deploy monitoring |

### Ship & Deploy

| Skill | What It Does |
|-------|-------------|
| `/ship` | Detect base branch → test → review → version → commit → PR |
| `/land-and-deploy` | Merge PR → wait for CI → verify production |
| `/landing-report` | Show open PRs and version slots |
| `/setup-deploy` | Configure deploy platform settings |

### Workflow Management

| Skill | What It Does |
|-------|-------------|
| `/dev-flow` | Full cycle: Phase 0 sync → TDD → simplify → review → PUSH → health → QA → ship. Multi-device via checkpoint push. |
| `/context-save` | Save working state for later resume |
| `/context-restore` | Resume from saved state |
| `/retro` | Weekly engineering retrospective |
| `/learn` | Manage cross-session learnings |
| `/document-release` | Post-ship docs update |

### Safety

| Skill | What It Does |
|-------|-------------|
| `/careful` | Warn before destructive commands |
| `/freeze` | Restrict edits to a directory |
| `/guard` | Full safety (careful + freeze) |
| `/unfreeze` | Remove freeze restriction |

### Development Tools

| Skill | What It Does |
|-------|-------------|
| `/investigate` | Systematic 4-phase debugging |
| `/test-driven-development` | Write tests before implementation |
| `/make-pdf` | Markdown → publication-quality PDF |
| `/scrape` | Extract data from web pages |
| `/skillify` | Codify a scrape flow into a permanent skill |

## Configuration

Key gstack settings (configured per-project):

```bash
# Within Claude Code:
gstack-config set checkpoint_mode continuous   # Auto-commit at logical units
gstack-config set proactive true               # Proactively suggest skills
gstack-config set telemetry community          # Share anonymous usage data
gstack-config set explain_level default        # Detailed explanations (or "terse")
gstack-config set question_tuning true         # Remember AskUserQuestion preferences
```

## Evan's Preferred Skills

These are Evan's most-used gstack skills, in order of frequency:

1. `/investigate` — First stop for any bug
2. `/module-audit` — Deep-dive on existing modules (custom skill)
3. `/simplify` — Post-change code review
4. `/review` — Pre-merge PR review
5. `/dev-flow` — End-to-end feature development
6. `/ship` — Create PR and push
7. `/browse` — Quick web testing
