# AI-Augmented SDLC Framework
**GitHub Copilot · VS Code · IntelliJ · Spring Boot**

A complete multi-agent pipeline that takes a feature name and produces
fully implemented, tested, reviewed, documented Spring Boot code ending
in a pull request — triggered by one Copilot command.

---

## Quick Start

Open Copilot Chat, select `@orchestrator-agent`, and type:

```
@orchestrator-agent Task: implement employee-search-api
- Remember to follow the orchestration workflow as described in AGENTS.md
- Run subagents for each phase
```

That is the only command you need.

---

## Repository Structure

```
.
├── AGENTS.md                                   ← Global rules read by ALL agents automatically
├── standards/
│   └── engineering-standards.md               ← Team coding standards (agents enforce these)
├── plans/                                      ← Agent handoff files (auto-generated per run)
├── docs/                                       ← Generated documentation (auto-generated)
│
└── .github/
    ├── agents/                                 ← 10 specialist agents
    │   ├── orchestrator.agent.md               ← Pipeline coordinator — start here
    │   ├── repository-intelligence.agent.md    ← Phase 1
    │   ├── standards.agent.md                  ← Phase 2
    │   ├── planner.agent.md                    ← Phase 3
    │   ├── architect.agent.md                  ← Phase 4
    │   ├── java-dev.agent.md                   ← Phase 5
    │   ├── test.agent.md                       ← Phase 6a (parallel)
    │   ├── documentation.agent.md              ← Phase 6b (parallel)
    │   ├── review.agent.md                     ← Phase 7
    │   ├── retry.agent.md                      ← Phase 9 (only if needed)
    │   └── git.agent.md                        ← Phase 10
    │
    ├── skills/                                 ← 7 auto-loaded knowledge libraries
    │   ├── generate-springboot-api/SKILL.md
    │   ├── write-tests/SKILL.md
    │   ├── parse-swagger/SKILL.md
    │   ├── run-sonar-analysis/SKILL.md
    │   ├── generate-architecture-doc/SKILL.md
    │   ├── create-pull-request/SKILL.md
    │   └── read-confluence/SKILL.md
    │
    ├── prompts/
    │   └── implement-feature.prompt.md         ← /implement-feature slash command
    │
    └── workflows/
        └── ai-agent-quality-gate.yml           ← CI: build + test + sonar on every PR
```

---

## How Each Agent Works

### orchestrator-agent
**Model:** `claude-opus-4-6` · **infer:** `false` (only triggered by you)

The pipeline coordinator. You talk to this agent only. It never writes
code itself — it delegates every phase to a specialist via `runSubagent`.
Each subagent runs in complete context isolation, receiving only the
handoff file from the previous step via `#file:plans/...`.

---

### repository-intelligence-agent · Phase 1
**Model:** `gemini-2.0-flash` · **infer:** `true`

Scans your actual repository: package names, frameworks from `pom.xml`,
existing class naming patterns, test patterns, and whether shared components
like `GlobalExceptionHandler` already exist. Writes everything to
`plans/repository-context.md` so no downstream agent needs to rescan.

---

### standards-agent · Phase 2
**Model:** `claude-sonnet-4-5` · **infer:** `true`

Compares the repo scan against `standards/engineering-standards.md`.
Flags violations (e.g. field injection found) and missing components
(e.g. no `ApiResponse<T>`). Writes override instructions to
`plans/standards-check.md` that the java-dev-agent must follow.

---

### planner-agent · Phase 3
**Model:** `claude-opus-4-6` → `gpt-5` fallback · **infer:** `true`

Analyses the feature name and produces the full REST API design: endpoints,
HTTP methods, request/response fields with validation rules, business logic
rules, error scenarios, and an ordered component task list. Writes to
`plans/implementation-plan.md`. Has a **handoff button** to architect-agent.

---

### architect-agent · Phase 4
**Model:** `claude-opus-4-6` → `o3` fallback · **infer:** `true`

Produces exact class signatures for every component — all fields with JPA
and validation annotations, all method signatures with return types, all
class-level annotations. The java-dev-agent implements exactly this, making
no design decisions. Writes to `plans/architecture-design.md`.

---

### java-dev-agent · Phase 5
**Model:** `gpt-4.1` · **infer:** `true`

Implements every class in the architecture design with full business logic.
Enforces constructor injection, SLF4J logging, `@Transactional`, manual DTO
mapping, `ApiResponse<T>` on all endpoints, and specific exception classes.
Creates `GlobalExceptionHandler` and `ApiResponse<T>` only if missing.
Runs `mvn compile` and fixes errors before writing `plans/dev-handoff.md`.

---

### test-agent · Phase 6a (runs in parallel)
**Model:** `gpt-4.1` · **infer:** `true`

Writes JUnit 5 + Mockito unit tests for every service method and
`@WebMvcTest` integration tests for every controller endpoint. Checks
80% minimum coverage via `mvn jacoco:report`. Adds more tests if below
threshold. Writes `plans/test-handoff.md`.

---

