# Note 03: The Relational Model, Database Keys & Formal Relational Algebra [Sobuz Sir & Murad Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Dr. Md. Samsuzzaman: `ch2(1).pptx.pdf` (Relational Model & Relational Algebra)  
> - Prof. Golam Md. Muradul Bashir: `Database Design Using the E-R Model.pptx` (Keys Theory)  
> **Exam Coverage:** Final 2020 (Q2[A], Q2[D], Q5[A]), Final 2022 (Q1[B], Q4[B]), Final 2024 (Q1[B], Q4[B])

---

## 1. Core Theoretical Foundations

### 1.1 Mathematical Structure of the Relational Model [Sobuz Sir]
- **Domain ($D$):** A set of atomic, indivisible values.
- **Relation Schema ($R$):** Denoted by $`R(A_1, A_2, \dots, A_n)`$, where $R$ is the relation name and $`A_1, \dots, A_n`$ is the list of attributes.
- **Relation Instance ($r(R)$):** A relation $r$ over schema $R$ is a finite subset of the Cartesian product of the domains of its attributes:

```math
r(R) \subseteq \text{dom}(A_1) \times \text{dom}(A_2) \times \dots \times \text{dom}(A_n)
```
- **Tuple ($t$):** An ordered list of $n$ values $`t = \langle v_1, v_2, \dots, v_n \rangle`$, where each $`v_i \in \text{dom}(A_i)`$.

---

### 1.2 Formal Taxonomy of Database Keys [Sobuz Sir & Murad Sir]
*(100% Guaranteed Final Exam Question appearing in 2020, 2022, and 2024)*

```mermaid
graph TD
    SK["Superkey (SK)<br>Any set of attributes that uniquely identifies a tuple"]
    CK["Candidate Key (CK)<br>Minimal Superkey (No redundant attributes)"]
    PK["Primary Key (PK)<br>Selected Candidate Key (Unique & NOT NULL)"]
    AK["Alternate Key (AK)<br>Unselected Candidate Keys"]
    FK["Foreign Key (FK)<br>References Primary Key of another relation"]
    CompK["Composite Key<br>Key formed by combining 2 or more attributes"]

    SK -->|Minimality Condition| CK
    CK -->|Designer Choice| PK
    CK -->|Remaining Keys| AK
    PK -.->|Referenced by| FK
    CK -.->|Multi-attribute| CompK
```

1. **Superkey ($K$):**
   - *Definition:* A set of one or more attributes that, taken collectively, allows us to identify uniquely a tuple in the relation.
   - *Condition:* If $K$ is a superkey, then no two distinct tuples $`t_1, t_2`$ can have $`t_1[K] = t_2[K]`$.
   - *Example:* For `Student(ID, Reg_No, Email, Name)`, both `{ID}`, `{ID, Name}`, and `{ID, Email, Name}` are superkeys.
2. **Candidate Key ($K_{\text{cand}}$):**
   - *Definition:* A **minimal superkey**; a superkey for which no proper subset is itself a superkey.
   - *Condition:* Uniqueness + Irreducibility (if any attribute is removed, it loses uniqueness).
   - *Example:* Both `{ID}` and `{Reg_No}` are candidate keys.
3. **Primary Key ($PK$):**
   - *Definition:* The specific candidate key chosen by the database designer as the principal means of identifying tuples within the relation.
   - *Condition:* Must be strictly **Unique** and **Never NULL** (Entity Integrity Constraint).
   - *Example:* `{ID}` in relation `Student`.
4. **Foreign Key ($FK$):**
   - *Definition:* An attribute (or set of attributes) in a relation $r_1$ whose values must match the primary key values of another relation $r_2$ (or be null).
   - *Condition:* Referential Integrity Constraint ($`\Pi_{FK}(r_1) \subseteq \Pi_{PK}(r_2)`$).
   - *Example:* `dept_name` in relation `Instructor` referencing `dept_name` in `Department`.
5. **Composite Key:**
   - *Definition:* A primary key or candidate key that consists of **two or more attributes** combined together to guarantee uniqueness.
   - *Example:* `(loan_number, payment_number)` in weak entity `Payment`; `(course_id, sec_id, semester, year)` in `Section`.
6. **Alternate Key:**
   - *Definition:* Candidate keys that were not chosen as the primary key.
   - *Example:* If `ID` is chosen as PK, then `Reg_No` is the alternate key.

---

### 1.3 Relational Algebra Operators [Sobuz Sir]

#### Fundamental Operators:
1. **Select ($\sigma_p(r)$):** Selects tuples that satisfy predicate $p$.

```math
\sigma_{\text{salary} > 50000}(\text{instructor})
```

2. **Project ($`\Pi_{A_1, \dots, A_k}(r)`$):** Selects specified columns, removing duplicate tuples.

```math
\Pi_{\text{ID, name}}(\text{instructor})
```

