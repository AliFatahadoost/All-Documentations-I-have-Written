# Spring Boot 01 — dependency injection and beans

**Read:** SpringBoot.docx; [Spring IoC container](https://docs.spring.io/spring-framework/reference/core/beans.html), [Java-based configuration](https://docs.spring.io/spring-framework/reference/core/beans/java.html).

- **SPR-DI-01 (7 min):** Create a Boot application with one @Service and inject it through constructor injection. **Pass:** context starts and no field injection is used.
- **SPR-DI-02 (8 min):** Register two implementations of one interface and select with @Qualifier. **Pass:** correct implementation is injected and ambiguity is explained.
- **SPR-DI-03 (10 min):** Define a @Configuration class with two @Bean methods and explicit dependency wiring. **Pass:** singleton behavior is demonstrated and bean lifecycle is explained.
- **SPR-DI-04 (10 min):** Use @Profile to load different implementations for dev and prod. **Pass:** active profile changes the bean without conditional logic in business code.
- **SPR-DI-05 (12 min):** Diagnose a circular dependency in a small sample and refactor the design to remove it. **Pass:** application context starts and dependency direction is justified.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
