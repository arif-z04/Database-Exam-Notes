# Database Systems — Comprehensive Exam & Study Archive

[![Course](https://img.shields.io/badge/Course-CCE%20223%20%7C%20CCE%20224-blue.svg)](#)
[![Faculty](https://img.shields.io/badge/Faculty-CSE%20%7C%20CCE-darkgreen.svg)](#)
[![University](https://img.shields.io/badge/PSTU-Patuakhali%20Science%20%26%20Technology%20University-red.svg)](#)
[![Exam Ready](https://img.shields.io/badge/Exam%20Prep-100%25%20Verified%20Solutions-success.svg)](#)

Welcome to the **Master Database Systems Archive** for **CCE 223: Database Systems (Theory)** and **CCE 224: Database Systems Sessional (Lab)** at **Patuakhali Science and Technology University (PSTU)**.

This repository provides an all-in-one academic and examination preparation resource, integrating core theoretical lectures, mathematical foundations, practical SQL/PL-SQL implementations, verbatim past exam papers, and complete paper-by-paper final exam solutions (2020–2024).

---

## 📂 Repository Structure

```text
Database-Exam-Notes/
├── README.md                                       # Main repository documentation & guide
├── Note/                                           # 11 Modular lecture & exam-preparation notes
│   ├── README_Exam_Master_Index.md                 # Question-to-note solution cross-index
│   ├── 01_DBMS_Foundations_and_Architecture.md     # 3-Schema, DBMS vs File System, DDL/DML/TCL
│   ├── 02_ER_Modeling_Attributes_and_Relationships.md # ER diagrams, Attribute taxonomy, Weak entities
│   ├── 03_Relational_Model_and_Relational_Algebra.md # Formal Relational Algebra, Database Keys
│   ├── 04_SQL_Queries_Joins_and_Integrity.md       # Joins, Foreign keys, Referential integrity
│   ├── 05_Case_Study_Grant_and_Scholarship_SQL.md  # 7-Mark Signature Case Study (DDL + Queries)
│   ├── 06_Relational_Database_Design_and_Normalization.md # Functional dependencies, UNF to 5NF, BCNF
│   ├── 07_Transactions_Concurrency_and_Serializability.md # ACID, Concurrency anomalies, Precedence graphs
│   ├── 08_Database_Triggers_and_Event_Driven_Integrity.md # Triggers, :NEW/:OLD, Auditing, Privileges
│   ├── 09_Oracle_Database_Administration_and_Security.md # Security, Oracle Profiles, Account locking
│   ├── 10_Advanced_SQL_Analytical_Functions_and_PLSQL.md # Window functions, Cursors, PL/SQL blocks
│   └── 11_Storage_Management_Indexing_and_Advanced_DBs.md # B+ Trees, Storage layouts, Distributed DBs
├── Question/                                       # Verbatim university examination papers
│   ├── README_Question_Index.txt                   # Question papers catalog & mapping
│   ├── CCE223_Final_Exam_19-20.txt                 # Theory Final 2020 (Session 2018-2019)
│   ├── CCE223_Final_Exam_20-21.txt                 # Theory Final 2022 (Session 2020-2021)
│   ├── CCE223_Final_Exam_21-22.txt                 # Theory Final 2023 (Session 2021-2022)
│   ├── CCE223_Final_Exam_22-23.txt                 # Theory Final 2024 (Session 2022-2023)
│   ├── CCE224_Sessional_Final_Exam_2021_and_Midterm.txt # Lab Final 2021 & Midterm Exams
│   └── CCE224_Sessional_Final_Exam_2024.txt        # Lab Final 2024 (Viva, SQL, Triggers, Profiles)
└── Question-Solve/                                 # Complete paper-by-paper CCE 223 final solutions
    ├── README.md                                   # Exam solutions index & overview
    ├── CCE223_Final_Exam_2020_Solution.md          # Complete Solution: Final 2020 (Session 2018-2019)
    ├── CCE223_Final_Exam_2022_Solution.md          # Complete Solution: Final 2022 (Session 2020-2021)
    ├── CCE223_Final_Exam_2023_Solution.md          # Complete Solution: Final 2023 (Session 2021-2022)
    └── CCE223_Final_Exam_2024_Solution.md          # Complete Solution: Final 2024 (Session 2022-2023)
```

---

## 📚 Study Notes Curriculum

Each note is self-contained with pedagogical foundations, mathematical derivations, step-by-step examples, and exact past exam question solutions.

| # | Topic / Note | Core Subjects & Pedagogical Concepts | Past Exam Coverage |
|:---:|:---|:---|:---|
| **01** | [DBMS Foundations & Architecture](Note/01_DBMS_Foundations_and_Architecture.md) | 3-Schema Architecture, DBMS vs File Systems, Procedural vs Declarative Languages, Degree & Cardinality, `DELETE` vs `TRUNCATE` vs `DROP` | Final 2020 Q1, Final 2022 Q1[A], Q2[C], Final 2023 Q1[A,B,C], Final 2024 Q1[A], Q3[B] |
| **02** | [ER Modeling & Relationships](Note/02_ER_Modeling_Attributes_and_Relationships.md) | Entity-Relationship Diagrams, Attribute Classification (Simple/Composite, Stored/Derived, Multivalued), Relationship Cardinality & Attribute Placement Rule, Weak Entity Sets (Loan-Payment) | Final 2020 Q4[A], Q6[A][i], Final 2022 Q1[C], Q6[B], Final 2023 Q2[D], Q5[B], Q6[A][a], Q6[B], Final 2024 Q1[C], Q4[A], Q5[B] |
| **03** | [Relational Model & Relational Algebra](Note/03_Relational_Model_and_Relational_Algebra.md) | Formal Relational Algebra ($\sigma, \Pi, \cup, -, \times, \bowtie$), Complete Keys Taxonomy (Super, Candidate, Primary, Foreign, Composite, Secondary) | Final 2020 Q2[A,D], Q5[A], Final 2022 Q1[B], Q4[B], Final 2023 Q2[A], Final 2024 Q1[B], Q4[B] |
| **04** | [SQL Queries, Joins & Integrity](Note/04_SQL_Queries_Joins_and_Integrity.md) | Multi-table Joins (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`), Referential Integrity Violations (Insert/Delete Violations, `ON DELETE CASCADE`), Complex Nested Queries | Final 2020 Q3, Final 2022 Q1[D], Q2[A,B], Final 2023 Q1[D], Q2[B], Q3[A,B], Final 2024 Q1[D], Q2[A,B,C] |
| **05** | [Case Study: Grant & Scholarship SQL](Note/05_Case_Study_Grant_and_Scholarship_SQL.md) | **The Signature PSTU 7-Mark Real-World Problem**: Schema design, table DDL (`CREATE TABLE`), sample data (`INSERT INTO`), and multi-conditional filtering queries | Final 2020 Q6[B], Final 2022 Q4[A], Final 2023 Q5[A] (UGC Scholarship), Final 2024 Q6[A] (BCSA Grant) |
| **06** | [Relational Design & Normalization](Note/06_Relational_Database_Design_and_Normalization.md) | Design Anomalies, Armstrong's Axioms, Attribute Closure ($X^+$), Lossless-Join Decomposition, Step-by-Step Normalization (UNF $\to$ 1NF $\to$ 2NF $\to$ 3NF $\to$ BCNF $\to$ 4NF $\to$ 5NF) | Final 2020 Q4[B], Final 2022 Q5[B], Final 2023 Q4[B], Final 2024 Q5[A] |
| **07** | [Transactions & Concurrency Control](Note/07_Transactions_Concurrency_and_Serializability.md) | ACID Properties, Transaction State Transitions, Concurrency Anomalies (Dirty Read, Non-repeatable Read, Lost Update), Snapshot Isolation, Precedence Graphs & Conflict Serializability | Final 2020 Q1[B], Q2[B,C], Final 2022 Q3[B,C,D], Final 2023 Q2[C], Q3[D], Final 2024 Q3[C,D] |
| **08** | [Database Triggers & Event-Driven Integrity](Note/08_Database_Triggers_and_Event_Driven_Integrity.md) | Triggers vs Stored Procedures, System Privileges, Row-level vs Statement-level, `:NEW` & `:OLD` correlation variables, Audit Logging, Value Coercion | Final 2020 Q5[B], Final 2022 Q6[A], Final 2023 Q3[C], Final 2024 Q3[A], Sessional 2024 Q3 |
| **09** | [Oracle DBA, Security & Profiles](Note/09_Oracle_Database_Administration_and_Security.md) | Password Hashing & Salts, Oracle User Profiles, Account Locking after failed logins (`FAILED_LOGIN_ATTEMPTS`), Expired vs Locked Accounts, Password History / Reuse, Data Dictionary Views | Final 2020 Q6[A][ii], Final 2022 Q3[A], Q5[A], Final 2023 Q4[A], Q6[A][b], Final 2024 Q6[B], Sessional 2024 Q4 |
| **10** | [Advanced SQL Analytics & PL/SQL](Note/10_Advanced_SQL_Analytical_Functions_and_PLSQL.md) | Analytical Window Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`), PL/SQL Control Structures, Implicit Cursors (`SQL%FOUND`), Explicit Cursors & Record Loops | Sessional Finals (2021, 2024), Advanced Lab Work |
| **11** | [Storage, Indexing & Advanced Databases](Note/11_Storage_Management_Indexing_and_Advanced_DBs.md) | Slotted-Page Layout, Dense vs Sparse Indexing, B+ Trees vs B-Trees, Bitmap Indices, Distributed & Parallel Database Architectures, SQL Injection Defense | Advanced Database Internals & Physical Tuning |

---

## 🎯 CCE 223 Final Exam Pattern Blueprint

The CCE 223 Final Examination consists of **6 questions** carrying **14 marks each** (total **70 marks**, answer any **5**). Historical analysis of 2020, 2022, 2023, and 2024 shows a remarkably consistent, invariant structure:

```mermaid
flowchart TD
    Q1["Question 1 (14m)<br>• Relational Algebra Queries (5m)<br>• Foundations / Language Merits / Joins (9m)"]
    Q2["Question 2 (14m)<br>• Complex Multi-Table SQL (7m)<br>• Foreign Key Constraints & Violations (4m)<br>• SQL Data Types & Pattern Matching (3m)"]
    Q3["Question 3 (14m)<br>• ACID Properties & Fund Transfer (4m)<br>• Precedence Graph Conflict Serializability (3m)<br>• Transaction States / Lost Update / Triggers (7m)"]
    Q4["Question 4 (14m)<br>• Database Keys Taxonomy (7m)<br>• Attribute Classification with Diagrams (7m)"]
    Q5["Question 5 (14m)<br>• Normalization: UNF ➔ 1NF ➔ 2NF ➔ 3NF ➔ BCNF (7m)<br>• Strong vs Weak Entities (Loan-Payment) (7m)"]
    Q6["Question 6 (14m)<br>• Signature Case-Study Grant/Scholarship SQL (7m)<br>• Oracle Security / User Profiles / Triggers (7m)"]

```

> 💡 **Quick Navigation:** For the detailed question-by-question mapping linking every sub-question directly to its exact solution, consult [Note/README_Exam_Master_Index.md](Note/README_Exam_Master_Index.md).

---

## 📑 Past Exam Papers & Complete Solutions

Verbatim university examination papers are archived in [`Question/`](Question/), paired with complete, exam-ready paper-by-paper Markdown solutions (with math notation, Mermaid diagrams, and verified SQL/Oracle scripts) in [`Question-Solve/`](Question-Solve/).

### CCE 223 — Theory Final Examinations

| Exam Year | Session | Question Paper | Complete Solution | Coverage |
|:---:|:---|:---|:---|:---|
| **2024** | 2022–2023 (July–Dec 2024) | [CCE223_Final_Exam_22-23.txt](Question/CCE223_Final_Exam_22-23.txt) | [CCE223_Final_Exam_2024_Solution.md](Question-Solve/CCE223_Final_Exam_2024_Solution.md) | Q1–Q6 Complete (70 Marks) |
| **2023** | 2021–2022 (July–Dec 2023) | [CCE223_Final_Exam_21-22.txt](Question/CCE223_Final_Exam_21-22.txt) | [CCE223_Final_Exam_2023_Solution.md](Question-Solve/CCE223_Final_Exam_2023_Solution.md) | Q1–Q6 Complete (70 Marks) |
| **2022** | 2020–2021 (July–Dec 2022) | [CCE223_Final_Exam_20-21.txt](Question/CCE223_Final_Exam_20-21.txt) | [CCE223_Final_Exam_2022_Solution.md](Question-Solve/CCE223_Final_Exam_2022_Solution.md) | Q1–Q6 Complete (70 Marks) |
| **2020** | 2018–2019 (July–Dec 2020) | [CCE223_Final_Exam_19-20.txt](Question/CCE223_Final_Exam_19-20.txt) | [CCE223_Final_Exam_2020_Solution.md](Question-Solve/CCE223_Final_Exam_2020_Solution.md) | Q1–Q6 Complete (70 Marks) |

### CCE 224 — Sessional Lab Finals, Midterms & Indexes

- [CCE224_Sessional_Final_Exam_2024.txt](Question/CCE224_Sessional_Final_Exam_2024.txt) — Sessional Lab Final 2024 (Viva, SQL, Triggers, Oracle Profiles)
- [CCE224_Sessional_Final_Exam_2021_and_Midterm.txt](Question/CCE224_Sessional_Final_Exam_2021_and_Midterm.txt) — Lab Final 2021 & Midterm Exams
- [Question/README_Question_Index.txt](Question/README_Question_Index.txt) — Question Papers Catalog & Cross-Reference Directory
- [Question-Solve/README.md](Question-Solve/README.md) — Final Examination Solutions Directory Index

---

## ⚡ Core Formulas & Quick Reference

### 1. Conflict Serializability
A concurrent schedule $S$ is **conflict serializable** if and only if its **precedence graph (serialization graph)** contains **no directed cycles**:

```math
\text{Schedule } S \text{ is Conflict Serializable} \iff G(V, E) \text{ is acyclic}
```

### 2. Lossless-Join Decomposition
A decomposition of relation $R$ into $R_1$ and $R_2$ is **lossless** with respect to functional dependency set $F$ if:

```math
(R_1 \cap R_2) \to R_1 \in F^+ \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \in F^+
```

*(i.e., the common attributes must form a superkey of at least one of the decomposed relations).*

### 3. Armstrong's Axioms for Functional Dependencies
- **Reflexivity:** If $Y \subseteq X$, then $X \to Y$.
- **Augmentation:** If $X \to Y$, then $XZ \to YZ$.
- **Transitivity:** If $X \to Y$ and $Y \to Z$, then $X \to Z$.
- *Derived Rules:* Union ($X \to Y, X \to Z \implies X \to YZ$), Decomposition ($X \to YZ \implies X \to Y, X \to Z$), Pseudo-transitivity ($X \to Y, WY \to Z \implies WX \to Z$).

### 4. Normal Forms Summary
- **1NF:** All attributes contain atomic (indivisible) values; no repeating groups.
- **2NF:** In 1NF and no non-prime attribute is partially dependent on any candidate key (full functional dependency).
- **3NF:** In 2NF and no non-prime attribute is transitively dependent on any candidate key ($X \to A \implies X$ is superkey or $A$ is prime).
- **BCNF:** In 3NF and for every non-trivial $X \to Y$, $X$ must be a superkey.

### 5. Primary Key of a Weak Entity Set

```math
\text{Primary Key}(\text{Weak Entity}) = [\text{Primary Key of Identifying Strong Entity}] \cup [\text{Discriminator / Partial Key}]
```

---

## Recommended Exam Preparation Roadmap

1. **Step 1: Theory Foundations & ER Modeling**
   - Read [Note 01](Note/01_DBMS_Foundations_and_Architecture.md) and [Note 02](Note/02_ER_Modeling_Attributes_and_Relationships.md).
   - Practice drawing ER diagrams and classifying attribute types (Simple vs Composite, Stored vs Derived, Multivalued).
2. **Step 2: Relational Algebra & Keys**
   - Study [Note 03](Note/03_Relational_Model_and_Relational_Algebra.md) and solve all University/Employee schema relational algebra queries.
3. **Step 3: SQL Mastery & The 7-Mark Case Study**
   - Work through [Note 04](Note/04_SQL_Queries_Joins_and_Integrity.md) for Joins and Foreign Key violations.
   - Master [Note 05](Note/05_Case_Study_Grant_and_Scholarship_SQL.md) to guarantee the 7 marks on Question 6[A].
4. **Step 4: Design Theory & Normalization**
   - Practice attribute closure ($X^+$) and step-by-step table decomposition in [Note 06](Note/06_Relational_Database_Design_and_Normalization.md).
5. **Step 5: Concurrency, Triggers & Oracle Security**
   - Master Precedence Graphs and ACID properties in [Note 07](Note/07_Transactions_Concurrency_and_Serializability.md).
   - Practice writing Triggers in [Note 08](Note/08_Database_Triggers_and_Event_Driven_Integrity.md) and Oracle Profile commands in [Note 09](Note/09_Oracle_Database_Administration_and_Security.md).
6. **Step 6: Mock Exam**
   - Pick any past exam from [`Question/`](Question/) and verify your answers against the complete paper-by-paper solutions in [`Question-Solve/`](Question-Solve/) or the topic cross-index in [Note/README_Exam_Master_Index.md](Note/README_Exam_Master_Index.md).

---

## 👥 Acknowledgments & References

- **Course Instructors:**
  - **Prof. Dr. Md. Samsuzzaman** — Professor, Dept. of CCE / CSE, PSTU
  - **Prof. Golam Md. Muradul Bashir**  — Professor, Dept. of CCE / CSE, PSTU
- **Textbooks & References:**
  - Abraham Silberschatz, Henry F. Korth, S. Sudarshan — *Database System Concepts* (6th/7th Edition)
  - Ramez Elmasri, Shamkant B. Navathe — *Fundamentals of Database Systems*
  - Kevin Loney — *Oracle Database 11g/12c: The Complete Reference*
