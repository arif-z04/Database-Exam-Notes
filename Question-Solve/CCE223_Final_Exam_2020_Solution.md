# CCE-223: Database System — Final Examination 2020 (Complete Solution)

> **University:** Patuakhali Science and Technology University (PSTU)  
> **Department:** Computer and Communication Engineering (CCE), Faculty of CSE  
> **Exam:** Final Examination of B.Sc. Engineering in CSE | **Level:** 2, **Semester:** II | **Session:** 2018–2019 | **Exam:** July–December 2020  
> **Course Code:** CCE-223 | **Credit:** 03 | **Time:** 03 Hours | **Full Marks:** 70 *(Answer any 05 out of 06 Questions)*  
> **Source Paper:** [CCE223_Final_Exam_2020.txt](file:///home/noir/Desktop/4th/Database/Question/CCE223_Final_Exam_2020.txt)

---

## QUESTION 1

### 1[A] Five Responsibilities of a DBMS & Consequences if Undischarged `[4 Marks]`

> **Question:** Write the five responsibilities of a database-management system. For each responsibility, explain the problems that would arise if the responsibility were not discharged.

**Answer:**

1. **Interaction with the File Manager (Storage Management):**
   - *Responsibility:* Translates high-level DML statements into low-level file system commands and manages disk blocks, indexes, and buffer pools.
   - *Problem if Undischarged:* Applications would have to directly manage byte offsets, disk blocks, and file structures, causing severe data dependence, poor I/O performance, and fragile programs whenever storage layouts change.
2. **Integrity Enforcement:**
   - *Responsibility:* Ensures stored data satisfies all semantic consistency constraints (Primary Keys, Foreign Keys, `CHECK`, `NOT NULL`, domain rules).
   - *Problem if Undischarged:* Invalid, inconsistent, or orphaned records (such as negative bank balances, duplicate student IDs, or enrollments referencing nonexistent courses) would corrupt the database.
3. **Security Enforcement:**
   - *Responsibility:* Authenticates users and enforces role-based access control (`GRANT`/`REVOKE`), ensuring users only access authorized views, tables, or columns.
   - *Problem if Undischarged:* Unauthorized users could read confidential information (e.g., salaries, grades, medical records) or maliciously alter/delete critical records.
4. **Backup and Recovery (Atomicity & Durability):**
   - *Responsibility:* Maintains Write-Ahead Logs (WAL), checkpoints, and backups to detect failures and restore the database to a consistent state after power outages, hardware crashes, or aborted transactions.
   - *Problem if Undischarged:* System crashes mid-transaction would leave partial updates on disk (e.g., money deducted from Account A but never credited to Account B) and cause permanent data loss.
5. **Concurrency Control:**
   - *Responsibility:* Coordinates simultaneous access by multiple users/transactions using locking protocols, timestamps, or MVCC to ensure isolation and serializability.
   - *Problem if Undischarged:* Race conditions such as **lost updates**, **dirty reads**, and **inconsistent retrievals** would occur (e.g., two passengers booking the exact same last airline seat).

---

### 1[B] Concurrency Race Condition: Three Students Registering for One Open Seat `[4 Marks]`

> **Question:** Assume that three students are trying to register for a database course in which there is only one open seat. What component of a database system prevents of the three students from being given that last seat? Explain.

**Answer:**

- **Responsible DBMS Component:** The **Concurrency Control Manager** (working together with the **Transaction Manager** and **Lock Manager**).
- **What Happens Without Concurrency Control (Race Condition):**
  1. Student 1 ($T_1$), Student 2 ($T_2$), and Student 3 ($T_3$) simultaneously read `available_seats = 1`.
  2. All three evaluate `available_seats > 0` as `TRUE`.
  3. All three decrement the counter to `0` and insert their registration records — resulting in **overbooking** (3 students assigned to 1 seat).
- **How the Concurrency Control Manager Prevents It (Strict 2PL / Exclusive Locking):**
  1. When $T_1$ initiates registration, the Lock Manager grants it an **Exclusive Lock ($X$-lock)** on the course seat record before reading/updating it.
  2. Concurrent requests from $T_2$ and $T_3$ for the same record are **blocked and queued** until $T_1$ finishes and executes `COMMIT`.
  3. $T_1$ checks `available_seats = 1`, decrements it to `0`, enrolls Student 1, commits, and releases the lock.
  4. $T_2$ (and subsequently $T_3$) then acquires the lock, reads `available_seats = 0`, fails the availability condition, and rolls back cleanly. Only **one** student receives the last seat.

---

### 1[C] Main Characteristics of the Database Approach vs. Traditional File Systems `[3 Marks]`

> **Question:** Discuss the main characteristics of the database approach and how it differs from traditional file systems.

**Answer:**

| Characteristic | Traditional File-Processing System | Database Approach (DBMS) |
|---|---|---|
| **Self-Describing Nature** | File structure is hard-coded inside every application program. | Metadata (schema, types, constraints) is stored centrally in the **System Catalog / Data Dictionary**. |
| **Program–Data Independence** | Changing a file format breaks every program reading that file. | Logical and physical **data independence** (3-schema architecture) insulates apps from storage changes. |
| **Data Redundancy & Consistency** | Each department duplicates files, leading to conflicting updates. | Centralized, normalized tables eliminate redundancy and enforce consistency. |
| **Multiple Views of Data** | Difficult; requires separate custom files per user group. | Supports customized virtual **Views** tailored to each user's permissions and perspective. |
| **Multi-User Concurrency & Recovery** | Concurrent writes corrupt files; no built-in crash recovery. | ACID transactions, locking, and Write-Ahead Logging (WAL) guarantee safe multi-user sharing. |
| **Integrity & Security** | Ad-hoc checks duplicated across programs. | Declarative constraints (`PK`, `FK`, `CHECK`) and centralized RBAC enforced by the DBMS kernel. |

---

### 1[D] Why DBMS Supports a Declarative Query Language Instead of Procedural Functions `[3 Marks]`

> **Question:** List at least two reasons why database systems support data manipulation using a declarative query language, instead of just providing a library of procedural language functions to carry out data manipulation.

**Answer:**

1. **Automated Query Optimization:**
   - In a declarative language like SQL, the user specifies **what** data is needed rather than **how** to retrieve it.
   - The DBMS **Query Optimizer** inspects table statistics, indexes, and join cardinalities to automatically choose the fastest physical execution plan (e.g., index scan vs. hash join). With procedural libraries, the programmer hard-codes a single access path that degrades as data grows.
2. **Physical Data Independence & Reduced Development Effort:**
   - Declarative queries remain completely unchanged even if indexes are added/dropped, tables are partitioned, or file organization changes.
   - Writing concise declarative SQL (a few lines) is vastly faster, less error-prone, and easier to maintain than writing complex procedural loops, pointer traversals, and manual join algorithms.

---

## QUESTION 2

### 2[A] Relational Algebra Queries (Employee–Company Schema) `[4 Marks]`

> **Schema:**  
> `employee(e-name, street, city)`  
> `works(e-name, c-name, salary)`  
> `company(c-name, city)`  
> `manages(e-name, m-name)`

**Answers:**

#### i) Find the names, street address, and cities of all employees who work for Rupali Bank and earn more than 50,000 taka per month.

```math
\Pi_{\text{employee.e-name, employee.street, employee.city}}\left(\sigma_{\text{c-name} = \text{'Rupali Bank'} \;\land\; \text{salary} > 50000}(\text{employee} \bowtie \text{works})\right)
```

#### ii) Find the names of all employees in this database who live in the same city as the company for which they work.

```math
\Pi_{\text{employee.e-name}}\left(\sigma_{\text{employee.city} = \text{company.city}}(\text{employee} \bowtie \text{works} \bowtie \text{company})\right)
```

#### iii) Find the names of all employees who live in the same city and on the same street as do their managers.

```math
\begin{aligned}
\text{EmpMgr} &\leftarrow \text{employee} \bowtie \text{manages} \\
\text{MgrInfo} &\leftarrow \rho_{\text{mgr}(\text{m-name, m-street, m-city})}\left(\Pi_{\text{e-name, street, city}}(\text{employee})\right) \\
\text{Result} &= \Pi_{\text{EmpMgr.e-name}}\left(\sigma_{\text{EmpMgr.city} = \text{mgr.m-city} \;\land\; \text{EmpMgr.street} = \text{mgr.m-street}}\left(\text{EmpMgr} \bowtie_{\text{EmpMgr.m-name} = \text{mgr.m-name}} \text{MgrInfo}\right)\right)
\end{aligned}
```

#### iv) Find the names of all employees in this database who do not work for the First Bank Corporation.

```math
\begin{aligned}
\text{All\_Employees} &\leftarrow \Pi_{\text{e-name}}(\text{employee}) \\
\text{First\_Bank\_Employees} &\leftarrow \Pi_{\text{e-name}}\left(\sigma_{\text{c-name} = \text{'First Bank Corporation'}}(\text{works})\right) \\
\text{Result} &= \text{All\_Employees} - \text{First\_Bank\_Employees}
\end{aligned}
```

---

### 2[B] Lost Update Anomaly under `READ COMMITTED` vs. `REPEATABLE READ` `[4 Marks]`

> **Question:**  
> a. Give an example of a schedule showing the lost update anomaly.  
> b. Give an example schedule to show that the lost update anomaly is possible with the read committed isolation level.  
> c. Explain why the lost update anomaly is not possible with the repeatable read isolation level.

**Answer:**

#### a. Schedule Demonstrating the Lost Update Anomaly
Assume initial account balance $`X = \$100`$. Transaction $T_j$ deposits <span>$</span>10 and Transaction $T_k$ deposits <span>$</span>20:

| Step | Transaction $T_j$ | Transaction $T_k$ | DB Value of $X$ |
|---|---|---|---|
| $t_1$ | $R_j(X)$ *(reads 100)* | | 100 |
| $t_2$ | | $R_k(X)$ *(reads 100)* | 100 |
| $t_3$ | | $W_k(X := 120)$ | 120 |
| $t_4$ | | **Commit** | 120 |
| $t_5$ | $W_j(X := 110)$ | | **110** |
| $t_6$ | **Commit** | | **110** |

*Result:* $T_k$'s committed update (+<span>$</span>20) is completely overwritten and **lost** by $T_j$ (final value is <span>$</span>110 instead of <span>$</span>130).

#### b. Why Lost Update Is Possible Under `READ COMMITTED`
Under `READ COMMITTED` (short-duration read locks, long-duration write locks):
1. At $t_1$, $T_j$ acquires a **Shared Lock ($S$-lock)** on $X$, reads `100`, and **immediately releases** the $S$-lock.
2. At $t_2$–$t_4$, because $T_j$ no longer holds any lock on $X$, $T_k$ freely acquires an $S$-lock, reads `100`, upgrades to an **Exclusive Lock ($X$-lock)**, writes `120`, commits, and releases its lock.
3. At $t_5$, $T_j$ acquires an $X$-lock on $X$ and writes `110` based on its stale value `100`, overwriting $T_k$'s committed deposit. Thus, the schedule in part (a) is legal under `READ COMMITTED`.

#### c. Why Lost Update Is Impossible Under `REPEATABLE READ`
Under `REPEATABLE READ` (Strict Two-Phase Locking — both read and write locks are held until `COMMIT`/`ABORT`):
1. $T_j$ acquires an $S$-lock on $X$ at $t_1$ and **holds it until commit**.
2. When $T_k$ attempts to write $X$ at $t_3$, it needs an $X$-lock on $X$, which conflicts with $T_j$'s active $S$-lock.
3. $T_k$ is **blocked** until $T_j$ commits (or if both attempt to upgrade their $S$-locks to $X$-locks, the DBMS detects a deadlock and aborts one transaction). Hence, neither transaction can overwrite the other's committed update using a stale read.

---

### 2[C] Snapshot Isolation in an Airline Booking System `[3 Marks]`

> **Question:** Consider a database for an airline where the database system uses snapshot isolation. Describe a particular scenario in which a nonserializable execution occurs, but the airline may be willing to accept it in order to gain better overall performance.

**Answer:**

- **Scenario (Write Skew Anomaly on Overbooking / Flight Crew Scheduling):**
  - Suppose an airline enforces a constraint that **at least one senior pilot** must remain assigned to Flight `BG-101`, and currently both Pilot Alice and Pilot Bob are on duty.
  - Transaction $T_1$ (Alice requests leave) and Transaction $T_2$ (Bob requests leave) start concurrently under **Snapshot Isolation**, reading the same initial snapshot where both pilots are on duty.
  - $T_1$ verifies Bob is still on duty and updates **Alice's row** to `'On Leave'`.
  - $T_2$ verifies Alice is still on duty and updates **Bob's row** to `'On Leave'`.
  - Because $T_1$ and $T_2$ modify **disjoint rows** (no write–write conflict), Snapshot Isolation allows **both** transactions to commit — leaving **zero** senior pilots on duty, which is **non-serializable** (cannot occur in either $`T_1 \to T_2`$ or $`T_2 \to T_1`$).
  - *(Alternative equivalent scenario: Two agents simultaneously reserve the last 2 adjacent seats or slightly overbook a flight with 1 seat remaining when separate seat-request rows are inserted.)*
- **Why the Airline Accepts It:**
  - Snapshot Isolation ensures **readers never block writers and writers never block readers**, delivering massive throughput during peak booking traffic.
  - Such write-skew collisions are rare in practice and can be handled cheaply via standard airline operational policies (standby crews, overbooking compensation vouchers, or periodic reconciliation checks) rather than slowing down every customer search with strict serializable locking.

---

### 2[D] Primary Key vs. Candidate Key vs. Foreign Key `[3 Marks]`

> **Question:** Differentiate between primary key, candidate key and foreign key with example.

**Answer:**

| Feature | Candidate Key | Primary Key | Foreign Key |
|---|---|---|---|
| **Definition** | Any minimal superkey that uniquely identifies every tuple in a relation. | The single candidate key chosen by the designer as the main tuple identifier. | An attribute (or set) in one table referencing the Primary Key of another table. |
| **Count per Table** | One or more (can have multiple). | **Exactly one** per relation. | Zero, one, or many per relation. |
| **NULL Allowed?** | May allow NULL unless chosen as PK. | **Never NULL** (Entity Integrity). | **Allowed** (unless constrained `NOT NULL`). |
| **Duplicate Values?** | Strictly Unique. | Strictly Unique. | **Allowed** (many child rows can reference one parent row). |
| **Purpose** | Lists all possible unique identifiers. | Uniquely identifies rows within the table. | Enforces **Referential Integrity** across tables. |

- **Example:**
  - `DEPARTMENT(Dept_ID, Dept_Name)` -> **Primary Key:** `Dept_ID`.
  - `STUDENT(Student_ID, Reg_No, Email, Name, Dept_ID)` ->
    - **Candidate Keys:** `{Student_ID}`, `{Reg_No}`, `{Email}` (all minimal & unique).
    - **Primary Key:** `{Student_ID}` (chosen from the candidate keys).
    - **Foreign Key:** `Dept_ID` referencing `DEPARTMENT(Dept_ID)`.

---

## QUESTION 3

### 3[A] SQL vs. Oracle vs. SQL Server & `CHAR` vs. `VARCHAR` `[4 Marks]`

> **Question:** Distinguish among SQL, Oracle, and SQL Server. What is the difference between CHAR and VARCHAR?

**Answer:**

#### Part 1: SQL vs. Oracle vs. SQL Server
| Aspect | SQL | Oracle Database | Microsoft SQL Server |
|---|---|---|---|
| **Nature** | Standard declarative **query language** (ANSI/ISO) for managing RDBMS. | Proprietary enterprise **RDBMS software** developed by Oracle Corp. | Proprietary enterprise **RDBMS software** developed by Microsoft. |
| **Procedural Extension** | Standard SQL/PSM. | **PL/SQL** (Procedural Language/SQL). | **T-SQL** (Transact-SQL). |
| **Platform Support** | Universal across all RDBMS. | Cross-platform (Linux, Unix, Windows, Cloud). | Primarily Windows & Linux, tightly integrated with Azure/.NET. |
| **Transaction Control** | Defined by standard (`COMMIT`/`ROLLBACK`). | Implicit transaction start; explicit `COMMIT` required. | Auto-commit by default unless `BEGIN TRAN` is issued. |

#### Part 2: `CHAR(n)` vs. `VARCHAR(n)`
| Feature | `CHAR(n)` | `VARCHAR(n)` / `VARCHAR2(n)` |
|---|---|---|
| **Storage Allocation** | **Fixed-length:** Always reserves $n$ bytes/characters; pads shorter strings with trailing spaces. | **Variable-length:** Uses only the actual string length + 1–2 bytes length prefix. |
| **Space Efficiency** | Wastes space for variable-length values. | Highly storage-efficient for variable-length text. |
| **Performance** | Slightly faster for fixed-width data (no length parsing/reallocation). | Slightly more overhead on updates that grow string length. |
| **Best Use Case** | Fixed-size codes: `Gender CHAR(1)`, `Country_Code CHAR(2)`. | Variable text: `Name VARCHAR(50)`, `Email VARCHAR(100)`. |

---

### 3[B] Types of SQL Constraints and Integrity Constraints `[3 Marks]`

> **Question:** Explain different types of SQL constraints and integrity constraints.

**Answer:**

1. **`NOT NULL` (Domain / Attribute Constraint):** Prevents an attribute from accepting `NULL` values (e.g., `name VARCHAR(50) NOT NULL`).
2. **`UNIQUE` Constraint:** Ensures every non-null value in a column (or column group) is distinct (e.g., `email VARCHAR(100) UNIQUE`).
3. **`PRIMARY KEY` (Entity Integrity Constraint):** Combines `UNIQUE` and `NOT NULL` to uniquely identify every tuple in a table (e.g., `PRIMARY KEY (ID)`).
4. **`FOREIGN KEY` (Referential Integrity Constraint):** Ensures values in a child column match an existing Primary Key value in the parent table or are `NULL` (e.g., `FOREIGN KEY (dept_name) REFERENCES department(dept_name)`).
5. **`CHECK` (Domain Integrity Constraint):** Restricts column values to satisfy a Boolean predicate (e.g., `CHECK (salary > 0)`, `CHECK (cgpa BETWEEN 0.00 AND 4.00)`).
6. **`DEFAULT` Constraint:** Automatically assigns a fallback value when no explicit value is provided during `INSERT` (e.g., `status VARCHAR(15) DEFAULT 'Active'`).

---

### 3[C] SQL Queries on the University Database Schema `[7 Marks]`

> **Schema:**  
> `classroom(building, room_number, capacity)`  
> `department(dept_name, building, budget)`  
> `course(course_id, title, dept_name, credits)`  
> `instructor(ID, name, dept_name, salary)`  
> `section(course_id, sec_id, semester, year, building, room_number, time_slot_id)`  
> `teaches(ID, course_id, sec_id, semester, year)`  
> `student(ID, name, dept_name, tot_cred)`  
> `takes(ID, course_id, sec_id, semester, year, grade)`  
> `advisor(s_ID, i_ID)`

**Answers:**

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

#### c. Find the ID and name of each student who has taken at least one Comp. Sci. course; make sure there are no duplicate names in the result.
```sql
SELECT DISTINCT s.ID, s.name
FROM student s
JOIN takes tk ON s.ID = tk.ID
JOIN course c ON tk.course_id = c.course_id
WHERE c.dept_name = 'Comp. Sci.';
```

#### d. Find the `course_id`, `section_id`, and `building` for each section of a Biology course.
```sql
SELECT sec.course_id, sec.sec_id AS section_id, sec.building
FROM section sec
JOIN course c ON sec.course_id = c.course_id
WHERE c.dept_name = 'Biology';
```

#### e. Output instructor names sorted by the ratio of their salary to their department's budget (in ascending order).
```sql
SELECT i.name
FROM instructor i
JOIN department d ON i.dept_name = d.dept_name
ORDER BY (i.salary / d.budget) ASC;
```

---

## QUESTION 4

### 4[A] Different Types of Attributes with Neat Sketching `[7 Marks]`

> **Question:** Explain the different types of attributes with neat sketching.

**Answer:**

```
                     ( First_Name )   ( Last_Name )
                           \             /
                            \           /
                            (   Name    )            <-- Composite Attribute
                                  |
    (( Phone_No )) ────── ┌───────────────┐ ────── (  ID  )  [Underlined = Key]
     (Multi-valued)       │    STUDENT    │
                          └───────────────┘
                           /             \
                          /               \
                  (   DOB   )           ( - Age - )  <-- Dashed Oval = Derived
                   (Stored)
```

1. **Simple (Atomic) Attribute:** Cannot be divided into smaller meaningful sub-parts. Represented by a **single oval**.
   - *Example:* `Student_ID`, `Gender`, `Salary`.
2. **Composite Attribute:** Can be decomposed into smaller sub-attributes with independent meanings. Represented by an **oval branching into child ovals**.
   - *Example:* `Name` $\to$ (`First_Name`, `Middle_Name`, `Last_Name`); `Address` $\to$ (`Street`, `City`, `Zip`).
3. **Single-Valued Attribute:** Holds at most one value for a given entity instance. Represented by a **single oval**.
   - *Example:* `Date_of_Birth`, `NID`, `Blood_Group`.
4. **Multi-Valued Attribute:** Can hold multiple values simultaneously for a single entity. Represented by a **double oval**.
   - *Example:* `Phone_Numbers`, `Skills`, `Degrees`.
5. **Stored Attribute:** Physically stored in the database on disk. Represented by a **solid oval**.
   - *Example:* `Date_of_Birth`, `Joining_Date`.
6. **Derived Attribute:** Not stored physically; dynamically computed from stored attributes. Represented by a **dashed oval**.
   - *Example:* `Age` (derived from $`\text{Current\_Date} - \text{DOB}`$), `Total_Credits`.
7. **Key Attribute:** Uniquely identifies every entity in an entity set. Represented by an **oval with underlined text**.
   - *Example:* `Student_ID`, `Roll_No`.
8. **Null Attribute:** Holds `NULL` when a value is unknown, missing, or not applicable (e.g., `Middle_Name` for a person without one).

---

### 4[B] Significance of Normalization & Types of Normalization with Examples `[7 Marks]`

> **Question:** What is the significance of normalization in database design? Describe different types of normalization with appropriate examples.

**Answer:**

#### Significance of Normalization
Normalization is the systematic process of decomposing relations using functional dependencies to eliminate data redundancy and prevent three critical **update anomalies**:
1. **Insertion Anomaly:** Inability to insert valid data (e.g., a new department) without dummy data for an unrelated entity (e.g., an employee).
2. **Update Anomaly:** Updating a duplicated fact (e.g., department head) in one row but missing others leads to inconsistent data.
3. **Deletion Anomaly:** Deleting the last record of one entity accidentally wipes out the only copy of another entity's data.

#### Normal Forms Step by Step

1. **First Normal Form (1NF) — Atomicity:**
   - *Rule:* Every cell must contain a single atomic (indivisible) value; no repeating groups or multi-valued cells.
   - *Violation:* `Student(ID, Name, Courses)` where `Courses = {CCE223, MAT211}`.
   - *Fix (1NF):* Split into separate atomic rows: `(101, Rahim, CCE223)` and `(101, Rahim, MAT211)`.

2. **Second Normal Form (2NF) — No Partial Dependencies:**
   - *Rule:* Must be in 1NF and every non-prime attribute must be **fully functionally dependent** on the entire composite primary key.
   - *Violation:* $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}}, \text{Student\_Name}, \text{Project\_Title})`$ has partial dependencies `Student_ID -> Student_Name` and `Project_ID -> Project_Title`.
   - *Fix (2NF):*
     - $`\text{Student}(\underline{\text{Student\_ID}}, \text{Student\_Name})`$
     - $`\text{Project}(\underline{\text{Project\_ID}}, \text{Project\_Title})`$
     - $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}})`$

