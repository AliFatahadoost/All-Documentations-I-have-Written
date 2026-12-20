# Spring Boot 02 — REST APIs and validation

**Read:** SpringBoot.docx; [Spring MVC REST](https://docs.spring.io/spring-framework/reference/web/webmvc.html), [Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html).

- **SPR-API-01 (8 min):** Implement CRUD endpoints for a small resource using DTOs. **Pass:** correct HTTP methods and status codes; entity is not exposed directly.
- **SPR-API-02 (8 min):** Add request validation for required fields, length and numeric range. **Pass:** invalid requests return structured 400 responses.
- **SPR-API-03 (10 min):** Implement centralized exception handling with @ControllerAdvice. **Pass:** validation, not-found and unexpected errors have distinct response shapes.
- **SPR-API-04 (10 min):** Add pagination, sorting and filtering to a list endpoint. **Pass:** bounds are validated and stable ordering is guaranteed.
- **SPR-API-05 (12 min):** Write an integration test for create → retrieve → update → delete. **Pass:** test asserts response codes and response bodies, not just HTTP 200.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
