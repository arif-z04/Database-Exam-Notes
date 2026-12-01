# Note 06: Relational Database Design Theory & Normalization [Murad Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Golam Md. Muradul Bashir: `Database Design Using the E-R Model 7-7-26.pptx`, `Database Design Using the E-R Model.pptx`, `Normalization 29-6-26.ppt`  
> **Exam Coverage:** Final 2020 (Q4[B]), Final 2022 (Q5[B]), Final 2024 (Q5[A]) — **100% Guaranteed Recurrence (7 Marks)**

---

## 1. Core Theoretical Foundations

### 1.1 Pitfalls in Bad Relational Designs (Anomalies) [Murad Sir]
A poorly designed relational schema that combines unrelated entities causes severe anomalies:

```
BAD TABLE: Student_Course_Dept
┌────────┬──────────┬───────────┬──────────────┬───────────────┬────────────────┐
│ RollNo │   Name   │ Course_ID │ Course_Title │ Dept_Name     │ Dept_Head      │
├────────┼──────────┼───────────┼──────────────┼───────────────┼────────────────┤
│ 101    │ Rahim    │ CCE 223   │ Database     │ CCE           │ Prof. Bashir   │
│ 101    │ Rahim    │ CCE 225   │ Data Comm    │ CCE           │ Prof. Bashir   │
│ 102    │ Karim    │ CCE 223   │ Database     │ CCE           │ Prof. Bashir   │
└────────┴──────────┴───────────┴──────────────┴───────────────┴────────────────┘
```

1. **Data Redundancy:** `Dept_Head` ('Prof. Bashir') is repeated for every course taken by every CCE student, wasting disk space.
2. **Insertion Anomaly:** We cannot insert a newly established department (e.g., 'Robotics') without simultaneously enrolling a student in a course, because the composite primary key `(RollNo, Course_ID)` cannot accept `NULL`.
3. **Deletion Anomaly:** If student `102` drops `CCE 223`, we lose the student record; if all CCE students drop, the entire existence of the department and its head is deleted from the database!
4. **Update / Modification Anomaly:** If the `Dept_Head` changes, we must update hundreds of redundant rows. If even a single row is missed, data becomes inconsistent.

---

### 1.2 Functional Dependencies (FD) [Murad Sir]
- **Formal Definition:** Given a relation schema $R$, a functional dependency $\alpha \to \beta$ holds on $R$ if, in any legal relation instance $r(R)$, for all pairs of tuples $`t_1, t_2 \in r`$:

```math
t_1[\alpha] = t_2[\alpha] \implies t_1[\beta] = t_2[\beta]
```
  *(Values of attribute set $\alpha$ uniquely determine values of attribute set $\beta$).*
- **Trivial FD:** An FD $\alpha \to \beta$ is trivial if $\beta \subseteq \alpha$ (e.g., `(ID, Name) -> ID`).
- **Partial Dependency:** An FD $X \to Y$ is partial if some proper subset of candidate key $X$ also functionally determines $Y$.
- **Transitive Dependency:** If $X \to Y$ and $Y \to Z$ hold (where $Y$ is non-prime and $Y \not\to X$), then $X \to Z$ is transitive.

---

### 1.3 Armstrong's Axioms (Sound & Complete Inference Rules) [Murad Sir]
*(From Prof. Murad Bashir's lecture slides)*

1. **Reflexivity Rule:** If $\beta \subseteq \alpha$, then $\alpha \to \beta$.
2. **Augmentation Rule:** If $\alpha \to \beta$, then $\gamma\alpha \to \gamma\beta$.
3. **Transitivity Rule:** If $\alpha \to \beta$ and $\beta \to \gamma$, then $\alpha \to \gamma$.

**Secondary Rules Derived from Armstrong's Axioms:**
- **Union Rule:** If $\alpha \to \beta$ and $\alpha \to \gamma$, then $\alpha \to \beta\gamma$.
  - *Proof:* By augmentation, $\alpha \to \beta \implies \alpha\alpha \to \alpha\beta \implies \alpha \to \alpha\beta$. Also $\alpha \to \gamma \implies \alpha\beta \to \beta\gamma$. By transitivity: $\alpha \to \beta\gamma$.
- **Decomposition Rule:** If $\alpha \to \beta\gamma$, then $\alpha \to \beta$ and $\alpha \to \gamma$.
- **Pseudotransitivity Rule:** If $\alpha \to \beta$ and $\gamma\beta \to \delta$, then $\alpha\gamma \to \delta$.

---

### 1.4 Attribute Closure Algorithm ($X^+$) & Candidate Keys [Murad Sir]
- **Algorithm to compute $X^+$ under FD set $F$:**
  1. $\text{result} := X$;
  2. While (changes occur to $\text{result}$):
     - For each FD $\beta \to \gamma$ in $F$:
       - If $\beta \subseteq \text{result}$, then $\text{result} := \text{result} \cup \gamma$;
  3. Return $\text{result}$.
- **Candidate Key Determination:** An attribute set $K$ is a candidate key of $R$ if:
  1. $K^+ = R$ (Superkey property), and
  2. For any proper subset $K' \subset K$, $(K')^+ \neq R$ (Minimality property).

