# CCE-223: Database System — Final Examination 2024 (Complete Solution)

> **University:** Patuakhali Science and Technology University (PSTU)  
> **Department:** Computer and Communication Engineering (CCE), Faculty of CSE  
> **Exam:** Final Examination of B.Sc. Engineering in CSE | **Level:** 2, **Semester:** II | **Session:** 2022–2023 | **Exam:** July–December 2024  
> **Course Code:** CCE 223 | **Credit:** 03 | **Time:** 03 Hours | **Full Marks:** 70 *(Answer any 05 out of 06 Questions)*  
> **Source Paper:** [CCE223_Final_Exam_2024.txt](file:///home/noir/Desktop/4th/Database/Question/CCE223_Final_Exam_2024.txt)

---

## QUESTION 1

### 1[A] Reasons for Null Values & Imperative vs. Functional vs. Declarative Languages `[2 + 3 = 5 Marks]`

#### a. List two reasons why null values might be introduced into a database `[2 Marks]`
1. **Value Unknown / Missing:** A real-world attribute exists for the entity, but its exact value is currently unknown or not yet recorded (e.g., a newly registered student whose `grade` for an ongoing course is not yet published, or a missing `phone_number`).
2. **Value Not Applicable (Does Not Exist):** The attribute simply does not apply to that specific entity instance (e.g., `spouse_name` for an unmarried student, `middle_name` for a person without one, or `manager_id` for the company CEO).

#### b. Discuss the relative merits of imperative, functional, and declarative languages `[3 Marks]`

| Paradigm | How It Works | Examples | Key Merits | Limitations |
|---|---|---|---|---|
| **Imperative** | Specifies step-by-step commands that explicitly mutate program state. | C, Java, Python | Fine-grained control over algorithms, memory, I/O, and hardware performance. | Hard to optimize automatically; verbose; tightly coupled to physical storage layout. |
| **Functional** | Evaluates pure mathematical functions without side effects or mutable state. | Relational Algebra, Haskell | Referential transparency makes expressions easy to compose, reason about, and parallelize. | Still requires specifying the order of operations/transformations. |
| **Declarative** | Specifies **what** result is desired without specifying **how** to compute it. | **SQL**, Datalog | Concise and readable; enables **automated DBMS Query Optimization** and full **physical data independence**. | Less control over low-level execution order or procedural control flow. |

---

### 1[B] Relational Algebra Queries (University Database Schema) `[5 Marks]`

> **Schema:**  
> `classroom(building, room_number, capacity)`, `department(dept_name, building, budget)`, `course(course_id, title, dept_name, credits)`, `instructor(ID, name, dept_name, salary)`, `section(course_id, sec_id, semester, year, building, room_number, time_slot_id)`, `teaches(ID, course_id, sec_id, semester, year)`, `student(ID, name, dept_name, tot_cred)`, `takes(ID, course_id, sec_id, semester, year, grade)`, `advisor(s_ID, i_ID)`, `time_slot(time_slot_id, day, start_time, end_time)`, `prereq(course_id, prereq_id)`

**Answers:**

#### a. Find the ID and name of each student who has a total credit value greater than 100.

```math
\Pi_{\text{ID, name}}\left(\sigma_{\text{tot\_cred} > 100}(\text{student})\right)
```

#### b. Find the ID and name of each instructor who teaches at least one course in the "Biology" department.

```math
\Pi_{\text{instructor.ID, instructor.name}}\left(\sigma_{\text{course.dept\_name} = \text{'Biology'}}(\text{instructor} \bowtie \text{teaches} \bowtie \text{course})\right)
```

#### c. Find the ID and title of each course that has been taught in a room numbered "100".

```math
\Pi_{\text{course.course\_id, course.title}}\left(\sigma_{\text{room\_number} = \text{'100'}}(\text{course} \bowtie \text{section})\right)
```

#### d. Find the ID and name of each student who has taken a course from the instructor with ID `'10101'`.

```math
\Pi_{\text{student.ID, student.name}}\left(\sigma_{\text{teaches.ID} = \text{'10101'}}(\text{student} \bowtie \text{takes} \bowtie \text{teaches})\right)
```

#### e. Find the ID and name of each instructor who has not taught any course in the semester `'Fall'`.

```math
\begin{aligned}
\text{All\_Instructors} &\leftarrow \Pi_{\text{ID, name}}(\text{instructor}) \\
\text{Fall\_Instructors} &\leftarrow \Pi_{\text{instructor.ID, instructor.name}}\left(\sigma_{\text{semester} = \text{'Fall'}}(\text{instructor} \bowtie \text{teaches})\right) \\
\text{Result} &= \text{All\_Instructors} - \text{Fall\_Instructors}
\end{aligned}
```

---

### 1[C] ER Model for a Hospital Management System `[3 Marks]`

> **Question:** Propose an Entity-Relationship (ER) model for a Hospital Management System, clearly defining the entities, attributes, and relationships.

**Answer:**

```mermaid
erDiagram
    PATIENT {
        string patient_id PK
        string name
        date dob
        string gender
        string blood_group
        string phone
    }
    DOCTOR {
        string doctor_id PK
        string name
        string specialization
        string phone
    }
    DEPARTMENT {
        string dept_id PK
        string dept_name
        string location
    }
    APPOINTMENT {
        string appt_id PK
        date appt_date
        string status
        string diagnosis
    }
    ROOM {
        string room_no PK
        string room_type
        decimal daily_rate
    }
    BILL {
        string bill_id PK
        decimal amount
        date bill_date
        string payment_status
    }

    DEPARTMENT ||--|{ DOCTOR : "employs (1:N)"
    PATIENT ||--o{ APPOINTMENT : "books (1:N)"
    DOCTOR ||--o{ APPOINTMENT : "conducts (1:N)"
    PATIENT }o--o| ROOM : "admitted_to (N:1)"
    PATIENT ||--o{ BILL : "incurs (1:N)"
```

- **Entities & Key Attributes:**
  1. `PATIENT`: `patient_id` (PK), `name`, `dob`, `gender`, `blood_group`, `phone`.
  2. `DOCTOR`: `doctor_id` (PK), `name`, `specialization`, `phone`.
  3. `DEPARTMENT`: `dept_id` (PK), `dept_name`, `location`.
  4. `APPOINTMENT`: `appt_id` (PK), `appt_date`, `status`, `diagnosis`.
  5. `ROOM`: `room_no` (PK), `room_type`, `daily_rate`.
  6. `BILL`: `bill_id` (PK), `amount`, `bill_date`, `payment_status`.
- **Relationships:** `Employs` ($1:N$), `Books` ($1:N$), `Conducts` ($1:N$), `Admitted_To` ($N:1$), `Incurs` ($1:N$).

---

### 1[D] `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and `FULL JOIN` with Example `[3 Marks]`

> **Question:** What are the differences between `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and `FULL JOIN`? Explain with a small example.

**Answer:**

Consider two small tables:

| `EMPLOYEES` (`emp_id`, `name`, `dept_id`) | `DEPARTMENTS` (`dept_id`, `dept_name`) |
|---|---|
| `(1, Rahim, 10)` | `(10, Engineering)` |
| `(2, Karim, 20)` | `(20, HR)` |
| `(3, Sakib, NULL)` | `(30, Marketing)` |

1. **`INNER JOIN`:** Returns **only** rows that have matching `dept_id` values in **both** tables.
   ```sql
   SELECT e.name, d.dept_name
   FROM EMPLOYEES e INNER JOIN DEPARTMENTS d ON e.dept_id = d.dept_id;
   ```
   *Result:* `(Rahim, Engineering)`, `(Karim, HR)`. *(Sakib and Marketing are excluded.)*

2. **`LEFT OUTER JOIN` (`LEFT JOIN`):** Returns **all** rows from the left table (`EMPLOYEES`), plus matched rows from the right table; unmatched right attributes become `NULL`.
   ```sql
   SELECT e.name, d.dept_name
   FROM EMPLOYEES e LEFT JOIN DEPARTMENTS d ON e.dept_id = d.dept_id;
   ```
   *Result:* `(Rahim, Engineering)`, `(Karim, HR)`, `(Sakib, NULL)`.

3. **`RIGHT OUTER JOIN` (`RIGHT JOIN`):** Returns **all** rows from the right table (`DEPARTMENTS`), plus matched rows from the left table; unmatched left attributes become `NULL`.
   ```sql
   SELECT e.name, d.dept_name
   FROM EMPLOYEES e RIGHT JOIN DEPARTMENTS d ON e.dept_id = d.dept_id;
   ```
   *Result:* `(Rahim, Engineering)`, `(Karim, HR)`, `(NULL, Marketing)`.

4. **`FULL OUTER JOIN` (`FULL JOIN`):** Returns **all** rows from **both** tables, matching where possible and padding non-matches on either side with `NULL`.
   ```sql
   SELECT e.name, d.dept_name
   FROM EMPLOYEES e FULL OUTER JOIN DEPARTMENTS d ON e.dept_id = d.dept_id;
   ```
   *Result:* `(Rahim, Engineering)`, `(Karim, HR)`, `(Sakib, NULL)`, `(NULL, Marketing)`.

---

## QUESTION 2

### 2[A] Seven SQL Queries (Employee–Works–Company–Manages Schema) `[7 Marks]`

> **Schema:**  
> `employee(ID, person_name, street, city)`  
> `works(ID, company_name, salary)`  
> `company(company_name, city)`  
> `manages(ID, manager_id)`

**Answers:**

#### a.) ID, name, and city of residence of each employee who works for `"First Bank Corporation"` and earns more than \$10,000.
```sql
SELECT e.ID, e.person_name, e.city
FROM employee e
JOIN works w ON e.ID = w.ID
WHERE w.company_name = 'First Bank Corporation'
  AND w.salary > 10000;
```

#### b.) ID, name, and city of residence of each employee who works for `"First Bank Corporation"` and lives in the same city as the company for which they work.
```sql
SELECT e.ID, e.person_name, e.city
FROM employee e
JOIN works w   ON e.ID = w.ID
JOIN company c ON w.company_name = c.company_name
WHERE w.company_name = 'First Bank Corporation'
  AND e.city = c.city;
```

#### c.) ID of each employee who does not work for `"First Bank Corporation"`.
```sql
SELECT ID
FROM employee
WHERE ID NOT IN (
    SELECT ID
    FROM works
    WHERE company_name = 'First Bank Corporation'
);
```
*(Using `NOT IN` against `employee` correctly includes employees who might not appear in `works` at all.)*

#### d.) ID of each employee who earns more than every employee of `"Small Bank Corporation"`.
```sql
SELECT ID
FROM works
WHERE salary > ALL (
    SELECT salary
    FROM works
    WHERE company_name = 'Small Bank Corporation'
);
```

#### e.) Name of each company located in every city in which `"Small Bank Corporation"` is located (Relational Division).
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

#### f.) Name of the company that has the most employees (including ties).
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

#### g.) Name of each company whose employees earn a higher salary, on average, than the average salary at `"First Bank Corporation"`.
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

### 2[B] Foreign-Key Violations (`advisor.i_ID` $\to$ `instructor.ID`) & `ON DELETE CASCADE` `[4 Marks]`

#### a) Insert Violation (Child Table `advisor`)
```sql
INSERT INTO advisor (s_ID, i_ID) VALUES ('2202015', '99999');
```
- *Why it fails:* Before accepting the row, the DBMS searches `instructor(ID)` for `'99999'`. Because no instructor with ID `'99999'` exists in the parent table, the insert violates referential integrity and is aborted (`parent key not found`).

#### b) Delete Violation (Parent Table `instructor`)
```sql
DELETE FROM instructor WHERE ID = '10101';
```
- *Why it fails:* One or more rows in `advisor` currently reference `i_ID = '10101'`. Deleting `'10101'` from `instructor` would leave dangling, orphaned rows in `advisor` pointing to a nonexistent instructor. By default (`ON DELETE RESTRICT` / `NO ACTION`), the DBMS rejects the deletion (`child record found`).

#### c) Effect of `ON DELETE CASCADE`
If the foreign key is declared with `ON DELETE CASCADE`:
```sql
FOREIGN KEY (i_ID) REFERENCES instructor(ID) ON DELETE CASCADE
```
When `DELETE FROM instructor WHERE ID = '10101';` executes:
1. **`instructor` table:** The row where `ID = '10101'` is deleted.
2. **`advisor` table:** The DBMS **automatically deletes every row** in `advisor` where `i_ID = '10101'`. Referential integrity is preserved automatically with zero orphaned rows.

---

### 2[C] MySQL Numeric Data Types & `%` / `_` Wildcards in `LIKE` `[3 Marks]`

#### i. Numeric Data Types in MySQL
1. **Exact Integer Types:** `TINYINT` (1 byte), `SMALLINT` (2 bytes), `MEDIUMINT` (3 bytes), `INT` / `INTEGER` (4 bytes), `BIGINT` (8 bytes) — all support `SIGNED` and `UNSIGNED`.
2. **Exact Fixed-Point Types:** `DECIMAL(M, D)` / `NUMERIC(M, D)` — stores exact decimal values without rounding errors (ideal for currency/financial amounts).
3. **Approximate Floating-Point Types:** `FLOAT` (4-byte single precision) and `DOUBLE` (8-byte double precision) — used for scientific calculations.
4. **Bit-Value Type:** `BIT(M)` — stores $M$-bit binary values (1 to 64 bits).

#### ii. Meaning of `%` and `_` in the `LIKE` Operator
- **`%` (Percent Sign):** Matches **zero, one, or any number of characters**.
  - *Example:* `WHERE name LIKE 'Ra%'` matches `'Ra'`, `'Rahim'`, `'Rakibul'`.
- **`_` (Underscore):** Matches **exactly one single character**.
  - *Example:* `WHERE student_id LIKE '__02%'` matches any ID whose 3rd and 4th characters are `'02'` (e.g., `'2202015'`).

---

## QUESTION 3

### 3[A] MySQL Triggers: Definition & Implementation `[4 Marks]`

> **Question:** What is a trigger in MySQL? How do you implement it?

**Answer:**

- **Definition:** A **MySQL Trigger** is a named stored database program attached to a specific table that **executes automatically** in response to a DML event (`INSERT`, `UPDATE`, or `DELETE`), either `BEFORE` or `AFTER` each affected row (`FOR EACH ROW`).
- **General Syntax:**
  ```sql
  DELIMITER $$
  CREATE TRIGGER trigger_name
  {BEFORE | AFTER} {INSERT | UPDATE | DELETE}
  ON table_name FOR EACH ROW
  BEGIN
      -- SQL / procedural logic using OLD.col and NEW.col
  END$$
  DELIMITER ;
  ```
- **Complete Implementation Example (Salary Audit Trigger):**
  ```sql
  CREATE TABLE Salary_Audit (
      audit_id    INT AUTO_INCREMENT PRIMARY KEY,
      emp_id      INT,
      old_salary  DECIMAL(10, 2),
      new_salary  DECIMAL(10, 2),
      changed_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  );

  DELIMITER $$
  CREATE TRIGGER trg_after_salary_update
  AFTER UPDATE ON Employees
  FOR EACH ROW
  BEGIN
      IF OLD.salary <> NEW.salary THEN
          INSERT INTO Salary_Audit (emp_id, old_salary, new_salary)
          VALUES (OLD.emp_id, OLD.salary, NEW.salary);
      END IF;
  END$$
  DELIMITER ;
  ```
- **Management Commands:** View triggers with `SHOW TRIGGERS;`; remove with `DROP TRIGGER trg_after_salary_update;`.

---

### 3[B] DBMS Role in Integrity & Security + `DELETE` vs. `TRUNCATE` vs. `DROP` `[4 Marks]`

#### i. Role of DBMS in Handling Data Integrity and Security `[2 Marks]`
- **Data Integrity:** Enforces domain rules (`NOT NULL`, `CHECK`), entity integrity (`PRIMARY KEY`), referential integrity (`FOREIGN KEY`), triggers, and ACID concurrency/recovery so data remains accurate and consistent across concurrent users and crashes.
- **Data Security:** Provides authentication (salted password hashing, account lockout profiles), authorization (`GRANT`/`REVOKE` roles), Views (restricting column/row visibility), auditing, and encryption at rest/in transit.

#### ii. Difference Between `DELETE`, `TRUNCATE`, and `DROP` in MySQL `[2 Marks]`

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| **Command Type** | **DML** (Data Manipulation Language) | **DDL** (Data Definition Language) | **DDL** (Data Definition Language) |
| **Scope** | Removes specific rows (using `WHERE`) or all rows. | Removes **all rows** immediately (no `WHERE`). | Permanently removes **all rows AND the table structure/indexes**. |
| **Rollback?** | **Yes** (row-by-row undo log; rollbackable before `COMMIT`). | **No** (implicit commit in MySQL/Oracle). | **No** (implicit commit). |
| **Triggers Fired?** | Fires `ON DELETE` triggers. | Does **NOT** fire `DELETE` triggers. | Does **NOT** fire triggers. |
| **AUTO_INCREMENT** | Preserves counter. | Resets `AUTO_INCREMENT` counter to 1. | Table no longer exists. |
| **Speed** | Slower (logs every deleted row). | Very fast (deallocates data pages). | Instantaneous. |

---

### 3[C] ACID Concept Using a Bank Application Transfer Scenario `[4 Marks]`

> **Question:** Explain ACID concept using a bank application scenario with account transfers and a set of transactions that access and update data items.

**Answer:**

Suppose Account $A$ has <span>$</span>1000 and Account $B$ has <span>$</span>2000. Transaction $T_1$ transfers <span>$</span>50 from $A$ to $B$ (`R(A); A := A - 50; W(A); R(B); B := B + 50; W(B); Commit`), while Transaction $T_2$ audits total bank deposits (`R(A); R(B); Output(A + B)`).

1. **Atomicity ("All-or-Nothing"):**
   - Either **both** debit from $A$ and credit to $B$ occur, or **neither** occurs.
   - If a server power failure happens after `W(A)` (debiting <span>$</span>50) and before `W(B)`, the DBMS Recovery Manager rolls back $T_1$ so $A$ returns to <span>$</span>1000 and no money vanishes.
2. **Consistency (Preservation of Database Invariants):**
   - Executing $T_1$ transitions the database from one consistent state to another, preserving the accounting invariant:

```math
\text{Balance}(A) + \text{Balance}(B) = \text{Constant} \quad (1000 + 2000 = 950 + 2050 = 3000)
```

3. **Isolation (Concurrent Independence):**
   - When $T_1$ and $T_2$ run concurrently, $T_2$ must **never** observe the inconsistent intermediate state ($A = 950, B = 2000 \implies \text{total} = 2950$).
   - Concurrency control ensures $T_2$ sees either the state strictly before $T_1$ (`3000`) or strictly after $T_1$ (`3000`).
4. **Durability (Permanent Persistence):**
   - Once $T_1$ commits (`A = 950, B = 2050`), Write-Ahead Logging (WAL) guarantees the updated balances survive crashes, restarts, or disk failures permanently.

---

### 3[D] Serializability & Conflict Serializability Testing of Schedules (a) and (b) `[2 Marks]`

#### Schedule (a):
Operations: `R1(A)`, `R1(C)`, `R2(B)`, `W1(A)`, `R3(A)`, `W3(C)`, `W2(B)`.

1. **On item $A$:** `W1(A)` precedes `R3(A)` (`WR` conflict) $\implies$ **Edge $`T_1 \longrightarrow T_3`$**.
2. **On item $C$:** `R1(C)` precedes `W3(C)` (`RW` conflict) $\implies$ **Edge $`T_1 \longrightarrow T_3`$**.
3. **On item $B$:** Only $T_2$ accesses $B$ (`R2(B)`, `W2(B)`) $\implies$ no cross-transaction conflict.
4. **Precedence Graph for (a):**

```math
V = \{ T_1, T_2, T_3 \}, \quad E = \{ T_1 \longrightarrow T_3 \}
```

- **Cycle Check:** **Acyclic** (no directed cycles).
- **Conclusion:** Schedule (a) is **Both Serializable and Conflict Serializable** (equivalent serial orders: $`\langle T_1, T_2, T_3 \rangle`$, $`\langle T_2, T_1, T_3 \rangle`$, or $`\langle T_1, T_3, T_2 \rangle`$).

#### Schedule (b):
Operations: `R3(A)`, `R2(A)`, `W3(A)`, `R2(B)`, `W2(B)`, `R1(B)`, `W3(B)`.

1. **On item $A$:** `R2(A)` precedes `W3(A)` (`RW` conflict) $\implies$ **Edge $`T_2 \longrightarrow T_3`$**. *(Note: `R3(A)` and `R2(A)` do not conflict.)*
2. **On item $B$:**
   - `W2(B)` precedes `R1(B)` (`WR` conflict) $\implies$ **Edge $`T_2 \longrightarrow T_1`$**.
   - `R1(B)` precedes `W3(B)` (`RW` conflict) $\implies$ **Edge $`T_1 \longrightarrow T_3`$**.
   - `W2(B)` precedes `W3(B)` (`WW` conflict) $\implies$ **Edge $`T_2 \longrightarrow T_3`$**.
3. **Precedence Graph for (b):**

```math
V = \{ T_1, T_2, T_3 \}, \quad E = \{ T_2 \longrightarrow T_1, \; T_1 \longrightarrow T_3, \; T_2 \longrightarrow T_3 \}
```

- **Cycle Check:** Forms a strict DAG ($`T_2 \to T_1 \to T_3`$) with **NO cycles**.
- **Conclusion:** Schedule (b) is **Both Serializable and Conflict Serializable** (unique equivalent serial order: $`\langle T_2, T_1, T_3 \rangle`$).

---

## QUESTION 4

### 4[A] Attribute Types with Real Examples `[7 Marks]`

> **Question:** Describe attributes types with real example.

**Answer:**

1. **Simple (Atomic) Attribute:** Indivisible scalar value *(Single Oval)*.
   - *Real Example:* Student's `Gender` (`'Male'`), `CGPA` (`3.85`).
2. **Composite Attribute:** Decomposable into meaningful sub-parts *(Branching Ovals)*.
   - *Real Example:* `Full_Name` $\to$ (`First_Name: 'Tanvir'`, `Last_Name: 'Hasan'`); `Address` $\to$ (`Street`, `District: 'Patuakhali'`, `Postal_Code: '8602'`).
3. **Single-Valued Attribute:** Exactly one value per entity instance *(Single Oval)*.
   - *Real Example:* `NID` (`1999123456789`), `Date_of_Birth` (`2003-05-14`).
4. **Multi-Valued Attribute:** Can hold multiple values for one entity *(Double Oval)*.
   - *Real Example:* `Phone_Numbers` (`{'01711-000111', '01912-000222'}`), `Programming_Languages` (`{'C++', 'SQL', 'Python'}`).
5. **Stored Attribute:** Physically stored on disk *(Solid Oval)*.
   - *Real Example:* `Date_of_Birth`, `Joining_Date`, `Basic_Salary`.
6. **Derived Attribute:** Computed dynamically from stored attributes *(Dashed Oval)*.
   - *Real Example:* `Age` = $`\text{Floor}((\text{CURRENT\_DATE} - \text{Date\_of\_Birth}) / 365.25)`$, `Gross_Salary`.
7. **Key Attribute:** Uniquely identifies every entity instance *(Underlined Oval)*.
   - *Real Example:* `Student_ID` (`'2202015'`), `Employee_ID`.
8. **Null Attribute:** Accepts `NULL` when unknown or inapplicable (e.g., `Middle_Name`, `Termination_Date` for an active employee).

---

### 4[B] Define Primary Key, Candidate Key, Foreign Key & Composite Key with Examples `[7 Marks]`

Consider the university tables:
- `DEPARTMENT(Dept_ID, Dept_Name)`
- `STUDENT(Student_ID, Reg_No, NID, Name, Dept_ID)`
- `ENROLLMENT(Student_ID, Course_ID, Semester, Grade)`

#### a) Primary Key
- **Definition:** The single candidate key chosen by the database designer to uniquely identify every tuple in a table. Enforces **Entity Integrity** (must be strictly `UNIQUE` and `NOT NULL`).
- **Example:** `Student_ID` in `STUDENT`; `Dept_ID` in `DEPARTMENT`.

#### b) Candidate Key
- **Definition:** A **minimal superkey** — a set of attributes that uniquely identifies every row in a relation such that no proper subset is also unique. A table may have multiple candidate keys (one becomes the Primary Key; the rest are Alternate Keys).
- **Example:** In `STUDENT`, `{Student_ID}`, `{Reg_No}`, and `{NID}` are all Candidate Keys.

#### c) Foreign Key
- **Definition:** An attribute (or group of attributes) in a child (referencing) table whose values must either match an existing Primary Key value in a parent (referenced) table or be `NULL`. Enforces **Referential Integrity**.
- **Example:** `Dept_ID` in `STUDENT` references `DEPARTMENT(Dept_ID)`.

#### d) Composite Key
- **Definition:** A primary or candidate key formed by combining **two or more attributes** together because no single column alone guarantees row uniqueness.
- **Example:** `(Student_ID, Course_ID, Semester)` in `ENROLLMENT` (a student can take multiple courses, and multiple students take the same course, so the combination uniquely identifies each enrollment).

---

## QUESTION 5

### 5[A] Normalization & Normal Forms with Suitable Examples `[7 Marks]`

> **Question:** What is Normalization in a database? Explain the different types (forms) of normalization with suitable examples.

**Answer:**

**Normalization** is the systematic process of decomposing database tables using functional dependencies to eliminate data redundancy and prevent **insertion, update, and deletion anomalies**.

1. **1NF (First Normal Form):** Eliminates repeating groups; every cell must contain a single **atomic** value.
   - *Example:* Split `Student(101, Rahim, {CCE223, MAT211})` into `(101, Rahim, CCE223)` and `(101, Rahim, MAT211)`.
2. **2NF (Second Normal Form):** Must be in 1NF + **no partial dependencies** (no non-prime attribute depends on a proper subset of a composite primary key).
   - *Violation:* $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}}, \text{Student\_Name}, \text{Project\_Title})`$ (`Student_ID -> Student_Name`).
   - *2NF Decomposition:*
     - $`\text{Student}(\underline{\text{Student\_ID}}, \text{Student\_Name})`$
     - $`\text{Project}(\underline{\text{Project\_ID}}, \text{Project\_Title})`$
     - $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}})`$
3. **3NF (Third Normal Form):** Must be in 2NF + **no transitive dependencies** (for every non-trivial FD $X \to Y$, either $X$ is a superkey OR $Y$ is a prime attribute).
   - *Violation:* $`\text{Student\_Exam}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID}, \text{Dept\_Name})`$ (`Roll_No -> Dept_ID -> Dept_Name`).
   - *3NF Decomposition:*
     - $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID})`$
     - $`\text{Department}(\underline{\text{Dept\_ID}}, \text{Dept\_Name})`$
