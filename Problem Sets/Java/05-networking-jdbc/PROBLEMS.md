# Java 05 — networking and JDBC

**Read:** Java Documentation.docx; [Java networking](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/package-summary.html), [JDBC tutorial](https://docs.oracle.com/javase/tutorial/jdbc/).

- **JAVA-NET-01 (8 min):** Write a TCP echo client using Socket with timeouts and try-with-resources. **Pass:** handles server unavailable and clean EOF.
- **JAVA-NET-02 (12 min):** Write a multi-client echo server using ExecutorService. **Pass:** concurrent clients do not block one another and the executor shuts down cleanly.
- **JAVA-NET-03 (8 min):** Connect to SQL Server using JDBC and run a parameterized SELECT. **Pass:** no SQL string concatenation for user values; resources close correctly.
- **JAVA-NET-04 (10 min):** Insert a batch of records inside a transaction and roll back if one operation fails. **Pass:** database contains either all intended rows or none.
- **JAVA-NET-05 (12 min):** Implement a small DAO with create/find/update/delete and map SQL NULL correctly. **Pass:** tests cover missing row, null column and duplicate key.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
