# Note 01: DBMS Foundations, Architectural Paradigms & Fundamentals [Sobuz Sir & Murad Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Dr. Md. Samsuzzaman: `Introduction to Database.pptx.pdf`, `Lecture_1_Intro.pptx.pdf`  
> - Prof. Golam Md. Muradul Bashir: `DBMS vs File System 2-7-26.pptx`  
> **Exam Coverage:** Final 2020 (Q1[A,B,C,D], Q3), Final 2022 (Q1[A], Q2[C]), Final 2024 (Q1[A], Q3[B]), Midterm 2021 (Q1[a,b,c,d])

---

## 1. Core Theoretical Foundations

### 1.1 Data Explosion & The Need for DBMS [Sobuz Sir]
- **Data Growth Context:** From gigabytes to exabytes and zettabytes (1 ZB = $10^{21}$ bytes). Examples include the Large Hadron Collider generating ~500 Exabytes/day, millions of emails/sec, and video streaming.
- **Big Data Dimensions (The 3Vs):**
  1. **Volume:** Extreme magnitude of stored and streaming data.
  2. **Velocity:** Real-time generation, ingestion, and processing speed.
  3. **Variety:** Heterogeneous formats (structured relational rows, semi-structured JSON/XML, unstructured audio/video).

---

### 1.2 File-Processing Systems vs. Database Management Systems (DBMS) [Murad Sir & Sobuz Sir]

| Feature / Dimension | Traditional File-Processing System | Database Management System (DBMS) |
|---|---|---|
| **Data Storage & Structure** | Data stored in isolated, application-specific flat files (e.g., text, CSV, binary). | Centralized, integrated repository organized according to formal data models (Relational, Object-Relational). |
| **Data Redundancy & Inconsistency** | High redundancy; same data duplicated across departments (e.g., Student address in Exam and Library files). Leads to inconsistent copies when updated in one place only. | Minimal redundancy via normalization; single logical copy ensures system-wide data consistency. |
| **Data Access & Querying** | Inflexible; writing custom procedural programs (C/C++, Java) required for every new query report. | Declarative, high-level non-procedural query language (SQL); users specify *what* to retrieve, not *how*. |
| **Data Isolation & Formats** | Scattered data in diverse file formats; difficult to write programs cross-referencing different files. | Standardized tabular formats; relations easily joined via common keys. |
| **Integrity Enforcement** | Integrity constraints hardcoded into application program source code; difficult to update or enforce consistently. | Declarative integrity constraints (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `NOT NULL`) managed centrally by DBMS catalog. |
| **Atomicity of Operations** | Lacks automatic atomicity; system crash mid-transfer leaves data partially updated (money deducted from Account A but not added to B). | ACID guarantees via Transaction & Recovery Manager (Write-Ahead Logging / Rollback). |
| **Concurrent Multi-User Access** | Uncontrolled concurrent file writes cause data corruption, lost updates, and race conditions. | Concurrency Control Subsystem (Locking protocols, 2PL, Timestamp ordering) guarantees isolation and serializability. |
| **Security & Authorization** | Coarse-grained OS file permissions (read/write on entire file); cannot restrict specific columns/rows. | Fine-grained discretionary/mandatory access control (`GRANT`/`REVOKE`, Views, Row-level security). |

---
## **Difference Between Traditional File Processing System and DBMS**

| Feature               | Traditional File Processing System               | DBMS                                                    |
| --------------------- | ------------------------------------------------ | ------------------------------------------------------- |
| **Data Storage**      | Data is stored in separate files.                | Data is stored in an organized database.                |
| **Data Redundancy**   | Same data may be stored multiple times.          | Reduces duplicate data.                                 |
| **Data Consistency**  | Difficult to keep data updated everywhere.       | Keeps data consistent and updated.                      |
| **Data Access**       | Requires separate programs to find data.         | Uses SQL to easily access data.                         |
| **Data Isolation**    | Data is scattered across different files.        | Data is organized in one database.                      |
| **Data Integrity**    | Rules are managed by application programs.       | DBMS automatically enforces rules.                      |
| **Atomicity**         | A failed operation may leave incomplete changes. | A transaction either completes fully or is rolled back. |
| **Concurrent Access** | Multiple users may cause data conflicts.         | Safely manages multiple users accessing data.           |
| **Security**          | Basic file-level security.                       | Provides user, table, row, and column-level security.   |

### **Easy Example**

Imagine a university managing student information.