4. **BCNF (Boyce–Codd Normal Form):** Must be in 3NF + for **every** non-trivial FD $X \to Y$, $X$ **must be a superkey**.
   - *Violation:* `Student_Advisor(Student, Subject, Advisor)` with `(Student, Subject) -> Advisor` and `Advisor -> Subject` (`Advisor` is not a superkey).
   - *BCNF Decomposition:*
     - $`\text{Advisor\_Subject}(\underline{\text{Advisor}}, \text{Subject})`$
     - $`\text{Student\_Advisor}(\underline{\text{Student, Advisor}})`$
5. **4NF (Fourth Normal Form):** In BCNF + no non-trivial **Multivalued Dependencies** ($\alpha \twoheadrightarrow \beta$ unless $\alpha$ is a superkey).
   - *Example:* Split `Instructor(ID, Mobile_No, Hobby)` into `Instructor_Mobile(ID, Mobile_No)` and `Instructor_Hobby(ID, Hobby)`.
6. **5NF (Fifth Normal Form / PJNF):** In 4NF + every **Join Dependency** is implied by candidate keys (eliminates lossless 3-way join redundancy).

---

### 5[B] Entity Concepts, Strong vs. Weak Entities & Entity Identification `[7 Marks]`

#### a) What is an entity in a database? Give two examples.
An **entity** is a distinguishable real-world object, person, place, event, or concept about which data is stored in a database.
- *Example 1:* A specific student — `Student(ID='2202015', Name='Tanvir', Dept='CCE')`.
- *Example 2:* A specific course — `Course(Course_ID='CCE-223', Title='Database System', Credits=3)`.

