# Chapter 3: Introduction to SQL (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 65 – 115 | **Style:** Easy vocabulary, crystal-clear SQL examples, common exam traps, and cheat sheets  

---

## 3.1 Overview of the SQL Query Language

**SQL (Structured Query Language)** is the universal language used to talk to almost every relational database (Oracle, MySQL, PostgreSQL, SQL Server). IBM originally created it in the 1970s under the name **Sequel**.

Even though we call it a "query language", SQL actually does **much more** than just ask questions:
- **DDL (Data-Definition Language):** Create, change, or delete tables and rules (`CREATE`, `ALTER`, `DROP`).
- **DML (Data-Manipulation Language):** Search, add, edit, and remove data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
- **Integrity & Security:** Enforce keys/checks and control user permissions (`GRANT`, `REVOKE`).
- **Views & Transactions:** Create virtual tables (`CREATE VIEW`) and safely commit/undo changes (`COMMIT`, `ROLLBACK`).

---

## 3.2 SQL Data Definition (Building Tables)

### 3.2.1 Basic Data Types

| SQL Type | Simple Meaning | Example |
|---|---|---|
| `char(n)` | **Fixed-length** text of length $n$ (adds extra blank spaces if shorter). | `char(2)` for `'BD'` |
| `varchar(n)` | **Variable-length** text up to $n$ characters (saves space!). | `varchar(50)` for `'Einstein'` |
| `int` / `smallint` | Whole numbers (no decimals). | `credits int` |
| `numeric(p, d)` | Exact decimal number: $p$ total digits, $d$ digits after decimal point. | `numeric(8, 2)` allows up to `999999.99` |
| `real` / `double precision` | Floating-point numbers (approximate decimals). | Scientific measurements |
| `float(n)` | Floating-point number with at least $n$ digits of precision. | `float(10)` |

> **Exam Tip (`char` vs `varchar`):** Use `char(n)` for fixed-size codes (like gender `'M'`/`'F'`) and `varchar(n)` for names/addresses.

### 3.2.2 Creating, Changing, and Removing Tables

```sql
CREATE TABLE department (
    dept_name VARCHAR(20),
    building  VARCHAR(15),
    budget    NUMERIC(12, 2),
    PRIMARY KEY (dept_name)
);

CREATE TABLE instructor (
    ID        VARCHAR(5),
    name      VARCHAR(20) NOT NULL,
    dept_name VARCHAR(20),
    salary    NUMERIC(8, 2),
    PRIMARY KEY (ID),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);
```

- **`PRIMARY KEY (...)`:** Must be **unique** and **never `NULL`**.
- **`FOREIGN KEY (...) REFERENCES ...`:** Ensures the value actually exists in the parent table.
- **`NOT NULL`:** Stops a column from being left blank.

**Other Handy Schema Commands:**
- **Remove all rows, keep the empty table:** `DELETE FROM student;`
- **Delete the entire table (rows + structure):** `DROP TABLE student;`
- **Add a new column:** `ALTER TABLE student ADD phone VARCHAR(15);`
- **Remove a column:** `ALTER TABLE student DROP phone;`

---

## 3.3 Basic Structure of SQL Queries

Every basic SQL query has **three core clauses**:

```sql
SELECT A1, A2, ..., An   -- 3. Which columns to show (Project)
FROM   r1, r2, ..., rm   -- 1. Which tables to look in (Cartesian Product / Join)
WHERE  P;                -- 2. Which rows to keep (Select condition)
```

> **Super Important:** SQL **does NOT automatically remove duplicate rows** (unlike Relational Algebra)!
> - Add **`DISTINCT`** to remove duplicates: `SELECT DISTINCT dept_name FROM instructor;`
> - Default is **`ALL`** (keeps duplicates).

### 3.3.1 Queries on a Single Table
- **Find names of all Comp. Sci. instructors earning over 70,000:**
  ```sql
  SELECT name
  FROM instructor
  WHERE dept_name = 'Comp. Sci.' AND salary > 70000;
  ```