3. **Third Normal Form (3NF) — No Transitive Dependencies:**
   - *Rule:* Must be in 2NF and for every non-trivial FD $X \to Y$, either $X$ is a superkey OR $Y$ is a prime attribute (no non-key attribute determines another non-key attribute).
   - *Violation:* $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID}, \text{Dept\_Name})`$ where `Roll_No -> Dept_ID -> Dept_Name`.
   - *Fix (3NF):*
     - $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID})`$
     - $`\text{Department}(\underline{\text{Dept\_ID}}, \text{Dept\_Name})`$

4. **Boyce–Codd Normal Form (BCNF) — Every Determinant Is a Superkey:**
   - *Rule:* For every non-trivial FD $X \to Y$, $X$ **must** be a superkey.
   - *Violation:* `Student_Advisor(Student, Subject, Advisor)` with `(Student, Subject) -> Advisor` and `Advisor -> Subject` (in 3NF since `Subject` is prime, but `Advisor` is not a superkey).
   - *Fix (BCNF):*
     - $`\text{Advisor\_Subject}(\underline{\text{Advisor}}, \text{Subject})`$
     - $`\text{Student\_Advisor}(\underline{\text{Student, Advisor}})`$

5. **Fourth Normal Form (4NF) & Fifth Normal Form (5NF):**
   - **4NF:** In BCNF with no non-trivial **Multivalued Dependencies** ($\alpha \twoheadrightarrow \beta$ unless $\alpha$ is a superkey). Example: Separating independent `Mobile_No` and `Hobby` of an `Instructor`.
   - **5NF (PJNF):** In 4NF with no non-trivial **Join Dependencies** not implied by candidate keys (eliminates lossless 3-way join redundancy).

