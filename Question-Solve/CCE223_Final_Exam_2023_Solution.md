# CCE-223: Database System — Final Examination 2023 (Complete Solution)

> **University:** Patuakhali Science and Technology University (PSTU)  
> **Department:** Computer and Communication Engineering (CCE), Faculty of CSE  
> **Exam:** Final Examination of B.Sc. Engineering in CSE | **Level:** 2, **Semester:** II | **Session:** 2021–2022 | **Exam:** July–December 2023  
> **Course Code:** CCE-223 | **Credit:** 03 | **Time:** 03 Hours | **Full Marks:** 70 *(Answer any 05 out of 06 Questions)*  
> **Source Paper:** [CCE223_Final_Exam_2023.txt](file:///home/noir/Desktop/4th/Database/Question/CCE223_Final_Exam_2023.txt)

---

## QUESTION 1

### 1[A] Main Categories of Data Models & Relational vs. Object vs. XML Models `[4 Marks]`

> **Question:** Discuss the main categories of data models. What are the basic differences among the relational model, the object model, and the XML model?

**Answer:**

#### Part 1: Main Categories of Data Models
1. **High-Level (Conceptual) Data Models:** Provide concepts close to how end-users perceive real-world data (entities, attributes, relationships).
   - *Example:* Entity-Relationship (ER) Model, Enhanced ER (EER) Model.
2. **Representational (Implementation / Logical) Data Models:** Provide concepts understandable by users yet close to how data is organized inside a DBMS.
   - *Examples:* **Relational Model**, Object-Based Model, Semi-Structured (XML/JSON) Model, legacy Network & Hierarchical models.
3. **Low-Level (Physical) Data Models:** Describe how data is physically stored on storage media (record formats, slotted pages, B+ tree indexes, file ordering, access paths).

#### Part 2: Differences Among Relational, Object, and XML Models

| Feature | Relational Model | Object Data Model | XML (Semi-Structured) Model |
|---|---|---|---|
| **Core Structure** | Flat 2D **tables (relations)** of rows (tuples) and atomic columns. | **Objects** encapsulating both attributes (state) and methods (behavior), organized in classes with inheritance. | Hierarchical **tree of nested tagged elements** (`<tag>...</tag>`). |
| **Schema Strictness** | Rigid, predefined schema (fixed columns & types). | Predefined class hierarchy schema. | **Self-describing / flexible**; elements can have optional/varying attributes (DTD / XML Schema optional). |
| **Relationships** | Modeled via **Primary Key / Foreign Key** joins. | Direct **object references (OIDs)** and inheritance hierarchies. | **Parent–child nesting** and `ID`/`IDREF` links. |
| **Query Language** | **SQL** & Relational Algebra. | **OQL** (Object Query Language). | **XPath** & **XQuery**. |
| **Best Use Case** | Structured enterprise OLTP systems (banking, universities, ERP). | Complex multimedia, CAD/CAM, spatial/GIS data. | Data interchange across heterogeneous web services and document stores. |

---

### 1[B] Concurrency Component Preventing Three Students from Getting One Open Seat `[3 Marks]`

> **Question:** Assume that three students are trying to register for a database course in which there is only one open seat. What component of a database system prevents of the three students from being given that last seat? Explain.

**Answer:**

- **Responsible Component:** The **Concurrency Control Manager** (together with the **Transaction Manager** and **Lock Manager**).
- **Explanation:**
  - Without concurrency control, all three concurrent transactions ($`T_1, T_2, T_3`$) could simultaneously read `open_seats = 1`, verify `open_seats > 0`, decrement it to `0`, and register all three students for a single seat (a classic **race condition / lost update**).
  - The Concurrency Control Manager enforces **Isolation** via **Exclusive Locking ($X$-lock)** under Strict Two-Phase Locking (2PL):
    1. $T_1$ acquires an $X$-lock on the course seat record first; $T_2$ and $T_3$ are **blocked/queued** by the Lock Manager.
    2. $T_1$ reads `open_seats = 1`, decrements it to `0`, completes Student 1's enrollment, commits, and releases the lock.
    3. $T_2$ and $T_3$ subsequently acquire the lock one by one, read `open_seats = 0`, fail the availability check, and are cleanly rejected.

---

### 1[C] PSTU Student Database: Schema, Sample Data, Constraints & User Views `[4 Marks]`

> **Question:** Choose a database application with which you are familiar like PSTU student database. Design a schema and show a sample database for that application. What types of additional information and constraints would you like to represent in the schema? Think of several users of your database, and design a view for each.

**Answer:**

#### 1. Database Schema (PSTU Student Database)
- `DEPARTMENT(dept_id PK, dept_name UNIQUE, faculty, building)`
- `STUDENT(student_id PK, reg_no UNIQUE, name, gender, hall_name, cgpa, dept_id FK)`
- `COURSE(course_code PK, title, credits, dept_id FK)`
- `ENROLLMENT(student_id FK, course_code FK, semester, grade, PK(student_id, course_code, semester))`

#### 2. Sample Database Instance

**`DEPARTMENT`**
| `dept_id` | `dept_name` | `faculty` | `building` |
|---|---|---|---|
| `02` | CCE | CSE | Academic Bldg 1 |
| `01` | CSIT | CSE | Academic Bldg 1 |

**`STUDENT`**
| `student_id` | `reg_no` | `name` | `gender` | `hall_name` | `cgpa` | `dept_id` |
|---|---|---|---|---|---|---|
| `2102001` | `10201` | Tanvir Hasan | Male | Sher-e-Bangla Hall | 3.75 | `02` |
| `2102002` | `10202` | Nusrat Jahan | Female | Sufia Kamal Hall | 3.88 | `02` |

**`ENROLLMENT`**
| `student_id` | `course_code` | `semester` | `grade` |
|---|---|---|---|
| `2102001` | `CCE-223` | `2-II` | `A+` |
| `2102002` | `CCE-223` | `2-II` | `A` |

#### 3. Additional Information & Integrity Constraints
- **Domain & `CHECK` Constraints:** `cgpa BETWEEN 0.00 AND 4.00`; `credits IN (0.75, 1.5, 2.0, 3.0)`; `gender IN ('Male', 'Female')`.
- **Entity & Key Constraints:** `student_id` and `reg_no` must be `UNIQUE` and `NOT NULL`.
- **Referential Integrity:** `STUDENT.dept_id` references `DEPARTMENT(dept_id)`; `ENROLLMENT(student_id, course_code)` references `STUDENT` and `COURSE` with `ON DELETE RESTRICT`.
- **Business Constraints:** Maximum credit load per semester $\le 24$; prerequisite completion before enrolling in advanced courses.

#### 4. User Views
1. **Student Self-Service View** (hides other students' records and internal administrative fields):
   ```sql
   CREATE VIEW Student_Grade_View AS
   SELECT s.student_id, s.name, e.course_code, e.semester, e.grade, s.cgpa
   FROM STUDENT s
   JOIN ENROLLMENT e ON s.student_id = e.student_id;
   ```
2. **Hall Provost View** (shows only residential hall info; hides CGPA and grades):
   ```sql
   CREATE VIEW Hall_Directory_View AS
   SELECT student_id, name, gender, hall_name, dept_id
   FROM STUDENT;
   ```
3. **Course Instructor View** (shows enrolled roster per course without personal hall details):
   ```sql
   CREATE VIEW Course_Roster_View AS
   SELECT e.course_code, e.semester, s.student_id, s.name, e.grade
   FROM ENROLLMENT e
   JOIN STUDENT s ON e.student_id = s.student_id;
   ```

---

### 1[D] Foreign Key Violations (`instructor.dept_name` $\to$ `department`) `[3 Marks]`

> **Question:** Consider the foreign key constraint from the `dept_name` attribute of `instructor` to the `department` relation. Give examples of inserts and deletes to these relations, which can cause a violation of the foreign key constraint.

**Answer:**

1. **Insert Violation (into Child Relation `instructor`):**
   ```sql
   INSERT INTO instructor (ID, name, dept_name, salary)
   VALUES ('88888', 'Dr. Karim', 'Aerospace', 85000);
   ```
   - *Why it fails:* No tuple with `dept_name = 'Aerospace'` exists in the parent `department` table. Inserting this row creates a dangling foreign key reference (`ORA-02291: parent key not found`).
2. **Delete Violation (from Parent Relation `department`):**
   ```sql
   DELETE FROM department
   WHERE dept_name = 'Physics';
   ```
   - *Why it fails:* Existing rows in `instructor` (e.g., Einstein) currently reference `dept_name = 'Physics'`. Deleting `'Physics'` from `department` without `ON DELETE CASCADE` or `ON DELETE SET NULL` would leave orphaned child records (`ORA-02292: child record found`).

---

## QUESTION 2

### 2[A] Relational Algebra Queries (Employee–Company Schema) `[4 Marks]`

> **Schema:**  
> `employee(e-name, street, city)`  
> `works(e-name, c-name, salary)`  
> `company(c-name, city)`  
> `manages(e-name, m-name)`

**Answers:**

#### a) Names, street address, and cities of employees working for Rupali Bank earning > 50,000 taka/month.

```math
\Pi_{\text{employee.e-name, employee.street, employee.city}}\left(\sigma_{\text{c-name} = \text{'Rupali Bank'} \;\land\; \text{salary} > 50000}(\text{employee} \bowtie \text{works})\right)
```

#### b) Names of all employees who live in the same city as the company for which they work.

```math
\Pi_{\text{employee.e-name}}\left(\sigma_{\text{employee.city} = \text{company.city}}(\text{employee} \bowtie \text{works} \bowtie \text{company})\right)
```

#### c) Names of all employees who live in the same city and on the same street as do their managers.

```math
\begin{aligned}
\text{EmpMgr} &\leftarrow \text{employee} \bowtie \text{manages} \\
\text{MgrInfo} &\leftarrow \rho_{\text{mgr}(\text{m-name, m-street, m-city})}\left(\Pi_{\text{e-name, street, city}}(\text{employee})\right) \\
\text{Result} &= \Pi_{\text{EmpMgr.e-name}}\left(\sigma_{\text{EmpMgr.city} = \text{mgr.m-city} \;\land\; \text{EmpMgr.street} = \text{mgr.m-street}}\left(\text{EmpMgr} \bowtie_{\text{EmpMgr.m-name} = \text{mgr.m-name}} \text{MgrInfo}\right)\right)
\end{aligned}
```

#### d) Names of all employees who do not work for the First Bank Corporation.

```math
\begin{aligned}
\text{All\_Employees} &\leftarrow \Pi_{\text{e-name}}(\text{employee}) \\
\text{First\_Bank\_Employees} &\leftarrow \Pi_{\text{e-name}}\left(\sigma_{\text{c-name} = \text{'First Bank Corporation'}}(\text{works})\right) \\
\text{Result} &= \text{All\_Employees} - \text{First\_Bank\_Employees}
\end{aligned}
```

---

### 2[B] SQL Outer Joins & Scalar Subqueries (University Schema) `[4 Marks]`

#### a. All instructors with ID and number of sections taught (0 if none), using outer join and NO subqueries:
```sql
SELECT i.ID, COUNT(t.sec_id) AS number_of_sections
FROM instructor i
LEFT OUTER JOIN teaches t ON i.ID = t.ID
GROUP BY i.ID;
```
*(Important: Use `COUNT(t.sec_id)` instead of `COUNT(*)` so unmatched instructors with `NULL` in `t.sec_id` yield `0` rather than `1`.)*

#### b. Same query using a scalar subquery and NO outer join:
```sql
SELECT i.ID,
       (SELECT COUNT(*)
        FROM teaches t
        WHERE t.ID = i.ID) AS number_of_sections
FROM instructor i;
```

#### c. All course sections offered in Spring 2018 with instructor ID and name (`" — "` if no instructor):
```sql
SELECT s.course_id,
       s.sec_id,
       i.ID,
       COALESCE(i.name, ' — ') AS instructor_name
FROM section s
LEFT OUTER JOIN teaches t
  ON s.course_id = t.course_id
 AND s.sec_id    = t.sec_id
 AND s.semester  = t.semester
 AND s.year      = t.year
LEFT OUTER JOIN instructor i
  ON t.ID = i.ID
WHERE s.semester = 'Spring'
  AND s.year = 2018;
```
*(In Oracle SQL, `NVL(i.name, ' — ')` can also be used instead of `COALESCE`.)*

#### d. All departments with total number of instructors (0 if none), without subqueries:
```sql
SELECT d.dept_name, COUNT(i.ID) AS total_instructors
FROM department d
LEFT OUTER JOIN instructor i ON d.dept_name = i.dept_name
GROUP BY d.dept_name;
```

---

### 2[C] Airline Snapshot Isolation: Non-Serializable Execution Accepted for Performance `[3 Marks]`

> **Question:** Consider a database for an airline where the database system uses snapshot isolation. Describe a particular scenario in which a non-serializable execution occurs, but the airline may be willing to accept it in order to gain better overall performance.

**Answer:**

- **Scenario (Write Skew on Flight Crew / Seat Overbooking):**
  - Suppose Flight `BG-202` requires at least 1 senior flight engineer on duty, and both Alice ($T_1$) and Bob ($T_2$) are currently assigned.
  - Under **Snapshot Isolation**, $T_1$ and $T_2$ simultaneously read the same snapshot showing 2 engineers on duty.
  - $T_1$ marks **Alice** `'Off Duty'` (seeing Bob is on duty); concurrently $T_2$ marks **Bob** `'Off Duty'` (seeing Alice is on duty).
  - Because $T_1$ and $T_2$ update **different rows**, there is no write–write conflict, so Snapshot Isolation commits both — violating the invariant (0 engineers on duty), which is **non-serializable**.
  - *(Equivalently, two concurrent booking transactions insert separate passenger rows for the last remaining seat on an airplane, slightly overbooking the flight by 1 seat.)*
- **Why Acceptable for Performance:**
  - Snapshot Isolation avoids read locks entirely (readers never block writers), dramatically increasing query throughput for thousands of simultaneous ticket searches.
  - Rare edge cases (like slight overbooking or schedule collisions) are easily resolved via normal airline practices (standby crew, seat reassignment, or compensation vouchers) at far lower cost than strict serializability overhead.

---

### 2[D] ER Diagram of PSTU Rupali Bank Banking System `[3 Marks]`

> **Question:** Draw the ER Diagram of PSTU Rupali Bank Banking System.

**Answer:**

```mermaid
erDiagram
    BRANCH {
        string branch_code PK
        string branch_name
        string location
        decimal assets
    }
    CUSTOMER {
        string customer_id PK
        string name
        string nid UK
        string phone
        string address
        string customer_type
    }
    ACCOUNT {
        string account_no PK
        string account_type
        decimal balance
        date open_date
    }
    LOAN {
        string loan_no PK
        decimal amount
        float interest_rate
        date issue_date
    }
    PAYMENT {
        int payment_no PK "Partial Key"
        date payment_date
        decimal payment_amount
    }
    EMPLOYEE {
        string emp_id PK
        string emp_name
        string designation
        decimal salary
    }
    TRANSACTION {
        string txn_id PK
        string txn_type
        decimal amount
        datetime txn_date
    }

    BRANCH ||--o{ ACCOUNT : "maintains (1:N)"
    BRANCH ||--o{ LOAN : "grants (1:N)"
    BRANCH ||--|{ EMPLOYEE : "employs (1:N)"
    CUSTOMER }o--o{ ACCOUNT : "holds (M:N)"
    CUSTOMER }o--o{ LOAN : "borrows (M:N)"
    ACCOUNT ||--o{ TRANSACTION : "records (1:N)"
    LOAN ||--o{ PAYMENT : "loan_payment (1:N Identifying)"
```

- **Strong Entities:** `BRANCH` (PSTU Dumki Branch), `CUSTOMER` (students, teachers, staff), `ACCOUNT` (Savings/Current/Student), `LOAN`, `EMPLOYEE`, `TRANSACTION`.
- **Weak Entity:** `PAYMENT` (existence-dependent on `LOAN`, identified via composite key `(loan_no, payment_no)`).
- **Relationships:** `Maintains` ($1:N$), `Grants` ($1:N$), `Employs` ($1:N$), `Holds` ($M:N$), `Borrows` ($M:N$), `Records` ($1:N$), `Loan_Payment` ($1:N$ identifying relationship).

---

## QUESTION 3

### 3[A] `ON DELETE CASCADE` vs. `ON DELETE SET NULL` with Example `[4 Marks]`

> **Question:** Differentiate between `ON DELETE CASCADE` and `ON DELETE SET NULL` in DBMS with example.

**Answer:**

| Feature | `ON DELETE CASCADE` | `ON DELETE SET NULL` |
|---|---|---|
| **Behavior on Parent Delete** | Automatically **deletes all matching child rows** referencing the deleted parent row. | Keeps all child rows intact, setting their **foreign key column(s) to `NULL`**. |
| **Data Preservation** | Child records are permanently removed along with the parent. | Child records are preserved (orphaned reference becomes `NULL`). |
| **`NOT NULL` Restriction** | Works even when the child FK column is `NOT NULL` (or part of the child's Primary Key). | **Requires** the child FK column to allow `NULL` (cannot be used on PK columns). |
| **Typical Use Case** | Existence-dependent / weak entities (e.g., deleting a `Loan` deletes its `Payments`, or deleting an `Order` deletes its `Order_Items`). | Optional / independent associations (e.g., deleting a `Department` keeps `Employees` with `dept_id = NULL` until reassigned). |

**Concrete SQL Example:**
```sql
-- Example 1: ON DELETE CASCADE (Deleting a department deletes its instructors)
CREATE TABLE instructor_cascade (
    ID        VARCHAR2(10) PRIMARY KEY,
    name      VARCHAR2(50),
    dept_name VARCHAR2(30),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name) ON DELETE CASCADE
);

-- Example 2: ON DELETE SET NULL (Deleting a department keeps instructors with dept_name = NULL)
CREATE TABLE instructor_setnull (
    ID        VARCHAR2(10) PRIMARY KEY,
    name      VARCHAR2(50),
    dept_name VARCHAR2(30), -- Must allow NULL
    FOREIGN KEY (dept_name) REFERENCES department(dept_name) ON DELETE SET NULL
);
```
If `DELETE FROM department WHERE dept_name = 'Physics';` runs:
- In `instructor_cascade`, all Physics instructors are **deleted**.
- In `instructor_setnull`, all Physics instructors **remain**, with their `dept_name` updated to `NULL`.

---

### 3[B] SQL Constraints and Integrity Constraints with Example `[3 Marks]`

> **Question:** Explain different types of SQL constraints and integrity constraints with example.

**Answer:**

1. **Domain Integrity Constraints (`NOT NULL`, `CHECK`, `DEFAULT`):** Ensure attribute values conform to valid data types and rules.
2. **Entity Integrity Constraint (`PRIMARY KEY`):** Guarantees every row is uniquely identifiable and no primary key attribute is `NULL`.
3. **Key Uniqueness Constraint (`UNIQUE`):** Prevents duplicate non-null values in alternate key columns.
4. **Referential Integrity Constraint (`FOREIGN KEY`):** Ensures cross-table references always point to valid existing parent rows (or `NULL`).

**Example Demonstrating All Constraints:**
```sql
CREATE TABLE Employees (
    emp_id    INT PRIMARY KEY,                              -- Entity Integrity
    email     VARCHAR(100) UNIQUE NOT NULL,                 -- Key + Domain Integrity
    salary    DECIMAL(10, 2) CHECK (salary >= 15000),       -- Domain Integrity
    status    VARCHAR(15) DEFAULT 'Active',                 -- Default Constraint
    dept_id   INT,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)   -- Referential Integrity
        ON DELETE SET NULL
);
```

---

### 3[C] MySQL Triggers: Types, Chained Triggers & Data Modification `[3 Marks]`

> **Question:** What are the types of triggers available in MySQL? Can a trigger call another trigger in MySQL? Can a trigger modify the data being inserted or updated?

**Answer:**

1. **Types of Triggers Available in MySQL (6 Event–Timing Combinations):**
   MySQL supports **row-level triggers** (`FOR EACH ROW`) across **2 timings** (`BEFORE`, `AFTER`) $\times$ **3 DML events** (`INSERT`, `UPDATE`, `DELETE`):
   1. `BEFORE INSERT`
   2. `AFTER INSERT`
   3. `BEFORE UPDATE`
   4. `AFTER UPDATE`
   5. `BEFORE DELETE`
   6. `AFTER DELETE`

2. **Can a Trigger Call Another Trigger in MySQL?**
   - **Yes (Indirectly via Chaining):** A trigger on Table `A` can execute a DML statement (`INSERT`, `UPDATE`, or `DELETE`) on a **different** Table `B`, which automatically fires any corresponding trigger defined on Table `B`.
   - **Important Restriction:** MySQL **forbids recursive self-triggering** — a trigger on Table `A` cannot issue a DML statement that modifies Table `A` itself (it throws error `1442: Can't update table in stored function/trigger because it is already used by statement`).

3. **Can a Trigger Modify the Data Being Inserted or Updated?**
   - **Yes — in `BEFORE INSERT` and `BEFORE UPDATE` triggers ONLY:** You can directly modify incoming column values using `SET NEW.column_name = value;` before the row is written to disk.
   - **No — in `AFTER INSERT` and `AFTER UPDATE` triggers:** The row has already been written, so `NEW` values are read-only and attempting `SET NEW.col = ...` causes a syntax/runtime error.

---

### 3[D] Conflict vs. View Serializability & Checking Schedules `S1` and `S2` `[4 Marks]`

> **Question:** What is conflict serializability in DBMS? How to check if a schedule is serializable or not? What is the difference between view and conflict in DBMS?  
> Consider the following schedules involving two transactions:  
> `S1: R1(X) R1(Y) R2(X) R2(Y) W2(Y) W1(X)`  
> `S2: R1(X) R2(X) R2(Y) W2(Y) R1(Y) W1(X)`  
> Check S1 and S2 are conflict serializable or not and explain in step by step with graph.

**Answer:**

#### 1. Conflict Serializability & How to Test It
- **Conflict Serializability:** A concurrent schedule $S$ is **conflict serializable** if it can be transformed into a serial schedule by swapping adjacent non-conflicting operations (two operations conflict iff they belong to different transactions, access the same data item, and at least one is a `Write`: `RW`, `WR`, or `WW`).
- **Testing Method (Precedence / Serialization Graph $G = (V, E)$):**
  1. Create a vertex $T_i \in V$ for each transaction.
  2. Add a directed edge $`T_i \longrightarrow T_j`$ whenever an operation of $T_i$ precedes and conflicts with an operation of $T_j$.
  3. **$S$ is Conflict Serializable $\iff$ $G$ is ACYCLIC (contains NO directed cycles).** Topological order gives an equivalent serial schedule.

#### 2. Difference Between Conflict Serializability and View Serializability

| Aspect | Conflict Serializability | View Serializability |
|---|---|---|
| **Condition** | Preserves exact order of all conflicting (`RW`, `WR`, `WW`) operation pairs. | Preserves **initial reads**, **updated reads (reads-from)**, and **final writes** of some serial schedule. |
| **Blind Writes** | Rejects schedules with cycles even when blind writes make them equivalent to a serial schedule. | Can accept schedules with precedence cycles if **blind writes** exist. |
| **Set Relationship** | Strict subset: Every conflict-serializable schedule is view serializable. | Superset: Some view-serializable schedules are NOT conflict serializable. |
| **Testing Complexity** | **Polynomial time** $O(V + E)$ via precedence graph cycle detection. | **NP-Complete** in general. |

---

#### 3. Step-by-Step Analysis of `S1` and `S2`

##### Schedule `S1`: `R1(X) R1(Y) R2(X) R2(Y) W2(Y) W1(X)`
1. **Conflicts on item $X$:** Operations are `R1(X)`, `R2(X)`, `W1(X)`.
   - `R2(X)` precedes `W1(X)` (`RW` conflict) $\implies$ **Directed Edge: $`T_2 \longrightarrow T_1`$**.
2. **Conflicts on item $Y$:** Operations are `R1(Y)`, `R2(Y)`, `W2(Y)`.
   - `R1(Y)` precedes `W2(Y)` (`RW` conflict) $\implies$ **Directed Edge: $`T_1 \longrightarrow T_2`$**.
3. **Precedence Graph for `S1`:**

```mermaid
graph LR
    T1((T1)) -->|"R1(Y) -> W2(Y)"| T2((T2))
    T2 -->|"R2(X) -> W1(X)"| T1
```

```math
V = \{ T_1, T_2 \}, \quad E = \{ T_1 \longrightarrow T_2, \; T_2 \longrightarrow T_1 \}
```

- **Cycle Detection:** Contains a **directed cycle** ($`T_1 \to T_2 \to T_1`$).
- **Conclusion for `S1`:** **`S1` is NOT Conflict Serializable.**

##### Schedule `S2`: `R1(X) R2(X) R2(Y) W2(Y) R1(Y) W1(X)`
1. **Conflicts on item $X$:** Operations are `R1(X)`, `R2(X)`, `W1(X)`.
   - `R2(X)` precedes `W1(X)` (`RW` conflict) $\implies$ **Directed Edge: $`T_2 \longrightarrow T_1`$**.
2. **Conflicts on item $Y$:** Operations are `R2(Y)`, `W2(Y)`, `R1(Y)`.
   - `W2(Y)` precedes `R1(Y)` (`WR` conflict) $\implies$ **Directed Edge: $`T_2 \longrightarrow T_1`$**.
3. **Precedence Graph for `S2`:**

```mermaid
graph LR
    T2((T2)) -->|"R2(X)->W1(X), W2(Y)->R1(Y)"| T1((T1))
```

```math
V = \{ T_1, T_2 \}, \quad E = \{ T_2 \longrightarrow T_1 \}
```

- **Cycle Detection:** Strictly **ACYCLIC** (no directed cycles).
- **Conclusion for `S2`:** **`S2` IS Conflict Serializable** (equivalent serial schedule: $`\langle T_2, T_1 \rangle`$).

---

## QUESTION 4

### 4[A] Oracle Data Types, Displaying User Profile & Account Expiration Dates `[3 + 4 = 7 Marks]`

#### a) Different Data Types Available in Oracle with Examples `[3 Marks]`
1. **Character / String Types:**
   - `CHAR(size)`: Fixed-length character string, padded with blanks (e.g., `gender CHAR(1)`).
   - `VARCHAR2(size)`: Variable-length character string up to 4000 bytes (e.g., `student_name VARCHAR2(50)`).
   - `NVARCHAR2(size)` / `NCHAR(size)`: Unicode character strings for multilingual text.
2. **Numeric Types:**
   - `NUMBER(p, s)`: Exact decimal/integer with precision $p$ and scale $s$ (e.g., `salary NUMBER(10, 2)`, `age NUMBER(3)`).
   - `BINARY_FLOAT` / `BINARY_DOUBLE`: IEEE 754 floating-point numbers.
3. **Date & Time Types:**
   - `DATE`: Stores century, year, month, day, hour, minute, second (e.g., `hire_date DATE`).
   - `TIMESTAMP`: Extends `DATE` with fractional seconds and optional time zones.
4. **Large Object (LOB) Types:**
   - `CLOB`: Large character text up to several terabytes (e.g., articles, XML).
   - `BLOB`: Binary unstructured objects (images, PDFs, videos).
   - `BFILE`: External pointer to binary files stored on the OS filesystem.

#### b) Displaying a User Profile & Account Expiration Dates of All Users in Oracle `[4 Marks]`
1. **Display a User's Assigned Profile Name:**
   ```sql
   SELECT username, profile
   FROM dba_users
   WHERE username = 'JANE';
   ```
2. **Display All Resource & Password Limits Defined Inside a Profile:**
   ```sql
   SELECT profile, resource_name, resource_type, limit
   FROM dba_profiles
   WHERE profile = 'DEFAULT'
   ORDER BY resource_type, resource_name;
   ```
   *(A non-DBA user can view their own active profile limits via `SELECT * FROM user_resource_limits;`.)*
3. **View Account Expiration Dates (and Status) of All Users in Oracle:**
   ```sql
   SELECT username, account_status, expiry_date, lock_date, profile
   FROM dba_users
   ORDER BY expiry_date;
   ```

---

### 4[B] Normalization & Different Types of Normalization with Examples `[7 Marks]`

> **Question:** What is normalization? Describe the different types of normalization with appropriate examples.

**Answer:**

**Normalization** is the structured process of organizing columns and tables in a relational database to eliminate data redundancy and prevent **insertion, update, and deletion anomalies** using functional dependencies.

1. **1NF (First Normal Form) — Atomic Values:**
   - *Rule:* Every table cell must contain a single indivisible value; no repeating columns or nested lists.
   - *Example:* Convert `Order(Order_ID=1, Items={Pen, Book})` into two atomic rows: `(1, Pen)` and `(1, Book)`.
2. **2NF (Second Normal Form) — Eliminate Partial Dependencies:**
   - *Rule:* In 1NF + every non-prime attribute must depend on the **entire** composite primary key, not a proper subset.
   - *Example:* `Student_Project(Student_ID, Project_ID, Student_Name, Project_Title)` has `Student_ID -> Student_Name` (partial). Decompose into:
     - $`\text{Student}(\underline{\text{Student\_ID}}, \text{Student\_Name})`$
     - $`\text{Project}(\underline{\text{Project\_ID}}, \text{Project\_Title})`$
     - $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}})`$
3. **3NF (Third Normal Form) — Eliminate Transitive Dependencies:**
   - *Rule:* In 2NF + for every non-trivial FD $X \to Y$, either $X$ is a superkey or $Y$ is a prime attribute.
   - *Example:* `Student(Roll_No, Name, Dept_ID, Dept_Name)` has transitive chain `Roll_No -> Dept_ID -> Dept_Name`. Decompose into:
     - $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID})`$
     - $`\text{Department}(\underline{\text{Dept\_ID}}, \text{Dept\_Name})`$