- **Math inside `SELECT`:** You can calculate new values on the fly (without changing the real table!):
  ```sql
  SELECT ID, name, salary / 12 AS monthly_salary
  FROM instructor;
  ```

### 3.3.2 Queries on Multiple Tables
When you list two tables in `FROM`, SQL pairs every row of Table 1 with every row of Table 2 (Cartesian product), then `WHERE` keeps only the matching rows:

```sql
-- Find each instructor's name along with the building of their department
SELECT i.name, i.dept_name, d.building
FROM instructor i, department d
WHERE i.dept_name = d.dept_name;
```
*(Or using modern `JOIN` syntax: `FROM instructor i JOIN department d ON i.dept_name = d.dept_name`.)*

---

## 3.4 Additional Basic Operations

### 3.4.1 The Rename Operation (`AS`)
Use `AS` to give a column or table a short, friendly nickname (alias). Aliases are **required** when you compare a table with itself (**self-join**):

```sql
-- Find instructors who earn MORE than at least one Biology instructor
SELECT DISTINCT T.name
FROM instructor AS T, instructor AS S
WHERE T.salary > S.salary
  AND S.dept_name = 'Biology';
```

### 3.4.2 String Operations
- Strings use **single quotes**: `'Comp. Sci.'`. To put an apostrophe inside a string, type two single quotes: `'It''s right'`.
- Useful string functions: `||` (join strings), `UPPER(s)`, `LOWER(s)`, `TRIM(s)`.
- **Pattern Matching with `LIKE`:**
  - **`%`** = matches **any number of characters** (0, 1, or many).
  - **`_`** = matches **exactly ONE character**.
  ```sql
  -- Departments whose name contains 'Sci' anywhere
  SELECT dept_name FROM department WHERE dept_name LIKE '%Sci%';

  -- Names that are exactly 4 letters long
  SELECT name FROM instructor WHERE name LIKE '____';
  ```
- **Searching for a literal `%` or `_`:** Define an escape character with `ESCAPE '\'`:
  ```sql
  WHERE title LIKE '100\%' ESCAPE '\'
  ```

### 3.4.3 Selecting All Columns (`*`)
- `SELECT * FROM instructor;` shows **every column** of `instructor`.
- `SELECT instructor.* FROM instructor, teaches WHERE ...;` shows only `instructor`'s columns.

### 3.4.4 Sorting Results (`ORDER BY`)
- `ASC` = smallest to largest (**default**).
- `DESC` = largest to smallest.
```sql
-- Sort by highest salary first; if tied, sort alphabetically by name
SELECT name, salary
FROM instructor
ORDER BY salary DESC, name ASC;
```

### 3.4.5 Handy `WHERE` Shortcuts
- **Range check (`BETWEEN`):** Inclusive of both ends!
  ```sql
  WHERE salary BETWEEN 90000 AND 100000   -- Same as: salary >= 90000 AND salary <= 100000
  ```
- **Tuple comparison:** Compare multiple columns together neatly:
  ```sql
  WHERE (instructor.ID, dept_name) = (teaches.ID, 'Biology')
  ```

---

## 3.5 Set Operations (`UNION`, `INTERSECT`, `EXCEPT`)

Just like math sets! Both queries must return the **same number of columns** with **compatible types**.

| Operator | Plain-English Meaning | Duplicates Removed? | Keep Duplicates With |
|---|---|---|---|
| `UNION` | Rows in Query 1 **OR** Query 2 | Yes | `UNION ALL` |
| `INTERSECT` | Rows in **BOTH** Query 1 **AND** Query 2 | Yes | `INTERSECT ALL` |
| `EXCEPT` *(Oracle: `MINUS`)* | Rows in Query 1 **BUT NOT** in Query 2 | Yes | `EXCEPT ALL` |