#### b) Differentiate between Strong Entity and Weak Entity with Example Diagrams

| Aspect | Strong Entity Set | Weak Entity Set |
|---|---|---|
| **Primary Key** | Has its own independent Primary Key. | No independent PK; has a **Partial Key (Discriminator)** (dashed underline). |
| **Existence Dependency** | Exists independently. | Existence-dependent on an Owner (Strong) entity set. |
| **ER Box Notation** | **Single Rectangle**. | **Double Rectangle**. |
| **Relationship Notation** | Normal relationship (**Single Diamond**). | Identifying relationship (**Double Diamond**) + **Double Line** (total participation). |
| **Full Key Formula** | Own Primary Key. | $[\text{Owner Primary Key}] \cup [\text{Discriminator}]$. |

```
        ┌─────────────────┐        ╔══════════════╗      ╔═══════════════════╗
        │      LOAN       │───1────║ Loan-Payment ║===N==║      PAYMENT      ║
        │ [loan_number]   │        ╚══════════════╝      ║ [-payment_no-]    ║
        └─────────────────┘        (Identifying Rel.)    ╚═══════════════════╝
          (Strong Entity)                                   (Weak Entity)
```

#### c) Entity Identification from the Given Description
> *"A university keeps records of Students, Courses, and Teachers. Each student enrolls in multiple courses, and each course is taught by one teacher."*

