# Note 04: Structured Query Language (SQL) — Queries, Joins & Referential Integrity [Sobuz Sir & Murad Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Dr. Md. Samsuzzaman: `ch3(1).pptx.pdf`, `ch4(1).pptx.pdf`  
> - Prof. Golam Md. Muradul Bashir: `Core RDBMS & SQL 21-7-26.pptx`, `DDL.txt`, `DML.txt`  
> **Exam Coverage:** Final 2020 (Q3), Final 2022 (Q1[D], Q2[A], Q2[B]), Final 2024 (Q1[D], Q2[A], Q2[B], Q2[C])

---

## 1. Core Theoretical Foundations

### 1.1 SQL Data Types & Pattern Matching [Sobuz Sir & Murad Sir]
- **Numeric Data Types in MySQL:** `TINYINT`, `SMALLINT`, `MEDIUMINT`, `INT` / `INTEGER`, `BIGINT`, `DECIMAL(p, s)` (exact fixed-point), `FLOAT`, `DOUBLE` (floating-point).
- **Pattern Matching (`LIKE` Operator):**
  - `%` (Percent): Matches any sequence of zero or more characters.
  - `_` (Underscore): Matches exactly one single character.
  - *Example:* `WHERE name LIKE 'A%'` (starts with 'A'); `WHERE code LIKE 'CSE_23'` (matches 'CSE223', 'CSE123').

---

### 1.2 Comprehensive Analysis of Joins with Concrete Example [Sobuz Sir & Murad Sir]
*(Final Exam 2024, Q1[D] — 3 Marks)*

Consider two sample tables:

```
Table: EMPLOYEES                    Table: DEPARTMENTS
┌────────┬──────────┬─────────┐     ┌─────────┬──────────────┐
│ Emp_ID │   Name   │ Dept_ID │     │ Dept_ID │  Dept_Name   │
├────────┼──────────┼─────────┤     ├─────────┼──────────────┤
│   1    │  Rahim   │   10    │     │   10    │ Engineering  │
│   2    │  Karim   │   20    │     │   20    │ Human Res    │
│   3    │  Sakib   │  NULL   │     │   30    │ Marketing    │
└────────┴──────────┴─────────┘     └─────────┴──────────────┘
```

```mermaid
graph LR
    subgraph Types of Joins
        IJ["INNER JOIN<br>Only matching records"]
        LJ["LEFT JOIN<br>All Left + Matching Right"]
        RJ["RIGHT JOIN<br>Matching Left + All Right"]
        FJ["FULL JOIN<br>All records from both sides"]
    end
```

1. **INNER JOIN:**
   - Returns only the records that have matching values in both tables.
   ```sql
   SELECT e.Name, d.Dept_Name FROM EMPLOYEES e INNER JOIN DEPARTMENTS d ON e.Dept_ID = d.Dept_ID;
   ```
   *Result:* $\langle \text{Rahim, Engineering} \rangle$, $\langle \text{Karim, Human Res} \rangle$. *(Sakib and Marketing are excluded).*
2. **LEFT OUTER JOIN (LEFT JOIN):**
   - Returns all records from the left table, plus matched records from the right table. Unmatched right attributes are padded with `NULL`.
   *Result:* $\langle \text{Rahim, Engineering} \rangle$, $\langle \text{Karim, Human Res} \rangle$, $\langle \text{Sakib, NULL} \rangle$.
3. **RIGHT OUTER JOIN (RIGHT JOIN):**
   - Returns all records from the right table, plus matched records from the left table. Unmatched left attributes are padded with `NULL`.
   *Result:* $\langle \text{Rahim, Engineering} \rangle$, $\langle \text{Karim, Human Res} \rangle$, $\langle \text{NULL, Marketing} \rangle$.
4. **FULL OUTER JOIN:**
   - Combines the results of both Left and Right outer joins. Returns all records when there is a match in either left or right table.
   *Result:* $\langle \text{Rahim, Engineering} \rangle$, $\langle \text{Karim, Human Res} \rangle$, $\langle \text{Sakib, NULL} \rangle$, $\langle \text{NULL, Marketing} \rangle$.

---

### 1.3 Referential Integrity & Foreign Key Violations [Sobuz Sir & Murad Sir]
*(Final Exam 2022 Q1[D] & Final Exam 2024 Q2[B] — 4 Marks)*

Consider the foreign key constraint:

```math
\text{advisor}(s\_ID, i\_ID) \quad \text{FOREIGN KEY } (i\_ID) \text{ REFERENCES } \text{instructor}(ID)
```

