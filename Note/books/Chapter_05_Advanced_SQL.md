# Chapter 5: Advanced SQL (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 183 – 232 | **Style:** Easy vocabulary, crystal-clear code examples, diagrams, and exam cheat sheets  

---

## 5.1 Accessing SQL from a Programming Language

SQL is awesome for querying data, **but** SQL alone cannot build a web button, send an email, print a receipt, or run complex AI code. Real apps therefore combine a **host programming language** (Java, Python, C/C++) with SQL in two main ways:
1. **Dynamic SQL (API libraries like JDBC, ODBC, Python DB-API):** Your program connects to the database at runtime and sends SQL strings over the network.
2. **Embedded SQL:** You write SQL commands right inside your C code (`EXEC SQL ...`), and a special preprocessor translates them before compiling.

---

### 5.1.1 JDBC (Java Database Connectivity)
**JDBC** is Java's standard API for talking to any SQL database (Oracle, MySQL, PostgreSQL, etc.).

#### Typical 5-Step JDBC Flow
```java
// 1. Connect to the database
Connection conn = DriverManager.getConnection(
    "jdbc:postgresql://localhost:5432/university", "user", "password");

// 2. Prepare a safe parameterized SQL query (uses ? placeholders)
PreparedStatement pstmt = conn.prepareStatement(
    "SELECT name, salary FROM instructor WHERE dept_name = ?");
pstmt.setString(1, "Physics");

// 3. Run the query and get results
ResultSet rs = pstmt.executeQuery();

// 4. Loop through each row
while (rs.next()) {
    System.out.println(rs.getString("name") + " : " + rs.getDouble("salary"));
}

// 5. Close resources
rs.close();
pstmt.close();
conn.close();
```

#### Why `PreparedStatement` Beats Plain `Statement` (Defeating SQL Injection!)
- **Danger (SQL Injection):** If you glue user input directly into an SQL string:
  ```java
  // DANGEROUS!
  String q = "SELECT * FROM users WHERE name = '" + userInput + "'";
  ```
  An attacker typing `' OR '1'='1` turns your query into `WHERE name = '' OR '1'='1'` — logging in without a password or even running `; DROP TABLE users; --`!
- **Safe Solution (`PreparedStatement`):** Uses `?` placeholders (`pstmt.setString(1, userInput)`). The database compiles the SQL structure **first**, and treats user input strictly as plain text—making SQL Injection **impossible**! It is also **faster** when running the same query many times.

#### Other Handy JDBC Features
- **`executeUpdate()`:** Used for `INSERT`, `UPDATE`, `DELETE` (returns number of affected rows).
- **Transactions in JDBC:** By default, every query auto-commits. To group multiple queries into one atomic transaction:
  ```java
  conn.setAutoCommit(false);
  // ... run multiple updates ...
  conn.commit();   // or conn.rollback() if an error happens!
  ```
- **Metadata (`ResultSetMetaData` / `DatabaseMetaData`):** Lets Java ask the database *"What are the column names and types of this result?"* at runtime.
- **`CallableStatement`:** Used to call database Stored Procedures.

---

### 5.1.2 Database Access from Python (Python DB-API)
Python uses a clean standard interface (`sqlite3`, `psycopg2`, `mysql-connector`, `oracledb`):

```python
import sqlite3

conn = sqlite3.connect("university.db")
cur = conn.cursor()

# Always pass parameters as a tuple (prevents SQL Injection!)
cur.execute("SELECT name, salary FROM instructor WHERE dept_name = ?", ("Physics",))
for name, salary in cur.fetchall():
    print(name, salary)

conn.commit()
cur.close()
conn.close()
```

---

### 5.1.3 ODBC (Open Database Connectivity)
- **ODBC** is the standard API (originally for **C / C++** on Windows, now cross-platform) that lets one program talk to **any** database by simply swapping out a **Database Driver**.
- *(Note: Some apps like mobile phones also use an **Embedded Database** like **SQLite**, which runs right inside the app process with no separate server!)*

---

### 5.1.4 Embedded SQL
Lets you embed SQL straight inside a host language (like C) using `EXEC SQL ... END_EXEC;` and **host variables** prefixed with a colon (`:credit_amount`).
- Because SQL returns a **whole table** while C reads **one row at a time**, Embedded SQL uses a **Cursor** (a pointer that steps through results row-by-row):
  1. `EXEC SQL DECLARE c CURSOR FOR SELECT ...;` *(define query)*
  2. `EXEC SQL OPEN c;` *(run query)*
  3. `EXEC SQL FETCH c INTO :v_id, :v_name;` *(grab next row in a loop)*
  4. `EXEC SQL CLOSE c;` *(free memory)*

---