- **Traditional File System:** Student information is stored in separate files for the library, examination, and accounts departments. If a student changes their address, every file must be updated separately.
- **DBMS:** Student information is stored in an organized database. Different departments can access the same student information without maintaining separate copies.

### **The Main Differences**

| Traditional File System   | DBMS                      |
| ------------------------- | ------------------------- |
| Separate files            | Organized database        |
| More duplication          | Less duplication          |
| Difficult to update       | Easy to update            |
| Custom programs           | SQL queries               |
| Less security             | Better security           |
| No automatic transactions | ACID transactions         |
| Poor multi-user control   | Better multi-user control |



### 1.3 The ANSI/SPARC Three-Schema Architecture & Data Independence [Sobuz Sir]

```mermaid
flowchart TD
    subgraph ViewLevel["View / External Level"]
        V1["User View 1 (e.g., Student Portal)"]
        V2["User View 2 (e.g., Accounts Office)"]
        V3["User View 3 (e.g., Registrar / Dean)"]
    end

    subgraph LogicalLevel["Logical / Conceptual Level"]
        L["Conceptual Schema<br>(Entities, Data Types, Relationships, Constraints)"]
    end

    subgraph PhysicalLevel["Physical / Internal Level"]
        P["Physical Schema<br>(Record Layouts, File Organization, Slotted Pages, B+ Tree Indexes)"]
    end

    subgraph Storage["Physical Storage"]
        S[("Secondary Storage: Disk / SSD Blocks")]
    end

    V1 & V2 & V3 -->|Logical Data Independence| L
    L -->|Physical Data Independence| P
    P --> S
```

1. **Physical Level (Internal Schema):** Describes low-level physical storage structures, access paths, page formats, and indexing.
2. **Logical Level (Conceptual Schema):** Describes the community database structure—entities, attributes, relationships, domains, and integrity rules—independent of storage mechanics.
3. **View Level (External Schema):** Provides tailored, customized subsets of the database to specific end-user groups, hiding irrelevant or confidential data.
4. **Data Independence:**
   - **Physical Data Independence:** The capacity to modify the internal schema (e.g., switching from heap file to B+ Tree, changing disk blocks) without altering the logical schema or application programs.
   - **Logical Data Independence:** The capacity to modify the conceptual schema (e.g., adding an entity, splitting a table) without altering external view schemas or existing application code.

---

### 1.4 Relational Database Terminology & Properties [Sobuz Sir & Murad Sir]

- **Relation:** A two-dimensional table representing an entity set or relationship.
- **Tuple:** A single row in a relation representing an individual entity instance or record.
- **Attribute:** A named column in a relation representing a specific property or field.
- **Domain:** The set of allowable, atomic scalar values for a given attribute.
- **Degree:** The total number of attributes (columns) in a relation.
- **Cardinality:** The total number of tuples (rows) in a relation.

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2020, Q1[A]] — 5 Responsibilities of a DBMS [Sobuz Sir]
> **Question:** Write the five responsibilities of a database-management system. For each responsibility, explain the problems that would arise if the responsibility were not discharged. **[4 Marks]**

**Answer:**
A Database Management System (DBMS) discharges five fundamental system responsibilities:

1. **Storage Management & Access Optimization:**
   - *Responsibility:* Allocating physical disk storage, managing the buffer pool in RAM, and implementing access paths (indexes, hashing).
   - *Problem if not discharged:* Excessive disk I/O, extreme query latency, full table scans for every operation, and operating system file size exhaustion.
2. **Integrity Enforcement:**
   - *Responsibility:* Enforcing declarative constraints (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `NOT NULL`, domain boundaries) at the database engine level.
   - *Problem if not discharged:* Semantic data corruption (e.g., negative bank balances, orphaned enrollments with non-existent student IDs, duplicated primary keys).
3. **Concurrency Control:**
   - *Responsibility:* Scheduling interleaved operations of concurrent transactions to guarantee serializability without interference.
   - *Problem if not discharged:* Concurrency anomalies such as the *Lost Update Anomaly*, *Dirty Reads*, and unrepeatable reads, corrupting shared data.
4. **Crash Recovery & Durability:**
   - *Responsibility:* Logging all operations (WAL protocol) and restoring the database to a consistent committed state following hardware failures, crashes, or power loss.
   - *Problem if not discharged:* Permanent data loss, incomplete transactions remaining half-written, and irreversible database state corruption.