3. **Union ($r \cup s$):** Combines tuples from two union-compatible relations (same arity and compatible domains).
4. **Set Difference ($r - s$):** Returns tuples that are in $r$ but **not** in $s$.
5. **Cartesian Product ($r \times s$):** Combines every tuple of $r$ with every tuple of $s$.
6. **Rename ($\rho_{x}(E)$ or $`\rho_{x(A_1, \dots, A_n)}(E)`$):** Renames relational expression $E$ to $x$.

#### Additional / Derived Operators:
1. **Set Intersection ($r \cap s$):** Evaluated as $r - (r - s)$.
2. **Natural Join ($r \bowtie s$):** Projects distinct attributes after performing an equality selection on all common attribute names:

```math
r \bowtie s = \Pi_{R \cup S}(\sigma_{r.A_1 = s.A_1 \land \dots \land r.A_n = s.A_n}(r \times s))
```
3. **Assignment ($\leftarrow$):** Stores temporary intermediate relations to make complex queries readable.

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2024, Q1[B]] — Relational Algebra Queries (University Schema) [Sobuz Sir]
> **Question:** Consider the university database schema:  
> `classroom(building, room_number, capacity)`  
> `department(dept_name, building, budget)`  
> `course(course_id, title, dept_name, credits)`  
> `instructor(ID, name, dept_name, salary)`  
> `section(course_id, sec_id, semester, year, building, room_number, time_slot_id)`  
> `teaches(ID, course_id, sec_id, semester, year)`  
> `student(ID, name, dept_name, tot_cred)`  
> `takes(ID, course_id, sec_id, semester, year, grade)`  
> `advisor(s_ID, i_ID)`  
> `time_slot(time_slot_id, day, start_time, end_time)`  
> `prereq(course_id, prereq_id)`  
> Write the relational algebra expression for each of the following queries: **[5 Marks]**

**Answers:**

#### a. Find the ID and name of each student who has a total credit value greater than 100.

```math
\Pi_{\text{ID, name}}(\sigma_{\text{tot\_cred} > 100}(\text{student}))
```

#### b. Find the ID and name of each instructor who teaches at least one course in the "Biology" department.

```math
\Pi_{\text{instructor.ID, instructor.name}}(\sigma_{\text{course.dept\_name} = \text{'Biology'}}(\text{instructor} \bowtie \text{teaches} \bowtie \text{course}))
```

#### c. Find the ID and title of each course that has been taught in a room numbered "100".

```math
\Pi_{\text{course.course\_id, course.title}}(\sigma_{\text{room\_number} = \text{'100'}}(\text{course} \bowtie \text{section}))
```

#### d. Find the ID and name of each student who has taken a course from the instructor with ID '10101'.

```math
\Pi_{\text{student.ID, student.name}}(\sigma_{\text{teaches.ID} = \text{'10101'}}(\text{student} \bowtie \text{takes} \bowtie \text{teaches}))
```

#### e. Find the ID and name of each instructor who has not taught any course in the semester 'Fall'.
- *Technique:* Set Difference (All instructors minus instructors who taught in 'Fall'):

```math
\begin{aligned}
\text{All\_Instructors} &\leftarrow \Pi_{\text{ID, name}}(\text{instructor}) \\
\text{Fall\_Instructors} &\leftarrow \Pi_{\text{instructor.ID, instructor.name}}(\sigma_{\text{semester} = \text{'Fall'}}(\text{instructor} \bowtie \text{teaches})) \\
\text{Result} &= \text{All\_Instructors} - \text{Fall\_Instructors}
\end{aligned}
```

---

### [Final Exam 2022, Q1[B]] — Relational Algebra Queries (University Schema) [Sobuz Sir]
> **Question:** Write relational algebra expressions for the university schema queries: **[5 Marks]**

**Answers:**

#### a. Find the ID and name of each instructor in the Physics department.

```math
\Pi_{\text{ID, name}}(\sigma_{\text{dept\_name} = \text{'Physics'}}(\text{instructor}))
```

#### b. Find the ID and name of each instructor in a department located in the building "Watson".

```math
\Pi_{\text{instructor.ID, instructor.name}}(\sigma_{\text{department.building} = \text{'Watson'}}(\text{instructor} \bowtie \text{department}))
```

#### c. Find the ID and name of each student who has taken at least one course in the "Comp. Sci." department.

```math
\Pi_{\text{student.ID, student.name}}(\sigma_{\text{course.dept\_name} = \text{'Comp. Sci.'}}(\text{student} \bowtie \text{takes} \bowtie \text{course}))
```

#### d. Find the ID and name of each student who has taken at least one course section in the year 2018.

```math
\Pi_{\text{student.ID, student.name}}(\sigma_{\text{year} = 2018}(\text{student} \bowtie \text{takes}))
```