### documentation-agent · Phase 6b (runs in parallel with test-agent)
**Model:** `claude-sonnet-4-5` · **infer:** `true`

Generates three documentation files from architecture + source:
- `docs/architecture.md` — component diagram + layer responsibility table
- `docs/api.md` — full endpoint reference with request/response JSON examples
- `docs/sequence-diagram.md` — ASCII request flow diagrams

Writes to `docs/` only. Never touches source or test files.

---

### review-agent · Phase 7
**Model:** `claude-opus-4-6` → `o3` fallback · **infer:** `true` · **read-only**

Reviews all generated files against 25+ checkpoints across architecture
compliance, code quality, security, and test quality. Writes findings to
`plans/review-report.md` with a CRITICAL / WARNING / INFO severity rating.

- CRITICAL issues → triggers retry-agent
- WARNING only → approved with minor fixes, proceeds to PR
- No issues → approved, proceeds to PR

---

### retry-agent · Phase 9 (only triggered on failure)
**Model:** `o3` → `claude-opus-4-6` fallback · **infer:** `true`

Reads exact error output, applies targeted fixes to source or test files,
reruns `mvn clean test`. Tracks attempts in `plans/retry-log.md`.
Hard limit of **3 attempts**. Stops and reports to user if still failing.

---

### git-agent · Phase 10
**Model:** `gpt-4.1` · **infer:** `false` (never auto-triggered)

Creates `feature/<n>` branch, stages all generated files, commits with a
conventional commit message, pushes, and opens a structured PR with coverage
summary and review verdict included in the PR description.

---

## Skills — How They Work

Skills live in `.github/skills/<n>/SKILL.md`. Copilot automatically loads
a skill when its `description` matches the current task. You never call
them manually — they are injected into agent context on demand.

| Skill | Loaded When |
|---|---|
| `generate-springboot-api` | java-dev-agent generates code |
| `write-tests` | test-agent writes tests |
| `parse-swagger` | A Swagger spec is provided as input |
| `run-sonar-analysis` | Quality gate runs |
| `generate-architecture-doc` | documentation-agent runs |
| `create-pull-request` | git-agent creates PR |
| `read-confluence` | A Confluence URL is provided |

You can also invoke any skill directly: type `/generate-springboot-api` in chat.

---

## Key Files Explained

### `AGENTS.md` (repo root)
Automatically read by every agent. Contains global architecture rules,
package conventions, prohibited patterns, and the handoff file protocol.
This is the single source of truth for all agent behaviour.

### `standards/engineering-standards.md`
The company coding standards document. `standards-agent` reads this to
audit the repo. `java-dev-agent` reads this to ensure all generated code
is compliant. Edit this file to change what agents enforce.

### `plans/` folder
Agent handoff files. Each agent writes output here; the next agent reads it.
This is how truly isolated subagents share context with each other.
Commit these for traceability or add `plans/` to `.gitignore` to exclude.

---

## Use Case Walkthrough: Employee Search API

This section shows exactly what happens when you run the pipeline.

### Trigger

In VS Code Copilot Chat, select `@orchestrator-agent` from the dropdown:

```
@orchestrator-agent Task: implement employee-search-api
- Remember to follow the orchestration workflow as described in AGENTS.md
- Run subagents for each phase
```

### What You See in Chat

```
[orchestrator] Starting pipeline: employee-search-api

► Phase 1 — repository-intelligence-agent
  Scanning pom.xml... root package: com.example.app
  Architecture: layered Spring Boot
  GlobalExceptionHandler: NOT FOUND
  ApiResponse wrapper: NOT FOUND
  ✓ Written: plans/repository-context.md

► Phase 2 — standards-agent
  Checking 12 standards rules...
  ✓ Service pattern: PASS
  ✗ GlobalExceptionHandler: MISSING — java-dev-agent must create
  ✗ ApiResponse wrapper: MISSING — java-dev-agent must create
  ✓ Written: plans/standards-check.md

► Phase 3 — planner-agent
  Designing REST API for employee-search-api...
  Endpoints: POST /employees, GET /{id}, GET /search, PUT /{id}, DELETE /{id}
  Components: 10 classes to create
  ✓ Written: plans/implementation-plan.md

► Phase 4 — architect-agent
  Designing class signatures...
  EmployeeController (5 methods), EmployeeServiceImpl (5 methods + 2 private)
  EmployeeRepository (3 custom queries), Employee entity, 2 DTOs, 2 exceptions
  ✓ Written: plans/architecture-design.md

► Phase 5 — java-dev-agent
  Generating Java files...
  ✓ EmployeeController.java
  ✓ EmployeeService.java
  ✓ EmployeeServiceImpl.java
  ✓ EmployeeRepository.java
  ✓ Employee.java
  ✓ EmployeeRequest.java
  ✓ EmployeeResponse.java
  ✓ EmployeeNotFoundException.java
  ✓ DuplicateEmailException.java
  ✓ GlobalExceptionHandler.java  [new]
  ✓ ApiResponse.java             [new]
  Running mvn compile... ✅ SUCCESS
  ✓ Written: plans/dev-handoff.md

► Phase 6 — test-agent + documentation-agent (parallel)

  [test-agent]
  Writing EmployeeServiceImplTest.java... 10 test cases
  Writing EmployeeControllerTest.java... 8 test cases
  Running mvn test... ✅ 18 passed
  Coverage: 91% ✅
  ✓ Written: plans/test-handoff.md

  [documentation-agent]
  ✓ Written: docs/architecture.md
  ✓ Written: docs/api.md
  ✓ Written: docs/sequence-diagram.md

► Phase 7 — review-agent
  Reviewing 11 source files + 2 test files...
  Architecture: ✅ PASS
  Code Quality: ⚠️ 1 warning (missing Javadoc on toResponse())
  Security: ✅ PASS
  Tests: ✅ PASS
  Verdict: APPROVED WITH MINOR FIXES
  ✓ Written: plans/review-report.md

► Phase 8 — Quality Gate
  mvn clean test... ✅ 18 passed
  mvn jacoco:check... ✅ 91% ≥ 80%
  → Proceeding to PR (no retry needed)

► Phase 10 — git-agent
  Branch: feature/employee-search-api
  Staged: 14 files (11 source + 2 tests + 1 docs)
  Committed: feat: implement employee-search-api
  Pushed: ✅
  PR created: ✅

✅ Pipeline Complete

  Feature:    employee-search-api
  PR:         https://github.com/org/repo/pull/42
  Branch:     feature/employee-search-api
  Files:      14 committed
  Coverage:   91%
  Review:     APPROVED WITH MINOR FIXES
  Retries:    0
```