4. **BCNF (Boyce–Codd Normal Form):**
   - *Rule:* For **every** non-trivial FD $X \to Y$, $X$ **must be a superkey**.
   - *Example:* `Student_Advisor(Student, Subject, Advisor)` where `(Student, Subject) -> Advisor` and `Advisor -> Subject` (violates BCNF because `Advisor` is not a superkey). Decompose into:
     - $`\text{Advisor\_Subject}(\underline{\text{Advisor}}, \text{Subject})`$
     - $`\text{Student\_Advisor}(\underline{\text{Student, Advisor}})`$
5. **4NF (Fourth Normal Form):**
   - *Rule:* In BCNF + no non-trivial **Multivalued Dependencies** ($\alpha \twoheadrightarrow \beta$ unless $\alpha$ is a superkey).
   - *Example:* Split `Instructor(ID, Mobile_No, Hobby)` into `Instructor_Mobile(ID, Mobile_No)` and `Instructor_Hobby(ID, Hobby)`.
6. **5NF (Fifth Normal Form / Project–Join NF):**
   - *Rule:* In 4NF + every **Join Dependency** is implied by candidate keys (eliminates lossless 3-way decomposition anomalies).

---

## QUESTION 5

### 5[A] UGC Scholarship Table & Query + Saving Selected Data in Another Table in Oracle `[4 + 3 = 7 Marks]`