**Example:** Courses taught in **Fall 2017** OR **Spring 2018**:
```sql
(SELECT course_id FROM section WHERE semester = 'Fall'   AND year = 2017)
UNION
(SELECT course_id FROM section WHERE semester = 'Spring' AND year = 2018);
```
*(Swap `UNION` with `INTERSECT` for "both semesters", or with `EXCEPT` for "Fall 2017 only, not Spring 2018".)*

---

## 3.6 Null Values (Three-Valued Logic)

In SQL, `NULL` means **"unknown / missing"**, NOT zero and NOT empty text!

### Three Key Rules for `NULL`
1. **Math with `NULL` gives `NULL`:** `5 + NULL` $\to$ `NULL`.
2. **Comparing with `NULL` gives `UNKNOWN` (not `TRUE` or `FALSE`!):**
   - `salary = NULL` is **WRONG** (always evaluates to `UNKNOWN`, so `WHERE` rejects the row!).
   - Always write **`IS NULL`** or **`IS NOT NULL`**:
     ```sql
     SELECT name FROM instructor WHERE salary IS NULL;
     ```
3. **Three-Valued Truth Table (`TRUE`, `FALSE`, `UNKNOWN`):**
   - `TRUE AND UNKNOWN` = **`UNKNOWN`**
   - `FALSE AND UNKNOWN` = **`FALSE`** *(since `FALSE` already kills an `AND`!)*
   - `TRUE OR UNKNOWN` = **`TRUE`** *(since `TRUE` already wins an `OR`!)*
   - `FALSE OR UNKNOWN` = **`UNKNOWN`**
   - `NOT UNKNOWN` = **`UNKNOWN`**
   - **`WHERE` only keeps rows that evaluate to `TRUE`** (both `FALSE` and `UNKNOWN` are dropped).

---

## 3.7 Aggregate Functions (Summarizing Data)

Aggregate functions take a **whole group of values** and boil them down into **one summary number**:

### 3.7.1 The 5 Built-in Aggregates
- `AVG(col)` — average
- `MIN(col)` — smallest value
- `MAX(col)` — largest value
- `SUM(col)` — total sum
- `COUNT(col)` / `COUNT(*)` — number of rows

```sql
-- Count distinct instructors who taught in Spring 2018
SELECT COUNT(DISTINCT ID)
FROM teaches
WHERE semester = 'Spring' AND year = 2018;
```

### 3.7.2 Grouping with `GROUP BY`
Splits rows into buckets (groups) and computes the aggregate for **each bucket**:

```sql
-- Find the average salary in EACH department
SELECT dept_name, AVG(salary) AS avg_salary
FROM instructor
GROUP BY dept_name;
```

> **Golden Rule of `GROUP BY` (Classic Exam Trap!):**  
> Every column in `SELECT` that is **NOT inside an aggregate function** (`AVG`, `SUM`, `COUNT`, etc.) **MUST appear in `GROUP BY`**!  
> *Wrong:* `SELECT dept_name, ID, AVG(salary) FROM instructor GROUP BY dept_name;` *(Which `ID` should SQL print for a whole department? Error!)*

### 3.7.3 Filtering Groups with `HAVING` (`WHERE` vs. `HAVING`)
- **`WHERE`** filters **individual rows BEFORE grouping**.
- **`HAVING`** filters **whole groups AFTER grouping**.

```sql
-- Find departments whose AVERAGE salary is greater than 42,000
SELECT dept_name, AVG(salary) AS avg_salary
FROM instructor
GROUP BY dept_name
HAVING AVG(salary) > 42000;
```

### 3.7.4 Aggregates with `NULL` Values
- **All aggregate functions IGNORE `NULL` values — EXCEPT `COUNT(*)`** (which counts every row even if columns are `NULL`).
- If a column has only `NULL`s (or 0 matching rows):
  - `COUNT(...)` returns **`0`**.
  - `SUM`, `AVG`, `MIN`, `MAX` return **`NULL`**.

---

## 3.8 Nested Subqueries (A Query Inside a Query)