#### e. Find the ID and name of each student who has not taken any course section in the year 2018.

```math
\begin{aligned}
\text{All\_Students} &\leftarrow \Pi_{\text{ID, name}}(\text{student}) \\
\text{Students\_2018} &\leftarrow \Pi_{\text{student.ID, student.name}}(\sigma_{\text{year} = 2018}(\text{student} \bowtie \text{takes})) \\
\text{Result} &= \text{All\_Students} - \text{Students\_2018}
\end{aligned}
```

---

### [Final Exam 2020, Q2[A]] — Relational Algebra Queries (Employee-Company Schema) [Sobuz Sir]
> **Question:** Consider the relational database:  
> `employee(e_name, street, city)`  
> `works(e_name, c_name, salary)`  
> `company(c_name, city)`  
> `manages(e_name, m_name)`  
> For each of the following queries, give an expression in relational algebra: **[4 Marks]**

**Answers:**

#### i) Find the names, street address, and cities of all employees who work for Rupali Bank and earn more than 50,000 taka per month.

```math
\Pi_{\text{employee.e\_name, employee.street, employee.city}}(\sigma_{\text{c\_name} = \text{'Rupali Bank'} \;\land\; \text{salary} > 50000}(\text{employee} \bowtie \text{works}))
```

#### ii) Find the names of all employees in this database who live in the same city as the company for which they work.

```math
\Pi_{\text{employee.e\_name}}(\sigma_{\text{employee.city} = \text{company.city}}(\text{employee} \bowtie \text{works} \bowtie \text{company}))
```

#### iii) Find the names of all employees who live in the same city and on the same street as do their managers.
- *Technique:* Join `employee` with `manages`, then self-join with `employee` renamed as `manager`:

```math
\begin{aligned}
\text{EmpMgr} &\leftarrow \text{employee} \bowtie \text{manages} \\
\text{MgrInfo} &\leftarrow \rho_{\text{mgr}(\text{m\_name, m\_street, m\_city})}(\Pi_{\text{e\_name, street, city}}(\text{employee})) \\
\text{Result} &= \Pi_{\text{EmpMgr.e\_name}}(\sigma_{\text{EmpMgr.city} = \text{mgr.m\_city} \;\land\; \text{EmpMgr.street} = \text{mgr.m\_street}}(\text{EmpMgr} \bowtie_{\text{EmpMgr.m\_name} = \text{mgr.m\_name}} \text{MgrInfo}))
\end{aligned}
```

#### iv) Find the names of all employees in this database who do not work for the First Bank Corporation.

```math
\begin{aligned}
\text{All\_Employees} &\leftarrow \Pi_{\text{e\_name}}(\text{employee}) \\
\text{First\_Bank\_Employees} &\leftarrow \Pi_{\text{e\_name}}(\sigma_{\text{c\_name} = \text{'First Bank Corporation'}}(\text{works})) \\
\text{Result} &= \text{All\_Employees} - \text{First\_Bank\_Employees}
\end{aligned}
```

---

### [Final Exam 2024 Q4[B], 2022 Q4[B], 2020 Q5[A]] — Database Keys Defined with Examples [Sobuz Sir & Murad Sir]
> **Question:** Define the following types of keys with suitable examples: a) Primary Key, b) Candidate Key, c) Foreign Key, d) Composite Key. **[7 Marks — Invariant Exam Question]**

**Answer:**

Consider the schema:
```sql
STUDENT (Student_ID, Reg_No, NID, Name, Dept_Name)
COURSE (Course_ID, Title, Credits)
ENROLLMENT (Student_ID, Course_ID, Semester, Grade)
```

1. **Candidate Key:**
   - *Definition:* A minimal superkey possessing uniqueness without extraneous attributes.
   - *Example:* In `STUDENT`, `{Student_ID}`, `{Reg_No}`, and `{NID}` are all distinct Candidate Keys because each uniquely identifies a student and no single attribute can be dropped.
2. **Primary Key:**
   - *Definition:* The candidate key specifically selected by the DBA/designer to identify rows uniquely throughout the system. Cannot accept `NULL`.
   - *Example:* `{Student_ID}` is selected as the Primary Key for `STUDENT`.
3. **Foreign Key:**
   - *Definition:* An attribute in a referencing relation whose value must exist as a primary key in a referenced relation, maintaining referential integrity.
   - *Example:* `Student_ID` in `ENROLLMENT` is a Foreign Key referencing `STUDENT(Student_ID)`.
4. **Composite Key:**
   - *Definition:* A key composed of two or more attributes combined together to uniquely identify a record, because no single attribute suffices.
   - *Example:* In `ENROLLMENT`, neither `Student_ID` nor `Course_ID` alone is unique (a student takes many courses; a course has many students). The combination `{Student_ID, Course_ID, Semester}` serves as the Composite Primary Key.
