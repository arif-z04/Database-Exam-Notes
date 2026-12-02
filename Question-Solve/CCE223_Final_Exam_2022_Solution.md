# CCE-223: Database System — Final Examination 2022 (Complete Solution)

> **University:** Patuakhali Science and Technology University (PSTU)  
> **Department:** Computer and Communication Engineering (CCE), Faculty of CSE  
> **Exam:** Final Examination of B.Sc. Engineering in CSE | **Level:** 2, **Semester:** II | **Session:** 2020–2021 | **Exam:** July–December 2022  
> **Course Code:** CCE 223 | **Credit:** 03 | **Time:** 03 Hours | **Full Marks:** 70 *(Answer any 05 out of 06 Questions)*  
> **Source Paper:** [CCE223_Final_Exam_2022.txt](file:///home/noir/Desktop/4th/Database/Question/CCE223_Final_Exam_2022.txt)

---

## QUESTION 1

### 1[A] RDBMS Terminology and Properties from Given Table `[4 Marks]`

> **Question:** Explain the various terminology with properties of the below RDBMS:
>
> | `EMP_ID` | `ENAME` | `POST` | `Salary` |
> |---|---|---|---|
> | `e1` | Rahul | Clerk | 20000 |
> | `e2` | Kapil | Manager | 80000 |
> | `e3` | Mukesh | Clerk | 20000 |

**Answer:**

#### 1. RDBMS Terminology Illustrated
1. **Relation (Table):** The entire two-dimensional tabular structure (e.g., `Employee`).
2. **Attributes (Columns / Fields):** The named properties describing the entity: `EMP_ID`, `ENAME`, `POST`, `Salary`.
3. **Tuples (Rows / Records):** Each horizontal entry representing one entity instance:
   - $\langle \text{e1, Rahul, Clerk, 20000} \rangle$
   - $\langle \text{e2, Kapil, Manager, 80000} \rangle$
   - $\langle \text{e3, Mukesh, Clerk, 20000} \rangle$
4. **Degree (Arity):** The total number of attributes (columns) in the relation: $\text{Degree} = 4$.
5. **Cardinality:** The total number of tuples (rows) currently stored in the relation: $\text{Cardinality} = 3$.
6. **Domain:** The set of allowable atomic values for each attribute (e.g., $`\text{Domain}(\text{Salary}) = \{ x \in \mathbb{Z} \mid x \ge 0 \}`$, $`\text{Domain}(\text{POST}) = \{\text{'Clerk'}, \text{'Manager'}, \dots\}`$).
7. **Primary Key:** `EMP_ID` uniquely identifies each employee tuple (`e1`, `e2`, `e3`) and cannot be `NULL`.
8. **Relation Schema:** `Employee(EMP_ID, ENAME, POST, Salary)`.

#### 2. Fundamental Properties of Relations
- **Atomicity (1NF):** Every cell holds exactly one indivisible scalar value.
- **No Duplicate Tuples:** Every row is strictly unique (guaranteed by `EMP_ID`).
- **Tuple Order Independence:** Reordering rows does not change the meaning of the relation.
- **Attribute Order Independence:** Reordering columns does not change the relation semantics (columns are identified by unique names).
- **Domain Consistency:** Every value in a column belongs to that column's defined domain.

---

### 1[B] Relational Algebra Queries (University Database Schema) `[5 Marks]`

> **Schema:**  
> `classroom(building, room_number, capacity)`, `department(dept_name, building, budget)`, `course(course_id, title, dept_name, credits)`, `instructor(ID, name, dept_name, salary)`, `section(course_id, sec_id, semester, year, building, room_number, time_slot_id)`, `teaches(ID, course_id, sec_id, semester, year)`, `student(ID, name, dept_name, tot_cred)`, `takes(ID, course_id, sec_id, semester, year, grade)`, `advisor(s_ID, i_ID)`, `time_slot(time_slot_id, day, start_time, end_time)`, `prereq(course_id, prereq_id)`

**Answers:**

#### a. Find the ID and name of each instructor in the Physics department.

```math
\Pi_{\text{ID, name}}\left(\sigma_{\text{dept\_name} = \text{'Physics'}}(\text{instructor})\right)
```

#### b. Find the ID and name of each instructor in a department located in the building "Watson".

```math
\Pi_{\text{instructor.ID, instructor.name}}\left(\sigma_{\text{department.building} = \text{'Watson'}}(\text{instructor} \bowtie \text{department})\right)
```

#### c. Find the ID and name of each student who has taken at least one course in the "Comp. Sci." department.

```math
\Pi_{\text{student.ID, student.name}}\left(\sigma_{\text{course.dept\_name} = \text{'Comp. Sci.'}}(\text{student} \bowtie \text{takes} \bowtie \text{course})\right)
```

#### d. Find the ID and name of each student who has taken at least one course section in the year 2018.

```math
\Pi_{\text{student.ID, student.name}}\left(\sigma_{\text{year} = 2018}(\text{student} \bowtie \text{takes})\right)
```

#### e. Find the ID and name of each student who has not taken any course section in the year 2018.

```math
\begin{aligned}
\text{All\_Students} &\leftarrow \Pi_{\text{ID, name}}(\text{student}) \\
\text{Students\_2018} &\leftarrow \Pi_{\text{student.ID, student.name}}\left(\sigma_{\text{year} = 2018}(\text{student} \bowtie \text{takes})\right) \\
\text{Result} &= \text{All\_Students} - \text{Students\_2018}
\end{aligned}
```

---

### 1[C] ER Diagram of 18th Batch Management System `[3 Marks]`

> **Question:** Draw the ER diagram of your 18 batch management system.

**Answer:**

```mermaid
erDiagram
    BATCH_18 {
        string batch_id PK
        string session
        string cr_name
        int total_students
    }
    STUDENT {
        string student_id PK
        string reg_no UK
        string name
        string hall_name
        string phone
        float cgpa
    }
    COURSE {
        string course_code PK
        string title
        float credits
        string semester
    }
    TEACHER {
        string teacher_id PK
        string name
        string designation
        string department
    }
    EVENT {
        int event_id PK
        string title
        date event_date
        string venue
    }

    BATCH_18 ||--|{ STUDENT : "has (1:N)"
    STUDENT }o--o{ COURSE : "enrolls (M:N: mid_marks, final_marks, grade)"
    TEACHER ||--o{ COURSE : "conducts (1:N)"
    BATCH_18 ||--o{ EVENT : "organizes (1:N)"
```

- **Key Entities:** `BATCH_18`, `STUDENT`, `COURSE`, `TEACHER`, `EVENT`.
- **Key Relationships:**
  - `Has` ($1:N$): One 18th batch has many students; each student belongs to the 18th batch.
  - `Enrolls` ($M:N$): Many students enroll in many courses; descriptive attributes (`mid_marks`, `final_marks`, `grade`) reside on the `Enrolls` relationship.
  - `Conducts` ($1:N$): One teacher conducts multiple courses.
  - `Organizes` ($1:N$): The batch organizes multiple academic/cultural events (tours, seminars, rag day).

---

### 1[D] Foreign-Key Violations (`instructor.dept_name` $\to$ `department.dept_name`) `[2 Marks]`

> **Question:** Consider the foreign-key constraint from the `dept_name` attribute of `instructor` to the `department` relation. Give examples of inserts and deletes to these relations that can cause a violation of the foreign-key constraint.

**Answer:**

1. **Insert Violation (on Child Table `instructor`):**
   ```sql
   INSERT INTO instructor (ID, name, dept_name, salary)
   VALUES ('99101', 'Dr. Hasan', 'Robotics', 75000);
   ```
   - *Why it violates:* If `'Robotics'` does not exist in `department.dept_name`, inserting this row leaves a dangling reference and violates referential integrity.
2. **Delete Violation (on Parent Table `department`):**
   ```sql
   DELETE FROM department
   WHERE dept_name = 'Comp. Sci.';
   ```
   - *Why it violates:* If one or more tuples in `instructor` currently have `dept_name = 'Comp. Sci.'`, deleting `'Comp. Sci.'` from `department` would leave orphaned instructor records (unless `ON DELETE CASCADE` or `ON DELETE SET NULL` is defined).

---

## QUESTION 2

### 2[A] SQL Queries with `grade_points(grade, points)` & University Schema `[6 Marks]`

> **Question:** Suppose you are given a relation `grade_points(grade, points)` that provides a conversion from letter grades in the `takes` relation to numeric scores. Write each of the following queries in SQL.

**Answers:**

#### a. Find the total grade points earned by the student with ID `'12345'`, across all courses taken by the student.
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
SELECT s.ID,
       SUM(c.credits * gp.points) / SUM(c.credits) AS GPA
FROM student s
LEFT OUTER JOIN takes t ON s.ID = t.ID
LEFT OUTER JOIN course c ON t.course_id = c.course_id
LEFT OUTER JOIN grade_points gp ON t.grade = gp.grade
GROUP BY s.ID;
```
*(Note: Using `LEFT OUTER JOIN` ensures students who have not taken any courses still appear with `NULL` GPA; an `INNER JOIN` on `takes` lists all students who have taken at least one course.)*

#### d. Insert every student whose `tot_cred` attribute is greater than 100 as an instructor in the same department, with a salary of 10,000 taka.
```sql
INSERT INTO instructor (ID, name, dept_name, salary)
SELECT ID, name, dept_name, 10000
FROM student
WHERE tot_cred > 100;
```

---

### 2[B] Case-Insensitive `LIKE`, Empty Relation Analysis & Retaken Courses `[2 + 2 + 1 = 5 Marks]`

#### a. Case-insensitive matching for departments containing `"sci"` `[2 Marks]`
```sql
SELECT dept_name
FROM department
WHERE LOWER(dept_name) LIKE '%sci%';
```

#### b. Analysis of `SELECT p.a1 FROM p, r1, r2 WHERE p.a1 = r1.a1 OR p.a1 = r2.a1;` `[2 Marks]`
- The `FROM p, r1, r2` clause computes the **Cartesian product** $`p \times r_1 \times r_2`$.
- **Case 1 — Both $r_1$ and $r_2$ are non-empty:** The query correctly returns every `p.a1` value that matches at least one `r1.a1` or at least one `r2.a1` (potentially with duplicate rows unless `DISTINCT` is used).
- **Case 2 — Either $r_1$ or $r_2$ (or both) is empty ($\emptyset$):** Because $p \times \emptyset \times r_2 = \emptyset$ and $p \times r_1 \times \emptyset = \emptyset$, the Cartesian product produces **zero rows**. Therefore, the query returns an **empty result set**, even if the other non-empty relation contains matching `a1` values!
- **Condition:** The query selects values of `p.a1` in $r_1$ or $r_2$ **if and only if both $r_1$ and $r_2$ are non-empty**.

#### c. Find IDs of students who have retaken at least three distinct courses at least once `[1 Mark]`
```sql
SELECT ID
FROM (
    SELECT ID, course_id
    FROM takes
    GROUP BY ID, course_id
    HAVING COUNT(*) >= 2
) retaken
GROUP BY ID
HAVING COUNT(course_id) >= 3;
```

---

### 2[C] Differentiate Between SQL, MySQL, and SQL Server `[3 Marks]`

| Aspect | SQL | MySQL | Microsoft SQL Server |
|---|---|---|---|
| **Category** | Declarative **query language** (ANSI/ISO standard). | Open-source **RDBMS** (Oracle Corp.). | Commercial enterprise **RDBMS** (Microsoft). |
| **License / Cost** | Open standard (free language). | Open-source (GPL) & commercial editions. | Proprietary commercial (Express edition free). |
| **Procedural Dialect** | SQL/PSM. | MySQL Stored Program syntax. | **T-SQL** (Transact-SQL). |
| **Primary Ecosystem** | Universal across all RDBMS. | Web apps (LAMP/LEMP stack), PHP, Python, Node.js. | Enterprise Windows/Azure/.NET ecosystems. |
| **Storage Engines** | Not applicable (language only). | Pluggable engines (`InnoDB`, `MyISAM`). | Single unified Microsoft storage engine. |

---

## QUESTION 3

### 3[A] Scheme for Secure Storage & Verification of Passwords `[4 Marks]`

> **Question:** Suggest a scheme for the secure storage of passwords. Be sure that your scheme allows the system to test passwords supplied by users who are attempting to log into the system.

**Answer:**

1. **Core Principle — Never Store Plaintext:** Passwords must never be stored in plaintext or reversible encryption. Instead, store a **salted one-way cryptographic hash**.
2. **Registration (Storing the Password):**
   - Generate a unique, cryptographically random **Salt** (e.g., 128-bit random string) for each user.
   - Compute a slow, memory-hard cryptographic hash (such as **Argon2id**, **bcrypt**, or **PBKDF2**):

```math
\text{Stored\_Hash} = \text{HashFunction}(\text{Plaintext\_Password} \,\|\, \text{Salt})
```

   - Store `(username, Salt, Stored_Hash)` in the authentication table and immediately discard the plaintext password from memory.
3. **Authentication (Verifying Login Attempts):**
   - User submits `(username, candidate_password)`.
   - System looks up `(Salt, Stored_Hash)` for `username`.
   - System computes `Candidate_Hash = HashFunction(candidate_password || Salt)`.
   - System compares `Candidate_Hash` against `Stored_Hash` using a **constant-time comparison**. If they match, login succeeds; otherwise, access is denied.
4. **Why This Scheme Is Secure:**
   - **One-way property:** Even if the database is leaked, attackers cannot invert the hash to recover the original password.
   - **Per-user Salt:** Defeats precomputed **Rainbow Table** attacks and ensures two users with identical passwords have completely different stored hashes.
   - **Slow hashing / key stretching:** Throttles offline brute-force attacks.

---

### 3[B] Transaction States, Sequences & Reasons for State Transitions `[4 Marks]`

> **Question:** During its execution, a transaction passes through several states, until it finally commits or aborts. List all possible sequences of states through which a transaction may pass. Explain why each state transition may occur.

**Answer:**

```mermaid
stateDiagram-v2
    [*] --> Active: Begin Transaction
    Active --> Partially_Committed: Final statement executed
    Active --> Failed: Hardware / logic / constraint error
    Partially_Committed --> Committed: Changes flushed to disk (WAL)
    Partially_Committed --> Failed: Crash or integrity violation during flush
    Failed --> Aborted: Rollback completed
    Committed --> [*]
    Aborted --> [*]
```

#### All Possible State Sequences
1. **Successful Execution:** `Active` $\to$ `Partially Committed` $\to$ `Committed`
2. **Failure During Execution:** `Active` $\to$ `Failed` $\to$ `Aborted`
3. **Failure After Final Statement (Before Disk Flush):** `Active` $\to$ `Partially Committed` $\to$ `Failed` $\to$ `Aborted`

#### Reasons for Each Transition
- **`Active` $\to$ `Partially Committed`:** The transaction finishes executing its last read/write instruction, though updated buffers may still reside in volatile memory.
- **`Partially Committed` $\to$ `Committed`:** The DBMS successfully writes all redo log records and changes to stable non-volatile storage (disk). The transaction is now permanent.
- **`Active` $\to$ `Failed`:** Execution cannot proceed normally due to division by zero, constraint violation, deadlock abort, user `ROLLBACK`, or power/system failure.
- **`Partially Committed` $\to$ `Failed`:** A disk crash, power outage, or deferred constraint check failure occurs while flushing output to disk before the commit record is safely logged.
- **`Failed` $\to$ `Aborted`:** The Recovery Manager rolls back all uncommitted modifications using the undo log, restoring the database to its pre-transaction state.

---

### 3[C] ACID Transaction Properties with Example of $T_1$ and $T_2$ `[4 Marks]`

> **Question:** Explain the transaction property with an example of transaction $T_1$ and $T_2$.

**Answer:**

Consider two bank accounts: Account $A$ (initial balance <span>$</span>1000) and Account $B$ (initial balance <span>$</span>2000), with:
- **$T_1$:** Transfers <span>$</span>50 from $A$ to $B$ (`R(A); A := A - 50; W(A); R(B); B := B + 50; W(B); Commit`).
- **$T_2$:** Computes total combined balance (`R(A); R(B); Display(A + B); Commit`).

1. **Atomicity ("All-or-Nothing"):**
   - Either **all** operations of $T_1$ take effect or **none** do.
   - If the system crashes immediately after `W(A)` (deducting <span>$</span>50 from $A$) and before `W(B)`, the Recovery Manager rolls back $T_1$ so <span>$</span>50 is restored to $A$ instead of vanishing.
2. **Consistency (Preservation of Invariants):**
   - Executing $T_1$ in isolation preserves the database invariant $A + B = 3000$:
   - Before $T_1$: $1000 + 2000 = 3000$. After $T_1$: $950 + 2050 = 3000$.
3. **Isolation (No Interleaved Interference):**
   - If $T_1$ and $T_2$ run concurrently, $T_2$ must **never** see $T_1$'s intermediate uncommitted state ($A = 950, B = 2000 \implies \text{sum} = 2950$).
   - $T_2$ must behave as if it ran strictly before $T_1$ (seeing `3000`) or strictly after $T_1$ (seeing `3000`).
4. **Durability (Persistence After Commit):**
   - Once $T_1$ commits (`A = 950`, `B = 2050`), the updated balances persist permanently on non-volatile storage via Write-Ahead Logging (WAL), even if a crash occurs 1 millisecond after commit.

---

### 3[D] Conflict Serializability Check for Schedules (a) and (b) `[2 Marks]`

> **Question:** Consider Schedule (a) and Schedule (b). Is this schedule: serializable? Conflict serializable? Or both? Explain your own answer.

**Answer:**

#### Analysis of Schedule (a)
Operations in chronological order: `R1(X)`, `R2(X)`, `W2(Y)`, `W1(Y)`, `Commit1`, `Commit2`.
1. **On item $X$:** Both $T_1$ and $T_2$ execute `Read(X)`. Two reads do **not** conflict.
2. **On item $Y$:** $T_2$ executes `W2(Y)` before $T_1$ executes `W1(Y)` $\implies$ Write–Write conflict $\implies$ **Directed Edge $`T_2 \longrightarrow T_1`$**.
3. **Precedence Graph:**

```math
V = \{ T_1, T_2 \}, \quad E = \{ T_2 \longrightarrow T_1 \}
```

- **Cycle Check:** **Acyclic** (no directed cycle).
- **Conclusion:** Schedule (a) is **Conflict Serializable** (equivalent serial order: $`\langle T_2, T_1 \rangle`$). Since every conflict-serializable schedule is also serializable, it is **Both Serializable and Conflict Serializable**.

#### Analysis of Schedule (b)
Operations in chronological order: `R1(A)`, `W2(B)`, `W2(A)`, `Commit1`.
1. **On item $A$:** $T_1$ executes `R1(A)` before $T_2$ executes `W2(A)` $\implies$ Read–Write conflict $\implies$ **Directed Edge $`T_1 \longrightarrow T_2`$**.
2. **On item $B$:** Only $T_2$ accesses `B` (`W2(B)`) $\implies$ no conflict.
3. **Precedence Graph:**

```math
V = \{ T_1, T_2 \}, \quad E = \{ T_1 \longrightarrow T_2 \}
```

- **Cycle Check:** **Acyclic** (no directed cycle).
- **Conclusion:** Schedule (b) is **Conflict Serializable** (equivalent serial order: $`\langle T_1, T_2 \rangle`$), hence **Both Serializable and Conflict Serializable**.

---

## QUESTION 4

### 4[A] UGC Scholarship for PSTU CSE Students (Table & SQL Query) `[7 Marks]`

> **Criteria:**  
> a. Student must be of CSE Faculty of PSTU (`02` in the 3rd & 4th digits of student ID means CSE Students).  
> b. Students must be female.  
> c. Student do not get any other private scholarships such like Ankur scholarship.  
> d. Grade must be at least 3.75.  
> e. Student should not be punished for any awful activity.

**Answer:**

#### 1. Table Creation (DDL)
```sql
CREATE TABLE PSTU_Students (
    student_id          VARCHAR2(15) PRIMARY KEY,
    student_name        VARCHAR2(60) NOT NULL,
    gender              VARCHAR2(10) CHECK (gender IN ('Male', 'Female')),
    private_scholarship VARCHAR2(50),
    cgpa                NUMBER(3, 2) CHECK (cgpa BETWEEN 0.00 AND 4.00),
    punishment_status   VARCHAR2(10) DEFAULT 'No' CHECK (punishment_status IN ('Yes', 'No'))
);
```

#### 2. Sample Data Insertion (DML)
```sql
INSERT INTO PSTU_Students VALUES ('2002011', 'Maliha Rahman',  'Female', 'None',  3.88, 'No');
INSERT INTO PSTU_Students VALUES ('2002012', 'Nadia Sultana',  'Female', 'Ankur', 3.95, 'No');
INSERT INTO PSTU_Students VALUES ('2001015', 'Sumaiya Akter',  'Female', 'None',  3.90, 'No');
INSERT INTO PSTU_Students VALUES ('2002018', 'Tanvir Ahmed',   'Male',   'None',  3.85, 'No');
INSERT INTO PSTU_Students VALUES ('2002021', 'Fariha Tabassum','Female', NULL,    3.78, 'No');
INSERT INTO PSTU_Students VALUES ('2002025', 'Jannat Ara',     'Female', 'None',  3.65, 'No');
INSERT INTO PSTU_Students VALUES ('2002030', 'Mitu Begum',     'Female', 'None',  3.82, 'Yes');
```

#### 3. Query Satisfying Criteria a, b, c, d, and e
```sql
SELECT student_id, student_name, cgpa
FROM PSTU_Students
WHERE SUBSTR(student_id, 3, 2) = '02'
  AND gender = 'Female'
  AND (private_scholarship IS NULL OR UPPER(private_scholarship) = 'NONE')
  AND cgpa >= 3.75
  AND punishment_status = 'No';
```
*(Note: `student_id LIKE '__02%'` is an equivalent ANSI SQL alternative to `SUBSTR(student_id, 3, 2) = '02'`.)*

#### 4. Expected Output
| `student_id` | `student_name` | `cgpa` |
|---|---|---|
| `2002011` | Maliha Rahman | 3.88 |
| `2002021` | Fariha Tabassum | 3.78 |

---

### 4[B] Clarify Different Types of Database Keys with Examples `[7 Marks]`

> **Question:** Clarify the different types of database keys with examples.

**Answer:**

Consider tables `DEPARTMENT(Dept_ID, Dept_Name)`, `STUDENT(Student_ID, Reg_No, Email, Name, Dept_ID)`, and `TAKES(Student_ID, Course_ID, Semester, Grade)`:

1. **Superkey:** Any set of one or more attributes that uniquely identifies a row.
   - *Example:* `{Student_ID}`, `{Student_ID, Name}`, `{Reg_No, Email}`.
2. **Candidate Key:** A minimal superkey (no redundant attributes; removing any attribute breaks uniqueness).
   - *Example:* `{Student_ID}`, `{Reg_No}`, and `{Email}` in `STUDENT`.
3. **Primary Key:** The single candidate key selected by the database designer as the primary identifier. Must be `UNIQUE` and `NOT NULL`.
   - *Example:* `{Student_ID}` in `STUDENT`.
4. **Alternate Key:** All candidate keys not chosen as the primary key.
   - *Example:* `{Reg_No}` and `{Email}`.
5. **Foreign Key:** Attribute(s) in a referencing (child) table whose values match the Primary Key of a referenced (parent) table (or are `NULL`), maintaining referential integrity.
   - *Example:* `Dept_ID` in `STUDENT` referencing `DEPARTMENT(Dept_ID)`.
6. **Composite Key:** A key consisting of two or more attributes taken together to uniquely identify tuples.
   - *Example:* `(Student_ID, Course_ID, Semester)` in `TAKES`.
7. **Partial Key (Discriminator):** Attribute(s) distinguishing weak entities that share the same owner entity.
   - *Example:* `payment_number` in weak entity `Payment` (combined with `loan_number`).

---

## QUESTION 5

### 5[A] Expired vs. Locked Accounts & `PASSWORD_REUSE_MAX` / `PASSWORD_REUSE_TIME` `[3.5 + 3.5 = 7 Marks]`

#### a. "An 'expired' account is different from a 'locked' account" `[3.5 Marks]`

| Aspect | Expired Account (`EXPIRED`) | Locked Account (`LOCKED`) |
|---|---|---|
| **Cause** | Password exceeded `PASSWORD_LIFE_TIME` or DBA ran `ALTER USER u PASSWORD EXPIRE;`. | Too many failed logins (`FAILED_LOGIN_ATTEMPTS`) or DBA ran `ALTER USER u ACCOUNT LOCK;`. |
| **User Self-Recovery?** | **Yes** — during the grace period, the user can log in and immediately set a new password themselves. | **No** — user is completely blocked from logging in until `PASSWORD_LOCK_TIME` elapses or the DBA unlocks the account. |
| **Security Meaning** | Routine password aging/rotation policy. | Active security lockout (brute-force defense or administrative suspension). |
| **DBA Command** | `ALTER USER ali PASSWORD EXPIRE;` | `ALTER USER ali ACCOUNT LOCK;` / `UNLOCK;` |

- *Example:* If user `RAHIM` has `PASSWORD_LIFE_TIME = 90`, on Day 91 his account becomes `EXPIRED` and Oracle prompts him to enter a new password. In contrast, if an intruder enters the wrong password 5 times (`FAILED_LOGIN_ATTEMPTS = 5`), `RAHIM`'s account becomes `LOCKED` and rejects even the correct password until unlocked by the DBA (`ALTER USER RAHIM ACCOUNT UNLOCK;`).

#### b. "`PASSWORD_REUSE_MAX` or `PASSWORD_REUSE_TIME` are mutually exclusive" `[3.5 Marks]`
- **`PASSWORD_REUSE_TIME`:** Specifies the minimum number of **days** that must pass before a password can be reused.
- **`PASSWORD_REUSE_MAX`:** Specifies the minimum number of **password changes** required before a password can be reused.
- **Why They Must Be Coordinated (Mutually Exclusive with `UNLIMITED`):**
  - In Oracle, if you set a finite numeric value for **one** parameter (e.g., `PASSWORD_REUSE_TIME 30`) while leaving the **other** as `UNLIMITED` (e.g., `PASSWORD_REUSE_MAX UNLIMITED`), Oracle interprets `UNLIMITED` as requiring an **infinite** number of changes — meaning the user can **never** reuse any previous password at all!
  - Conversely, to enforce **both** conditions together, both must be set to finite integers (or to disable reuse checks completely, both must be `UNLIMITED`).
- **Valid vs. Invalid Examples:**
  ```sql
  -- PROBLEMATIC: Setting one to a value and leaving the other UNLIMITED blocks reuse forever!
  CREATE PROFILE bad_prof LIMIT
      PASSWORD_REUSE_TIME 30
      PASSWORD_REUSE_MAX  UNLIMITED;

  -- CORRECT: Both finite integers (must wait 30 days AND make 5 password changes)
  CREATE PROFILE good_prof LIMIT
      PASSWORD_REUSE_TIME 30
      PASSWORD_REUSE_MAX  5;
  ```

---

### 5[B] Normalization & Specific Examples for Each Normal Form `[7 Marks]`

> **Question:** Explain what normalization is and provide specific examples for each kind of normalization.

**Answer:**

**Normalization** is the formal process of structuring relational tables using functional dependencies to minimize data redundancy and eliminate **insertion, update, and deletion anomalies**.

1. **1NF (First Normal Form):** Every attribute contains only **atomic (single, indivisible)** values — no repeating groups.
   - *Before (UNF):* `Student(101, Rahim, {CCE223, MAT211})`
   - *After (1NF):* `(101, Rahim, CCE223)` and `(101, Rahim, MAT211)`.
2. **2NF (Second Normal Form):** In 1NF + **no partial dependencies** of non-prime attributes on a proper subset of a composite candidate key.
   - *Violation:* $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}}, \text{Student\_Name}, \text{Project\_Title})`$ where `Student_ID -> Student_Name`.
   - *After (2NF):* $`\text{Student}(\underline{\text{Student\_ID}}, \text{Student\_Name})`$, $`\text{Project}(\underline{\text{Project\_ID}}, \text{Project\_Title})`$, $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}})`$.
3. **3NF (Third Normal Form):** In 2NF + **no transitive dependencies** (for every non-trivial FD $X \to Y$, $X$ is a superkey or $Y$ is prime).
   - *Violation:* $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID}, \text{Dept\_Name})`$ (`Roll_No -> Dept_ID -> Dept_Name`).
   - *After (3NF):* $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID})`$ and $`\text{Department}(\underline{\text{Dept\_ID}}, \text{Dept\_Name})`$.
4. **BCNF (Boyce–Codd Normal Form):** In 3NF + for **every** non-trivial FD $X \to Y$, $X$ **must be a superkey**.
   - *Violation:* `Student_Advisor(Student, Subject, Advisor)` where `(Student, Subject) -> Advisor` and `Advisor -> Subject` (`Advisor` is not a superkey).
   - *After (BCNF):* $`\text{Advisor\_Subject}(\underline{\text{Advisor}}, \text{Subject})`$ and $`\text{Student\_Advisor}(\underline{\text{Student, Advisor}})`$.
5. **4NF (Fourth Normal Form):** In BCNF + no non-trivial **Multivalued Dependencies** ($\alpha \twoheadrightarrow \beta$ unless $\alpha$ is a superkey).
   - *Example:* Decompose `Instructor(ID, Phone, Hobby)` into `Instructor_Phone(ID, Phone)` and `Instructor_Hobby(ID, Hobby)`.
6. **5NF (Fifth Normal Form / PJNF):** In 4NF + no non-trivial **Join Dependencies** not implied by candidate keys (decomposing 3-way supplier–part–project relations only when lossless).

---

## QUESTION 6

### 6[A] Statement-Level `BEFORE DELETE` Trigger on `BOOKSHELF` `[7 Marks]`

> **Question:** Give an example which shows a statement-level `BEFORE DELETE` trigger on the `BOOKSHELF` table. When a user attempts to delete a record from the `BOOKSHELF` table, this trigger is executed and checks two system conditions: that the day of the week is neither Friday nor Saturday, and that the Oracle username (Student ID) of the account performing the delete includes the Student ID's 3rd and 4th digit equal `"02"` in respect of PSTU ID management of the students.

**Answer:**

```sql
CREATE OR REPLACE TRIGGER trg_bookshelf_before_delete
BEFORE DELETE ON BOOKSHELF
-- Omitting "FOR EACH ROW" makes this a STATEMENT-LEVEL trigger
DECLARE
    v_day  VARCHAR2(15);
    v_user VARCHAR2(30);