### What Gets Created

**Source files:**
```
src/main/java/com/example/app/
  controller/EmployeeController.java
  service/EmployeeService.java
  service/impl/EmployeeServiceImpl.java
  repository/EmployeeRepository.java
  model/Employee.java
  model/dto/EmployeeRequest.java
  model/dto/EmployeeResponse.java
  exception/EmployeeNotFoundException.java
  exception/DuplicateEmailException.java
  exception/GlobalExceptionHandler.java
  common/ApiResponse.java
```

**Test files:**
```
src/test/java/com/example/app/
  service/impl/EmployeeServiceImplTest.java
  controller/EmployeeControllerTest.java
```

**Documentation:**
```
docs/
  architecture.md
  api.md
  sequence-diagram.md
```

### Review the PR

Open the PR. The description includes:
- Checklist of all files changed
- Test count and coverage %
- Review verdict from review-agent
- Steps to test locally

Merge when satisfied. The CI workflow (`ai-agent-quality-gate.yml`) runs
automatically on every PR to verify build + tests + sonar pass.

---

## Using Individual Agents

You don't have to run the full pipeline. Each agent works standalone:

```
# Just plan a feature — no code written
@planner-agent analyse the employee-leave-management feature

# Review existing code
@review-agent review all files in src/main/java/com/example/app/service/

# Write tests for existing code
@test-agent write tests for EmployeeServiceImpl.java

# Generate docs for existing feature
@documentation-agent generate docs from plans/architecture-design.md

# Create PR from current branch
@git-agent create PR for the current feature branch
```

---

## Customising for Your Team

### Change enforced standards
Edit `standards/engineering-standards.md`. Every agent reads this on every run.

### Change model per agent
Edit the `model:` field in any `.agent.md` frontmatter. Supports arrays
for fallback: `model: ['claude-opus-4-6', 'gpt-5']`

### Add a new agent
Create `.github/agents/<n>.agent.md` and add it as a phase in the orchestrator.

### Add a new skill
Create `.github/skills/<n>/SKILL.md`. Copilot auto-discovers all skill folders.

---

## Setup Requirements

### VS Code
- GitHub Copilot extension with Chat enabled
- VS Code 1.107+ (for `runSubagent` + multi-agent support)
- Copilot Pro+ / Business / Enterprise plan

### IntelliJ
- GitHub Copilot plugin (latest)
- Custom agents: public preview for JetBrains IDEs
- Copilot Business / Enterprise plan

### Repository
- `pom.xml` with JaCoCo plugin (see `run-sonar-analysis` skill for config)
- `SONAR_TOKEN` and `SONAR_HOST_URL` in GitHub repo secrets
- GitHub Actions enabled in repo settings

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent not in dropdown | Check file is in `.github/agents/` with `.agent.md` extension. Restart IDE. |
| runSubagent not firing | Ensure `runSubagent` is in `tools:` frontmatter. Include "Run subagents for each phase" in prompt. |
| Handoff file not found | Check previous agent wrote its confirmation message. Check `plans/` folder exists. |
| Build fails in CI | Set `SONAR_TOKEN` + `SONAR_HOST_URL` secrets. Verify JaCoCo is in `pom.xml`. |
| Coverage below 80% | retry-agent adds tests automatically. Or invoke `@test-agent` directly. |
| Retry limit reached | Manual fix required. Check `plans/retry-log.md` for exact remaining issues. |