- **Identified Entities (3 Strong Entities):**
  1. **`Student`** (Attributes: `student_id` PK, `name`, `dept`, `email`)
  2. **`Course`** (Attributes: `course_id` PK, `title`, `credits`)
  3. **`Teacher`** (Attributes: `teacher_id` PK, `name`, `designation`)
- **Identified Relationships:**
  - `Enrolls` ($M:N$) between `Student` and `Course`.
  - `Teaches` ($1:N$) between `Teacher` and `Course` (each course taught by 1 teacher; a teacher may teach multiple courses).

---

## QUESTION 6

### 6[A] BCSA Cybersecurity Training Grant (`CyberStudents` DDL, Data, Query, Output & Explanation) `[7 Marks]`

> **Criteria:** (i) CSE or ICT department, (ii) Completed `"Cryptography & Network Security"`, (iii) `CGPA > 3.60`, (iv) No academic misconduct record.

#### a) Create Table `CyberStudents`
```sql
CREATE TABLE CyberStudents (
    student_id        VARCHAR2(15) PRIMARY KEY,
    student_name      VARCHAR2(60) NOT NULL,
    department        VARCHAR2(15) NOT NULL,
    completed_course  VARCHAR2(100),
    cgpa              NUMBER(3, 2) CHECK (cgpa BETWEEN 0.00 AND 4.00),
    misconduct_record VARCHAR2(10) DEFAULT 'No' CHECK (misconduct_record IN ('Yes', 'No'))
);
```