---

## QUESTION 5

### 5[A] Various Types of Keys with Examples & Distinctions `[7 Marks]`

> **Question:** Define various types of keys with appropriate examples and distinguish them from one another.

**Answer:**

Consider the schema:
- `DEPARTMENT(Dept_ID, Dept_Name)`
- `STUDENT(Student_ID, Reg_No, NID, Email, Name, Dept_ID)`
- `ENROLLMENT(Student_ID, Course_ID, Semester, Grade)`

1. **Superkey:** Any attribute or set of attributes that uniquely identifies every tuple in a relation.
   - *Example:* `{Student_ID}`, `{Student_ID, Name}`, `{Reg_No, Email, Name}`.
2. **Candidate Key:** A **minimal superkey** (no proper subset is a superkey).
   - *Example:* `{Student_ID}`, `{Reg_No}`, `{NID}`, `{Email}` in `STUDENT`.
3. **Primary Key (PK):** The specific candidate key selected by the designer as the principal unique identifier. Strictly `UNIQUE` and `NOT NULL`.
   - *Example:* `{Student_ID}` in `STUDENT`.
4. **Alternate Key (Secondary Key):** All remaining candidate keys that were **not** selected as the primary key.
   - *Example:* `{Reg_No}`, `{NID}`, `{Email}`.
