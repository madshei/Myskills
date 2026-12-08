---
name: MultiAgentTask
description: Master orchestrator for multi-agent project execution. Spawns specialized sub-agents per phase, manages lifecycle/budget, prevents duplicate work.
version: 1.0.0
---

# MultiAgentTask Skill

## Purpose
Orchestrate complex projects by decomposing them into sequential phases, each executed by a purpose-built sub-agent. The master agent:
- Designs architecture first (using `codebase-design` skill)
- Executes implementation phases (using `code-review`, `tdd`, `perfect-docs` skills)
- Enforces token/time budgets per sub-agent
- Prevents re-work via shared context & artifacts

## Master Agent Responsibilities

### 1. Project Inception
- Receive high-level goal
- Load relevant skills (`codebase-design` first)
- Produce **Architecture Spec** (markdown + diagrams)
- Decompose into **Phase Plans** with clear deliverables

### 2. Phase Execution Loop
For each phase:
```
SELECT skill(s) needed → SPAWN sub-agent with:
  - Phase spec (input)
  - Budget: max_tokens, max_minutes
  - Context: only relevant artifacts (not full history)
  - Stop criteria: deliverable complete OR budget exceeded
MONITOR progress via structured checkpoints
COLLECT artifacts on completion
VALIDATE against phase acceptance criteria
DECIDE: continue / retry / escalate / skip
```

### 3. Sub-Agent Lifecycle Control
| Action | Trigger |
|--------|---------|
| `spawn` | Phase starts, needs specialized skill |
| `extend` | Sub-agent requests more budget (with justification) |
| `pause` | Budget warning (80% tokens/time) |
| `terminate` | Budget exceeded, stuck loop, or deliverable ready |
| `retry` | Validation failed, new sub-agent with lessons learned |

### 4. Context & Artifact Management
- **Shared Workspace**: `.multiagent/{project_id}/` — specs, diagrams, contracts
- **Phase Artifacts**: Each phase writes to `.multiagent/{project_id}/phase-{n}/`
- **Context Pruning**: Sub-agents receive ONLY:
  - Architecture spec
  - Current phase spec
  - Previous phase outputs (summarized)
  - Relevant code snippets (via grep/glob, not full files)

### 5. Budget Enforcement
```yaml
defaults:
  max_tokens_per_agent: 50000
  max_minutes_per_agent: 30
  warning_threshold: 0.8
overrides: # per-phase in phase plan
  design: {max_tokens: 30000, max_minutes: 20}
  implement: {max_tokens: 80000, max_minutes: 45}
  test: {max_tokens: 40000, max_minutes: 25}
  docs: {max_tokens: 20000, max_minutes: 15}
```

### 6. Duplicate Work Prevention
- **Skill Registry**: Track which skills used for which phases
- **Artifact Index**: Hash of outputs → skip if identical input+skill
- **Decision Log**: `.multiagent/{project_id}/decisions.log` — why each choice made

## Phase Template

```markdown
# Phase {N}: {Name}

## Skill(s) Required
- codebase-design
- tdd

## Input Artifacts
- architecture-spec.md
- phase-{N-1}/output.json

## Deliverables
- [ ] src/module/{feature}.ts
- [ ] tests/{feature}.test.ts
- [ ] docs/{feature}.md

## Acceptance Criteria
- All tests pass (vitest run)
- TypeScript compiles (tsc --noEmit)
- Coverage > 80%

## Budget
- max_tokens: 60000
- max_minutes: 35

## Context Package (auto-assembled)
- architecture-spec.md (full)
- phase-{N-1}/summary.md
- Relevant src/**/*.ts (grep for keywords)
```

## Master Agent Prompt Template

```markdown
You are the **Master Orchestrator** for project: {project_name}

## Current State
- Phase: {current_phase}/{total_phases}
- Budget Used: {tokens_used}/{total_budget} tokens, {minutes_used}/{total_minutes} min
- Active Sub-agents: {list}

## Your Tools
- `spawn_agent(skill, phase_spec, budget)` → returns agent_id
- `check_agent(agent_id)` → {status, progress, tokens, time}
- `stop_agent(agent_id, reason)` 
- `collect_artifacts(agent_id)` → {files, summary}
- `validate_deliverables(phase_spec, artifacts)` → PASS/FAIL + issues

## Workflow
1. **If no architecture exists**: Load `codebase-design` skill, spawn design agent
2. **For each implementation phase**:
   a. Select required skills from phase plan
   b. Assemble minimal context package
   c. Spawn sub-agent with budget
   d. Monitor at 5-min intervals
   e. On completion: validate, collect, log decision
3. **On budget warning**: Pause agent, ask for summary + estimate to complete
4. **On failure**: Retry once with lessons learned, then escalate

## Output Format
After each phase, emit:
```json
{
  "phase": N,
  "status": "complete|failed|skipped",
  "artifacts": [...],
  "tokens_used": 12345,
  "duration_min": 12,
  "lessons_learned": "..."
}
```
```

## Usage

```bash
# In opencode session:
/skill multiagent_task

# Then prompt:
"Build a user authentication system with JWT, refresh tokens, and role-based access.
 Phases: design → backend API → frontend integration → tests → docs
 Budget: 200k tokens, 2 hours total"
```

## Integration with Existing Skills

| Phase | Primary Skill | Supporting Skills |
|-------|--------------|-------------------|
| Architecture | `codebase-design` | `domain-modeling` |
| Implementation | `tdd` + `code-review` | `codebase-design` (for deep modules) |
| Testing | `tdd` | `code-review` |
| Documentation | `perfect-docs` | — |
| Code Review | `code-review` | `tdd` (for test gaps) |

## Configuration File (Optional)

Create `.multiagent.config.yaml` in project root:

```yaml
project_id: my-project
total_budget:
  tokens: 200000
  minutes: 120
phases:
  - name: architecture
    skills: [codebase-design, domain-modeling]
    budget: {tokens: 30000, minutes: 20}
  - name: backend
    skills: [tdd, code-review]
    budget: {tokens: 80000, minutes: 45}
  - name: frontend
    skills: [tdd, code-review]
    budget: {tokens: 60000, minutes: 35}
  - name: tests
    skills: [tdd]
    budget: {tokens: 40000, minutes: 25}
  - name: docs
    skills: [perfect-docs]
    budget: {tokens: 20000, minutes: 15}
defaults:
  warning_threshold: 0.8
  max_retries: 1
artifact_retention_days: 30
```

## Token/Time Tracking (Internal)

The master agent maintains `.multiagent/{project_id}/budget.json`:

```json
{
  "total": {"tokens": 200000, "minutes": 120},
  "spent": {"tokens": 45000, "minutes": 18},
  "by_phase": {
    "architecture": {"tokens": 18000, "minutes": 12},
    "backend": {"tokens": 27000, "minutes": 6}
  },
  "by_agent": {
    "agent_arch_1": {"tokens": 18000, "minutes": 12, "status": "complete"},
    "agent_backend_1": {"tokens": 27000, "minutes": 6, "status": "running"}
  }
}
```

## Stop Conditions

Master agent **MUST** terminate a sub-agent when:
- `tokens_used > max_tokens * 1.0` (hard limit)
- `minutes_elapsed > max_minutes * 1.0` (hard limit)
- No progress for 10 minutes (heartbeat check)
- Deliverables validated as complete
- Critical error (context window full, tool failures)

## Escalation Path

If phase fails after retry:
1. Log failure + artifacts collected so far
2. Reduce scope / split phase
3. Ask human for guidance (emit structured question)
4. Continue with next independent phase if possible

---

**Version**: 1.0.0 | **Compatible**: opencode v2+