A **subquery** is a `SELECT ... FROM ... WHERE ...` query placed **inside** another SQL query!

### 3.8.1 Set Membership (`IN` and `NOT IN`)
Checks if a value exists inside the list returned by a subquery:
```sql
-- Courses offered in Fall 2017 AND also in Spring 2018
SELECT DISTINCT course_id
FROM section
WHERE semester = 'Fall' AND year = 2017
  AND course_id IN (
      SELECT course_id
      FROM section
      WHERE semester = 'Spring' AND year = 2018
  );
```

### 3.8.2 Set Comparison (`SOME` / `ANY` and `ALL`)
Compares one value against **at least one** (`SOME`) or **every** (`ALL`) value returned by a subquery:

| Expression | Plain-English Meaning |
|---|---|
| `x > SOME (subquery)` | `x` is greater than **at least one** value (i.e., `x > MIN`) |
| `x > ALL (subquery)` | `x` is greater than **every** value (i.e., `x > MAX`) |
| `x = SOME (subquery)` | Same as `x IN (subquery)` |
| `x <> ALL (subquery)` | Same as `x NOT IN (subquery)` |

```sql
-- Instructors who earn MORE than EVERY instructor in Biology
SELECT name
FROM instructor
WHERE salary > ALL (
    SELECT salary FROM instructor WHERE dept_name = 'Biology'
);
```

### 3.8.3 Testing for Empty Results (`EXISTS` and `NOT EXISTS`)
- `EXISTS (subquery)` returns **`TRUE`** if the subquery returns **at least 1 row**.
- A **correlated subquery** refers to a table from the outer query (evaluated row-by-row):

```sql
-- Courses taught in BOTH Fall 2017 and Spring 2018 using EXISTS
SELECT S.course_id
FROM section AS S
WHERE S.semester = 'Fall' AND S.year = 2017
  AND EXISTS (
      SELECT *
      FROM section AS T
      WHERE T.semester = 'Spring' AND T.year = 2018
        AND S.course_id = T.course_id
  );
```
- **Relational Division Trick ("Find X related to ALL Y"):** Write **"there does NOT exist any Y that X is missing"** using `NOT EXISTS ( (all Y) EXCEPT (Y taken by X) )`!

### 3.8.4 Testing for No Duplicates (`UNIQUE`)
`UNIQUE (subquery)` returns `TRUE` if the subquery produces **no duplicate rows** (e.g., finding courses offered **at most once** in 2017).

### 3.8.5 Subqueries in the `FROM` Clause (Derived Tables)
Since every query outputs a table, you can put a subquery right inside `FROM` and give it a name:

```sql
-- Departments whose average salary > 42,000 (without using HAVING)
SELECT dept_name, avg_salary
FROM (
    SELECT dept_name, AVG(salary) AS avg_salary
    FROM instructor
    GROUP BY dept_name
) AS dept_avg
WHERE avg_salary > 42000;
```
*(Bonus: Prefixing a `FROM` subquery with `LATERAL` lets it reference columns from earlier tables in the same `FROM` clause.)*

### 3.8.6 The `WITH` Clause (Temporary Named Query / CTE)
Makes complex queries super clean by defining a temporary helper table at the top:

```sql
-- Find department(s) with the maximum budget
WITH max_budget(value) AS (
    SELECT MAX(budget) FROM department
)
SELECT d.dept_name, d.budget
FROM department d, max_budget m
WHERE d.budget = m.value;
```

### 3.8.7 & 3.8.8 Scalar Subqueries (and Oracle's `DUAL`)
- A **Scalar Subquery** returns **one single value** (1 row, 1 column) and can be used anywhere a number/text value is allowed (such as inside `SELECT`):
  ```sql
  -- List each department and how many instructors work in it
  SELECT d.dept_name,
         (SELECT COUNT(*) FROM instructor i WHERE i.dept_name = d.dept_name) AS num_instructors
  FROM department d;
  ```
