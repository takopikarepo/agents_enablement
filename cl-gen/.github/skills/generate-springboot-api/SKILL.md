---
name: generate-springboot-api
description: >
  Step-by-step scaffold guide for a complete Spring Boot REST API layer:
  entity, DTOs, repository, service interface, service implementation, controller.
  Auto-loaded when generating any new Spring Boot feature code.
---

# Generate Spring Boot API — Scaffold Guide

## Entity
```java
@Entity @Table(name = "<table>")
public class <Entity> {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Column(nullable = false) private String name;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "dept_id") private Department department;
    // constructors, getters, setters
}
```

## Repository
```java
public interface <Entity>Repository extends JpaRepository<<Entity>, Long> {
    boolean existsByEmail(String email);
    Optional<<Entity>> findByEmail(String email);
}
```

## Request DTO (validation required)
```java
public class <Entity>Request {
    @NotBlank(message = "Name required") private String name;
    @Email @NotBlank private String email;
    @Positive private BigDecimal salary;
    @NotNull private Long departmentId;
}
```

## Response DTO (never expose entity)
```java
public class <Entity>Response {
    private Long id; private String name; private String email;
    private BigDecimal salary; private String departmentName;
}
```

## Service Interface
```java
public interface <Entity>Service {
    <Entity>Response create(<Entity>Request r);
    <Entity>Response getById(Long id);
    List<<Entity>Response> getAll();
    <Entity>Response update(Long id, <Entity>Request r);
    void delete(Long id);
}
```

## Service Implementation
```java
@Service @RequiredArgsConstructor
public class <Entity>ServiceImpl implements <Entity>Service {
    private static final Logger log = LoggerFactory.getLogger(<Entity>ServiceImpl.class);
    private final <Entity>Repository repo;

    @Override @Transactional
    public <Entity>Response create(<Entity>Request r) {
        log.info("Creating <entity>: {}", r.getEmail());
        if (repo.existsByEmail(r.getEmail())) throw new Duplicate<Entity>Exception(r.getEmail());
        return toResponse(repo.save(toEntity(r)));
    }
    @Override
    public <Entity>Response getById(Long id) {
        return repo.findById(id).map(this::toResponse)
            .orElseThrow(() -> new <Entity>NotFoundException(id));
    }
    private <Entity>Response toResponse(<Entity> e) {
        <Entity>Response r = new <Entity>Response();
        r.setId(e.getId()); r.setName(e.getName()); return r;
    }
}
```

## Controller
```java
@RestController @RequestMapping("/api/v1/<entities>")
@RequiredArgsConstructor @Tag(name = "<Entity> API")
public class <Entity>Controller {
    private static final Logger log = LoggerFactory.getLogger(<Entity>Controller.class);
    private final <Entity>Service service;

    @PostMapping
    public ResponseEntity<ApiResponse<<Entity>Response>> create(@Valid @RequestBody <Entity>Request r) {
        return ResponseEntity.ok(ApiResponse.success(service.create(r)));
    }
    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<<Entity>Response>> getById(@PathVariable Long id) {
        return ResponseEntity.ok(ApiResponse.success(service.getById(id)));
    }
    @DeleteMapping("/{id}")
    public ResponseEntity<ApiResponse<Void>> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.ok(ApiResponse.success(null));
    }
}
```

## Checklist
- [ ] Entity has @Entity + @Table
- [ ] Request DTO has jakarta.validation annotations
- [ ] Response DTO has NO JPA annotations
- [ ] ServiceImpl uses @RequiredArgsConstructor (constructor injection)
- [ ] ServiceImpl has SLF4J logger
- [ ] Write methods have @Transactional
- [ ] Controller returns ApiResponse<T>
- [ ] Controller has @Valid on @RequestBody