5. **Foreign Key (FK):** An attribute (or set) in a child table referencing the Primary Key of a parent table to enforce referential integrity.
   - *Example:* `Dept_ID` in `STUDENT` referencing `DEPARTMENT(Dept_ID)`.
6. **Composite Key:** A primary or candidate key composed of **two or more attributes** combined.
   - *Example:* `(Student_ID, Course_ID, Semester)` in `ENROLLMENT`.
7. **Partial Key (Discriminator):** Attribute(s) of a weak entity set that distinguish weak entities belonging to the same owner entity.
   - *Example:* `payment_number` in weak entity `Payment` (combined with `loan_number` to form its full key).

| Key Type | Minimal? | Unique? | NULL Allowed? | Scope |
|---|---|---|---|---|
| **Superkey** | Not necessarily | Yes | Depends | Single table |
| **Candidate Key** | Yes | Yes | Depends | Single table |
| **Primary Key** | Yes | Yes | **No** | Single table (only 1) |
| **Alternate Key** | Yes | Yes | Optional | Single table |
| **Composite Key** | Yes (if CK/PK) | Yes | No (if PK) | Multi-attribute key |
| **Foreign Key** | N/A | **No** | **Yes** | Cross-table link |

---

### 5[B] Why & When Triggers Are Used + Required System Privileges `[7 Marks]`