#### a) UGC Female Scholarship Criteria (Table, Sample Data & Query) `[4 Marks]`
> **Criteria:** (i) Female, (ii) No other private scholarship like DBBL, (iii) Grade $\ge 3.50$, (iv) No punishment for any awful activity.

```sql
-- 1. Create Table
CREATE TABLE UGC_Applicants (
    student_id          VARCHAR2(15) PRIMARY KEY,
    student_name        VARCHAR2(60) NOT NULL,
    gender              VARCHAR2(10) CHECK (gender IN ('Male', 'Female')),
    private_scholarship VARCHAR2(50),
    cgpa                NUMBER(3, 2) CHECK (cgpa BETWEEN 0.00 AND 4.00),
    punishment_record   VARCHAR2(10) DEFAULT 'No' CHECK (punishment_record IN ('Yes', 'No'))
);

-- 2. Insert Sample Data
INSERT INTO UGC_Applicants VALUES ('2102001', 'Nusrat Jahan',  'Female', 'None', 3.85, 'No');
INSERT INTO UGC_Applicants VALUES ('2102002', 'Sadia Islam',   'Female', 'DBBL', 3.92, 'No');
INSERT INTO UGC_Applicants VALUES ('2102003', 'Farhana Akter', 'Female', NULL,   3.55, 'No');
INSERT INTO UGC_Applicants VALUES ('2102004', 'Rakibul Hasan', 'Male',   'None', 3.90, 'No');
INSERT INTO UGC_Applicants VALUES ('2102005', 'Mim Khatun',    'Female', 'None', 3.30, 'No');
INSERT INTO UGC_Applicants VALUES ('2102006', 'Tania Rahman',  'Female', 'None', 3.70, 'Yes');

-- 3. Selection Query for i, ii, iii, and iv
SELECT student_id, student_name, cgpa
FROM UGC_Applicants
WHERE gender = 'Female'
  AND (private_scholarship IS NULL OR UPPER(private_scholarship) = 'NONE')
  AND cgpa >= 3.50
  AND punishment_record = 'No';
```

