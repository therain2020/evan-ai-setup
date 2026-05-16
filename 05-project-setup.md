# 05 — Project Setup

How to initialize a new project with Claude Code. Each project gets a `CLAUDE.md` that teaches Claude about your codebase.

## Quick Start

```bash
# In your project root:
claude --init
```

This generates a basic `CLAUDE.md`. Then customize it using the template below.

## CLAUDE.md Template

Copy `templates/CLAUDE.md.tmpl` to `<project-root>/CLAUDE.md` and fill in the placeholders:

```markdown
# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Project Overview

<2-3 sentences describing what this project is and who it's for>

## Tech Stack

- **Backend:** <language, framework version>
- **Frontend:** <framework, build tool>
- **Database:** <engine, version>
- **Other:** <caching, search, AI>

## Build & Run Commands

```bash
# Install dependencies
<command>

# Start dev server
<command>

# Run tests
<command>

# Build for production
<command>
```

## Architecture

### Package Layout

```
src/
├── <top-level-package>/
│   ├── controller/    # REST endpoints
│   ├── service/       # Business logic
│   ├── entity/        # DB entities
│   ├── dto/           # Request/Response objects
│   └── config/        # Spring @Configuration
```

### Key Architectural Decisions

- <decision 1 and why>
- <decision 2 and why>

## Key Files for Common Tasks

- **Add an endpoint:** `controller/<domain>/`
- **Add a service:** `service/<domain>/`
- **Modify DB schema:** `resources/mapper/`
- **Application config:** `resources/application.yml`

## Behavioral Rules

- <project-specific rule 1>
- <project-specific rule 2>

## Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `<VAR>` | `<description>` | `<default>` |
```

## Multi-Module Projects (Frontend + Backend)

For full-stack projects, include both module layouts:

```markdown
## Architecture

### Backend (`backend/`)
<...>

### Frontend (`frontend/`)
<...>
```

Example from Evan's AI Library project:
- Backend: Java 21, Spring Boot 3.4, MyBatis, MySQL, Redis
- Frontend: Vue 3.5, Vite, Element Plus, Pinia
- AI: DashScope SDK (Function Calling + Embeddings)

## When to Update CLAUDE.md

Update whenever:
- A new major dependency is added
- The package structure changes
- A new build/run command becomes common
- You discover a project-specific gotcha that cost you time
- After `/compact` — extract constraints from the session context

## Global vs. Project CLAUDE.md

| Scope | File | Content |
|-------|------|---------|
| Global | `~/.claude/CLAUDE.md` | Cross-project rules: agent workflow, communication style, tool preferences |
| Project | `<repo>/CLAUDE.md` | Project-specific: tech stack, architecture, commands, conventions |

Global rules take precedence for behavior; project rules override for technical details.