#### b) Insert Sample Data
```sql
INSERT INTO CyberStudents VALUES ('2202001', 'Arafat Hossain', 'CSE', 'Cryptography & Network Security', 3.85, 'No');
INSERT INTO CyberStudents VALUES ('2202002', 'Mehedi Hasan',   'ICT', 'Cryptography & Network Security', 3.72, 'No');
INSERT INTO CyberStudents VALUES ('2202003', 'Rakib Hasan',    'CSE', 'Cryptography & Network Security', 3.60, 'No');
INSERT INTO CyberStudents VALUES ('2202004', 'Sumaiya Akter',  'EEE', 'Cryptography & Network Security', 3.90, 'No');
INSERT INTO CyberStudents VALUES ('2202005', 'Nabila Islam',   'CSE', 'Database Systems',                3.88, 'No');
INSERT INTO CyberStudents VALUES ('2202006', 'Fahim Ahmed',    'ICT', 'Cryptography & Network Security', 3.95, 'Yes');
```

#### c) SQL Query to Find Eligible Students
```sql
SELECT student_id, student_name, department, cgpa
FROM CyberStudents
WHERE department IN ('CSE', 'ICT')
  AND completed_course = 'Cryptography & Network Security'
  AND cgpa > 3.60
  AND misconduct_record = 'No';
```