**Expected Output:** `2102001 (Nusrat Jahan, 3.85)` and `2102003 (Farhana Akter, 3.55)`.

#### b) How to Save Selected Data in Another Table in Oracle `[3 Marks]`
Oracle provides **two** standard methods depending on whether the destination table already exists:

1. **Method 1 — Create a Brand-New Table from a Query (`CTAS`: `CREATE TABLE ... AS SELECT`):**
   Automatically creates the new table with matching column names/types and populates it with the query results:
   ```sql
   CREATE TABLE UGC_Selected_Scholars AS
   SELECT student_id, student_name, cgpa
   FROM UGC_Applicants
   WHERE gender = 'Female'
     AND (private_scholarship IS NULL OR UPPER(private_scholarship) = 'NONE')
     AND cgpa >= 3.50
     AND punishment_record = 'No';
   ```
   *(Tip: To copy only the table structure with 0 rows, add `WHERE 1 = 0;`.)*

2. **Method 2 — Append Selected Rows into an Already Existing Table (`INSERT INTO ... SELECT`):**
   ```sql
   INSERT INTO UGC_Selected_Scholars (student_id, student_name, cgpa)
   SELECT student_id, student_name, cgpa
   FROM UGC_Applicants
   WHERE gender = 'Female'
     AND (private_scholarship IS NULL OR UPPER(private_scholarship) = 'NONE')
     AND cgpa >= 3.50
     AND punishment_record = 'No';
   COMMIT;
   ```