> **Question:** Why and in which case Triggers can be used? What system privileges are required to create a trigger on a table?

**Answer:**

#### Part 1: Why & When Triggers Are Used
A **Database Trigger** is a named PL/SQL block stored in the database that fires **automatically (implicitly)** whenever a specified DML (`INSERT`, `UPDATE`, `DELETE`) or system event occurs on a table.

**Key Use Cases:**
1. **Complex Business Rule & Integrity Enforcement:** Enforcing cross-table, time-based, or dynamic validation rules that declarative `CHECK` constraints cannot express (e.g., blocking deletions on Friday/Saturday, or preventing a salary decrease).
2. **Automated Auditing & Security Logging:** Automatically recording who modified sensitive records, timestamps, `:OLD` values, and `:NEW` values into an audit trail table.
3. **Automatic Derived Column Maintenance:** Keeping summary or calculated columns synchronized automatically (e.g., updating `Department.total_salary` whenever an employee is added/updated).
4. **Data Coercion & Default Formatting:** Normalizing or correcting input values before saving via `BEFORE INSERT/UPDATE` triggers (e.g., converting names to uppercase or enforcing a minimum salary floor).
5. **Table Replication & Event Notification:** Synchronizing shadow/archive tables automatically on writes.

#### Part 2: System Privileges Required to Create Triggers in Oracle
1. **`CREATE TRIGGER`:** Required to create a trigger on a table within the user's **own schema**.
2. **`CREATE ANY TRIGGER`:** Required to create a trigger on a table owned by **another user (another schema)**.
3. **Table Ownership or `ALTER` Privilege:** The user must own the target table OR hold the `ALTER` object privilege on that table (or the `ALTER ANY TABLE` system privilege).
4. **`RESOURCE` Role (Context):** In Oracle, the `CREATE TRIGGER` system privilege is bundled inside the standard `RESOURCE` role.
5. **Object Privileges Inside Trigger Body:** If the trigger body reads/writes other tables (e.g., an audit log table), those object privileges (`INSERT`, `UPDATE`, `SELECT`) must be granted **directly** to the trigger owner (not merely via a role).