#### d) Expected Output
| `student_id` | `student_name` | `department` | `cgpa` |
|---|---|---|---|
| `2202001` | Arafat Hossain | CSE | 3.85 |
| `2202002` | Mehedi Hasan | ICT | 3.72 |

#### e) Explanation of Each Part of the SQL Query
1. **`SELECT student_id, student_name, department, cgpa`:** Projects only the relevant identifying and merit columns of qualifying candidates.
2. **`FROM CyberStudents`:** Specifies the target table containing student records.
3. **`department IN ('CSE', 'ICT')`:** Enforces **Criterion (i)** — accepts only CSE or ICT students (rejects `Sumaiya Akter` from EEE).
4. **`AND completed_course = 'Cryptography & Network Security'`:** Enforces **Criterion (ii)** — ensures completion of the required course (rejects `Nabila Islam`).
5. **`AND cgpa > 3.60`:** Enforces **Criterion (iii)** — strictly greater than `3.60` (rejects `Rakib Hasan` whose CGPA is exactly `3.60`).
6. **`AND misconduct_record = 'No'`:** Enforces **Criterion (iv)** — ensures clean disciplinary standing (rejects `Fahim Ahmed`).

---

### 6[B] Oracle Data Types, Displaying User Profiles & Viewing Account Expiration Dates `[7 Marks]`

