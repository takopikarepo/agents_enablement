---
name: parse-swagger
description: >
  Guide for reading an OpenAPI 3 / Swagger spec and generating Spring Boot
  controller stubs, DTOs, and service interfaces from it.
  Auto-loaded when a Swagger spec is provided as feature input.
---

# Parse Swagger / OpenAPI 3

## Endpoint → Controller Method
```yaml
# Spec
paths:
  /employees:
    post:
      requestBody:
        content: { application/json: { schema: { $ref: '#/components/schemas/EmployeeRequest' } } }
      responses:
        '200': { content: { application/json: { schema: { $ref: '#/components/schemas/EmployeeResponse' } } } }
```
Maps to:
```java
@PostMapping
public ResponseEntity<ApiResponse<EmployeeResponse>> create(@Valid @RequestBody EmployeeRequest req)
```

## Schema → DTO
```yaml
components:
  schemas:
    EmployeeRequest:
      required: [name, email]
      properties:
        name: { type: string, minLength: 1 }
        email: { type: string, format: email }
        salary: { type: number, minimum: 0 }
```
Maps to:
```java
public class EmployeeRequest {
    @NotBlank private String name;
    @Email @NotBlank private String email;
    @PositiveOrZero private BigDecimal salary;
}
```

## OpenAPI → Java Type Mapping
| OpenAPI | Java |
|---|---|
| string | String |
| string + format: date | LocalDate |
| string + format: date-time | LocalDateTime |
| string + format: email | String + @Email |
| integer | Integer / Long |
| number | BigDecimal |
| boolean | Boolean |
| array | List<T> |

## Validation Mapping
| OpenAPI | Jakarta |
|---|---|
| required: true | @NotNull / @NotBlank |
| minLength: 1 | @NotBlank |
| minimum: 0 | @PositiveOrZero |
| minimum: 1 | @Positive |
| format: email | @Email |
| maxLength: N | @Size(max=N) |
