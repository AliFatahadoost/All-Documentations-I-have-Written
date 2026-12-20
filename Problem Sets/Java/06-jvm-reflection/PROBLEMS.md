# Java 06 — JVM basics and reflection

**Read:** Java Documentation.docx; [JVM specification](https://docs.oracle.com/javase/specs/jvms/se25/html/), [Reflection API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/package-summary.html).

- **JAVA-JVM-01 (8 min):** Use javap to inspect bytecode for a small method with a loop and object creation. **Pass:** identify local variables, branches and invocation instructions at a high level.
- **JAVA-JVM-02 (8 min):** Write a reflection utility that lists declared fields, methods, constructors and modifiers. **Pass:** distinguish declared members from inherited public members.
- **JAVA-JVM-03 (10 min):** Load a class by name and invoke a method reflectively with argument validation. **Pass:** handle class-not-found, method-not-found and invocation exceptions clearly.
- **JAVA-JVM-04 (10 min):** Demonstrate reference equality versus value equality and observe object identity/hash behavior. **Pass:** explain why identity hash is not a memory address contract.
- **JAVA-JVM-05 (12 min):** Diagnose a memory-retention issue caused by an unbounded static collection. **Pass:** explain reachability and demonstrate a bounded/weak-reference alternative where appropriate.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