#### a) Different Data Types Available in Oracle with Examples
1. **Character Types:**
   - `CHAR(n)`: Fixed-length string padded with blanks (e.g., `gender CHAR(1)`).
   - `VARCHAR2(n)`: Variable-length string up to 4000 bytes (e.g., `name VARCHAR2(50)`).
   - `NCHAR(n)` / `NVARCHAR2(n)`: Unicode character strings.
2. **Numeric Types:**
   - `NUMBER(p, s)`: Exact numeric with precision $p$ and scale $s$ (e.g., `salary NUMBER(10, 2)`, `cgpa NUMBER(3, 2)`).
   - `BINARY_FLOAT` / `BINARY_DOUBLE`: Floating-point types.
3. **Date / Time Types:**
   - `DATE`: Date and time to seconds (e.g., `dob DATE`).
   - `TIMESTAMP`: Date and time with fractional seconds and optional time zone.
4. **Large Object (LOB) Types:**
   - `CLOB` (large character text), `BLOB` (binary multimedia files), `BFILE` (external OS file pointer).

#### b) Displaying a User Profile & Account Expiration Dates in Oracle
1. **Check which profile is assigned to a specific user:**
   ```sql
   SELECT username, profile
   FROM dba_users
   WHERE username = 'STUDENT_USER';
   ```
2. **Display all resource & password parameters of that profile:**
   ```sql
   SELECT profile, resource_name, resource_type, limit
   FROM dba_profiles
   WHERE profile = 'DEFAULT'
   ORDER BY resource_type, resource_name;
   ```
   *(Current user's own limits can also be viewed via `SELECT * FROM user_resource_limits;`.)*
3. **View account expiration dates of all users in Oracle:**
   ```sql
   SELECT username, account_status, expiry_date, lock_date, profile
   FROM dba_users
   ORDER BY expiry_date;
   ```