---

## QUESTION 6

### 6[A] Relationships, Participation Constraints & Locking `JANE` in Oracle `[4 + 3 = 7 Marks]`

> **Question:**  
> i. Define relationship and relationship set. Specify the total and partial participation in the database management system. `[4 Marks]`  
> ii. If you want to Lock after five consecutive failed connection attempts to the JANE account, what will have to do in Oracle for this? `[3 Marks]`

**Answer:**

#### i. Relationship, Relationship Set & Participation Constraints `[4 Marks]`
- **Relationship:** An association among two or more distinct entities (e.g., Student *Rahim* is enrolled in Course *CCE-223*).
- **Relationship Set:** A mathematical set of relationships of the same type among $n \ge 2$ entity sets $`E_1, E_2, \dots, E_n`$:

```math
R \subseteq \{ (e_1, e_2, \dots, e_n) \mid e_1 \in E_1, e_2 \in E_2, \dots, e_n \in E_n \}
```

- **Participation Constraints:**
  - **Total Participation (Mandatory):** Every entity in an entity set **must** participate in at least one relationship instance in $R$. Drawn with a **Double Line (`===`)**.
    - *Example:* Every `Student` must belong to a `Department`.
  - **Partial Participation (Optional):** Only some entities in an entity set participate in relationship instances in $R$. Drawn with a **Single Line (`---`)**.
    - *Example:* An `Instructor` may be on leave and teach zero `Courses`.