5. **Security & Authorization Management:**
   - *Responsibility:* Authenticating users and enforcing fine-grained access privileges (`GRANT`/`REVOKE`) over relations, views, and procedural units.
   - *Problem if not discharged:* Unauthorized data breaches, tampering with sensitive organizational records (e.g., grade modifications), and privilege escalation.

---

### [Final Exam 2020, Q1[B] & Midterm 2021, Q1[a]] — The Concurrency Seat Reservation Race Condition [Sobuz Sir]
> **Question:** Assume that three students (or two students) are trying to register for a database course (CCE 223) in which there is only one open seat remaining. What component of a database system prevents all students from being given that last seat? Explain with an example. **[4 Marks]**

> [!Note]
>  This is a classic example of a **race condition** in concurrent programming, which is prevented by the **Concurrency-Control Subsystem**.
 
> [!WARNING] 
> Read from chapter 17 

**Answer:**

```mermaid
sequenceDiagram
    autonumber
    participant S1 as Student 1 Transaction (T1)
    participant CC as Concurrency Control Manager
    participant DB as Database (Course CCE 223)
    participant S2 as Student 2 Transaction (T2)

    S1->>CC: Request Exclusive Lock X(Seats)
    CC->>S1: Lock Granted
    S1->>DB: Read Seats (Seats = 1)
    S2->>CC: Request Exclusive Lock X(Seats)
    CC-->>S2: Lock Denied / T2 Waits
    S1->>DB: Write Seats := 0 (Seat Allocated to Student 1)
    S1->>CC: Commit & Release Lock X(Seats)
    CC->>S2: Lock Granted
    S2->>DB: Read Seats (Seats = 0)
    S2-->>S2: Registration Denied (Course Full)
    S2->>CC: Rollback / Terminate
```

- **Responsible Component:** The **Concurrency-Control Subsystem** (specifically the **Lock Manager** executing Two-Phase Locking / 2PL).
- **Mechanism:**
  - Without concurrency control, a classic **Lost Update / Race Condition** occurs:
    1. Transaction $T_1$ reads `Available_Seats = 1`.
    2. Interleaved Transaction $T_2$ reads `Available_Seats = 1`.
    3. Both transactions evaluate the condition `Available_Seats > 0` as `TRUE`.
    4. $T_1$ writes `Available_Seats := 0` and registers Student 1.
    5. $T_2$ writes `Available_Seats := 0` and registers Student 2.
    - *Result:* Overbooking by 1 seat.
  - **With DBMS Concurrency Control:**
    1. $T_1$ must acquire an **Exclusive Lock ($X$)** on the course record before reading and decrementing.
    2. When $T_2$ attempts to read or update the same record, its lock request is blocked/queued by the Lock Manager until $T_1$ commits.
    3. When $T_1$ commits, `Available_Seats` is 0. $T_2$ awakens, reads `0`, fails the seat check, and registration is rejected cleanly.

---

### [Final Exam 2020, Q1[C]] — Characteristics of the Database Approach vs. Traditional Files [Sobuz Sir]
> **Question:** Discuss the main characteristics of the database approach and how it differs from traditional file systems. **[3 Marks]**

**Answer:**
The database approach differs fundamentally from file systems through four self-describing characteristics:
1. **Self-Describing Nature of a Database System:** A DBMS stores not only the data itself, but also a complete definition of the database structure and constraints in the **Data Dictionary / System Catalog** (Metadata). Traditional file systems rely on external application code to interpret file formats.
2. **Insulation Between Programs and Data (Program-Data Independence):** The file structure is stored in the DBMS catalog rather than embedded in access programs. Modifying storage layouts requires zero alterations to user programs.
3. **Support for Multiple Views of Data:** Different users view distinct customized perspectives (e.g., student GPA view vs. accounts billing view) defined declaratively through views.
4. **Sharing of Data and Multi-User Transaction Processing:** Enforces concurrent multi-user ACID transactional execution, guaranteeing that concurrent interleaved tasks execute correctly.

---

### [Final Exam 2020, Q1[D]] — Declarative Query Language vs. Procedural Language Library [Sobuz Sir]
> **Question:** List at least two reasons why database systems support data manipulation using a declarative query language, instead of just providing a library of procedural language functions to carry out data manipulation. **[3 Marks]**

