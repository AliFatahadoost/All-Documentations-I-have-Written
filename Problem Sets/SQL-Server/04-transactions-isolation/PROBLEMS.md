# SQL Server 04 — transactions, locking and isolation

**Read:** SQL_JOZVE-1.pdf; [Transactions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transactions-transact-sql), [Isolation levels](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql), [Deadlocks guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide).

Use two query sessions. Understand ACID, autocommit, explicit transactions, locks, blocking, dirty/non-repeatable/phantom reads, deadlocks, snapshot isolation and retry boundaries.

- **SQL-TX-01 (8 min):** Transfer funds between two accounts in a transaction. Force an error after the debit. **Pass:** rollback leaves both balances unchanged.
- **SQL-TX-02 (10 min):** Demonstrate dirty read under READ UNCOMMITTED and compare with READ COMMITTED. **Pass:** explain the observed blocking/visibility.
- **SQL-TX-03 (10 min):** Demonstrate non-repeatable read and phantom read using two sessions. **Pass:** distinguish the two phenomena.
- **SQL-TX-04 (12 min):** Create a deadlock with opposite lock acquisition order, capture the deadlock evidence and fix the access order. **Pass:** explain victim selection is not a correctness strategy.
- **SQL-TX-05 (12 min):** Implement retry handling for a transient deadlock without retrying non-transient validation errors. **Pass:** bounded retry with backoff and transaction restart.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
