# SQL Server 03 — T-SQL programming

**Read:** SQL_JOZVE-1.pdf; [Stored procedures](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/stored-procedures-database-engine), [TRY...CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql), [table-valued parameters](https://learn.microsoft.com/en-us/sql/relational-databases/tables/use-table-valued-parameters-database-engine).

Understand procedure parameters, output values, variable scope, table variables, temp tables, dynamic SQL, parameterization, error propagation and set-based operations.

- **SQL-TSQL-01 (7 min):** Write a stored procedure with required input validation and an output parameter. **Pass:** valid and invalid calls return predictable results.
- **SQL-TSQL-02 (8 min):** Implement a procedure that accepts a list of IDs using a table-valued parameter. **Pass:** handles empty and duplicate input IDs.
- **SQL-TSQL-03 (10 min):** Replace a cursor-based row operation with a set-based UPDATE. **Pass:** same result with fewer procedural operations; explain NULL handling.
- **SQL-TSQL-04 (10 min):** Build safe dynamic SQL with sp_executesql and parameters. **Pass:** user-supplied values are parameters, not concatenated SQL.
- **SQL-TSQL-05 (12 min):** Implement an upsert-like operation with correct concurrency behavior and a unique constraint. **Pass:** concurrent duplicate attempts cannot create duplicate business keys.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
