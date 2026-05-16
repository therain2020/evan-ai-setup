# Evan's AI Development Environment Setup

> 中文摘要：Claude Code 全栈 AI 开发环境一键搭建手册。覆盖 CLI 配置、MCP Server 安装、gstack 技能生态、自建 Skills、项目模板和日常工作流。

A reproducible setup guide for replicating Evan's Claude Code-powered AI development environment. Follow each chapter in order — from zero to fully armed.

## Prerequisites

| Component | Minimum Version | Notes |
|-----------|----------------|-------|
| Windows 11 | 22H2+ | Primary OS; macOS/Linux paths differ |
| Java | 21+ | Backend (Spring Boot 3.4) |
| Node.js | 22+ | MCP servers, frontend tooling |
| Python | 3.11+ | Scripting, docx processing |
| Git | 2.40+ | Version control |
| Claude Code | latest | `npm install -g @anthropic-ai/claude-code` |

**Estimated setup time:** 30–45 minutes (excluding downloads)

## Chapters

| # | Chapter | What You'll Get |
|---|---------|----------------|
| 1 | [Claude Code Setup](01-claude-code.md) | CLI installed, settings.json configured, model preferences |
| 2 | [MCP Servers](02-mcp-servers.md) | 8 servers: web search, academic papers, diagrams, MySQL, browser, more |
| 3 | [gstack Skills](03-gstack-skills.md) | 50+ prebuilt skills: design review, QA, deployment, security audit |
| 4 | [Custom Skills](04-custom-skills.md) | Evan's 7 custom skills: thesis editor, module audit, diagram generation |
| 5 | [Project Setup](05-project-setup.md) | CLAUDE.md templates for new projects, multi-module repos |
| 6 | [Workflows](06-workflows.md) | Daily patterns: multi-agent concurrency, debugging, thesis editing |
| 7 | [Behavioral Rules](07-behavioral-rules.md) | Global constraints, tool preferences, communication style |

## Quick Start (for the impatient)

```bash
# 1. Install Claude Code
npm install -g @anthropic-ai/claude-code

# 2. Clone this repo
git clone https://github.com/therain2020/evan-ai-setup.git
cd evan-ai-setup

# 3. Install MCP servers (pick the ones you need)
# See 02-mcp-servers.md for per-server instructions

# 4. Install gstack skill ecosystem
git clone https://github.com/gstackio/gstack.git ~/.claude/skills/gstack

# 5. Install custom skills
bash scripts/install-custom-skills.sh

# 6. Copy templates
cp templates/CLAUDE.md.global.tmpl ~/.claude/CLAUDE.md
# For each project:
# cp templates/CLAUDE.md.tmpl <project-root>/CLAUDE.md
```

## Environment at a Glance

```
Evan's AI Dev Environment
├── Claude Code CLI (model: deepseek-v4-pro / claude-opus-4-7)
├── 8 MCP Servers
│   ├── tavily          → Web search
│   ├── semantic-scholar → Academic papers
│   ├── plantuml        → Sequence diagrams (SVG)
│   ├── mermaid         → Flowcharts, Gantt (SVG)
│   ├── mysql           → Read-only DB queries
│   ├── playwright      → Headless Chromium
│   ├── drawio          → Architecture diagrams
│   └── bb-browser      → 36-platform social/search
├── 50+ gstack Skills (design, QA, deploy, security)
├── 7 Custom Skills (thesis, audit, diagrams, docx)
└── Global CLAUDE.md (workflow rules, constraints)
```

## Conventions

- All file paths use `$HOME` as the user home directory
- API keys are referenced as `$ENV_VAR` — never hardcoded
- Windows paths use forward slashes (Git Bash compatible)
- Commands prefixed with `$` run in terminal; no prefix means file content