**Answer:**
1. **Query Optimization & Separation of Concerns (What vs. How):**
   - In a declarative language (like SQL), the programmer specifies *what* data is desired, not the algorithmic procedure of *how* to locate it.
   - The DBMS **Cost-Based Query Optimizer (CBO)** analyzes database catalog statistics, available indexes, block sizes, and data distributions to select the optimal physical execution plan (e.g., choosing Hash Join vs. Index Nested Loop Join). A human programmer writing procedural calls cannot adapt dynamically to data volume shifts.
2. **Physical Data Independence & Ease of Maintenance:**
   - If the underlying physical data structures change (e.g., creating a new B+ Tree index, reordering file blocks, or partitioning tables), declarative queries require **zero code changes**—the optimizer automatically utilizes the new structures. In contrast, procedural code hardcodes file-traversal pointers and breaks upon schema changes.

---

### [Final Exam 2022, Q1[A]] — RDBMS Terminology and Properties [Murad Sir]
> **Question:** Explain the various terminology with properties of the below RDBMS: **[4 Marks]**
>
> | EMP_ID | ENAME | POST | Salary |
> |---|---|---|---|
> | e1 | Rahul | Clerk | 20000 |
> | e2 | Kapil | Manager | 80000 |
> | e3 | Mukesh | Clerk | 20000 |

**Answer:**

```
                  Attributes (Degree = 4)
           ┌──────────┬──────────┬──────────┬──────────┐
           │  EMP_ID  │  ENAME   │   POST   │  Salary  │
           ├──────────┼──────────┼──────────┼──────────┤
Tuple 1 ──>│    e1    │  Rahul   │  Clerk   │  20000   │
Tuple 2 ──>│    e2    │  Kapil   │ Manager  │  80000   │  Cardinality = 3
Tuple 3 ──>│    e3    │  Mukesh  │  Clerk   │  20000   │
           └──────────┴──────────┴──────────┴──────────┘
```

1. **Relation:** The entire tabular grid (`Employee`).
2. **Attributes (Columns):** The properties describing the entity: `EMP_ID`, `ENAME`, `POST`, `Salary`.
3. **Tuples (Rows):** The individual records: $\langle \text{e1, Rahul, Clerk, 20000} \rangle$, $\langle \text{e2, Kapil, Manager, 80000} \rangle$, $\langle \text{e3, Mukesh, Clerk, 20000} \rangle$.
4. **Degree:** The total number of columns: $\text{Degree} = 4$.
5. **Cardinality:** The total number of rows: $\text{Cardinality} = 3$.
6. **Domain:** The allowable set of values for each attribute (e.g., $`\text{Domain}(\text{Salary}) = \{ x \in \mathbb{Z} \mid x \ge 0 \}`$).
7. **Properties of Relations Illustrated:**
   - *Atomic Values:* Every cell contains exactly one indivisible scalar value.
   - *Tuple Uniqueness:* Every row is uniquely distinguishable (by `EMP_ID`).
   - *Order Independence:* Tuples and attributes can be rearranged without altering relation semantics.

---

### [Final Exam 2024, Q1[A][a]] — Reasons for Null Values [Sobuz Sir]
> **Question:** List two reasons why null values might be introduced into a database. **[2 Marks]**

**Answer:**
A `NULL` in SQL represents missing, unknown, or inapplicable information. Two primary reasons:
1. **Value Exists but is Unknown or Missing at Data Entry Time:**
   - *Example:* A newly registered student's `email_address` or `phone_number` is unknown when their profile is first created.
2. **Attribute is Inapplicable for that Specific Tuple:**
   - *Example:* The attribute `spouse_name` is fundamentally inapplicable for an unmarried individual; `apartment_number` is inapplicable for an employee living in a standalone single-family house.
*(Bonus reason: Introduced by Outer Joins when padding unmatched tuples with nulls).*

---

### [Final Exam 2024, Q1[A][b]] — Relative Merits of Imperative, Functional, and Declarative Languages [Sobuz Sir]
> **Question:** Discuss the relative merits of imperative, functional, and declarative languages in the context of database programming. **[3 Marks]**

**Answer:**
1. **Declarative Languages (e.g., SQL):**
   - *Merits:* Programmers state *what* result is required, completely abstracted from execution algorithms. Maximizes productivity, allows DBMS cost-based query optimizers to select the best execution path, and guarantees physical data independence.
   - *Limitations:* Cannot easily express complex iterative control flow or procedural step-by-step business algorithms.
