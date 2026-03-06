# Test Coverage Analysis

## Current State

**This project has zero test coverage.** There are no test files, no test directories, and no test dependencies configured in any of the three modules (`api`, `service`, `app`). The Spring Boot parent POM provides `spring-boot-starter-test` transitionally, but it is not explicitly declared and no tests exist.

## Architecture Overview

```
HTTP GET /api/echo/{message}
    → EchoApi (REST Controller, api module)
        → EchoService (interface, api module)
            → DefaultEchoService (service module)
                → EchoRepository (interface, service module)
                    → DefaultEchoRepository (app module)
                        → returns "Echo message from Repository: " + input
```

## Recommended Test Improvements

### Priority 1: Unit Tests (highest value, lowest effort)

#### 1. `DefaultEchoService` unit test (service module)
- **Why:** This is the core business logic class. It orchestrates the repository call and constructs the `EchoMessage` response with two messages.
- **What to test:**
  - `echo()` returns an `EchoMessage` with exactly 2 messages
  - First message comes from the repository
  - Second message is prefixed with `"Echo message from Service: "`
  - Null/empty input handling (currently unguarded)
- **How:** Mock `EchoRepository` with Mockito, verify the output `EchoMessage` contents.

#### 2. `DefaultEchoRepository` unit test (app module)
- **Why:** Validates the data-access layer contract.
- **What to test:**
  - `echo()` returns a string prefixed with `"Echo message from Repository: "`
  - Input is correctly appended to the output
  - Null input handling (currently unguarded — `"Echo message from Repository: null"`)

#### 3. `EchoMessage` unit test (api module)
- **Why:** The DTO has lazy-initialization logic in `getMessages()` that could break silently.
- **What to test:**
  - `getMessages()` returns an empty list (not null) when no messages are set
  - `getMessages()` returns the same list instance on repeated calls (lazy init only runs once)
  - `setMessages()` replaces the list correctly
  - JSON serialization/deserialization with Jackson (verify `@JsonIgnoreProperties` works)

### Priority 2: Controller / Integration Tests (medium effort, high value)

#### 4. `EchoApi` controller test (api module)
- **Why:** Validates the REST endpoint contract — URL mapping, HTTP method, path variable binding, and response format.
- **What to test:**
  - `GET /echo/{message}` returns 200 with correct JSON body
  - Path variable is correctly passed to the service
  - Response content type is `application/json`
- **How:** Use `@WebMvcTest(EchoApi.class)` with `MockMvc` and a mocked `EchoService`.

#### 5. Spring Boot application context test (app module)
- **Why:** Verifies that the Spring context loads successfully and all beans are wired correctly across modules.
- **What to test:**
  - Application context starts without errors
  - All beans (`EchoApi`, `DefaultEchoService`, `DefaultEchoRepository`) are present
- **How:** Use `@SpringBootTest` on `ShareCarApp`.

### Priority 3: Edge Cases and Robustness (currently unguarded)

#### 6. Null and edge-case input handling
- **Why:** None of the classes guard against null input. Passing `null` through the chain produces `"Echo message from Repository: null"` and `"Echo message from Service: null"` — likely unintended.
- **What to test/fix:**
  - Null path variables (Spring may reject these at the controller level, but this should be verified)
  - Empty string input
  - Very long strings
  - Special characters (URL-encoded values in the path)

### Priority 4: End-to-End Integration Test

#### 7. Full stack integration test
- **Why:** Validates the entire request/response flow through all three modules.
- **What to test:**
  - Send HTTP request to `GET /api/echo/hello`
  - Verify response contains both repository and service messages
- **How:** Use `@SpringBootTest(webEnvironment = RANDOM_PORT)` with `TestRestTemplate`.

## Setup Required

To enable testing, the following dependencies should be added to the module POMs:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Test directories need to be created:
- `api/src/test/java/com/cognizant/sharecar/api/`
- `service/src/test/java/com/cognizant/sharecar/service/`
- `app/src/test/java/com/cognizant/sharecar/`

## Summary Table

| # | Test | Module | Type | Priority | Effort |
|---|------|--------|------|----------|--------|
| 1 | DefaultEchoService | service | Unit | High | Low |
| 2 | DefaultEchoRepository | app | Unit | High | Low |
| 3 | EchoMessage | api | Unit | High | Low |
| 4 | EchoApi controller | api | MockMvc | Medium | Medium |
| 5 | Application context | app | Integration | Medium | Low |
| 6 | Null/edge-case inputs | all | Unit | Medium | Low |
| 7 | Full stack E2E | app | Integration | Lower | Medium |