1. **Insert Violations (Referencing Child Table):**
   - *Example:* Attempting to execute:
     ```sql
     INSERT INTO advisor (s_ID, i_ID) VALUES ('2302027', '99999');
     ```
   - *Why it fails:* The DBMS checks `instructor` table for $ID = \text{'99999'}$. If no such instructor exists, the insert violates referential integrity and is aborted with: `ORA-02291: integrity constraint violated - parent key not found`.
2. **Delete Violations (Referenced Parent Table):**
   - *Example:* Attempting to delete an active instructor:
     ```sql
     DELETE FROM instructor WHERE ID = '10101';
     ```
   - *Why it fails:* If student '12345' has instructor '10101' as their advisor in the `advisor` table, deleting instructor '10101' leaves an orphaned row in `advisor`. The default constraint `ON DELETE RESTRICT` aborts the delete with: `ORA-02292: integrity constraint violated - child record found`.
3. **Cascading Actions (`ON DELETE CASCADE`):**
   - If defined with `FOREIGN KEY (i_ID) REFERENCES instructor(ID) ON DELETE CASCADE`:
     - When `DELETE FROM instructor WHERE ID = '10101'` is executed:
       1. Instructor '10101' is successfully deleted from `instructor`.
       2. The DBMS **automatically cascades** the deletion to `advisor`, deleting all rows where $`i\_ID = \text{'10101'}`$. No orphaned rows remain.

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2024, Q2[A]] — 7 Complex SQL Queries (Employee-Company-Manages Schema) [Sobuz Sir]
> **Question:** Consider the relational database:  
> `employee(ID, person_name, street, city)`  
> `works(ID, company_name, salary)`  
> `company(company_name, city)`  
> `manages(ID, manager_id)`  
> Give an expression in SQL for each of the following queries: **[7 Marks]**

**Answers:**

#### a.) Find the ID, name, and city of residence of each employee who works for "First Bank Corporation" and earns more than \$10,000.
```sql
SELECT e.ID, e.person_name, e.city
FROM employee e
JOIN works w ON e.ID = w.ID
WHERE w.company_name = 'First Bank Corporation'
  AND w.salary > 10000;
```

#### b.) Find the ID, name, and city of residence of each employee who works for "First Bank Corporation" and lives in the same city as the company is located.
```sql
SELECT e.ID, e.person_name, e.city
FROM employee e
JOIN works w ON e.ID = w.ID
JOIN company c ON w.company_name = c.company_name
WHERE w.company_name = 'First Bank Corporation'
  AND e.city = c.city;
```

#### c.) Find the ID of each employee who does not work for "First Bank Corporation".
```sql
SELECT ID 
FROM employee
WHERE ID NOT IN (
    SELECT ID 
    FROM works 
    WHERE company_name = 'First Bank Corporation'
);
```

#### d.) Find the ID of each employee who earns more than every employee of "Small Bank Corporation".
```sql
SELECT ID 
FROM works
WHERE salary > ALL (
    SELECT salary 
    FROM works 
    WHERE company_name = 'Small Bank Corporation'
);
```

#### e.) Assume that companies may be located in several cities. Find the name of each company that is located in every city in which "Small Bank Corporation" is located.
*(Relational Division using `NOT EXISTS`)*
```sql
SELECT c1.company_name
FROM company c1
WHERE c1.company_name <> 'Small Bank Corporation'
  AND NOT EXISTS (
      SELECT c2.city 
      FROM company c2 
      WHERE c2.company_name = 'Small Bank Corporation'
      EXCEPT
      SELECT c3.city 
      FROM company c3 
      WHERE c3.company_name = c1.company_name
  );
```

#### f.) Find the name of the company that has the most employees (or companies, in the case of a tie).
```sql
SELECT company_name
FROM works
GROUP BY company_name
HAVING COUNT(ID) >= ALL (
    SELECT COUNT(ID)
    FROM works
    GROUP BY company_name
);
```

#### g.) Find the name of each company whose employees earn a higher salary, on average, than the average salary at "First Bank Corporation".
```sql
SELECT company_name
FROM works
GROUP BY company_name
HAVING AVG(salary) > (
    SELECT AVG(salary)
    FROM works
    WHERE company_name = 'First Bank Corporation'
);
```

---

### [Final Exam 2022, Q2[A]] — University GPA Calculations with Grade Points Table [Sobuz Sir]
> **Question:** Suppose you are given a relation `grade_points(grade, points)` that provides a conversion from letter grades in the takes relation to numeric scores. Write SQL queries for: **[6 Marks]**