## 5.2 Functions and Procedures (Code Stored Inside the Database)

Instead of repeating the same business logic across 10 different apps, you can **save functions and procedures directly inside the database**!

### 5.2.1 SQL Functions & Procedures

1. **Scalar Function** (returns **one single value** — can be used inside `SELECT` or `WHERE`):
   ```sql
   CREATE FUNCTION dept_count(d_name VARCHAR(20))
   RETURNS INTEGER
   BEGIN
       DECLARE d_cnt INTEGER;
       SELECT COUNT(*) INTO d_cnt
       FROM instructor
       WHERE dept_name = d_name;
       RETURN d_cnt;
   END;

   -- Use it directly inside a query!
   SELECT dept_name, budget
   FROM department
   WHERE dept_count(dept_name) > 12;
   ```

2. **Table Function (Parameterized View)** (returns a **whole table**!):
   ```sql
   CREATE FUNCTION instructors_of(d_name VARCHAR(20))
   RETURNS TABLE (ID VARCHAR(5), name VARCHAR(20), dept_name VARCHAR(20), salary NUMERIC(8,2))
   RETURN TABLE (
       SELECT ID, name, dept_name, salary
       FROM instructor
       WHERE dept_name = d_name
   );

   -- Query it inside FROM!
   SELECT * FROM TABLE(instructors_of('Music'));
   ```

3. **Stored Procedure** (performs actions, can return multiple values via `OUT`/`INOUT` parameters, invoked with **`CALL`**):
   ```sql
   CREATE PROCEDURE dept_count_proc(IN d_name VARCHAR(20), OUT d_cnt INTEGER)
   BEGIN
       SELECT COUNT(*) INTO d_cnt
       FROM instructor
       WHERE dept_name = d_name;
   END;

   -- Run it with CALL:
   CALL dept_count_proc('Physics', @total);
   ```

### 5.2.2 Procedural Constructs (SQL/PSM)
SQL's Persistent Storage Module (PSM) adds normal programming tools inside functions/procedures:
- **Variables:** `DECLARE x INTEGER DEFAULT 0;` and `SET x = x + 1;`
- **Loops:** `WHILE ... DO ... END WHILE;`, `REPEAT ... UNTIL ... END REPEAT;`, and `FOR r AS SELECT ... DO ... END FOR;`
- **Decisions:** `IF ... THEN ... ELSEIF ... THEN ... ELSE ... END IF;`
- **Error Handling (Exceptions):** Define custom error conditions (`DECLARE out_of_classroom_seats CONDITION;`) and catch them cleanly with `DECLARE EXIT HANDLER FOR ...` or `SIGNAL`.

### 5.2.3 External Language Routines
Modern DBMSs let you write heavy-computation functions in **C, C++, or Java** and call them from SQL!
- **Speed vs. Safety Risk:** Running C code inside the database process is fast, **but** a bug/crash in C could crash or corrupt the entire database!
- **Solution — Sandboxing:** Run external code inside a restricted **Sandbox** (like a safe Java VM or a separate OS process) so bad code cannot damage database memory.

---

## 5.3 Triggers (Automatic Event-Driven Rules)

A **Trigger** is a statement that the database runs **automatically** whenever a specific change happens on a table. It follows the **ECA (Event – Condition – Action)** model:
- **Event:** What happened? (`INSERT`, `UPDATE`, or `DELETE`)
- **Condition:** Should it fire? (`WHEN (...)`)
- **Action:** What SQL code should run automatically?

### 5.3.1 Why Do We Need Triggers?
- Enforce complex business rules that simple `CHECK` or `FOREIGN KEY` constraints cannot express (e.g., *"no grade update can lower credits below 0"* or *"auto-reorder stock when inventory falls below 10"*).
- Maintain automatic **audit logs** (recording who changed what and when).
- Keep derived summary columns synchronized automatically.

### 5.3.2 Triggers in SQL

```sql
-- Automatically add course credits to student.tot_cred when a passing grade is recorded
CREATE TRIGGER credits_earned AFTER UPDATE OF grade ON takes
REFERENCING NEW ROW AS nrow
REFERENCING OLD ROW AS orow
FOR EACH ROW
WHEN (nrow.grade <> 'F' AND nrow.grade IS NOT NULL
      AND (orow.grade = 'F' OR orow.grade IS NULL))
BEGIN ATOMIC
    UPDATE student
    SET tot_cred = tot_cred + (
        SELECT credits FROM course WHERE course.course_id = nrow.course_id
    )
    WHERE student.ID = nrow.ID;
END;
```

