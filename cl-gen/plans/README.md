# plans/

Agent handoff files are written here during each pipeline run.

Each file is written by one agent and read by the next.
Do not manually edit these files while a pipeline is running.

## Handoff Chain

| File | Written By | Read By |
|---|---|---|
| `repository-context.md` | repository-intelligence-agent | standards-agent, planner-agent |
| `standards-check.md` | standards-agent | planner-agent, java-dev-agent |
| `implementation-plan.md` | planner-agent | architect-agent, git-agent |
| `architecture-design.md` | architect-agent | java-dev-agent, documentation-agent |
| `dev-handoff.md` | java-dev-agent | test-agent, review-agent, documentation-agent |
| `test-handoff.md` | test-agent | review-agent |
| `review-report.md` | review-agent | retry-agent, orchestrator-agent |
| `retry-log.md` | retry-agent | orchestrator-agent |

These files are auto-generated. You may commit them for traceability
or add `plans/` to `.gitignore` if you prefer not to track them.
