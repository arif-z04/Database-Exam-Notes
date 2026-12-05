# Chapter 3: Introduction to SQL — Practice Exercises Solutions

> **Textbook:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, and S. Sudarshan  
> **Chapter:** Chapter 3 — *Introduction to SQL* (Practice Exercises 3.1 – 3.10, Pages 115–119)  
> **Easy Chapter Note:** [Chapter_03_Introduction_to_SQL.md](file:///home/noir/Documents/GITHUB_REPOS/Database-Exam-Notes/Note/books/Chapter_03_Introduction_to_SQL.md)

---

## Practice Exercise 3.1
> **Question:** Write the following queries in SQL, using the university schema.

#### a. Find the titles of courses in the Comp. Sci. department that have 3 credits.
```sql
SELECT title
FROM course
WHERE dept_name = 'Comp. Sci.'
  AND credits = 3;
```

#### b. Find the IDs of all students who were taught by an instructor named Einstein; make sure there are no duplicates in the result.
```sql
SELECT DISTINCT tk.ID
FROM takes tk
JOIN teaches tc
  ON tk.course_id = tc.course_id
 AND tk.sec_id    = tc.sec_id
 AND tk.semester  = tc.semester
 AND tk.year      = tc.year
JOIN instructor i
  ON tc.ID = i.ID
WHERE i.name = 'Einstein';
```

#### c. Find the highest salary of any instructor.
```sql
SELECT MAX(salary) AS max_salary
FROM instructor;
```

#### d. Find all instructors earning the highest salary (there may be more than one with the same salary).
```sql
SELECT ID, name
FROM instructor
WHERE salary = (SELECT MAX(salary) FROM instructor);
```

#### e. Find the enrollment of each section that was offered in Fall 2017.
```sql
SELECT course_id, sec_id, COUNT(ID) AS enrollment
FROM takes
WHERE semester = 'Fall' AND year = 2017
GROUP BY course_id, sec_id;
```
*(Note: To also include Fall 2017 sections that have **0 enrolled students**, query `section` with a scalar subquery:)*
```sql
SELECT s.course_id,
       s.sec_id,
       (SELECT COUNT(t.ID)
        FROM takes t
        WHERE t.course_id = s.course_id
          AND t.sec_id    = s.sec_id
          AND t.semester  = s.semester
          AND t.year      = s.year) AS enrollment
FROM section s
WHERE s.semester = 'Fall' AND s.year = 2017;
```

#### f. Find the maximum enrollment, across all sections, in Fall 2017.
```sql
WITH sec_enrollment AS (
    SELECT course_id, sec_id, COUNT(ID) AS enrollment
    FROM takes
    WHERE semester = 'Fall' AND year = 2017
    GROUP BY course_id, sec_id
)
SELECT MAX(enrollment) AS max_enrollment
FROM sec_enrollment;
```
*(Note: If no sections had any enrollments, `MAX` returns `NULL`; using the scalar-subquery CTE over `section` returns `0`.)*

#### g. Find the sections that had the maximum enrollment in Fall 2017.
```sql
WITH sec_enrollment AS (
    SELECT course_id, sec_id, COUNT(ID) AS enrollment
    FROM takes
    WHERE semester = 'Fall' AND year = 2017
    GROUP BY course_id, sec_id
)
SELECT course_id, sec_id, enrollment
FROM sec_enrollment
WHERE enrollment = (SELECT MAX(enrollment) FROM sec_enrollment);
```

---

## Practice Exercise 3.2
> **Question:** Given `grade_points(grade, points)` and the university schema, write the following queries in SQL.

#### a. Find the total grade points earned by the student with ID `'12345'`, across all courses taken by the student.
```sql
SELECT SUM(c.credits * gp.points) AS total_grade_points
FROM takes t
JOIN course c        ON t.course_id = c.course_id
JOIN grade_points gp ON t.grade     = gp.grade
WHERE t.ID = '12345';
```

#### b. Find the grade point average (GPA) for the above student (total grade points divided by total credits).
```sql
SELECT SUM(c.credits * gp.points) / SUM(c.credits) AS GPA
FROM takes t
JOIN course c        ON t.course_id = c.course_id
JOIN grade_points gp ON t.grade     = gp.grade
WHERE t.ID = '12345';
```

#### c. Find the ID and the grade-point average of each student.
```sql
SELECT t.ID,
       SUM(c.credits * gp.points) / SUM(c.credits) AS GPA
FROM takes t
JOIN course c        ON t.course_id = c.course_id
JOIN grade_points gp ON t.grade     = gp.grade
GROUP BY t.ID;
```

#### d. Reconsider parts (a)–(c) assuming some `grade` values may be `NULL`. Do the solutions still work?
- **What Happens with `NULL` Grades:**
  1. Joining `takes` with `grade_points` on `t.grade = gp.grade` automatically excludes rows where `t.grade IS NULL` (because `NULL = gp.grade` evaluates to `UNKNOWN`). This is **good** for GPA calculation because ungraded courses must **not** be added into `SUM(c.credits)` in the denominator!
  2. **Problem 1 (Part a):** If student `'12345'` has taken **zero graded courses** (all grades are `NULL`, or no courses taken), `SUM(c.credits * gp.points)` returns **`NULL`** instead of `0`.
  3. **Problem 2 (Parts b & c):** Any student who has **only `NULL` grades** (or no `takes` rows at all) completely disappears from the result of part (c), and in part (b) returns `NULL` (or risks division by zero if unguarded).
- **Fixed Versions Handling `NULL` Grades Properly:**
  ```sql
  -- Part (a) fixed: returns 0 instead of NULL if student '12345' has no graded courses
  SELECT COALESCE(SUM(c.credits * gp.points), 0) AS total_grade_points
  FROM takes t
  JOIN course c        ON t.course_id = c.course_id
  JOIN grade_points gp ON t.grade     = gp.grade
  WHERE t.ID = '12345';

  -- Part (c) fixed: includes students with no graded courses (showing NULL GPA)
  (
      SELECT t.ID,
             SUM(c.credits * gp.points) / SUM(c.credits) AS GPA
      FROM takes t
      JOIN course c        ON t.course_id = c.course_id
      JOIN grade_points gp ON t.grade     = gp.grade
      GROUP BY t.ID
  )
  UNION
  (
      SELECT s.ID, NULL AS GPA
      FROM student s
      WHERE NOT EXISTS (
          SELECT *
          FROM takes t
          WHERE t.ID = s.ID AND t.grade IS NOT NULL
      )
  );
  ```

---

## Practice Exercise 3.3
> **Question:** Write the following inserts, deletes, or updates in SQL, using the university schema.

#### a. Increase the salary of each instructor in the Comp. Sci. department by 10%.
```sql
UPDATE instructor
SET salary = salary * 1.10
WHERE dept_name = 'Comp. Sci.';
```

#### b. Delete all courses that have never been offered (i.e., do not occur in the `section` relation).
```sql
DELETE FROM course
WHERE course_id NOT IN (
    SELECT course_id
    FROM section
);
```

#### c. Insert every student whose `tot_cred` attribute is greater than 100 as an instructor in the same department, with a salary of \$10,000.
```sql
INSERT INTO instructor (ID, name, dept_name, salary)
SELECT ID, name, dept_name, 10000
FROM student
WHERE tot_cred > 100;
```

---

## Practice Exercise 3.4
> **Schema (Figure 3.17 — Insurance Database):**  
> `person(driver_id, name, address)`  
> `car(license_plate, model, year)`  
> `accident(report_number, year, location)`  
> `owns(driver_id, license_plate)`  
> `participated(report_number, license_plate, driver_id, damage_amount)`

#### a. Find the total number of people who owned cars that were involved in accidents in 2017.
```sql
SELECT COUNT(DISTINCT o.driver_id) AS total_owners
FROM owns o
JOIN participated p ON o.license_plate = p.license_plate
JOIN accident a     ON p.report_number = a.report_number
WHERE a.year = 2017;
```
> **Key Detail:** Join `owns` and `participated` on **`license_plate`** (not `driver_id`!), because the person driving the car during the accident (`participated.driver_id`) may be different from the person who owns the car (`owns.driver_id`). Using `DISTINCT` avoids double-counting an owner involved in multiple 2017 accidents.

#### b. Delete all year-2010 cars belonging to the person whose ID is `'12345'`.
```sql
DELETE FROM car
WHERE year = 2010
  AND license_plate IN (
      SELECT license_plate
      FROM owns
      WHERE driver_id = '12345'
  );
```
*(Note: This assumes foreign keys in `owns` and `participated` referencing `car(license_plate)` are defined with `ON DELETE CASCADE`; otherwise, matching rows in `owns` must be removed first.)*

---

## Practice Exercise 3.5
> **Question:** Given `marks(ID, score)` with grading rules: `F` if `score < 40`, `C` if $40 \le \text{score} < 60$, `B` if $60 \le \text{score} < 80$, and `A` if $\text{score} \ge 80$.

#### a. Display the grade for each student, based on the `marks` relation.
```sql
SELECT ID,
       CASE
           WHEN score < 40 THEN 'F'
           WHEN score < 60 THEN 'C'
           WHEN score < 80 THEN 'B'
           ELSE 'A'
       END AS grade
FROM marks;
```

#### b. Find the number of students with each grade.
```sql
WITH student_grades AS (
    SELECT ID,
           CASE
               WHEN score < 40 THEN 'F'
               WHEN score < 60 THEN 'C'
               WHEN score < 80 THEN 'B'
               ELSE 'A'
           END AS grade
    FROM marks
)
SELECT grade, COUNT(ID) AS num_students
FROM student_grades
GROUP BY grade;
```

---

## Practice Exercise 3.6
> **Question:** Write a query using `lower()` and `like` that finds departments whose names contain `"sci"` as a substring, regardless of case.

**Solution:**
```sql
SELECT dept_name
FROM department
WHERE LOWER(dept_name) LIKE '%sci%';
```

---

## Practice Exercise 3.7
> **Question:** Consider the SQL query:
> ```sql
> SELECT p.a1
> FROM p, r1, r2
> WHERE p.a1 = r1.a1 OR p.a1 = r2.a1;
> ```
> Under what conditions does the preceding query select values of `p.a1` that are either in `r1` or in `r2`? Examine carefully the cases where either `r1` or `r2` may be empty.

**Solution:**

- In SQL, `FROM p, r1, r2` first computes the **Cartesian product** $`p \times r_1 \times r_2`$.
- **Case 1 — Both $r_1$ and $r_2$ are non-empty:**
  - Every tuple in `p` is paired with every pair of tuples from $r_1$ and $r_2$.
  - Therefore, the query selects all values of `p.a1` that appear in $r_1$ **or** in $r_2$ (note: it may output **duplicate values** unless `SELECT DISTINCT p.a1` is used).
- **Case 2 — Either $r_1$ is empty ($\emptyset$) OR $r_2$ is empty ($\emptyset$) (or both):**
  - The Cartesian product of any table with an empty table is **empty**:
    $`p \times \emptyset \times r_2 = \emptyset`$ and $`p \times r_1 \times \emptyset = \emptyset`$.
  - Consequently, the query returns an **empty result set (0 rows)**—completely missing matching `p.a1` values that exist in the other non-empty relation!
- **Exact Condition:** The query selects values of `p.a1` in $r_1$ or $r_2$ **if and only if BOTH $r_1$ and $r_2$ are non-empty** (and `DISTINCT` is added if no duplicates are desired).
- *(Safe Rewrite that works even when $r_1$ or $r_2$ is empty:)*
  ```sql
  SELECT DISTINCT p.a1
  FROM p
  WHERE p.a1 IN (SELECT a1 FROM r1)
     OR p.a1 IN (SELECT a1 FROM r2);
  ```

---

## Practice Exercise 3.8
> **Schema (Figure 3.18 — Banking Database):**  
> `branch(branch_name, branch_city, assets)`  
> `customer(ID, customer_name, customer_street, customer_city)`  
> `loan(loan_number, branch_name, amount)`  
> `borrower(ID, loan_number)`  
> `account(account_number, branch_name, balance)`  
> `depositor(ID, account_number)`

#### a. Find the ID of each customer of the bank who has an account but not a loan.
```sql
(SELECT ID FROM depositor)
EXCEPT
(SELECT ID FROM borrower);
```
*(In Oracle SQL, replace `EXCEPT` with `MINUS`, or use `SELECT DISTINCT ID FROM depositor WHERE ID NOT IN (SELECT ID FROM borrower);`.)*

#### b. Find the ID of each customer who lives on the same street and in the same city as customer `'12345'`.
```sql
SELECT c1.ID
FROM customer c1, customer c2
WHERE c2.ID = '12345'
  AND c1.customer_street = c2.customer_street
  AND c1.customer_city   = c2.customer_city;
```
*(Note: Add `AND c1.ID <> '12345'` if you wish to exclude customer `'12345'` itself.)*

#### c. Find the name of each branch that has at least one customer who has an account in the bank and who lives in `"Harrison"`.
```sql
SELECT DISTINCT a.branch_name
FROM account a
JOIN depositor d ON a.account_number = d.account_number
JOIN customer c  ON d.ID             = c.ID
WHERE c.customer_city = 'Harrison';
```

---

## Practice Exercise 3.9
> **Schema (Figure 3.19 — Employee Database):**  
> `employee(ID, person_name, street, city)`  
> `works(ID, company_name, salary)`  
> `company(company_name, city)`  
> `manages(ID, manager_id)`

#### a. Find the ID, name, and city of residence of each employee who works for `"First Bank Corporation"`.
```sql
SELECT e.ID, e.person_name, e.city
FROM employee e
JOIN works w ON e.ID = w.ID
WHERE w.company_name = 'First Bank Corporation';
```

#### b. Find the ID, name, and city of residence of each employee who works for `"First Bank Corporation"` and earns more than \$10,000.
```sql
SELECT e.ID, e.person_name, e.city
FROM employee e
JOIN works w ON e.ID = w.ID
WHERE w.company_name = 'First Bank Corporation'
  AND w.salary > 10000;
```

#### c. Find the ID of each employee who does not work for `"First Bank Corporation"`.
```sql
SELECT ID
FROM employee
WHERE ID NOT IN (
    SELECT ID
    FROM works
    WHERE company_name = 'First Bank Corporation'
);
```
*(Querying `employee` instead of `works` correctly includes employees who work for zero companies, and using `NOT IN` also handles employees who work for multiple companies.)*

#### d. Find the ID of each employee who earns more than every employee of `"Small Bank Corporation"`.
```sql
SELECT ID
FROM works
WHERE salary > ALL (
    SELECT salary
    FROM works
    WHERE company_name = 'Small Bank Corporation'
);
```

#### e. Find the name of each company that is located in every city in which `"Small Bank Corporation"` is located.
```sql
SELECT DISTINCT c1.company_name
FROM company c1
WHERE NOT EXISTS (
    SELECT c2.city
    FROM company c2
    WHERE c2.company_name = 'Small Bank Corporation'
      AND c2.city NOT IN (
          SELECT c3.city
          FROM company c3
          WHERE c3.company_name = c1.company_name
      )
);
```
*(In plain English: Select `c1.company_name` if there is **no city** of `"Small Bank Corporation"` that `c1.company_name` is missing.)*

#### f. Find the name of the company that has the most employees (or companies, in the case of a tie).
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

#### g. Find the name of each company whose employees earn a higher salary, on average, than the average salary at `"First Bank Corporation"`.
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

## Practice Exercise 3.10
> **Schema:** Employee Database (Figure 3.19)

#### a. Modify the database so that the employee whose ID is `'12345'` now lives in `"Newtown"`.
```sql
UPDATE employee
SET city = 'Newtown'
WHERE ID = '12345';
```

#### b. Give each manager of `"First Bank Corporation"` a 10 percent raise unless the salary becomes greater than \$100,000; in such cases, give only a 3 percent raise.
```sql
UPDATE works
SET salary = CASE
    WHEN salary * 1.10 <= 100000 THEN salary * 1.10
    ELSE salary * 1.03
END
WHERE company_name = 'First Bank Corporation'
  AND ID IN (SELECT manager_id FROM manages);
```
> **Important Detail:** Notice the condition `salary * 1.10 <= 100000` (not `salary <= 100000`), because the question specifies *"unless the salary **becomes** greater than \$100,000"*—for example, a manager earning \$95,000 would become \$104,500 under a 10% raise, so they receive the 3% raise instead.