#### Key Trigger Options to Know
| Option | Simple Meaning |
|---|---|
| **`BEFORE`** | Fires **before** the change is saved — great for **validating** or **cleaning/fixing** bad input values (`SET nrow.col = ...`). |
| **`AFTER`** | Fires **after** the change is saved — great for **audit logging** or updating summary tables. |
| **`FOR EACH ROW`** | Row-level trigger: runs **once per affected row** (can access `OLD ROW` and `NEW ROW`). |
| **`FOR EACH STATEMENT`** | Statement-level trigger: runs **once per SQL statement** even if 1,000 rows change (uses `OLD TABLE` / `NEW TABLE`). |
| **`INSTEAD OF`** | Used on **Views** to intercept writes to a non-updatable view and translate them into valid base-table writes. |

### 5.3.3 When NOT to Use Triggers! (Very Important Exam Question)
Triggers are powerful, **but** overusing them causes nasty surprises:
1. **Backup / Restore & Replication Bugs:** If you restore data from a backup (or replicate to a standby server), triggers might fire **a second time** and double-add credits or double-send alerts!
2. **Hidden Chains & Infinite Loops:** Trigger A updates Table B, which fires Trigger B, which updates Table A $\to$ infinite loop or slow, hard-to-debug behavior!
3. **Better Alternatives Exist:**
   - Use **`ON DELETE CASCADE`** instead of a delete trigger.
   - Use **Materialized Views** instead of summary-maintenance triggers.
   - Use built-in **`CHECK` / `FOREIGN KEY`** constraints whenever possible.

---

## 5.4 Recursive Queries (Following Chains of Unknown Depth)

Suppose `prereq(course_id, prereq_id)` stores direct prerequisites (`CS-347 -> CS-201`, `CS-201 -> CS-101`, `CS-101 -> CS-100`).
- Plain SQL joins can find 1-step or 2-step prerequisites, **but** what if a chain is 5, 10, or 50 levels deep?
- Finding all directly **and** indirectly connected items is called the **Transitive Closure** (common in course prerequisites, employee-manager hierarchies, and social-network friends-of-friends!).

### Two Ways to Compute Transitive Closure
1. **5.4.1 Iteration in a Host Language / Procedure:** Run a `WHILE` loop inserting newly discovered courses into a `CREATE TEMPORARY TABLE` until an iteration adds 0 new rows.
2. **Recursive SQL (`WITH RECURSIVE`) — Much Cleaner!**

```sql
WITH RECURSIVE rec_prereq(course_id, prereq_id) AS (
    -- 1. Base Query (direct 1-step prerequisites)
    SELECT course_id, prereq_id
    FROM prereq

    UNION

    -- 2. Recursive Query (expand by 1 more step each round)
    SELECT rec_prereq.course_id, prereq.prereq_id
    FROM rec_prereq, prereq
    WHERE rec_prereq.prereq_id = prereq.course_id
)
SELECT * FROM rec_prereq;
```

- **How it stops (Fixed Point):** SQL repeats the recursive step, adding new pairs each round (`UNION` drops duplicates), until a round produces **no new rows**—that stable answer is called the **Fixed Point**!
- **Monotonicity Rule:** Recursive queries must be **monotonic** (they can only *add* rows, never shrink earlier results)—so you **cannot** use `NOT IN`, `NOT EXISTS`, `EXCEPT`, or aggregates (`COUNT`/`SUM`) directly on the recursive view inside its own definition!

---

## 5.5 Advanced Aggregation Features (Analytics & OLAP)

Regular `GROUP BY` squashes rows into one summary row per group. **Window & OLAP functions** let you rank, compute moving averages, pivot columns, and generate subtotals cleanly!

### 5.5.1 Ranking Functions (`RANK`, `DENSE_RANK`, `ROW_NUMBER`, `NTILE`)

Suppose students have these GPA scores: `4.0, 3.8, 3.8, 3.5`. Look at how the three ranking functions handle the **tie** at `3.8`:

| Student | GPA | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` |
|---|---|---|---|---|
| Alice | 4.0 | 1 | 1 | 1 |
| Bob | 3.8 | 2 | **2** | **2** |
| Carol | 3.8 | 3 | **2** | **2** |
| Dave | 3.5 | 4 | **4** *(skips 3!)* | **3** *(no gap!)* |

- **`ROW_NUMBER()`:** Strictly assigns `1, 2, 3, 4` even on ties.
- **`RANK()`:** Gives ties the same rank, then **leaves a gap** (`1, 2, 2, 4`).
- **`DENSE_RANK()`:** Gives ties the same rank, with **NO gaps** (`1, 2, 2, 3`).
- **`NTILE(n)`:** Splits sorted rows into $n$ roughly equal buckets (e.g., `NTILE(4)` for quartiles).
- **`PARTITION BY`:** Restarts ranking separately inside each group (e.g., top students *per department*)!
- **`NULLS FIRST` / `NULLS LAST`:** Controls where `NULL` values appear in the ranking.

```sql
SELECT ID, dept_name, GPA,
       RANK() OVER (PARTITION BY dept_name ORDER BY GPA DESC NULLS LAST) AS dept_rank
