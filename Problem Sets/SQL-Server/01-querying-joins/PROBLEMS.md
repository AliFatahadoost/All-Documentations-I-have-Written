# SQL Server 01 — querying, joins and relational reasoning

**Read:** SQL_JOZVE-1.pdf, query/relational chapters; [T-SQL SELECT](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql), [JOIN](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins).

Use a disposable database with Customers, Orders, OrderItems, Products and Employees. Understand bag semantics, NULL logic, join cardinality, grouping, HAVING, EXISTS and anti-joins.

- **SQL-Q-01 (5 min):** Return customers with total order value, including customers with no orders. **Pass:** zero-order customers remain and totals are zero rather than missing.
- **SQL-Q-02 (7 min):** Find products that have never been ordered using both NOT EXISTS and LEFT JOIN anti-join. **Pass:** result sets match, including NULL edge cases.
- **SQL-Q-03 (8 min):** Find the second-highest distinct salary per department. **Pass:** ties are handled correctly and departments with fewer than two salaries are considered.
- **SQL-Q-04 (8 min):** Given duplicate rows on both sides, predict and then verify join output cardinality. **Pass:** explain why duplicates multiply rows.
- **SQL-Q-05 (10 min):** Write a report showing monthly revenue, order count and average order value for the last 12 months. **Pass:** month boundaries, empty months and decimal precision are handled deliberately.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
