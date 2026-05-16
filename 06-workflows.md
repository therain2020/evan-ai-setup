# 06 — Workflows

Daily development workflows that Evan uses with Claude Code.

## Multi-Agent Concurrency

When the user says "concurrent execution" or "并行执行任务":

**Iron Rule:** Never launch sub-agents directly. Follow this 5-step protocol:

1. **Confirm Concurrency Plan** — task breakdown, parallelism dependencies, which agent per task
2. **Confirm Constraints** — what each sub-agent is forbidden from doing, shared constraints
3. **Confirm Acceptance Criteria** — what each sub-agent delivers, how to verify (must be verifiable, not subjective)
4. **Start Execution** — only after user explicitly says "确认，开始执行"
5. **Review Reports** — pass → mark complete; fail → reassign. Same sub-task fails 3 times → escalate to user.

**Sub-Agent Prompt Rules:**
- Specify exact file paths and operation details
- Include agent-specific constraints and acceptance criteria
- Require a change list (location + action + result)
- Forbid sub-agents from expanding their own scope

## Degradation Awareness Principle

When the system degrades from a better mode to a worse mode (e.g., AI agent → plain chat), the user MUST be informed. Silent degradation is worse than no degradation.

**Checklist for any fallback path:**
1. Backend sets a `degraded` flag in the response
2. Frontend reads the flag and displays a visible indicator
3. The indicator explains what degraded and why
4. Degradation is logged at WARN level for monitoring

**Example:** Agent Function Calling fails → fallback to Chat mode → frontend shows amber banner: "智能模式暂时不可用，已自动切换为对话模式回复"

## Debugging Flow (`/investigate`)

```
Phase 1: Root Cause Investigation
  → Collect symptoms (errors, stack traces, repro steps)
  → Trace code path from symptom to potential causes
  → Check git log for recent changes (regression = diff is the cause)

Phase 2: Pattern Analysis
  → Race condition / Null propagation / State corruption / Cache staleness
  → Search learnings for prior investigations on same files

Phase 3: Hypothesis Testing
  → Add temporary log/assertion at suspected root cause
  → Reproduce → does evidence match?
  → 3-strike rule: 3 failed hypotheses → STOP and escalate

Phase 4: Implementation
  → Fix root cause, not symptom
  → Minimal diff (resist refactoring adjacent code)
  → Write regression test (fail without fix, pass with fix)

Phase 5: Verification & Report
  → Reproduce original scenario → confirm fixed
  → Structured debug report with evidence
```

## Thesis Modification Workflow

When editing `论文初稿-李泽林-8008122263.docx`:

1. **Paragraph replacement over character matching** — locate by paragraph index, replace entire paragraph
2. **No backup** — overwrite directly; user handles manual backups
3. **Diagram placement:**
   - drawio: Architecture, use case, info flow diagrams
   - PlantUML: Sequence diagrams only
   - Mermaid: Flowcharts, Gantt charts
4. **Diagram captions:** No "图X-X" prefix, no diagram-type suffix (e.g., no "用例图")
5. **Citation format:** `[N]` for numbered references
6. **Auto-load:** `/thesis-editor` skill on any thesis file touch

## Code Review Pipeline

For changes before merging:

```
/simplify  →  reuse + quality + efficiency review
   ↓
/review    →  SQL safety, LLM trust boundaries, conditional side effects
   ↓
/health    →  type check + lint + test + 0-10 composite score
   ↓
/qa        →  browser testing + bug fix + re-verify (if UI changes)
   ↓
/ship      →  detect base branch → test → version → commit → push → PR
```

## Diagram Generation Decision Tree

```
What kind of diagram?
├── Sequence / timing → PlantUML (SVG via MCP)
├── Flowchart / Gantt → Mermaid (SVG via MCP)
├── Architecture / ER / Class / Network → DrawIO (.drawio → export PNG/SVG)
├── UML (use case, component, deployment) → DrawIO
└── Data model (CDM/PDM) → PlantUML
```

## Daily Dev Flow (`/dev-flow`)

Full-cycle feature development with multi-device collaboration:

```
Phase 0: git pull --rebase  →  sync from other device
   ↓
Stage 1: /TDD               →  write tests first, then code
   ↓
Stage 2: /simplify          →  quality check on diff
   ↓
Stage 3: /review            →  deep review (specialists + adversarial)
   ↓
PUSH node: git push         →  handoff to other device
   ↓
Stage 4: /health            →  compile + lint + test dashboard
   ↓
Stage 5: /qa (if UI)        →  browser testing + fix
   ↓
Stage 6: /ship              →  commit + push + PR
```

**Multi-device pattern:** Desktop writes code and pushes. Mobile pulls via Phase 0, runs stages 1-3, pushes at PUSH node. Desktop pulls and completes stages 4-6 with full tooling. Continuous checkpoint WIP commits push automatically (`checkpoint_push: true`).
