# Spring Boot 03 — persistence and transactions

**Read:** SpringBoot.docx; [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/), [Declarative transactions](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html).

- **SPR-DATA-01 (8 min):** Map a parent-child relationship and fetch the required data without exposing lazy-loading failures. **Pass:** explain owning side and fetch behavior.
- **SPR-DATA-02 (10 min):** Implement repository methods using derived query names and a custom query. **Pass:** correct filtering and pagination.
- **SPR-DATA-03 (10 min):** Implement a service operation with @Transactional that updates two related records. Force an exception. **Pass:** both updates roll back.
- **SPR-DATA-04 (12 min):** Diagnose an N+1 query using SQL logs and repair with an appropriate fetch strategy. **Pass:** query count decreases without returning duplicate parent rows.
- **SPR-DATA-05 (12 min):** Implement optimistic locking for concurrent updates. **Pass:** stale update is detected and handled deliberately.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
