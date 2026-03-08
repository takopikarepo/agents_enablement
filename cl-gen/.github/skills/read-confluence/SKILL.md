---
name: read-confluence
description: >
  Guide for fetching Confluence pages and extracting requirements, acceptance
  criteria, and API specs for use in feature planning.
  Auto-loaded when a Confluence URL or page title is provided as input.
---

# Read Confluence

## Fetch via REST API
```bash
curl -u <email>:<api-token> \
  "https://<org>.atlassian.net/wiki/rest/api/content/<id>?expand=body.storage" \
  | jq '.body.storage.value'
```

## Extract from Page Content

### User Stories → Endpoints
`As a <role>, I want to <action>` → define REST endpoint + service method

### Acceptance Criteria → Tests
```
Given <context> / When <action> / Then <result>
```
→ each criterion becomes one test case

### Tables → DTO fields
| Field | Type | Required | Validation |
→ map directly to Request DTO with jakarta.validation

## Output Summary Format
```markdown
## Requirements from Confluence: <Page Title>
### User Stories
1. As an HR manager, I want to search employees by name

### Acceptance Criteria
- Email must be unique
- Salary must be positive

### API from Confluence
| Method | Path | Description |
|---|---|---|
| POST | /api/v1/employees | Create |
```
Append to or include in `plans/implementation-plan.md`.