```
Total Participation (Double Line)          Partial Participation (Single Line)
┌───────────┐       ╔══════════╗           ┌────────────┐       ┌─────────┐
│  Student  │=======║ Belongs  ║           │ Instructor │───────│ Teaches │
└───────────┘       ╚══════════╝           └────────────┘       └─────────┘
```

#### ii. Locking Oracle Account `JANE` After 5 Failed Login Attempts `[3 Marks]`
Create an Oracle security profile with `FAILED_LOGIN_ATTEMPTS 5` and assign it to user `JANE`:

```sql
-- Step 1: Create a profile specifying 5 failed login attempts before locking
CREATE PROFILE limited_login_profile LIMIT
    FAILED_LOGIN_ATTEMPTS 5
    PASSWORD_LOCK_TIME 1;

-- Step 2: Assign the profile to user JANE
ALTER USER JANE PROFILE limited_login_profile;
```
*(Alternatively, if `JANE` already has a custom profile, modify it with `ALTER PROFILE <profile_name> LIMIT FAILED_LOGIN_ATTEMPTS 5;`. To manually unlock later: `ALTER USER JANE ACCOUNT UNLOCK;`.)*

---

### 6[B] University Female Scholarship Table & SQL Query `[7 Marks]`

> **Question:** University wants to give scholarship to some students on the following criteria:  
> i. Students must be female.  
> ii. Student do not get any other private scholarships such like DBBL (Dutch-Bangla Bank Ltd.) scholarship.  
> iii. Grade must be at least 3.50.  
> iv. Student should not be punished for any awful activity.  
> Create necessary table (yourself) and write necessary query for i, ii, iii and iv.

