# CCE 223 / CCE 224: Database Systems — Master Examination Notes Directory

Welcome to the exam-ready study notes repository for **CCE 223: Database Systems** and **CCE 224: Database Systems Sessional** at **Patuakhali Science and Technology University (PSTU)**.

All notes synthesize lecture slides, code scripts, textbook chapters, and past final examination questions from **Prof. Dr. Md. Samsuzzaman ("Sobuz sir")** and **Prof. Golam Md. Muradul Bashir ("Murad Sir")**.

---

## 1. Master Directory Navigation

| # | Note File | Instructor | Core Pedagogical Topics | Past Exam Solutions Included |
|---|---|---|---|---|
| **01** | [01_DBMS_Foundations_and_Architecture.md](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md) | `[Sobuz Sir & Murad Sir]` | 3-Schema Architecture, File System vs DBMS, Language Merits, Terminology (Tuples, Attributes, Cardinality), DELETE vs TRUNCATE vs DROP | Final 2020 Q1[A,B,C,D], Final 2022 Q1[A], Q2[C], Final 2024 Q1[A], Q3[B], Midterm 2021 |
| **02** | [02_ER_Modeling_Attributes_and_Relationships.md](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md) | `[Murad Sir & Sobuz Sir]` | ER Diagrams, Attribute Classification (Simple/Composite, Stored/Derived, Multi-valued), Cardinality & Attribute Placement Rule, Weak Entity Sets (Loan-Payment) | Final 2020 Q4[A], Q6[A][i], Final 2022 Q1[C], Q6[B], Final 2024 Q1[C], Q4[A], Q5[B] |
| **03** | [03_Relational_Model_and_Relational_Algebra.md](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md) | `[Sobuz Sir & Murad Sir]` | Relational Algebra ($\sigma, \Pi, \bowtie, -$), Complete Database Keys Taxonomy (Super, Candidate, Primary, Foreign, Composite) | Final 2020 Q2[A,D], Q5[A], Final 2022 Q1[B], Q4[B], Final 2024 Q1[B], Q4[B] |
| **04** | [04_SQL_Queries_Joins_and_Integrity.md](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md) | `[Sobuz Sir & Murad Sir]` | Multi-table Joins (INNER, LEFT, RIGHT, FULL), Referential Integrity Violations (Insert/Delete Violations, ON DELETE CASCADE), Advanced Queries | Final 2020 Q3, Final 2022 Q1[D], Q2[A,B], Final 2024 Q1[D], Q2[A,B,C] |
| **05** | [05_Case_Study_Grant_and_Scholarship_SQL.md](file:///home/noir/Desktop/4th/Database/Note/05_Case_Study_Grant_and_Scholarship_SQL.md) | `[Murad Sir & Sobuz Sir]` | The Signature PSTU 7-Mark Real-World Problem: DDL (`CREATE TABLE`), Sample Data (`INSERT INTO`), Multi-conditional Query & Output | Final 2020 Q6[B], Final 2022 Q4[A], Final 2024 Q6[A] (BCSA Grant) |
| **06** | [06_Relational_Database_Design_and_Normalization.md](file:///home/noir/Desktop/4th/Database/Note/06_Relational_Database_Design_and_Normalization.md) | `[Murad Sir]` | Design Anomalies, Armstrong's Axioms, Attribute Closure ($X^+$), Lossless Decomposition, Complete Normalization Guide (UNF to 5NF, BCNF) | Final 2020 Q4[B], Final 2022 Q5[B], Final 2024 Q5[A] |
| **07** | [07_Transactions_Concurrency_and_Serializability.md](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md) | `[Sobuz Sir]` | ACID Properties, Transaction State Machine, Lost Update Anomaly (Read Committed vs Repeatable Read), Precedence Graphs & Serializability | Final 2020 Q1[B], Q2[B,C], Final 2022 Q3[B,C,D], Final 2024 Q3[C,D] |
| **08** | [08_Database_Triggers_and_Event_Driven_Integrity.md](file:///home/noir/Desktop/4th/Database/Note/08_Database_Triggers_and_Event_Driven_Integrity.md) | `[Murad Sir & Sobuz Sir]` | Triggers vs Procedures, System Privileges, Row vs Statement level, `:NEW` & `:OLD` availability, Audit Logging, Value Coercion | Final 2020 Q5[B], Final 2022 Q6[A], Final 2024 Q3[A], Sessional 2024 Q3 |
| **09** | [09_Oracle_Database_Administration_and_Security.md](file:///home/noir/Desktop/4th/Database/Note/09_Oracle_Database_Administration_and_Security.md) | `[Murad Sir & Sobuz Sir]` | Password Hashing & Salts, Oracle Profiles, Account Locking after 5 failed logins, Expired vs Locked, Password Reuse Exclusivity, Data Dictionary | Final 2020 Q6[A][ii], Final 2022 Q3[A], Q5[A], Final 2024 Q6[B], Sessional 2024 Q4 |
| **10** | [10_Advanced_SQL_Analytical_Functions_and_PLSQL.md](file:///home/noir/Desktop/4th/Database/Note/10_Advanced_SQL_Analytical_Functions_and_PLSQL.md) | `[Murad Sir]` | Window Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`), Self-Joins, PL/SQL Blocks, Loops, Implicit Cursors (`SQL%FOUND`), Explicit Cursors | Sessional Finals (2021, 2024), Advanced Practice |
| **11** | [11_Storage_Management_Indexing_and_Advanced_DBs.md](file:///home/noir/Desktop/4th/Database/Note/11_Storage_Management_Indexing_and_Advanced_DBs.md) | `[Murad Sir & Sobuz Sir]` | Slotted-Page Layout, B+ Trees vs B-Trees, Dense vs Sparse Index, Bitmap Indices, Distributed DBs, Parallel Architectures, SQL Injection Defense | Advanced Theory, Physical Storage Internals |
| **12** | [12_NoSQL_Databases_and_Architectures.md](./12_NoSQL_Databases_and_Architectures.md) | `[Sobuz Sir]` | NoSQL History & Business Drivers, 4+2 NoSQL Data Models, CAP Theorem (CP/AP/CA), RDBMS vs NoSQL, Search Engines & Inverted Indexes, Hybrid Multi-Model DBs, Quorum/Vector Clocks/CRDTs, ACID vs BASE, Polyglot Persistence | Unit 1 NoSQL Lecture & Discussion Q&A |

---

## 2. Invariant Final Examination Question Blueprint

The 6 questions on the CCE 223 Final Exam follow an almost identical structure every year. Here is the guaranteed layout:

```mermaid
flowchart TD
    Q1["Question 1 (14m) [Sobuz Sir & Murad Sir]<br>Relational Algebra Queries (5m)<br>+ Foundations / Language Merits / Joins (9m)"]
    Q2["Question 2 (14m) [Sobuz Sir & Murad Sir]<br>Complex Multi-Table SQL (7m)<br>+ Foreign Key Constraints & Violations (4m)<br>+ SQL Data Types (3m)"]
    Q3["Question 3 (14m) [Sobuz Sir]<br>ACID Properties & Bank Fund Transfer (4m)<br>+ Precedence Graph Conflict Serializability (3m)<br>+ Transaction States or Lost Update (7m)"]
    Q4["Question 4 (14m) [Sobuz Sir & Murad Sir]<br>Database Keys: Primary, Candidate, Foreign, Composite (7m)<br>+ Attribute Classification with Diagrams (7m)"]
    Q5["Question 5 (14m) [Murad Sir]<br>Relational Normalization: UNF -> 1NF -> 2NF -> 3NF -> BCNF (7m)<br>+ Strong vs Weak Entity Sets (Loan-Payment) (7m)"]
    Q6["Question 6 (14m) [Murad Sir & Sobuz Sir]<br>Case-Study Table & Scholarship/Grant Query (7m)<br>+ Oracle Security / Profiles / Triggers (7m)"]

    style Q1 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style Q2 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style Q3 fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style Q4 fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style Q5 fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style Q6 fill:#fce4ec,stroke:#c2185b,stroke-width:2px
```

---

## 3. Master Past Exam Solutions Index

### Final Examination 2024 (Session 2022–2023)
- **Q1[A]:** Reasons for null values & Merits of declarative vs imperative languages $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2024-q1aa--reasons-for-null-values)
- **Q1[B]:** 5 Relational Algebra queries on University Schema $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2024-q1b--relational-algebra-queries-university-schema)
- **Q1[C]:** ER Diagram for Hospital Management System $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2024-q1c--er-diagram-hospital-management-system)
- **Q1[D]:** Differences between INNER, LEFT, RIGHT, and FULL Joins $\to$ [Note 04, Sec. 1.2](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#12-comprehensive-analysis-of-joins-with-concrete-example)
- **Q2[A]:** 7 SQL queries on Employee-Works-Company schema $\to$ [Note 04, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#final-exam-2024-q2a--7-complex-sql-queries-employee-works-company-manages-schema)
- **Q2[B]:** Foreign Key Insert/Delete Violations & `ON DELETE CASCADE` $\to$ [Note 04, Sec. 1.3](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#13-referential-integrity--foreign-key-violations)
- **Q2[C]:** MySQL numeric types & `%`, `_` in LIKE $\to$ [Note 04, Sec. 1.1](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#11-sql-data-types--pattern-matching)
- **Q3[A]:** MySQL Triggers & implementation $\to$ [Note 08, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/08_Database_Triggers_and_Event_Driven_Integrity.md#final-exam-2024-q3a--trigger-implementation-in-mysql)
- **Q3[B]:** Role of DBMS in integrity/security & DELETE vs TRUNCATE vs DROP $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2024-q3bi--role-of-dbms-in-handling-data-integrity-and-security)
- **Q3[C]:** ACID concept with bank transfer scenario $\to$ [Note 07, Sec. 1.2](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#12-acid-properties-deep-mathematical-analysis)
- **Q3[D]:** Schedule serializability & Precedence Graph analysis $\to$ [Note 07, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#final-exam-2024-q3d--conflict-serializability-testing-of-concurrent-schedules)
- **Q4[A]:** Attribute Types with real examples $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2020-q4a-2022-q6b-2024-q4a--attribute-types-with-real-examples)
- **Q4[B]:** Primary, Candidate, Foreign, Composite Keys $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2024-q4b-2022-q4b-2020-q5a--database-keys-defined-with-examples)
- **Q5[A]:** Normalization definitions & forms with examples $\to$ [Note 06, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/06_Relational_Database_Design_and_Normalization.md#2-complete-step-by-step-normalization-guide-unf-to-5nf)
- **Q5[B]:** Entities, Strong vs Weak (Loan-Payment), Entity identification $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2024-q5b--entity-concepts-strong-vs-weak-entities--entity-identification)
- **Q6[A]:** BCSA Cybersecurity Training Grant (Table, Data, SQL Query) $\to$ [Note 05, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/05_Case_Study_Grant_and_Scholarship_SQL.md#final-exam-2024-q6a--bcsa-cybersecurity-training-grant)
- **Q6[B]:** Oracle data types, display user profile & view account expiration $\to$ [Note 09, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/09_Oracle_Database_Administration_and_Security.md#final-exam-2024-q6b--oracle-data-types-user-profiles--expiration-views)

### Final Examination 2022 (Session 2020–2021)
- **Q1[A]:** RDBMS terminology (Rahul/Kapil table, Degree, Cardinality) $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2022-q1a--rdbms-terminology-and-properties)
- **Q1[B]:** 5 Relational Algebra queries on University Schema $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2022-q1b--relational-algebra-queries-university-schema)
- **Q1[C]:** ER Diagram for 18 Batch Management System $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2022-q1c--er-diagram-18th-batch-management-system)
- **Q1[D]:** Foreign key violations (instructor.dept_name) $\to$ [Note 04, Sec. 1.3](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#13-referential-integrity--foreign-key-violations)
- **Q2[A]:** GPA calculation queries with `grade_points` table $\to$ [Note 04, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#final-exam-2022-q2a--university-gpa-calculations-with-grade-points-table)
- **Q2[B]:** Case-insensitive `LOWER()`, empty relation analysis, retaken courses $\to$ [Note 04, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#final-exam-2022-q2b--advanced-sql-predicate--case-insensitive-queries)
- **Q2[C]:** SQL vs MySQL vs SQL Server $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2020-q3--final-exam-2022-q2c--sql-vs-mysql-vs-sql-server--char-vs-varchar)
- **Q3[A]:** Secure password storage scheme $\to$ [Note 09, Sec. 1.1](file:///home/noir/Desktop/4th/Database/Note/09_Oracle_Database_Administration_and_Security.md#11-secure-password-storage-architecture)
- **Q3[B]:** Transaction states & transition sequences $\to$ [Note 07, Sec. 1.3](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#13-transaction-state-machine--transitions)
- **Q3[C]:** ACID properties with $T_1$ and $T_2$ examples $\to$ [Note 07, Sec. 1.2](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#12-acid-properties-deep-mathematical-analysis)
- **Q3[D]:** Precedence graph serializability testing $\to$ [Note 07, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#final-exam-2022-q3d--conflict-serializability-of-2-transaction-schedule)
- **Q4[A]:** UGC Scholarship for PSTU CSE (Table, Data, Query) $\to$ [Note 05, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/05_Case_Study_Grant_and_Scholarship_SQL.md#final-exam-2022-q4a--ugc-scholarship-for-pstu-cse-faculty)
- **Q4[B]:** Clarify types of database keys $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2024-q4b-2022-q4b-2020-q5a--database-keys-defined-with-examples)
- **Q5[A]:** Expired vs Locked accounts & Password reuse exclusivity $\to$ [Note 09, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/09_Oracle_Database_Administration_and_Security.md#final-exam-2022-q5aa--expired-account-vs-locked-account)
- **Q5[B]:** Normalization definitions & forms with examples $\to$ [Note 06, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/06_Relational_Database_Design_and_Normalization.md#2-complete-step-by-step-normalization-guide-unf-to-5nf)
- **Q6[A]:** Statement-level `BEFORE DELETE` trigger on `BOOKSHELF` $\to$ [Note 08, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/08_Database_Triggers_and_Event_Driven_Integrity.md#final-exam-2022-q6a--statement-level-before-delete-trigger-with-day--id-verification)
- **Q6[B]:** Attribute classification with examples $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2020-q4a-2022-q6b-2024-q4a--attribute-types-with-real-examples)

### Final Examination 2020 (Session 2018–2019)
- **Q1[A]:** 5 responsibilities of DBMS $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2020-q1a--5-responsibilities-of-a-dbms)
- **Q1[B]:** Registration race condition (last open seat) $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2020-q1b--midterm-2021-q1a--the-concurrency-seat-reservation-race-condition)
- **Q1[C]:** Database approach vs traditional file systems $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2020-q1c--characteristics-of-the-database-approach-vs-traditional-files)
- **Q1[D]:** Declarative query language vs procedural library $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2020-q1d--declarative-query-language-vs-procedural-language-library)
- **Q2[A]:** 4 Relational Algebra queries on Employee-Company schema $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2020-q2a--relational-algebra-queries-employee-company-schema)
- **Q2[B]:** Lost update anomaly in Read Committed vs Repeatable Read $\to$ [Note 07, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#final-exam-2020-q2b--the-lost-update-anomaly-in-read-committed-vs-repeatable-read)
- **Q2[C]:** Snapshot isolation in airline systems $\to$ [Note 07, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/07_Transactions_Concurrency_and_Serializability.md#final-exam-2020-q2c--snapshot-isolation-in-airline-booking-systems)
- **Q2[D]:** Primary key, candidate key, foreign key with example $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2024-q4b-2022-q4b-2020-q5a--database-keys-defined-with-examples)
- **Q3:** CHAR vs VARCHAR, constraints, University SQL queries $\to$ [Note 01, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/01_DBMS_Foundations_and_Architecture.md#final-exam-2020-q3--final-exam-2022-q2c--sql-vs-mysql-vs-sql-server--char-vs-varchar), [Note 04, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/04_SQL_Queries_Joins_and_Integrity.md#final-exam-2020-q3--university-sql-queries)
- **Q4[A]:** Attribute types with neat sketching $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2020-q4a-2022-q6b-2024-q4a--attribute-types-with-real-examples)
- **Q4[B]:** Normalization significance & forms with examples $\to$ [Note 06, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/06_Relational_Database_Design_and_Normalization.md#2-complete-step-by-step-normalization-guide-unf-to-5nf)
- **Q5[A]:** Types of keys with examples $\to$ [Note 03, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/03_Relational_Model_and_Relational_Algebra.md#final-exam-2024-q4b-2022-q4b-2020-q5a--database-keys-defined-with-examples)
- **Q5[B]:** Why and when Triggers are used & required system privileges $\to$ [Note 08, Sec. 1.2](file:///home/noir/Desktop/4th/Database/Note/08_Database_Triggers_and_Event_Driven_Integrity.md#12-system-privileges-required-to-create-triggers)
- **Q6[A][i]:** Relationships, relationship sets, total/partial participation $\to$ [Note 02, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/02_ER_Modeling_Attributes_and_Relationships.md#final-exam-2020-q6ai--relationships--participation-constraints)
- **Q6[A][ii]:** Lock JANE account after 5 failed login attempts in Oracle $\to$ [Note 09, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/09_Oracle_Database_Administration_and_Security.md#final-exam-2020-q6aii--lock-account-after-5-failed-connection-attempts-in-oracle)
- **Q6[B]:** University Female Scholarship (Table, Data, Query) $\to$ [Note 05, Sec. 2](file:///home/noir/Desktop/4th/Database/Note/05_Case_Study_Grant_and_Scholarship_SQL.md#final-exam-2020-q6b--university-female-scholarship)

---

## 4. Quick-Revision Formulas & Core Theorems

1. **Serializability Theorem:**

```math
\text{Schedule } S \text{ is Conflict Serializable} \iff \text{Precedence Graph } G(V, E) \text{ contains NO directed cycles.}
```

2. **Lossless-Join Decomposition Condition:**

```math
\text{Decomposition of } R \text{ into } (R_1, R_2) \text{ is Lossless-Join} \iff (R_1 \cap R_2) \to R_1 \in F^+ \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \in F^+
```

3. **Primary Key of a Weak Entity Set:**

```math
\text{Primary Key of Weak Entity} = [\text{Primary Key of Owner Entity}] \cup [\text{Discriminator / Partial Key}]
```

4. **Armstrong's Axioms:**
   - **Reflexivity:** $\beta \subseteq \alpha \implies \alpha \to \beta$
   - **Augmentation:** $\alpha \to \beta \implies \gamma\alpha \to \gamma\beta$
   - **Transitivity:** $\alpha \to \beta \land \beta \to \gamma \implies \alpha \to \gamma$

5. **BCNF Strict Condition:**

```math
\forall (X \to Y) \in F \text{ with } Y \not\subseteq X \implies X \text{ must be a Superkey of } R.
```