---

### 5[B] Weak Entity Set: Definition, Characteristics, ER Diagram & Example `[7 Marks]`

> **Question:** What is a weak entity set? Describe the characteristics of a weak entity set with a suitable ER diagram and example.

**Answer:**

#### 1. Definition
A **Weak Entity Set** is an entity set that does **not** possess enough attributes of its own to form a unique Primary Key. Its existence and unique identification depend entirely on a related **Strong (Owner / Identifying) Entity Set**.

#### 2. Key Characteristics of a Weak Entity Set
1. **Existence Dependency:** Every weak entity instance must be associated with an owner entity; if the owner entity is deleted, all its dependent weak entities cease to exist.
2. **Total Participation:** The weak entity set always has **total participation** (represented by a **Double Line**) in its identifying relationship.
3. **Identifying Relationship:** Connects the weak entity to its owner entity via a many-to-one ($N:1$) relationship represented by a **Double Diamond**.
4. **Partial Key (Discriminator):** Possesses a subset of attributes (underlined with a **dashed line**) that uniquely distinguishes weak entities belonging to the *same* owner entity.
5. **Composite Primary Key Formation:**

```math
\text{Primary Key of Weak Entity} = [\text{Primary Key of Owner Entity}] \cup [\text{Discriminator}]
```

6. **ER Diagram Notation:** Drawn as a **Double Rectangle**.

