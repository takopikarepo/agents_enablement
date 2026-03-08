---
name: create-pull-request
description: >
  Commands and PR description template for creating git branches and pull
  requests for Spring Boot features. Auto-loaded when git-agent creates a PR.
---

# Create Pull Request

## Branch Naming
```
feature/<feature-name-kebab-case>
fix/<bug-description>
```

## Git Commands
```bash
git checkout -b feature/<name>
git add src/ docs/ plans/
git commit -m "feat: implement <name>

- Add <Entity>Controller with REST endpoints
- Add <Entity>ServiceImpl with business logic
- Add unit + integration tests: N tests, X% coverage
- Add architecture + API documentation

Closes #<issue>"
git push -u origin feature/<name>
```

## PR Description Template
```markdown
## Summary
<Feature summary>

## Changes
- [ ] <Entity>Controller.java
- [ ] <Entity>ServiceImpl.java
- [ ] <Entity>Repository.java + entity + DTOs
- [ ] Unit tests (N tests, X% coverage)
- [ ] Integration tests
- [ ] docs/architecture.md + docs/api.md

## Quality
- Tests: N passed, 0 failed | Coverage: X% ✅
- Review: <verdict>

## Test Locally
1. mvn clean test
2. mvn spring-boot:run
3. http://localhost:8080/swagger-ui.html

Closes #<issue>
```