---

### 1.5 Lossless-Join Decomposition Property [Murad Sir]
A decomposition of schema $R$ into $R_1$ and $R_2$ is **Lossless-Join** with respect to FD set $F$ if and only if:

```math
(R_1 \cap R_2) \to R_1 \in F^+ \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \in F^+
```
*(The common attributes must form a superkey of at least one of the decomposed tables).*

---

## 2. Complete Step-by-Step Normalization Guide (UNF to 5NF) [Murad Sir]

```mermaid
flowchart TD
    UNF["UNF (Unnormalized Form)<br>Contains non-atomic values / repeating groups"]
    NF1["1NF (First Normal Form)<br>All attributes are atomic; no repeating groups"]
    NF2["2NF (Second Normal Form)<br>1NF + No partial dependencies on composite keys"]
    NF3["3NF (Third Normal Form)<br>2NF + No transitive dependencies (Non-key -> Non-key)"]
    BCNF["BCNF (Boyce-Codd Normal Form)<br>For every non-trivial X -> Y, X MUST be a Superkey"]
    NF4["4NF (Fourth Normal Form)<br>BCNF + No non-trivial Multivalued Dependencies (MVD)"]
    NF5["5NF (Fifth Normal Form / PJNF)<br>4NF + No non-trivial Join Dependencies (JD)"]

    UNF -->|Flatten & enforce atomicity| NF1
    NF1 -->|Decompose partial dependencies| NF2
    NF2 -->|Decompose transitive dependencies| NF3
    NF3 -->|Enforce determinant is superkey| BCNF
    BCNF -->|Eliminate MVDs X ->-> Y| NF4
    NF4 -->|Eliminate Join Dependencies| NF5
```

---

### 2.1 Unnormalized Form (UNF) to First Normal Form (1NF) [Murad Sir]

**Unnormalized Table (UNF):** Multi-valued attributes / repeating groups present:

| Student_ID | Student_Name | Phone_Numbers | Courses_Taken |
|---|---|---|---|
| 101 | Rahim | 01711..., 01922... | CCE 223, CCE 224 |
| 102 | Karim | 01833... | CCE 223 |

**Rule for 1NF:** A relation is in 1NF if and only if all domain values are **atomic** (indivisible scalars) and there are **no repeating groups**.

**Decomposition into 1NF:** Flatten repeating groups into individual tuples:

| Student_ID (PK) | Student_Name | Phone_No (PK) | Course_ID (PK) |
|---|---|---|---|
| 101 | Rahim | 01711... | CCE 223 |
| 101 | Rahim | 01711... | CCE 224 |
| 101 | Rahim | 01922... | CCE 223 |
| 101 | Rahim | 01922... | CCE 224 |
| 102 | Karim | 01833... | CCE 223 |

---

### 2.2 First Normal Form (1NF) to Second Normal Form (2NF) [Murad Sir]

Consider the 1NF table:

```math
\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}}, \text{Student\_Name}, \text{Project\_Title})
```

**Primary Key:** Composite key `(Student_ID, Project_ID)`.  
**Functional Dependencies:**
1. `(Student_ID, Project_ID) -> Project_Title` (Full FD)
2. `Student_ID -> Student_Name` (**Partial Dependency!** `Student_Name` depends on part of PK).
3. `Project_ID -> Project_Title` (**Partial Dependency!** `Project_Title` depends on part of PK).

**Rule for 2NF:** A relation is in 2NF if it is in 1NF **AND** every non-prime attribute is **fully functionally dependent** on the primary key (no partial dependencies on a proper subset of a composite candidate key).

