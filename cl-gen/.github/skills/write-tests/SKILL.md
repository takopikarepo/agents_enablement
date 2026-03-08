---
name: write-tests
description: >
  Templates and patterns for JUnit 5 + Mockito unit tests for service classes
  and @WebMvcTest integration tests for controllers. Auto-loaded when writing
  or reviewing Spring Boot test code.
---

# Write Spring Boot Tests

## Service Unit Test Template
```java
@ExtendWith(MockitoExtension.class)
class <Entity>ServiceImplTest {
    @Mock private <Entity>Repository repo;
    @InjectMocks private <Entity>ServiceImpl service;

    @Test @DisplayName("create() — success")
    void create_success() {
        // given
        <Entity>Request req = buildRequest();
        <Entity> saved = buildEntity();
        when(repo.existsByEmail(req.getEmail())).thenReturn(false);
        when(repo.save(any())).thenReturn(saved);
        // when
        <Entity>Response result = service.create(req);
        // then
        assertNotNull(result);
        assertEquals(saved.getId(), result.getId());
        verify(repo).save(any());
    }

    @Test @DisplayName("create() — throws on duplicate email")
    void create_duplicate_throws() {
        when(repo.existsByEmail(any())).thenReturn(true);
        assertThrows(Duplicate<Entity>Exception.class, () -> service.create(buildRequest()));
        verify(repo, never()).save(any());
    }

    @Test @DisplayName("getById() — throws NotFoundException when missing")
    void getById_notFound_throws() {
        when(repo.findById(99L)).thenReturn(Optional.empty());
        assertThrows(<Entity>NotFoundException.class, () -> service.getById(99L));
    }

    @Test @DisplayName("delete() — throws when not found")
    void delete_notFound_throws() {
        when(repo.existsById(99L)).thenReturn(false);
        assertThrows(<Entity>NotFoundException.class, () -> service.delete(99L));
    }

    private <Entity>Request buildRequest() { /* populate fields */ return new <Entity>Request(); }
    private <Entity> buildEntity() { <Entity> e = new <Entity>(); e.setId(1L); return e; }
}
```

## Controller Integration Test Template
```java
@WebMvcTest(<Entity>Controller.class)
class <Entity>ControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean <Entity>Service service;
    @Autowired ObjectMapper objectMapper;

    @Test @DisplayName("POST — 200 on success")
    void create_success() throws Exception {
        when(service.create(any())).thenReturn(buildResponse());
        mockMvc.perform(post("/api/v1/<entities>")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(buildRequest())))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.id").exists());
    }

    @Test @DisplayName("POST — 400 on invalid input")
    void create_invalid_returns400() throws Exception {
        mockMvc.perform(post("/api/v1/<entities>")
                .contentType(MediaType.APPLICATION_JSON).content("{}"))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.success").value(false));
    }

    @Test @DisplayName("GET /{id} — 404 when not found")
    void getById_notFound_returns404() throws Exception {
        when(service.getById(99L)).thenThrow(new <Entity>NotFoundException(99L));
        mockMvc.perform(get("/api/v1/<entities>/99"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.success").value(false));
    }
}
```

## Rules
- Service tests: `@Mock` + `@InjectMocks` — never `@SpringBootTest`
- Controller tests: `@WebMvcTest` + `@MockBean` — never `@SpringBootTest`
- Every method: 1 happy path + 1 failure test minimum
- Use `@DisplayName` on every test
- Check `jsonPath("$.success")` in every controller assertion