**Answers:**

#### a. Find the total grade points earned by the student with ID '12345', across all courses taken.
```sql
SELECT SUM(c.credits * gp.points) AS total_grade_points
FROM takes t
JOIN course c ON t.course_id = c.course_id
JOIN grade_points gp ON t.grade = gp.grade
WHERE t.ID = '12345';
```

#### b. Find the grade point average (GPA) for the above student (total grade points divided by total credits).
```sql
SELECT SUM(c.credits * gp.points) / SUM(c.credits) AS GPA
FROM takes t
JOIN course c ON t.course_id = c.course_id
JOIN grade_points gp ON t.grade = gp.grade
WHERE t.ID = '12345';
```

#### c. Find the ID and the grade-point average of each student.
```sql
SELECT t.ID, SUM(c.credits * gp.points) / SUM(c.credits) AS GPA
FROM takes t
JOIN course c ON t.course_id = c.course_id
JOIN grade_points gp ON t.grade = gp.grade
GROUP BY t.ID;
```

#### d. Insert every student whose `tot_cred` attribute is greater than 100 as an instructor in the same department, with a salary of 10,000 taka.
```sql
INSERT INTO instructor (ID, name, dept_name, salary)
SELECT ID, name, dept_name, 10000
FROM student
WHERE tot_cred > 100;
```

---

### [Final Exam 2022, Q2[B]] — Advanced SQL Predicate & Case-Insensitive Queries [Sobuz Sir]
> **Question:**  
> a. The SQL `LIKE` operator is case-sensitive, but `LOWER()` can be used. Write a query that finds departments whose names contain 'sci' as a substring regardless of case. **[2 Marks]**  
> b. Consider the SQL query:  
> `select p.a1 from p, r1, r2 where p.a1 = r1.a1 or p.a1 = r2.a1;`  
> Under what conditions does the query select values of `p.a1` that are either in `r1` or in `r2`? Examine carefully cases where `r1` or `r2` may be empty. **[2 Marks]**  
> c. Find IDs of students who have retaken at least 3 distinct courses at least once (taken at least twice). **[1 Mark]**

**Answers:**

#### a. Case-Insensitive Substring Match:
```sql
SELECT dept_name 
FROM department 
WHERE LOWER(dept_name) LIKE '%sci%';
```

#### b. Evaluation under Empty Relations:
- In SQL, `FROM p, r1, r2` performs a **Cartesian Product** ($`p \times r_1 \times r_2`$).
- If **either** $r_1$ or $r_2$ is **empty**, the Cartesian product produces **zero rows** ($p \times \emptyset \times r_2 = \emptyset$).
- Therefore, the query returns an **empty result set** if either $r_1$ or $r_2$ is empty, failing to select values present in the non-empty relation.
- *Condition for correct selection:* Both $r_1$ and $r_2$ must be **non-empty** for the query to return values of $p.a_1$ that match $`r_1.a_1`$ or $`r_2.a_1`$.

#### c. Retaken Courses Query:
```sql
SELECT ID
FROM (
    SELECT ID, course_id
    FROM takes
    GROUP BY ID, course_id
    HAVING COUNT(*) >= 2
) retaken_courses
GROUP BY ID
HAVING COUNT(DISTINCT course_id) >= 3;
```

---

### [Final Exam 2020, Q3] — University SQL Queries [Sobuz Sir & Murad Sir]
> **Question:** Write SQL queries on University database for: **[7 Marks]**  
> a. Find the titles of courses in the Comp. Sci. department that have 3 credits.  
> b. Find IDs of all students taught by an instructor named Einstein (no duplicates).  
> c. Output instructor names sorted by the ratio of their salary to department budget in ascending order.

**Answers:**

#### a.
```sql
SELECT title 
FROM course 
WHERE dept_name = 'Comp. Sci.' AND credits = 3;
```

#### b.
```sql
SELECT DISTINCT t.ID 
FROM takes t
JOIN teaches te ON t.course_id = te.course_id 
               AND t.sec_id = te.sec_id 
               AND t.semester = te.semester 
               AND t.year = te.year
JOIN instructor i ON te.ID = i.ID
WHERE i.name = 'Einstein';
```

#### c.
```sql
SELECT i.name, (i.salary / d.budget) AS salary_budget_ratio
FROM instructor i
JOIN department d ON i.dept_name = d.dept_name
ORDER BY salary_budget_ratio ASC;
```