**Answer:**

#### 1. Table Creation (DDL)
```sql
CREATE TABLE University_Students (
    student_id          VARCHAR2(15) PRIMARY KEY,
    student_name        VARCHAR2(60) NOT NULL,
    gender              VARCHAR2(10) CHECK (gender IN ('Male', 'Female')),
    private_scholarship VARCHAR2(50),
    cgpa                NUMBER(3, 2) CHECK (cgpa BETWEEN 0.00 AND 4.00),
    punishment_record   VARCHAR2(10) DEFAULT 'No' CHECK (punishment_record IN ('Yes', 'No'))
);
```

#### 2. Sample Data Insertion (DML)
```sql
INSERT INTO University_Students VALUES ('1802001', 'Nusrat Jahan',   'Female', 'None', 3.85, 'No');
INSERT INTO University_Students VALUES ('1802002', 'Tasnim Akter',   'Female', 'DBBL', 3.90, 'No');
INSERT INTO University_Students VALUES ('1802003', 'Farhana Islam',  'Female', NULL,   3.60, 'No');
INSERT INTO University_Students VALUES ('1802004', 'Mahmudul Hasan', 'Male',   'None', 3.92, 'No');
INSERT INTO University_Students VALUES ('1802005', 'Sadia Afrin',    'Female', 'None', 3.40, 'No');
INSERT INTO University_Students VALUES ('1802006', 'Rupa Khatun',    'Female', 'None', 3.75, 'Yes');
```

#### 3. Selection Query (Satisfying Criteria i, ii, iii, and iv)
```sql
SELECT student_id, student_name, cgpa
FROM University_Students
WHERE gender = 'Female'
  AND (private_scholarship IS NULL OR UPPER(private_scholarship) = 'NONE')
  AND cgpa >= 3.50
  AND punishment_record = 'No';
```

#### 4. Expected Output
| `student_id` | `student_name` | `cgpa` |
|---|---|---|
| `1802001` | Nusrat Jahan | 3.85 |
| `1802003` | Farhana Islam | 3.60 |

*(Rejected: `1802002` holds DBBL scholarship; `1802004` is Male; `1802005` has CGPA < 3.50; `1802006` has a punishment record.)*
