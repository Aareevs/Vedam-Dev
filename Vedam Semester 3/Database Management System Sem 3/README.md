# DBMS Sem 3

| File | Topic |
|---|---|
| DBMS_Lec1_Basics.sql | SQL basics |
| DBMS_Lec2_Queries.sql | Queries |
| DBMS_Lec3_JoinCmd.sql | Joins |
| DBMS_Lec4_SubQueries.sql | Subqueries |
| DBMS_Lec5_TableQues.sql | Table questions |
| DBMS_Lec6_CommonTableExpression_CTE.sql | CTEs |
| DBMS_Lec7_WindowFunctions.sql | Window functions |

## What's used in each lecture

Found by scanning the SQL files, so these are the commands that actually appear in the practice queries.

| Lecture | Commands / functions used in practice |
|---|---|
| **Lec 1 – Basics** | `CREATE DATABASE`, `USE`, `CREATE TABLE` (with `UNIQUE`), `INSERT INTO`; `SELECT`, `SELECT DISTINCT`; filtering with `WHERE`, `AND` / `OR` / `NOT`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`; `ORDER BY`, `LIMIT`; aggregates `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`; `GROUP BY` and `HAVING` (intro) |
| **Lec 2 – Queries** | `PRIMARY KEY`, `FOREIGN KEY`; heavy `GROUP BY` + `HAVING`; aggregates `COUNT`, `AVG`, `SUM`, `MAX` |
| **Lec 3 – Joins** | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `NATURAL JOIN`; `UNION` (to emulate full outer join); table/column aliases with `AS`; `ANY` / `ALL`; `SHOW` |
| **Lec 4 – Subqueries** | Subqueries inside `WHERE`; `IN` / `NOT IN`; `ANY` / `ALL`; aggregates inside subqueries (`AVG`, `MAX`, `MIN`); `GROUP BY` + `HAVING`, `LIMIT` |
| **Lec 5 – Table Questions** | Practice questions combining everything: `GROUP BY`, `HAVING`, `ORDER BY` + `LIMIT`, `JOIN`; aggregates `AVG`, `COUNT`, `MAX`, `MIN`, `SUM`; `ABS()`; lots of `AS` aliases |
| **Lec 6 – CTEs** | `WITH ... AS (...)` common table expressions (multiple CTEs), joined and aggregated (`AVG`, `COUNT`) with `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` |
| **Lec 7 – Window Functions** | `OVER (...)` with `PARTITION BY` and `ORDER BY`; ranking: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`; windowed aggregates `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`; `ROUND()`; CTEs combined with window functions |

**Progression:** single-table filtering → aggregation → joins → subqueries → CTEs → window functions.