FROM student_grades;
```

### 5.5.2 Windowing (Running Totals & Moving Averages)
A **Window** defines a sliding frame of neighboring rows around each current row:

```sql
-- 3-day moving average of sales (previous day, today, next day)
SELECT day, amount,
       AVG(amount) OVER (
           ORDER BY day
           ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
       ) AS moving_avg_3day
FROM daily_sales;

-- Cumulative (running) total from the very start up to today
SELECT day, amount,
       SUM(amount) OVER (
           ORDER BY day
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM daily_sales;
```
- **`ROWS` vs. `RANGE`:** `ROWS` counts an exact number of rows; `RANGE` includes **all rows with the same (or within-range) sort value** (ties included together!).

### 5.5.3 Pivoting (Cross-Tab Tables)
**Pivoting** turns distinct **values** of a column into **new column headers** (like Excel Pivot Tables!).

```sql
-- Turn color values ('dark', 'pastel', 'white') into columns showing SUM(quantity)
SELECT *
FROM sales
PIVOT (
    SUM(quantity)
    FOR color IN ('dark', 'pastel', 'white')
);
```
*Before:* `(dress, small, dark, 2)`, `(dress, small, pastel, 4)`, `(dress, small, white, 2)`  
*After:* `(dress, small | dark: 2 | pastel: 4 | white: 2)`

### 5.5.4 `ROLLUP`, `CUBE`, and `GROUPING SETS` (Multi-Level Subtotals in One Query!)
Instead of writing 4 separate `GROUP BY` queries glued with `UNION`, SQL computes **subtotals and grand totals** automatically:

| Clause | Groups Computed for `(item_name, color)` | Total Groupings for $n$ Columns |
|---|---|---|
| `GROUP BY ROLLUP(a, b)` | `(a, b)`, `(a)`, `()` *(hierarchical subtotals + grand total)* | $n + 1$ |
| `GROUP BY CUBE(a, b)` | `(a, b)`, `(a)`, `(b)`, `()` *(EVERY possible subset!)* | $2^n$ |
| `GROUP BY GROUPING SETS((a), (b))` | Only the exact groupings you explicitly list | Custom |

```sql
-- Print subtotals per item AND a grand total row (replacing summary NULL with 'all')
SELECT COALESCE(item_name, 'all') AS item_name,
       COALESCE(color, 'all')     AS color,
       SUM(quantity)              AS total_qty
FROM sales
GROUP BY ROLLUP(item_name, color);
```
*(Tip: Use the `GROUPING(col)` function — returns `1` for summary subtotal rows and `0` for normal rows — so you can tell a summary `NULL` apart from a real `NULL` value in the table!)*

---

## 5.6 One-Minute Exam Revision Cheat Sheet

1. **App-to-DB Access:**
   - **JDBC** (Java), **DB-API** (Python), **ODBC** (C/C++), **Embedded SQL** (`EXEC SQL` + Cursors).
   - Always use **`PreparedStatement` / parameterized queries** to prevent **SQL Injection**!
2. **Stored Routines:**
   - **Functions** return a scalar value or a table (usable inside `SELECT`/`FROM`); **Procedures** use `IN`/`OUT` parameters and `CALL`.
   - External C/Java routines need **Sandboxing** for safety.
3. **Triggers (ECA):**
   - `BEFORE` (validate/modify input) vs `AFTER` (audit/sync); `FOR EACH ROW` vs `FOR EACH STATEMENT`; `INSTEAD OF` (for views).
   - **Avoid triggers** when `ON DELETE CASCADE`, `CHECK`, or Materialized Views can do the job (prevents backup/replication double-firing bugs!).
4. **Recursion (`WITH RECURSIVE`):**
   - Base query `UNION` Recursive query $\to$ stops at **Fixed Point**; must be **monotonic**.
5. **Analytics & OLAP:**
   - **`RANK()`** leaves gaps after ties (`1, 2, 2, 4`); **`DENSE_RANK()`** leaves **no** gaps (`1, 2, 2, 3`); **`ROW_NUMBER()`** never ties (`1, 2, 3, 4`).
   - **Windowing:** `OVER (PARTITION BY ... ORDER BY ... ROWS BETWEEN ... AND ...)`.
   - **`PIVOT`** converts row values into columns (cross-tab).
   - **`ROLLUP(a, b)`** creates $n + 1$ hierarchical subtotal levels; **`CUBE(a, b)`** creates all $2^n$ subtotal combinations!
