# Templates

Read only the section you need.

## 1. Architecture doc (`docs/architecture.md`)

```markdown
# Architecture: {project/feature}

## Goal and constraints
- Goal: ...
- Stack: ...
- Hard constraints: ...

## Current state (existing mode only)
- Strengths to keep: ...
- Problems found (with file refs): ...

## Module map
| Module | Responsibility | Public interface | Depends on |
|--------|----------------|------------------|------------|

## Key decisions
- D1: {decision} - because {reason}

## Implementation plan (ordered)
1. {module/step} - tests first: {what to test}
2. ...
Parallelizable: {steps that are independent, or "none"}

## Risks / open questions
- ...
```

## 2. Approval summary (max 15 lines, shown to the user)

```
Architecture ready: docs/architecture.md
- Mode/size: {existing/M}
- Main idea: {2 lines}
- Modules: {list}
- Biggest decisions: {2-3 bullets}
- Plan: {N steps}, sub-agents: {none | where and why}
Approve, or tell me what to change?
```

## 3. Sub-agent brief

```markdown
# Task: {short title}

## Goal
{one paragraph, what "done" means}

## Inputs (read these, do not ask for more)
- docs/architecture.md (sections: {...})
- {file paths}

## Constraints
- Touch only: {paths}. Do not modify: {paths}.
- Follow skills: {tdd | code-review}
- Stop and report if blocked after 2 attempts.
- Keep effort proportional: aim for at most {N} files changed.

## Deliverable
- {files / tests that must exist and pass}
- Acceptance: {commands, e.g. `npm test`, `tsc --noEmit`}

## Return format (strict)
- Summary: max 10 lines
- Changed files: list
- Open issues: list or "none"
```

## 4. Reviewer sub-agent brief (fresh eyes)

```markdown
# Task: independent code review

Review the changes in {paths or `git diff {base}`} against docs/architecture.md using the code-review skill.
Do NOT edit code. Report findings only.

## Return format (strict)
For each finding: severity (critical|major|minor), file:line, problem, suggested fix (1-2 lines).
End with: overall verdict (pass | needs-fixes) and counts per severity.
Max 40 lines total.
```

## 5. decisions.md (one line each)

```
- {date} D{n}: {decision} - {reason} - {phase}
```

## 6. plan.md

```
Project: {name} | mode: {new|existing} | size: {S|M|L} | approval: {ask|auto}
- [x] Phase 0 triage
- [ ] Phase 1 architecture (approved: no)
- [ ] Phase 2 implement: step 1 ... step N
- [ ] Phase 3 review (round 0/2)
- [ ] Phase 4 docs
Sub-agents used: {none | name - reason - result}
```

## 7. Final report

```
Done: {what was built/changed}
Tests: {pass/fail, coverage if measured}
Review: {rounds run, critical/major fixed, minor remaining}
Decisions: {2-4 bullets}
Effort: phases run {..}, sub-agents {n, why}
```