2. **Imperative / Procedural Languages (e.g., C/C++, Java, PL/SQL):**
   - *Merits:* Provides fine-grained control over computational execution flow (`loops`, `if-else`, pointers, cursors). Essential for complex application logic, batch ETL pipelines, and user interfaces.
   - *Limitations:* Programmer must write explicit iteration algorithms; code is tightly coupled with data structures and cannot be automatically optimized by a query engine.
3. **Functional Languages (e.g., Haskell, Scala, Lisp / MapReduce):**
   - *Merits:* Treats computation as mathematical evaluation of pure functions without mutable state or side-effects. Highly suited for parallel, distributed big data processing frameworks (e.g., Apache Spark).
   - *Limitations:* Steeper learning curve; high memory overhead due to immutable data structures.

---

### [Final Exam 2024, Q3[B][i]] — Role of DBMS in Handling Data Integrity and Security [Sobuz Sir]
> **Question:** What is the role of the DBMS in handling data integrity and security? **[2 Marks]**

**Answer:**
- **Data Integrity:** The DBMS acts as a central gatekeeper ensuring that all data persisted adheres strictly to business semantics:
  - *Entity Integrity:* Rejects null or duplicate primary keys (`PRIMARY KEY`).
  - *Referential Integrity:* Prevents orphaned foreign key references (`REFERENCES`).
  - *Domain Integrity:* Enforces data type validity and range boundaries (`CHECK`).
- **Data Security:** The DBMS manages authentication and authorization:
  - Validates user credentials and encrypts passwords.
  - Restricts unauthorized access through Discretionary Access Control (`GRANT`/`REVOKE`) and Virtual Views.
  - Enforces role-based profiles (locking accounts after repeated failed logins, expiring inactive passwords).

---

### [Final Exam 2024, Q3[B][ii]] — Difference Between DELETE, TRUNCATE, and DROP [Murad Sir & Sobuz Sir]
> **Question:** What is the difference between DELETE, TRUNCATE, and DROP in MySQL? **[2 Marks]**

**Answer:**

| Parameter / Feature | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| **SQL Category** | **DML** (Data Manipulation) | **DDL** (Data Definition) | **DDL** (Data Definition) |
| **Operation Scope** | Removes specific rows matching `WHERE` clause (or all rows if omitted). | Removes **all** rows in the table; resets table storage. | Deletes the **entire table structure** and all its data permanently. |
| **Performance** | Slow; deletes row-by-row and records each deleted row in undo log. | Very Fast; deallocates entire disk data pages directly. | Very Fast; drops metadata and table definition from catalog. |
| **Rollback Capability** | **Can be rolled back** within active transaction (`ROLLBACK`). | **Cannot be rolled back** in MySQL (implicit commit). | **Cannot be rolled back** (implicit commit). |
| **Triggers** | Fires row-level `ON DELETE` triggers. | Does **NOT** fire delete triggers. | Does **NOT** fire delete triggers. |
| **Table Structure** | Preserved (structure remains intact). | Preserved (structure remains, empty table). | Destroyed (table no longer exists in catalog). |

---

### [Final Exam 2020, Q3 & Final Exam 2022, Q2[C]] — SQL vs. MySQL vs. SQL Server & CHAR vs. VARCHAR [Sobuz Sir & Murad Sir]
> **Question:** Differentiate between SQL, MySQL, and SQL Server. What is the difference between CHAR and VARCHAR? **[4 Marks]**

**Answer:**
1. **Differentiating SQL, MySQL, and SQL Server:**
   - **SQL (Structured Query Language):** The international standard ANSI/ISO declarative language used to communicate with relational databases. It is a language specification, not a software product.
   - **MySQL:** An open-source Relational Database Management System (RDBMS) developed by Oracle, widely used in web applications (LAMP/LNMP stack).
   - **Microsoft SQL Server:** A commercial, enterprise-grade closed-source RDBMS developed by Microsoft, tightly integrated with the Windows and .NET ecosystem using T-SQL.

2. **Differentiating CHAR and VARCHAR:**
   - **`CHAR(n)` (Fixed-Length Character String):** Allocates exactly $n$ bytes on disk regardless of the actual string length stored. If shorter text is entered, the remaining space is padded with blank spaces. Used for fixed-length attributes (e.g., `Country_Code CHAR(2)`, `Gender CHAR(1)`).
   - **`VARCHAR(n)` / `VARCHAR2(n)` (Variable-Length Character String):** Allocates only the actual number of bytes of the entered text plus 1–2 prefix bytes tracking length. Saves significant storage space when string lengths fluctuate widely (e.g., `Name VARCHAR(100)`).
