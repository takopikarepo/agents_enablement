---
name: implement-feature
description: >
  Triggers the full AI-SDLC pipeline for any Spring Boot feature.
  Invokes the orchestrator-agent which chains all 10 specialist agents.
  This is the single entry point for any new feature implementation.
mode: agent
tools:
  - runSubagent
  - read
  - githubRepo
---

# /implement-feature

Runs the complete AI-SDLC pipeline from feature name to pull request.

## Usage

```
/implement-feature <feature-name>
```

## Examples

```
/implement-feature employee-search-api
/implement-feature product-inventory-service
/implement-feature customer-notification-api
/implement-feature order-management-system
```

## What Runs

```
Phase 1:  repository-intelligence-agent  → plans/repository-context.md
Phase 2:  standards-agent                → plans/standards-check.md
Phase 3:  planner-agent                  → plans/implementation-plan.md
Phase 4:  architect-agent                → plans/architecture-design.md
Phase 5:  java-dev-agent                 → src/ files + plans/dev-handoff.md
Phase 6a: test-agent      ┐ parallel     → test files + plans/test-handoff.md
Phase 6b: documentation-agent ┘          → docs/
Phase 7:  review-agent                   → plans/review-report.md
Phase 8:  quality-gate (mvn test)        → pass/fail
Phase 9:  retry-agent (if failed, ≤3x)  → plans/retry-log.md
Phase 10: git-agent                      → branch + PR
```

---

@orchestrator-agent Task: implement {{feature-name}}
- Remember to follow the orchestration workflow as described in AGENTS.md
- Run subagents for each phase using runSubagent
- Write handoff files to plans/ between every phase
- Do not skip any phase
- Pass the relevant #file:plans/ reference to each subagent
