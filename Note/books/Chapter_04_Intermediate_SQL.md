# Chapter 4: Intermediate SQL (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 125 – 175 | **Style:** Easy vocabulary, crystal-clear SQL examples, diagrams, and exam cheat sheets  

---

## 4.1 Join Expressions (Combining Tables Properly)

In Chapter 3, we joined tables by putting commas in `FROM` and matching columns in `WHERE`. Chapter 4 introduces dedicated **`JOIN`** keywords that are much cleaner—and let you keep unmatched rows when needed!

### 4.1.1 Natural Join (`NATURAL JOIN`)
- Automatically matches rows where **all columns with the exact same name** are equal, and keeps only **one copy** of each common column.
```sql
SELECT name, course_id
FROM student NATURAL JOIN takes;
```

> **Classic Trap with `NATURAL JOIN`!**  
> Suppose you write: `SELECT name, title FROM student NATURAL JOIN takes NATURAL JOIN course;`  
> Both `student` and `course` have a column named **`dept_name`**! So `NATURAL JOIN` accidentally forces `student.dept_name = course.dept_name`, silently **hiding** any course a student took outside their own department!

### 4.1.2 Join Conditions (`USING` and `ON`)
To avoid `NATURAL JOIN` bugs, tell SQL **exactly** which columns to match:

1. **`JOIN ... USING (col1, col2)`:** Matches only the specific identically named column(s) you list (and removes the duplicate column copy):
   ```sql
   SELECT name, title
   FROM (student NATURAL JOIN takes) JOIN course USING (course_id);
   ```
2. **`JOIN ... ON <condition>`:** Most flexible—allows **any** condition, even when column names are different (keeps both columns in the result):
   ```sql
   SELECT s.name, a.i_ID
   FROM student s JOIN advisor a ON s.ID = a.s_ID;
   ```