**Decomposition into 2NF:** Split into 3 independent tables:
1. $`\text{Student}(\underline{\text{Student\_ID}}, \text{Student\_Name})`$
2. $`\text{Project}(\underline{\text{Project\_ID}}, \text{Project\_Title})`$
3. $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}})`$

---

### 2.3 Second Normal Form (2NF) to Third Normal Form (3NF) [Murad Sir]

Consider the 2NF table:

```math
\text{Student\_Exam}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID}, \text{Dept\_Name}, \text{Dept\_Head})
```

**Primary Key:** `Roll_No` (Single attribute, so no partial dependencies; table is in 2NF).  
**Functional Dependencies:**
1. `Roll_No -> Dept_ID`
2. `Dept_ID -> Dept_Name, Dept_Head`  
*(Therefore, by transitivity: $`\text{Roll\_No} \to \text{Dept\_Name}`$ via non-key $`\text{Dept\_ID}`$. This is a **Transitive Dependency**).*

**Rule for 3NF:** A relation is in 3NF if it is in 2NF **AND** for every non-trivial functional dependency $X \to Y$, either:
1. $X$ is a **Superkey**, OR
2. $Y$ is a **Prime Attribute** (a member of some candidate key).

**Decomposition into 3NF:** Remove transitive dependencies into separate tables:
1. $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID})`$
2. $`\text{Department}(\underline{\text{Dept\_ID}}, \text{Dept\_Name}, \text{Dept\_Head})`$

---

### 2.4 Third Normal Form (3NF) to Boyce-Codd Normal Form (BCNF) [Murad Sir]

**Rule for BCNF:** A relation is in BCNF if and only if for **every** non-trivial functional dependency $X \to Y$, $X$ is a **Superkey**.

**Classic BCNF Violation Example:**
Consider relation `Student_Advisor(Student, Subject, Advisor)`:
- A student can take multiple subjects.
- For each subject, each student has exactly one advisor: `(Student, Subject) -> Advisor`.
- An advisor specializes in only one subject: `Advisor -> Subject`.
- **Candidate Keys:** `(Student, Subject)` and `(Student, Advisor)`.

*Is it in 3NF?*
- For `Advisor -> Subject`: `Advisor` is NOT a superkey, BUT `Subject` is a prime attribute (part of candidate key `(Student, Subject)`). **Yes, it is in 3NF!**
*Is it in BCNF?*
- In `Advisor -> Subject`, `Advisor` is **NOT** a superkey. **No, it violates BCNF!**

**Decomposition into BCNF:**
1. $`\text{Advisor\_Subject}(\underline{\text{Advisor}}, \text{Subject})`$
2. $`\text{Student\_Advisor}(\underline{\text{Student, Advisor}})`$

---

### 2.5 Fourth Normal Form (4NF) & Fifth Normal Form (5NF) [Murad Sir]

1. **Multivalued Dependency (MVD):** Denoted $\alpha \twoheadrightarrow \beta$. Holds when the presence of a pair of tuples implies the presence of other tuples with the same $\alpha$ but swapped $\beta$ values.
   - *Example:* `Instructor(ID, Mobile_No, Hobby)`. Mobile numbers and hobbies are mutually independent. If an instructor has 2 phones and 3 hobbies, 6 tuples must exist.
   - **4NF Rule:** For every non-trivial MVD $\alpha \twoheadrightarrow \beta$, $\alpha$ is a superkey.
2. **Fifth Normal Form (5NF / Project-Join NF):**
   - Deals with relations that can be losslessly decomposed into three or more relations, but not into two.
   - **5NF Rule:** Guarantees that every join dependency in the relation is implied by candidate keys.

---

## 3. Solved University Final Exam Questions

---

### [Final Exam 2024 Q5[A], 2022 Q5[B], 2020 Q4[B]] — Normalization Explained with Examples [Murad Sir]
> **Question:** What is Normalization in a database? What is its significance in database design? Explain the different types (forms) of normalization with suitable examples. **[7 Marks — Invariant Exam Question]**

**Answer Structure for Full Marks:**
1. **Definition:** Normalization is the systematic process of decomposing relational tables to eliminate data redundancy and prevent update, insertion, and deletion anomalies, while preserving data integrity and functional dependencies.
2. **Significance:**
   - Minimizes storage consumption.
   - Prevents anomalies (insertion, deletion, update).
   - Simplifies database maintenance and enforces referential integrity.
3. **Step-by-step Forms:** Reproduce Sections 2.1 to 2.4 above with the tables (`Student_Project` for 2NF, `Student_Exam` for 3NF, and `Student_Advisor` for BCNF).
