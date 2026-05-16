# 02 — MCP Servers

MCP (Model Context Protocol) servers give Claude Code access to external tools and data sources. Each server runs as a subprocess; Claude auto-discovers their capabilities.

## Server Catalog

| Server | Provider | Purpose | Required |
|--------|----------|---------|----------|
| tavily | Tavily | Web search & crawl | For research tasks |
| semantic-scholar | Semantic Scholar | Academic paper search | For thesis work |
| plantuml | PlantUML MCP | Sequence diagrams (SVG) | For thesis diagrams |
| mermaid | mcp-mermaid | Flowcharts, Gantt charts | For thesis diagrams |
| mysql | mysql-mcp | Read-only DB queries | For code auditing |
| playwright | Playwright MCP | Headless browser | For QA testing |
| drawio | drawio-mcp | Architecture diagrams | For design docs |
| bb-browser | bb-browser | 36-platform social/search | For web research |

## Configuration File

All servers are defined in `~/.claude/mcp.json`. The structure:

```json
{
  "mcpServers": {
    "<server-name>": {
      "command": "<executable>",
      "args": ["<arg1>", "<arg2>"],
      "env": {
        "<KEY>": "<value>"
      }
    }
  }
}
```

---

## Tavily — Web Search

```bash
# No installation needed — runs via npx
```

```json
{
  "tavily": {
    "command": "npx",
    "args": ["-y", "tavily-mcp"],
    "env": {
      "TAVILY_API_KEY": "$TAVILY_API_KEY"
    }
  }
}
```

Get API key: https://tavily.com → free tier: 1000 searches/month

**Tools provided:** `tavily_search`, `tavily_extract`, `tavily_crawl`, `tavily_map`, `tavily_research`

---

## Semantic Scholar — Academic Papers

```bash
npm install -g @xbghc/semanticscholar-mcp
```

```json
{
  "semantic-scholar": {
    "command": "node",
    "args": ["$HOME/node_modules/@xbghc/semanticscholar-mcp/dist/index.js"]
  }
}
```

No API key required.

**Tools provided:** `search_papers`, `get_paper`, `get_paper_citations`, `get_paper_references`, `search_authors`, `get_author`, `get_recommendations`

---

## PlantUML — Sequence Diagrams

```bash
npm install -g plantuml-mcp-server
```

```json
{
  "plantuml": {
    "command": "plantuml-mcp-server",
    "args": [],
    "env": {
      "PLANTUML_ALLOWED_DIRS": "/path/to/output/dir"
    }
  }
}
```

Restrict `PLANTUML_ALLOWED_DIRS` to a specific output directory for security.

**Tools provided:** `generate_plantuml_diagram`, `encode_plantuml`, `decode_plantuml`

**Output format:** SVG (recommended for thesis)

---

## Mermaid — Flowcharts & Gantt

```bash
git clone https://github.com/your-org/mermaid-mcp.git /path/to/mermaid-mcp
cd /path/to/mermaid-mcp && npm install && npm run build
```

```json
{
  "mermaid": {
    "command": "node",
    "args": ["/path/to/mermaid-mcp/build/index.js"]
  }
}
```

**Tools provided:** `generate` (PNG or SVG from Mermaid markdown)

---

## MySQL — Read-Only Queries

```bash
npm install -g mysql-mcp
```

```json
{
  "mysql": {
    "command": "mysql-mcp",
    "args": [],
    "env": {
      "DB_HOST": "localhost",
      "DB_PORT": "3306",
      "DB_USER": "root",
      "DB_PASSWORD": "$DB_PASSWORD",
      "DB_NAME": "ai_library",
      "NODE_ENV": "production",
      "NO_COLOR": "1",
      "LOG_LEVEL": "error"
    }
  }
}
```

Security note: The mysql-mcp only exposes SELECT and DESCRIBE — no write operations.

**Tools provided:** `list_databases`, `list_tables`, `describe_table`, `execute_query` (SELECT only)

---

## Playwright — Headless Browser

```bash
npm install -g @playwright/mcp
npx playwright install chromium
```

```json
{
  "playwright": {
    "command": "playwright-mcp",
    "args": [
      "--browser", "chromium",
      "--headless",
      "--isolated",
      "--executable-path", "/path/to/chromium/chrome.exe",
      "--no-sandbox"
    ]
  }
}
```

On Windows, find the Chromium executable path under `~/.chromium-browser-snapshots/`.

**Tools provided:** Full Playwright API — navigate, click, screenshot, evaluate JS

---

## DrawIO — Architecture Diagrams

```bash
npm install -g drawio-mcp
```

```json
{
  "drawio": {
    "command": "drawio-mcp",
    "args": []
  }
}
```

**Output format:** `.drawio` files, exportable to PNG/SVG/PDF

**Use for:** architecture diagrams, ER diagrams, class diagrams, network diagrams. NOT for sequence diagrams (use PlantUML).

---

## bb-browser — Social/Web Search

```bash
# No installation needed — runs via npx
```

```json
{
  "bb-browser": {
    "command": "npx",
    "args": ["-y", "bb-browser", "--mcp"]
  }
}
```

**Platforms covered:** 小红书, 抖音, 微博, 推特, B站, V2EX, Reddit, LinkedIn, GitHub, YouTube, and 27 more.

---

## Verification

After adding each server, restart Claude Code and verify discovery:

```
> List your available MCP tools.
```

Claude should list all tools from all configured servers.
