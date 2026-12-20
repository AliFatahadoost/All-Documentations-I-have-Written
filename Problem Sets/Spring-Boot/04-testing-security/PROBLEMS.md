# Spring Boot 04 — testing and security

**Read:** SpringBoot.docx; [Spring Security](https://docs.spring.io/spring-security/reference/), [Spring Boot testing](https://docs.spring.io/spring-boot/reference/testing/).

- **SPR-TEST-01 (8 min):** Unit-test a service with Mockito, including success and repository failure. **Pass:** verify behavior and avoid testing private methods.
- **SPR-TEST-02 (10 min):** Write a MockMvc test for validation and exception handling. **Pass:** asserts status, headers and JSON fields.
- **SPR-TEST-03 (10 min):** Configure two roles and protect endpoints with authorization rules. **Pass:** anonymous, low-privilege and authorized requests behave correctly.
- **SPR-TEST-04 (12 min):** Write an integration test using a disposable test database and rollback/cleanup strategy. **Pass:** tests are repeatable and do not depend on production data.
- **SPR-TEST-05 (12 min):** Diagnose a security misconfiguration that permits an unintended endpoint. **Pass:** add a regression test proving access is denied.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
