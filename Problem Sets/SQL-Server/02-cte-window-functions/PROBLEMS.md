# SQL Server 02 — CTEs, recursion and window functions

**Read:** SQL_JOZVE-1.pdf; [CTE](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql), [OVER clause](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql).

Understand logical query processing, CTE scope, recursive anchor/member, window partition/order/frame, ranking, offsets and running aggregates.

- **SQL-WIN-01 (7 min):** Rank employees by salary within each department using ROW_NUMBER, RANK and DENSE_RANK. **Pass:** explain tie behavior.
- **SQL-WIN-02 (8 min):** Return each customer's latest order and previous order date using ROW_NUMBER and LAG. **Pass:** deterministic ordering when timestamps tie.
- **SQL-WIN-03 (10 min):** Build an employee hierarchy using a recursive CTE, returning depth and full path. **Pass:** handles root nodes and detects/prevents cycles in the test data.
- **SQL-WIN-04 (10 min):** Calculate a running total and a 7-row moving average. **Pass:** explicitly choose ROWS/RANGE frame and explain its consequence.
- **SQL-WIN-05 (12 min):** For each product, return the top three sales months, including ties. **Pass:** correct partitioning and tie semantics.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
