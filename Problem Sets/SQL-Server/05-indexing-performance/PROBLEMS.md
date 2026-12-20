# SQL Server 05 — indexing and query performance

**Read:** SQL_JOZVE-1.pdf; [Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes), [Execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans), [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store).

Understand clustered/nonclustered indexes, key versus included columns, selectivity, sargability, statistics, scans/seeks/lookups, join algorithms, memory grants and actual versus estimated plans.

- **SQL-PERF-01 (8 min):** Capture an actual execution plan for a selective lookup before and after adding an index. **Pass:** explain plan changes and logical reads.
- **SQL-PERF-02 (8 min):** Rewrite a non-sargable date predicate into a range predicate. **Pass:** compare plan and result equivalence.
- **SQL-PERF-03 (10 min):** Design a covering index for a report query. **Pass:** justify key order and INCLUDE columns; discuss write overhead.
- **SQL-PERF-04 (12 min):** Diagnose an implicit conversion or parameter-sensitive plan from plan warnings and runtime evidence. **Pass:** identify root cause rather than blindly adding indexes.
- **SQL-PERF-05 (12 min):** Use Query Store or DMVs to identify an expensive query in a lab database and propose one measured improvement. **Pass:** provide before/after logical reads and elapsed time with caveats.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
