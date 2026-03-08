# AGENTS.md

This file is automatically read by every GitHub Copilot agent and coding agent
in this repository. All rules below are mandatory for every agent at all times.

---

## Project Overview

This is a **Spring Boot microservices** project.
- Language: Java 21
- Build: Maven
- Framework: Spring Boot 3.x

---

## Architecture Rules

- Pattern: Layered microservice
- Package layout (always follow this exactly):
  ```
  src/main/java/<root-package>/
    controller/
    service/
    service/impl/
    repository/
    model/
    model/dto/
    exception/
    config/
    common/
  ```
- Service pattern: Interface + Implementation always
  - `EmployeeService` (interface) + `EmployeeServiceImpl` (class)
- Exception handling: one `GlobalExceptionHandler` per service (`@RestControllerAdvice`)
- Logging: SLF4J only — `System.out.println` is strictly prohibited
- Validation: `jakarta.validation` annotations on all request DTOs
- Injection: constructor injection only — field `@Autowired` is prohibited
- All REST responses wrapped in `ApiResponse<T>`

---

## Technology Stack

- Java 21, Spring Boot 3.x, Maven
- Spring Data JPA, Spring Security (if applicable)
- JUnit 5 + Mockito for tests
- SLF4J for logging
- Swagger / OpenAPI 3 (`springdoc-openapi`)
- JaCoCo for coverage, SonarQube for quality

---

## Testing Rules

- Minimum coverage: **80%**
- Service tests: `@ExtendWith(MockitoExtension.class)`, mock all repos
- Controller tests: `@WebMvcTest` only — never `@SpringBootTest` for unit tests
- Every public method: at least 1 happy path + 1 failure path test
- Test class naming: `<ClassName>Test.java`

---

## Handoff File Protocol (CRITICAL)

Every agent MUST follow this protocol without exception:

1. READ the handoff file from `plans/` written by the previous agent
2. DO YOUR WORK based only on that file + the relevant source files
3. WRITE your output to your designated `plans/` file before finishing
4. NEVER skip writing your handoff file — the next agent depends on it

| Agent | Reads | Writes |
|---|---|---|
| repository-intelligence-agent | (repo scan) | `plans/repository-context.md` |
| standards-agent | `plans/repository-context.md` | `plans/standards-check.md` |
| planner-agent | `plans/repository-context.md` + `plans/standards-check.md` | `plans/implementation-plan.md` |
| architect-agent | `plans/implementation-plan.md` | `plans/architecture-design.md` |
| java-dev-agent | `plans/architecture-design.md` | `plans/dev-handoff.md` |
| test-agent | `plans/dev-handoff.md` | `plans/test-handoff.md` |
| review-agent | `plans/dev-handoff.md` + `plans/test-handoff.md` | `plans/review-report.md` |
| retry-agent | `plans/review-report.md` | `plans/retry-log.md` |
| documentation-agent | `plans/architecture-design.md` + `plans/dev-handoff.md` | `docs/` |
| git-agent | `plans/implementation-plan.md` | branch + PR |

---

## Agent Boundaries

| Agent | Can Edit | Cannot Edit |
|---|---|---|
| review-agent | nothing (read-only) | all files |
| documentation-agent | `docs/` only | `src/`, tests |
| git-agent | nothing (git ops only) | all files |
| standards-agent | nothing (read-only) | all files |
| retry-agent | `src/` and test files | `docs/`, `plans/` |

---

## Prohibited Patterns (enforce in all generated code)

| Prohibited | Use Instead |
|---|---|
| `System.out.println` | SLF4J logger |
| `@Autowired` on fields | Constructor injection + `@RequiredArgsConstructor` |
| Returning JPA entity from REST | Return DTO (`*Response`) |
| Empty catch blocks | Log + rethrow or throw specific exception |
| Magic numbers inline | Named constants |
| `new RuntimeException("msg")` | Specific custom exception class |
| SQL string concatenation | `@Query` with named parameters |
| ModelMapper | Manual DTO mapping in `toResponse()` / `toEntity()` |