#### 3. Classic Example & ER Diagram (`Loan` – `Payment`)
- **Owner (Strong) Entity:** `Loan` with primary key `loan_number`.
- **Weak Entity:** `Payment` with discriminator (partial key) `payment_number` (e.g., Payment #1, #2, #3 — repeats across different loans!).
- **Identifying Relationship:** `Loan-Payment` ($1:N$, Total Participation on `Payment`).
- **Primary Key of `Payment`:** `(loan_number, payment_number)`.

```
     (loan_number)   (amount)                    (payment_no)  (payment_date)  (payment_amt)
     [underlined]                                [dashed line]
          \             /                              \             |             /
        ┌─────────────────┐        ╔══════════════╗      ╔═══════════════════════════╗
        │      LOAN       │───1────║ Loan-Payment ║===N==║          PAYMENT          ║
        └─────────────────┘        ╚══════════════╝      ╚═══════════════════════════╝
          (Strong Entity)          (Identifying Rel.)       (Weak Entity: Double Box)
                                   [Double Diamond]         [Double Line = Total Part.]
```

---

## QUESTION 6

### 6[A] Cardinality Ratio & Attribute Placement + Password Reuse Mutual Exclusivity `[3 + 4 = 7 Marks]`

#### a) Justify: "The cardinality ratio of a relationship can affect the placement of relationship attributes" `[3 Marks]`
A relationship set can have descriptive attributes (such as `access_date` or `grade`). Whether a descriptive attribute can be migrated onto a participating entity set without causing data redundancy depends directly on the **cardinality ratio**:

1. **In a $1:1$ (One-to-One) Relationship:**
   - Each entity in $A$ maps to at most one entity in $B$ (and vice versa).
   - Therefore, a descriptive attribute can be placed cleanly on **either** entity set $A$ or entity set $B$ with zero redundancy.
   - *Example:* `Employee` $1 \longleftrightarrow 1$ `Department` (`manages` with attribute `start_date`) $\implies$ `start_date` can be stored in either `Employee` or `Department`.
2. **In a $1:N$ (One-to-Many) Relationship:**
   - Each entity on the **"Many" ($N$) side** participates in **at most one** relationship instance, whereas the "One" ($1$) side participates in many.
   - Therefore, a descriptive attribute **can ONLY be migrated to the "Many" ($N$) side** (moving it to the $1$-side would require multi-valued attributes / duplicate rows).
   - *Example:* `Customer` $1 \longleftrightarrow N$ `Account` (with `access_date`) $\implies$ `access_date` can be placed directly on `Account` (the $N$-side).
3. **In an $M:N$ (Many-to-Many) Relationship:**
   - Entities on **both** sides can participate in multiple relationship instances.
   - Therefore, a descriptive attribute **MUST remain on the relationship set itself** (becoming a column in the separate junction table).
   - *Example:* `Student` $M \longleftrightarrow N$ `Course` (with `grade`) $\implies$ `grade` depends on the *pair* `(Student_ID, Course_ID)` and cannot be placed in `Student` or `Course` without massive redundancy.

#### b) Justify: `PASSWORD_REUSE_MAX` and `PASSWORD_REUSE_TIME` Are Mutually Exclusive with `UNLIMITED` `[4 Marks]`
- **`PASSWORD_REUSE_TIME`:** Specifies the number of **days** that must elapse before a user can reuse an old password.
- **`PASSWORD_REUSE_MAX`:** Specifies the number of **password changes** required before a user can reuse an old password.
- **Justification of Mutual Exclusivity:**
  - In Oracle, when a user attempts to reuse a password, Oracle checks **both** parameters.
  - If an administrator sets a finite integer for **one** parameter (e.g., `PASSWORD_REUSE_TIME 60`) while setting/leaving the **other** as `UNLIMITED` (e.g., `PASSWORD_REUSE_MAX UNLIMITED`), Oracle enforces the `UNLIMITED` rule as requiring an **infinite** number of changes — meaning the user can **NEVER** reuse any previous password, completely defeating the 60-day timer!
  - Therefore, if you specify an integer value for one parameter, the other **must NOT be set to `UNLIMITED`** — both must be set to finite integer values (or both set to `UNLIMITED` to disable reuse tracking altogether).
- **Example:**
  ```sql
  -- VALID: Password can be reused only after 60 days AND 5 password changes
  CREATE PROFILE sec_profile LIMIT
      PASSWORD_REUSE_TIME 60
      PASSWORD_REUSE_MAX  5;
  ```

---

### 6[B] Different Types of Attributes with Suitable Examples `[7 Marks]`

> **Question:** Explain the different types of attributes with suitable examples.

**Answer:**

1. **Simple (Atomic) Attribute:** Cannot be further divided into meaningful components. *(Single Oval)*
   - *Example:* `Roll_No`, `Gender`, `CGPA`.
2. **Composite Attribute:** Can be split into smaller sub-attributes with independent meanings. *(Oval branching to child ovals)*
   - *Example:* `Name` $\to$ (`First_Name`, `Middle_Name`, `Last_Name`); `Address` $\to$ (`Street`, `City`, `Postal_Code`).
3. **Single-Valued Attribute:** Stores only a single value for a particular entity instance. *(Single Oval)*
   - *Example:* `NID`, `Date_of_Birth`, `Blood_Group`.
4. **Multi-Valued Attribute:** Can store multiple values simultaneously for a single entity. *(Double Oval)*
   - *Example:* `Phone_Numbers` (`{01711..., 01912...}`), `Email_Addresses`, `Skills`.
5. **Stored Attribute:** Physically stored on disk in the database table. *(Solid Oval)*
   - *Example:* `Date_of_Birth`, `Hire_Date`, `Base_Salary`.
6. **Derived Attribute:** Dynamically calculated from stored attributes or system date; not stored physically. *(Dashed Oval)*
   - *Example:* `Age` (derived from $`\text{CURRENT\_DATE} - \text{Date\_of\_Birth}`$), `Experience_Years`, `Total_Marks`.
7. **Key Attribute:** Uniquely identifies every entity instance in an entity set. *(Underlined Oval)*
   - *Example:* `Student_ID`, `Account_Number`.
8. **Complex Attribute:** Nested combination of composite and multi-valued attributes (e.g., multiple `Addresses`, where each address is composite `{Street, City, Zip}`).
9. **Null Attribute:** Contains `NULL` when a value is missing, unknown, or inapplicable (e.g., `Middle_Name` for a student who has none).