- **Without a `FROM` clause (e.g., quick ratio calculation):** In Oracle, use the built-in 1-row dummy table **`DUAL`**, and multiply by `1.0` so integer division doesn't chop off decimals:
  ```sql
  SELECT (1.0 * (SELECT COUNT(*) FROM teaches)) / (SELECT COUNT(*) FROM instructor)
  FROM dual;
  ```

---

## 3.9 Modification of the Database (Changing Data)

### 3.9.1 Deleting Rows (`DELETE`)
Always deletes **whole rows** from **one table at a time**:
```sql
-- Delete instructors who earn less than the university average salary
DELETE FROM instructor
WHERE salary < (SELECT AVG(salary) FROM instructor);
```
> **Good to Know:** SQL computes `AVG(salary)` and finds **all** rows to delete **first**, and deletes them afterwards—so the average does NOT shift mid-delete!  
> *Warning:* `DELETE FROM instructor;` (with no `WHERE`) wipes **every row** in the table!

### 3.9.2 Inserting Rows (`INSERT`)
1. **Insert a single row:**
   ```sql
   INSERT INTO course (course_id, title, dept_name, credits)
   VALUES ('CS-437', 'Database Systems', 'Comp. Sci.', 4);
   ```
2. **Insert results from a `SELECT` query:**
   ```sql
   -- Make every student with > 144 credits an instructor in the same department
   INSERT INTO instructor
   SELECT ID, name, dept_name, 18000
   FROM student
   WHERE tot_cred > 144;
   ```

### 3.9.3 Updating Rows (`UPDATE` and `CASE`)
Changes column values in existing rows.

**Classic Exam Bug (Order of Two Updates Matters!):**
Suppose you want to give a **3% raise** to salaries `> 100,000` and a **5% raise** to salaries `<= 100,000`.
- If you run the 5% raise first, someone earning `98,000` jumps to `102,900` — and then the 3% raise hits them **a second time**!
- **Best Fix — Use a Single `UPDATE` with `CASE`:**
  ```sql
  UPDATE instructor
  SET salary = CASE
      WHEN salary <= 100000 THEN salary * 1.05
      ELSE salary * 1.03
  END;
  ```
  `CASE` checks conditions top-to-bottom and applies **only the first match** cleanly in one pass!

---

## 3.10 One-Minute Exam Revision Cheat Sheet

### How SQL Actually Executes a Query (Order of Evaluation)

```mermaid
flowchart LR
    F["1. FROM / JOIN<br>(Gather tables)"] --> W["2. WHERE<br>(Filter rows)"]
    W --> G["3. GROUP BY<br>(Make buckets)"]
    G --> H["4. HAVING<br>(Filter buckets)"]
    H --> S["5. SELECT<br>(Pick cols + aggregates)"]
    S --> D["6. DISTINCT<br>(Drop duplicates)"]
    D --> O["7. ORDER BY<br>(Sort final output)"]
```

### Top 7 Exam Traps to Remember
1. **Duplicates:** `SELECT` keeps duplicates by default (`DISTINCT` removes them); `UNION`/`INTERSECT`/`EXCEPT` remove duplicates by default (`ALL` keeps them).
2. **`NULL` Checks:** Never write `col = NULL` — always write `col IS NULL` or `col IS NOT NULL`.
3. **`LIKE` Wildcards:** `%` = any string (0+ chars); `_` = exactly 1 char.
4. **`GROUP BY` Rule:** Any non-aggregated column in `SELECT` must be listed in `GROUP BY`.
5. **`WHERE` vs. `HAVING`:** `WHERE` runs *before* grouping (cannot use `AVG`/`SUM`); `HAVING` runs *after* grouping (filters groups).
6. **`COUNT(*)` vs. `COUNT(col)`:** `COUNT(*)` counts `NULL` rows too; `COUNT(col)` ignores `NULL`s!
7. **Multiple Conditional Updates:** Always use `UPDATE ... SET ... CASE WHEN ... ELSE ... END` to avoid double-updating rows!