BEGIN
    -- Get current day of week (trimmed to remove trailing padding spaces)
    v_day  := TRIM(UPPER(TO_CHAR(SYSDATE, 'DAY')));
    -- Get currently logged-in Oracle username (PSTU Student ID)
    v_user := USER;

    -- Condition 1: Reject deletes on Friday or Saturday (weekend)
    IF v_day IN ('FRIDAY', 'SATURDAY') THEN
        RAISE_APPLICATION_ERROR(
            -20001,
            'Access Denied: Deletions from BOOKSHELF are not allowed on Friday or Saturday.'
        );
    END IF;

    -- Condition 2: Only PSTU CSE students (3rd & 4th digits of ID = '02') may delete
    IF SUBSTR(v_user, 3, 2) <> '02' OR SUBSTR(v_user, 3, 2) IS NULL THEN
        RAISE_APPLICATION_ERROR(
            -20002,
            'Access Denied: Only PSTU CSE students (ID digits 3-4 = 02) can delete from BOOKSHELF.'
        );
    END IF;
END;
/
```

#### Key Points Explained
1. **Statement-Level Trigger:** Because `FOR EACH ROW` is omitted, the trigger fires **once per `DELETE` statement** (regardless of whether 1 or 1,000 rows match).
2. **`TRIM(UPPER(TO_CHAR(SYSDATE, 'DAY')))`:** Oracle pads `TO_CHAR(..., 'DAY')` to 9 characters (`'FRIDAY   '`), so `TRIM()` is essential for accurate matching.
3. **`SUBSTR(USER, 3, 2)`:** Extracts the 3rd and 4th characters of the Oracle username (e.g., for ID `2002015`, characters 3–4 are `'02'`, identifying the CSE Faculty).
4. **`RAISE_APPLICATION_ERROR(-20001, ...)`:** Aborts the entire `DELETE` statement cleanly before any row is removed.

---

### 6[B] Various Types of Attributes with Appropriate Examples `[7 Marks]`

> **Question:** Describe the various types of attributes with an appropriate example.

**Answer:**

1. **Simple (Atomic) Attribute:** Indivisible into smaller meaningful parts. *(Single Oval)*
   - *Example:* `Gender`, `CGPA`, `Age`.
2. **Composite Attribute:** Can be subdivided into smaller independent sub-attributes. *(Oval with branching child ovals)*
   - *Example:* `Full_Name` $\to$ (`First_Name`, `Middle_Name`, `Last_Name`); `Address` $\to$ (`House_No`, `Road`, `City`, `Zip`).
3. **Single-Valued Attribute:** Takes at most one value per entity instance. *(Single Oval)*
   - *Example:* `Student_ID`, `Date_of_Birth`, `NID`.
4. **Multi-Valued Attribute:** Can store multiple values for a single entity instance. *(Double Oval)*
   - *Example:* `Phone_Numbers` (e.g., `{01711-..., 01819-...}`), `Skills`.
5. **Stored Attribute:** Physically saved in database storage. *(Solid Oval)*
   - *Example:* `Date_of_Birth`, `Join_Date`.
6. **Derived Attribute:** Computed dynamically from stored attributes; not physically stored. *(Dashed Oval)*
   - *Example:* `Age` = $`\text{Floor}((\text{CURRENT\_DATE} - \text{DOB}) / 365.25)`$, `Years_of_Service`.
7. **Key Attribute:** Uniquely identifies every entity in an entity set. *(Underlined Oval)*
   - *Example:* `EMP_ID`, `Roll_No`.
8. **Null Attribute:** Holds `NULL` when value is unknown, missing, or inapplicable (e.g., `Spouse_Name` for an unmarried student).