### 4.1.3 Outer Joins (Keeping Unmatched Rows!)
A normal **`INNER JOIN`** drops any row that has no match in the other table (for example, a brand-new student who hasn't taken any courses yet disappears!). **Outer Joins** preserve unmatched rows by padding missing columns with **`NULL`**.

| Join Type | What Rows Appear in the Result? | Missing Side Filled With |
|---|---|---|
| `INNER JOIN` *(default)* | **Only** matching rows from both tables. | *(Unmatched rows dropped)* |
| `LEFT OUTER JOIN` | **All** rows from the **Left** table + matches from Right. | `NULL` on Right side |
| `RIGHT OUTER JOIN` | **All** rows from the **Right** table + matches from Left. | `NULL` on Left side |
| `FULL OUTER JOIN` | **All** rows from **BOTH** tables (matches + non-matches). | `NULL` on whichever side is missing |

```sql
-- Find ALL students, even those who have NOT taken any course yet
SELECT s.ID, s.name, t.course_id
FROM student s LEFT OUTER JOIN takes t ON s.ID = t.ID;

-- Trick: Find ONLY students who have taken ZERO courses!
SELECT s.ID, s.name
FROM student s LEFT OUTER JOIN takes t ON s.ID = t.ID
WHERE t.course_id IS NULL;
```

### 4.1.4 Join Types vs. `ON` vs. `WHERE` (Huge Exam Trap!)
Putting a filter inside **`ON`** vs. inside **`WHERE`** gives **different results** in an Outer Join!
- **`ON` condition** runs *during* the join—so unmatched rows from the outer side are **still kept** with `NULL`s.
- **`WHERE` condition** runs *after* the join—so if `WHERE` checks a column from the `NULL`-padded side, it **deletes** the unmatched rows!

```sql
-- Keeps ALL students (shows NULL for those who didn't take CS-101)
SELECT s.ID, t.course_id
FROM student s LEFT OUTER JOIN takes t
  ON s.ID = t.ID AND t.course_id = 'CS-101';
```

---

## 4.2 Views (Virtual Tables)

### 4.2.1 & 4.2.2 Defining and Using Views
A **View** is a **virtual table** defined by a saved `SELECT` query. It does **not** store actual copies of data—every time you query a view, SQL runs its saved query on the latest live data!

**Why use Views?**
1. **Security / Privacy:** Hide sensitive columns (like `salary`) from users who shouldn't see them.
2. **Simplicity:** Save a complicated multi-table join under one short name.

```sql
-- Create a view of instructors WITHOUT their salary column
CREATE VIEW faculty AS
SELECT ID, name, dept_name
FROM instructor;

-- Now query the view just like a normal table!
SELECT name FROM faculty WHERE dept_name = 'Biology';
```
- You can even build a view on top of another view (nested views).

### 4.2.3 Materialized Views
- Unlike a regular view, a **Materialized View** **physically stores** the query result on disk for ultra-fast reading (great for heavy summary/report queries).
- **Trade-off:** Whenever the underlying base tables change, the DBMS must keep the materialized view up to date (*materialized view maintenance*).

### 4.2.4 Updating a View (When Is It Allowed?)
Modifying data *through* a view (`INSERT`, `UPDATE`, `DELETE`) is tricky because the change must translate cleanly back to the real base table!
- **Simple views ARE updatable** when:
  1. The `FROM` clause has **only ONE** real table.
  2. The `SELECT` clause contains **only plain column names** (no `DISTINCT`, no expressions like `salary * 12`, no aggregates like `AVG`/`SUM`).
  3. No `GROUP BY` or `HAVING` clause is used.
  4. Any base-table columns left out of the view allow `NULL` (or have a `DEFAULT` value).
- **`WITH CHECK OPTION`:** Prevents inserting/updating a row through a view if the new row would immediately fail the view's own `WHERE` condition and vanish from the view!
  ```sql
  CREATE VIEW history_instructors AS
  SELECT * FROM instructor WHERE dept_name = 'History'
  WITH CHECK OPTION;
  -- Rejects trying to insert a 'Physics' instructor through history_instructors!
  ```

---

## 4.3 Transactions (All-or-Nothing Execution)

A **Transaction** is a sequence of SQL steps treated as **one single indivisible unit of work** (like transferring money from Account A to Account B).

- **`COMMIT WORK`** (or `COMMIT`): Saves all changes made by the transaction **permanently** to the database.
- **`ROLLBACK WORK`** (or `ROLLBACK`): **Undoes** all changes made by the transaction (used when an error occurs so data stays clean).
- **Atomic Execution:** Either **every** step succeeds (`COMMIT`), or **none** of them take effect (`ROLLBACK`).
- **Auto-Commit Mode:** By default in many systems, every single SQL statement auto-commits immediately; you can turn it off or wrap statements inside `BEGIN ... COMMIT` (or `BEGIN ATOMIC ... END`) to group multiple queries into one transaction.

---

## 4.4 Integrity Constraints (Guarding Data Quality)

Integrity constraints are rules the database **automatically enforces** so bad or broken data can never enter your tables.

### 4.4.1 – 4.4.4 Single-Table Constraints
1. **`NOT NULL`:** Column cannot be left empty (`name VARCHAR(20) NOT NULL`).
2. **`UNIQUE (A1, A2, ...)`:** Every non-null combination of these columns must be distinct (forms a **candidate key**; unlike `PRIMARY KEY`, `UNIQUE` allows `NULL`s!).
3. **`PRIMARY KEY`:** `UNIQUE` + `NOT NULL` (only one per table).
4. **`CHECK (P)`:** Ensures every row satisfies a custom condition:
   ```sql
   CREATE TABLE section (
       course_id VARCHAR(8),
       semester  VARCHAR(6),
       year      NUMERIC(4, 0),
       CHECK (semester IN ('Fall', 'Winter', 'Spring', 'Summer'))
   );
   ```

### 4.4.5 Referential Integrity (`FOREIGN KEY` & Cascading Actions)
Ensures every value in a child table's Foreign Key matches an existing Primary Key in the parent table.

**What happens if someone deletes or updates a referenced parent row?**
By default, SQL **rejects** the change! Or you can specify an automatic action:

| Clause | What It Does When Parent Row Is Deleted / Updated |
|---|---|
| `ON DELETE CASCADE` | Automatically **deletes** all matching child rows too. |
| `ON DELETE SET NULL` | Keeps child rows, setting their foreign key to **`NULL`**. |
| `ON DELETE SET DEFAULT` | Keeps child rows, setting their foreign key to its `DEFAULT` value. |
| `ON UPDATE CASCADE` | Automatically **updates** the matching foreign key values in child rows. |

```sql
CREATE TABLE course (
    course_id VARCHAR(8) PRIMARY KEY,
    title     VARCHAR(50),
    dept_name VARCHAR(20),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

### 4.4.6 – 4.4.8 Deferred Checking & Assertions
- **Deferred Constraints (`INITIALLY DEFERRED`):** Sometimes two rows point to each other (circular foreign keys), so inserting Row 1 first temporarily breaks the FK until Row 2 is inserted. Marking a constraint `DEFERRABLE INITIALLY DEFERRED` tells SQL to check it **at `COMMIT` time** instead of immediately after each line!
- **Assertions (`CREATE ASSERTION`):** A global database-wide rule checked across **multiple tables** (not tied to just one table).
  ```sql
  -- Example: Sum of loan amounts at each branch must be less than branch assets
  CREATE ASSERTION credits_earned_constraint CHECK (
      NOT EXISTS (
          SELECT ID FROM student
          WHERE tot_cred < 0
      )
  );
  ```
  *(Note: Most commercial DBMSs like Oracle/MySQL do not implement `CREATE ASSERTION` directly due to high checking cost—they use **Triggers** from Chapter 5 instead!)*

---

## 4.5 SQL Data Types and Schemas

### 4.5.1 Date and Time Types
- **`DATE`:** Calendar date (`'2024-07-15'` — YYYY-MM-DD).
- **`TIME`:** Time of day (`'09:30:00'`).
- **`TIMESTAMP`:** Date + time together (`'2024-07-15 09:30:00.45'`).
- **`INTERVAL`:** A duration/difference between two dates or times (e.g., `INTERVAL '1' DAY`).
- Useful functions: `CURRENT_DATE`, `CURRENT_TIME`, `EXTRACT(YEAR FROM d)`.

### 4.5.2 Type Conversion & Null Helpers
- **`CAST(expr AS type)`:** Converts one data type to another (e.g., `CAST(salary AS INTEGER)`).
- **`COALESCE(a, b, c)`:** Returns the **first non-null value** in the list! Super handy for replacing `NULL` with `0` or `'N/A'`:
  ```sql
  SELECT ID, COALESCE(tot_cred, 0) FROM student;
  ```

### 4.5.3 Default Values
Supplies a fallback value if `INSERT` omits the column:
```sql
tot_cred NUMERIC(3, 0) DEFAULT 0
```

### 4.5.4 Large-Object Types (LOBs)
For storing huge multimedia or document data:
- **`CLOB`** (*Character Large Object*): Huge text files (books, articles, JSON/XML).
- **`BLOB`** (*Binary Large Object*): Raw binary files (photos, audio, PDFs, videos).

### 4.5.5 User-Defined Types & Domains
Create reusable custom types so you don't accidentally mix incompatible numbers (like adding `Dollars` to `Pounds`!):
- **`CREATE TYPE Dollars AS NUMERIC(12, 2) FINAL;`** (strict distinct type — prevents accidentally mixing `Dollars` with `Pounds`).
- **`CREATE DOMAIN degree_level VARCHAR(10) CONSTRAINT degree_test CHECK (VALUE IN ('Bachelors', 'Masters', 'Doctorate'));`** (reusable column type + built-in `CHECK` & `DEFAULT`).

### 4.5.6 Generating Unique Key Values
Automatically assigns unique sequential IDs (`1, 2, 3, ...`) for Primary Keys:
```sql
CREATE TABLE student (
    ID   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(20)
);
```
*(In MySQL: `AUTO_INCREMENT`; in PostgreSQL: `SERIAL`; in Oracle: `GENERATED ALWAYS AS IDENTITY` or `SEQUENCE`.)*

### 4.5.7 Handy `CREATE TABLE` Shortcuts
1. **Copy structure only (no data):**
   ```sql
   CREATE TABLE temp_instructor LIKE instructor;
   ```
2. **Create a new table AND fill it with query results (`CTAS`):**
   ```sql
   CREATE TABLE t1 AS
   (SELECT * FROM instructor WHERE dept_name = 'Comp. Sci.')
   WITH DATA;
   ```
   *(In Oracle, just omit `WITH DATA`: `CREATE TABLE t1 AS SELECT ...;`)*

### 4.5.8 Schemas, Catalogs, and Environments
Modern databases organize tables in a 3-level folder hierarchy so teams don't clash on table names:
**`Catalog`** (database) $\to$ **`Schema`** (namespace/owner) $\to$ **`Relation`** (table) — e.g., `university.cse_schema.student`.

---

## 4.6 Index Definition in SQL

An **Index** is a fast lookup data structure (like the **alphabetical index at the back of a textbook**) that lets the DBMS jump straight to matching rows without scanning the whole table!

```sql
CREATE INDEX studentID_index ON student(ID);
```
- **Pros:** Makes `SELECT ... WHERE ID = '12345'` and `JOIN`s drastically faster.
- **Cons:** Uses extra disk space and slightly slows down `INSERT`/`UPDATE`/`DELETE` (because the index must be updated too).
- Remove with: `DROP INDEX studentID_index;`.

---

## 4.7 Authorization (Database Security & Permissions)

Not every user should be allowed to see or change every table! SQL controls access with **Privileges** and **Roles**.

### 4.7.1 Privileges & `GRANT`
The main table privileges are:
- **`SELECT`** (read data)
- **`INSERT`** (add new rows)
- **`UPDATE`** (modify rows — can be restricted to specific columns, e.g., `UPDATE (budget)`)
- **`DELETE`** (remove rows)
- **`ALL PRIVILEGES`** (shorthand for all of the above)

```sql
-- Give Amit and Satoshi permission to read the department table
GRANT SELECT ON department TO Amit, Satoshi;

-- Let Amit update ONLY the budget column of department
GRANT UPDATE (budget) ON department TO Amit;
```

### 4.7.2 Roles (Grouping Permissions Cleanly)
Instead of granting 20 privileges to 500 teachers one by one, create a **Role**, grant permissions to the role, and assign the role to users!
```sql
CREATE ROLE instructor_role;
GRANT SELECT ON takes TO instructor_role;
GRANT instructor_role TO Amit;

-- Roles can even inherit from other roles!
CREATE ROLE dean_role;
GRANT instructor_role TO dean_role;
GRANT dean_role TO Satoshi;
```

### 4.7.3 – 4.7.4 Authorization on Views & Schema (`REFERENCES`)
- **Views for Security:** You can grant `SELECT` on a restricted **View** (like `faculty` without salaries) WITHOUT giving access to the underlying `instructor` table!
- **`REFERENCES` Privilege:** Needed to create a **Foreign Key** pointing to another user's table (because an FK can restrict deletes on that table!).
  ```sql
  GRANT REFERENCES (dept_name) ON department TO Mariano;
  ```

### 4.7.5 & 4.7.6 Transferring (`WITH GRANT OPTION`) and Revoking Privileges
- Adding **`WITH GRANT OPTION`** lets a user pass their privilege onward to other users:
  ```sql
  GRANT SELECT ON department TO Amit WITH GRANT OPTION;
  ```
- **Authorization-Grant Graph:** Tracks who granted a privilege to whom (rooted at the **DBA**). A user keeps a privilege **if and only if there is still a directed path from the `DBA` to that user**!

```mermaid
graph TD
    DBA((DBA)) --> U1((U1))
    DBA --> U2((U2))
    DBA --> U3((U3))
    U1 --> U4((U4))
    U1 --> U5((U5))
    U2 --> U5
```

- **Revoking Privileges (`REVOKE`):**
  ```sql
  REVOKE SELECT ON department FROM Amit;
  ```
  - **Cascading Revocation (`CASCADE` — default):** In the graph above, if the DBA revokes from `U1`, **`U4` ALSO loses the privilege** (no path left from DBA!), **but `U5` keeps it** (still has path `DBA -> U2 -> U5`). Even if two users grant to each other in a cycle, cutting their link to the DBA revokes **both**!
  - **`RESTRICT`:** Cancels the `REVOKE` with an error if it would cause any cascading revocations:
    ```sql
    REVOKE SELECT ON department FROM Amit RESTRICT;
    ```
  - **`GRANTED BY CURRENT_ROLE`:** Prevents cascading revocations when a dean/admin leaves their job—the grant is owned by the *role* (e.g., `dean`), not the individual person!

### 4.7.7 Row-Level Authorization (Oracle VPD)
Standard `GRANT` works on whole tables or columns. **Row-Level Authorization** (like **Oracle Virtual Private Database / VPD**) lets each user see **only their own rows** by automatically appending a hidden `WHERE` condition to every query they run (e.g., `ID = SYS_CONTEXT('USERENV', 'SESSION_USER')`).

---

## 4.8 One-Minute Exam Revision Cheat Sheet

1. **Joins:**
   - `NATURAL JOIN` matches **all** identically named columns (dangerous if two tables accidentally share a column like `dept_name`!).
   - Prefer `JOIN ... USING (col)` or `JOIN ... ON (...)`.
   - `LEFT` / `RIGHT` / `FULL OUTER JOIN` keep unmatched rows padded with **`NULL`**.
   - In outer joins, **`ON`** filters *during* matching (keeps unmatched rows); **`WHERE`** filters *after* (can wipe out `NULL`-padded rows!).
2. **Views:**
   - Regular View = virtual saved query (no extra data stored).
   - Materialized View = physically stored result (fast reads, needs maintenance).
   - Updatable View = single table, plain columns, no `DISTINCT`/`GROUP BY`/aggregates; add `WITH CHECK OPTION` to guard writes.
3. **Transactions:** `COMMIT` saves permanently; `ROLLBACK` undoes everything cleanly.
4. **Constraints:** `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `CHECK`, `FOREIGN KEY` (`ON DELETE CASCADE` / `SET NULL` / `SET DEFAULT`), `INITIALLY DEFERRED`, `CREATE ASSERTION`.
5. **Handy SQL Features:** `COALESCE(a, 0)` replaces `NULL`; `CLOB`/`BLOB` for large text/binary; `CREATE INDEX` speeds up searches; `CREATE TABLE ... AS SELECT` copies query results into a new table.
6. **Authorization:**
   - `GRANT <priv> ON <table> TO <user> [WITH GRANT OPTION];`
   - `REVOKE <priv> ON <table> FROM <user> [CASCADE | RESTRICT];`
   - **Graph Rule:** A user keeps a privilege **iff** a path from `DBA` still exists!
   - **Roles** group permissions cleanly; **`GRANTED BY CURRENT_ROLE`** prevents losing grants when a manager leaves.
