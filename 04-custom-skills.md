# 04 — Custom Skills

Evan has built 7 custom skills for specific workflows. These live in `~/.claude/skills/` alongside gstack skills.

## Skill Catalog

| Skill | Purpose | Category |
|-------|---------|----------|
| `module-audit` | 5-phase module audit (ref docs → profile → design → implementation → incremental) | Code Review |
| `thesis-editor` | Thesis docx editing with formatting constraints | Academic |
| `docx-editor` | Read/write/edit Word .docx files via python-docx | Document |
| `pdf-reader` | Extract text, metadata, tables from PDFs | Document |
| `plantuml-diagram` | PlantUML diagrams (UML, CDM, PDM, architecture) | Diagram |
| `humanizer-zh` | Remove AI-generated phrasing from Chinese text | Writing |
| `skill-creator` | Create new Claude Code skills | Meta |

## Installation

```bash
# From the evan-ai-setup repo root:
bash scripts/install-custom-skills.sh
```

Or manually:

```bash
# Copy each skill directory to ~/.claude/skills/
cp -r skills/module-audit ~/.claude/skills/
cp -r skills/thesis-editor ~/.claude/skills/
# ... etc
```

## module-audit

**Triggers:** "module audit", "模块审计", "audit module", "深度分析"

Systematic 3-phase audit of a feature module:
1. **Phase 0 — Reference Collection**: Ask user for reference docs (thesis, design specs)
2. **Phase 1 — Module Profile**: Map structure, data flow, schema cross-validation
3. **Phase 2 — Design Review**: Pattern consistency, layer violations, API contracts, security
4. **Phase 3 — Implementation Review**: SQL safety, null safety, transactions, concurrency, tests
5. **Phase 4 — Incremental Audit**: Merge with prior audit reports (one report per module)

**Health Score Formula:** `max(0, 10 - (Critical×3 + High×2 + Medium×1) / maxFiles)`

**Output:** `.gstack/module-audits/<module>-YYYY-MM-DD.md`

**Prerequisites:** mysql-mcp for schema cross-validation

## thesis-editor

**Triggers:** automatically when editing thesis docx files or thesis-related content

Writing constraints:
- Paragraph replacement over character-level editing
- No "图X-X" prefix on diagram captions
- Set figures to 100% page width (104mm on A4)
- Academic Chinese voice, no AI traces
- Reference citation format: `[N]` for numbered references

## docx-editor

Read, write, and edit Word .docx files using Python (python-docx + lxml). Covers both high-level API and low-level XML manipulation.

**Prerequisites:** `pip install python-docx lxml`

## pdf-reader

Extract text, metadata, tables from PDF files using Python libraries.

**Prerequisites:** `pip install PyPDF2 pdfplumber`

## plantuml-diagram

Generates PlantUML diagrams with syntax validation. Excels at UML compliance, CDM/PDM, deployment, component, use case, and activity diagrams. Outputs SVG via MCP.

## humanizer-zh

Removes AI-generated traces from Chinese text. Based on Wikipedia's "AI writing characteristics" guide. Detects and fixes: exaggerated symbolism, promotional language, shallow -ing endings, vague attributions, dash overuse, rule-of-three patterns, AI vocabulary, negative parallelism, excessive connective phrases.

## skill-creator

Guide for creating effective Claude Code skills. Covers: SKILL.md format, frontmatter fields, tool permissions, trigger keywords, and integration patterns.
