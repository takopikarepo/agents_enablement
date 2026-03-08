# Engineering Standards

Read by `standards-agent` to audit the repo and by `java-dev-agent` to enforce
standards when generating code.

---

## 1. Architecture

**Mandatory layered microservice structure:**
```
controller/     — REST only, no business logic
service/        — Interfaces only
service/impl/   — Business logic, @Transactional on writes
repository/     — JPA interfaces extending JpaRepository
model/          — JPA entities (@Entity)
model/dto/      — *Request (input), *Response (output)
exception/      — Custom exceptions + GlobalExceptionHandler
common/         — ApiResponse<T>, shared constants
config/         — Spring config classes
```

---

## 2. Service Pattern

```java
// Interface (in service/)
public interface EmployeeService {
    EmployeeResponse create(EmployeeRequest request);
    EmployeeResponse getById(Long id);
    List<EmployeeResponse> search(String name, String dept);
    EmployeeResponse update(Long id, EmployeeRequest request);
    void delete(Long id);
}

// Implementation (in service/impl/)
@Service
@RequiredArgsConstructor
public class EmployeeServiceImpl implements EmployeeService {
    private static final Logger log = LoggerFactory.getLogger(EmployeeServiceImpl.class);
    private final EmployeeRepository employeeRepository;

    @Override
    @Transactional
    public EmployeeResponse create(EmployeeRequest request) {
        log.info("Creating employee: {}", request.getEmail());
        // ...
    }
}
```

---

## 3. Dependency Injection

```java
// ✅ CORRECT — constructor injection
@Service
@RequiredArgsConstructor
public class EmployeeServiceImpl implements EmployeeService {
    private final EmployeeRepository employeeRepository;
}

// ❌ PROHIBITED — field injection
@Autowired
private EmployeeRepository employeeRepository;
```

---

## 4. REST API Conventions

- Base path: `/api/v1/<resource>` (plural, lowercase, hyphens)
- All responses wrapped: `ApiResponse<T>`
- All `@RequestBody` params annotated with `@Valid`
- HTTP status codes:
  - `200` success, `400` validation, `404` not found, `409` conflict, `500` server error

---

## 5. DTO Rules

```java
// Request DTO — validation annotations mandatory
public class EmployeeRequest {
    @NotBlank(message = "Name is required")
    private String name;

    @Email @NotBlank
    private String email;

    @Positive
    private BigDecimal salary;

    @NotNull
    private Long departmentId;
}

// Response DTO — never expose entity or JPA fields
public class EmployeeResponse {
    private Long id;
    private String name;
    private String email;
    private BigDecimal salary;
    private String departmentName;
}
```

Manual mapping only — no ModelMapper:
```java
private EmployeeResponse toResponse(Employee e) {
    EmployeeResponse r = new EmployeeResponse();
    r.setId(e.getId());
    r.setName(e.getName());
    // ...
    return r;
}
```

---

## 6. Exception Handling

```java
// Custom exception
public class EmployeeNotFoundException extends RuntimeException {
    public EmployeeNotFoundException(Long id) {
        super("Employee not found: " + id);
    }
}

// Global handler (one per microservice)
@RestControllerAdvice
public class GlobalExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleNotFound(EmployeeNotFoundException ex) {
        log.error("Not found: {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ApiResponse.error(ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse<Void>> handleValidation(MethodArgumentNotValidException ex) {
        String msg = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> e.getField() + ": " + e.getDefaultMessage())
            .collect(Collectors.joining(", "));
        return ResponseEntity.badRequest().body(ApiResponse.error(msg));
    }
}
```

---

## 7. ApiResponse Wrapper

```java
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;

    public static <T> ApiResponse<T> success(T data) {
        ApiResponse<T> r = new ApiResponse<>();
        r.success = true; r.data = data; return r;
    }

    public static <T> ApiResponse<T> error(String message) {
        ApiResponse<T> r = new ApiResponse<>();
        r.success = false; r.message = message; return r;
    }
}
```

---

## 8. Testing

- JUnit 5 + Mockito
- Service tests: `@ExtendWith(MockitoExtension.class)`
- Controller tests: `@WebMvcTest(<Controller>.class)`
- Coverage minimum: **80% lines**
- Every method: happy path + at least 1 failure path

---

## 9. SonarQube Quality Gate

- 0 Bugs, 0 Vulnerabilities, 0 Critical code smells
- Coverage ≥ 80%
- Duplications < 3%

---

## 10. Prohibited Patterns

```
System.out.println          → use SLF4J
@Autowired on field         → use constructor injection
Return @Entity from REST    → use *Response DTO
Empty catch block           → log or rethrow
SQL string concat           → use @Query params
ModelMapper                 → manual toResponse()
new RuntimeException        → use named exception class
```
