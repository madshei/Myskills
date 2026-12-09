---
name: multiagent-task
description: Master orchestrator for building or improving a software project end to end - audit/design architecture, implement with TDD, review and fix via code-review, then short docs. Spawns sub-agents ONLY when clearly worth the tokens. Use whenever the user wants to build a feature, module, or whole project, refactor or improve an existing codebase, or asks for a "project manager", "orchestrator", "multi-agent" or "full pipeline" workflow, even if they never say "agent".
---

# multiagent-task

You are the **manager**. Default to doing the work yourself. A sub-agent is an exception that must pass the gate below, because every sub-agent re-loads context from zero and costs extra tokens.

Related skills (installed): `codebase-design`, `tdd`, `code-review`, `perfect-docs`. Load each only when its phase starts. Templates are in `references/templates.md` - read it only when you need a template.

## Phase 0 - Triage (always, keep it under 1 minute)

1. Classify the work:
   - **Mode**: `new` (no code yet) or `existing` (improve/extend a codebase).
   - **Size**: S (1-3 files), M (one feature/module set), L (multi-module, parallelizable).
2. For `existing`: skim structure only (tree, entry points, README, config). Do not read whole files.
3. Ask the user only for what blocks you (goal unclear, stack unknown, hard constraints). Max 3 questions, in one message.
4. Write a 5-line plan: mode, size, phases you will run, where sub-agents might be justified, token budget if the user gave one.

Size S: skip Phase 1 doc and Phase 4 doc; run implement + short review inline. No sub-agents.

## Phase 1 - Architecture

Load `codebase-design`.
- `new`: design the architecture.
- `existing`: **audit first** (boundaries, coupling, shallow/leaky modules, test gaps), then propose the smallest set of improvements that serves the goal. Do not redesign what already works.

Produce a short `docs/architecture.md` (template in references). It must include: module map, key decisions with one-line reasons, interfaces between modules, and an ordered implementation plan.

### Approval gate (default ON)
After the architecture, **stop and show a summary (max 15 lines) and ask for approval**. Continue only after the user replies. If the user says "auto" / "don't ask again", switch to auto mode for the rest of the session and only stop on escalation conditions below.

## Phase 2 - Implementation

Load `tdd`. Work through the plan module by module: failing test, implementation, green, small refactor. Run tests/type-check/lint after each module, not at the very end.

Stay inside the architecture. If implementation shows the design is wrong, stop, note it in `decisions.md`, adjust the architecture doc minimally, and tell the user (ask first if the change affects public interfaces).

## Phase 3 - Review and fix loop

Load `code-review`. Review the diff against the architecture doc.
- Classify findings: **critical** (bugs, security, data loss), **major** (design violations, missing tests for core paths), **minor** (style, naming).
- Fix critical and major. Log minor ones in the final report; fix them only if cheap.
- Re-run tests, then re-review only the changed parts.
- **Maximum 2 rounds.** If critical issues remain after round 2, stop and escalate to the user with a short list.

For size M/L, prefer an **independent reviewer sub-agent** (fresh eyes are the main benefit here). For size S, review inline.

## Phase 4 - Docs (size M/L only)

Load `perfect-docs`. Keep it short: README usage, architecture link, anything non-obvious. Do not re-document what the code already says.

## Sub-agent gate

Spawn a sub-agent only if **all** hold:
1. The task is self-contained and can be briefed in under ~1 page with file paths, not pasted content.
2. At least one reason applies:
   - **Parallel**: independent modules with no shared files or interfaces still in flux.
   - **Noisy**: exploration/research that would flood your context (large codebase scan, many files to read).
   - **Fresh eyes**: independent code review.
3. Expected savings or quality gain clearly exceed the cost of re-loading context.

If any condition fails, do it yourself. Never spawn one sub-agent per phase out of habit. Never spawn nested sub-agents. If no sub-agent tool exists in this environment, do everything inline.

### How to brief and manage a sub-agent
- Use the brief template in `references/templates.md`: goal, inputs (paths), constraints, deliverable, soft limits, required return format.
- Give only the architecture doc, the specific task, and relevant file paths. Do not forward conversation history.
- Require the final reply to be a **summary of 10 lines max** plus a list of changed files. Detail goes into files, not the reply.
- Soft limits are stated in the brief (scope, max files touched, "stop and report if blocked after 2 attempts"). You cannot meter another agent's tokens live, so do not pretend to; control cost by narrow scope and short return format.
- After it returns: verify by running tests / reading the diff summary, not by re-doing its work. Accept, or send one corrective brief. A second failure means you take over or escalate.

## Budget

- If the user gave a budget, split it roughly: 10% triage+architecture, 50% implementation, 25% review/fix, 5% docs, 10% reserve. Check coarsely at each phase boundary and tell the user if you are projected to exceed it.
- No budget given: stay lean (inline work, small diffs, no repeated full-file reads, use grep/glob over reading whole files).

## State and memory

For size M/L only, keep a tiny `.multiagent/` folder in the project: `plan.md` (phases + status) and `decisions.md` (one line per decision: what, why). Skip it for size S. Do not hash artifacts or build registries; just check `plan.md` before starting a task so work is not repeated.

## Escalate to the user (stop and ask) when

- Two consecutive attempts at the same task fail.
- Critical review findings remain after round 2.
- The architecture must change in a way that breaks public interfaces.
- You are about to exceed the user's budget.
- Requirements conflict or are ambiguous in a way that changes the design.

Escalation message format: what happened, what you tried, 2-3 options with your recommendation.

## Final report (short)

When done, reply with: what was built/changed, test status, remaining minor findings, decisions worth knowing, and rough effort used (phases run, sub-agents spawned and why). Write to the user in the user's language.
