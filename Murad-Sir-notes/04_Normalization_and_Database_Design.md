# Murad Sir Note 04: Relational Database Design, Functional Dependencies & Normalization (1NF–5NF)

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `Normalization 29-6-26.ppt`  
> - `Database Design Using the E-R Model.pptx` & `Database Design Using the E-R Model 7-7-26.pptx`

---

## 1. Features of Good Relational Designs & Anomalies

A well-designed (normalized) relational database achieves three core goals:
1. **Reduce Data Redundancy** (store each fact in one place)
2. **No Loss of Information** (lossless-join decomposition)
3. **Save Database Space & Prevent Anomalies**

### Three Anomalies Caused by Poor Design
1. **Insertion Anomaly:** Unable to insert valid data about one entity without supplying unrelated/dummy data for another entity.
   - *Goal ("No Insertion Anomaly" — Slide 4):* In a normalized database, each fact is stored independently so new records (e.g., a brand-new Department with 0 employees) can be inserted freely.
2. **Update Anomaly:** Updating one duplicated copy of a fact while missing other copies creates conflicting data.
3. **Deletion Anomaly:** Deleting the last record of one entity accidentally wipes out the only remaining copy of another entity's data.

---

## 2. Functional Dependencies (FD) & Armstrong's Axioms

### 2.1 Functional Dependency Definition
Given relation schema $R$, a **Functional Dependency** $\alpha \to \beta$ holds if whenever two tuples $`t_1, t_2`$ agree on $\alpha$, they must also agree on $\beta$:

```math
t_1[\alpha] = t_2[\alpha] \implies t_1[\beta] = t_2[\beta]
```

*(Read as: "$\alpha$ functionally determines $\beta$". Here $\alpha$ is the **determinant**.)*

### 2.2 Types of Functional Dependencies
- **Trivial FD:** $\alpha \to \beta$ where $\beta \subseteq \alpha$ (e.g., `(Student_ID, Name) -> Student_ID`).
- **Full Functional Dependency:** $X \to Y$ where $Y$ depends on the **entire** composite key $X$ and **no** proper subset of $X$.
- **Partial Dependency:** $X \to Y$ where a **proper subset** of composite candidate key $X$ alone determines $Y$ *(violates 2NF)*.
- **Transitive Dependency:** $X \to Y$ and $Y \to Z$ where $Y$ is a non-prime attribute and $Y \not\to X$, giving $X \to Z$ *(violates 3NF)*.

### 2.3 Functional Dependency Theory — Armstrong's Axioms
Rules used to derive (discover) all logically implied functional dependencies ($F^+$):

| Rule Type | Rule Name | Formula |
|---|---|---|
| **Primary (Axiom)** | **Reflexivity** | If $\beta \subseteq \alpha$, then $\alpha \to \beta$ |
| **Primary (Axiom)** | **Augmentation** | If $\alpha \to \beta$, then $\gamma\alpha \to \gamma\beta$ |
| **Primary (Axiom)** | **Transitivity** | If $\alpha \to \beta$ and $\beta \to \gamma$, then $\alpha \to \gamma$ |
| **Derived** | **Union** | If $\alpha \to \beta$ and $\alpha \to \gamma$, then $\alpha \to \beta\gamma$ |
| **Derived** | **Decomposition** | If $\alpha \to \beta\gamma$, then $\alpha \to \beta$ and $\alpha \to \gamma$ |
| **Derived** | **Pseudotransitivity** | If $\alpha \to \beta$ and $\gamma\beta \to \delta$, then $\alpha\gamma \to \delta$ |

### 2.4 Two Essential Decomposition Properties
When splitting table $R$ into $R_1$ and $R_2$, a good decomposition guarantees:
1. **Lossless-Join Property:** Joining $`R_1 \bowtie R_2`$ reproduces the exact original table $R$ with zero spurious tuples:
 
   ```math

   (R_1 \cap R_2) \to R_1 \in F^+ \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \in F^+
   
   ```

   *(The common columns must be a superkey of at least one decomposed table!)*
3. **Dependency Preservation:** Every original functional dependency can still be checked within individual decomposed tables without needing expensive joins.

---

## 3. Complete Step-by-Step Normalization Guide (1NF $\to$ 5NF)

```mermaid
flowchart LR
    UNF["UNF<br>(Repeating groups)"] -->|"Atomic values"| NF1["1NF"]
    NF1 -->|"Remove Partial FD"| NF2["2NF"]
    NF2 -->|"Remove Transitive FD"| NF3["3NF"]
    NF3 -->|"Every determinant = Superkey"| BCNF["BCNF"]
    BCNF -->|"Remove Multivalued FD"| NF4["4NF"]
    NF4 -->|"Remove Join Dependency"| NF5["5NF (PJ/NF)"]
```

### 3.1 First Normal Form (1NF) — Atomic Values
- **Rule:** Every cell must hold a single **atomic (indivisible)** value; no repeating groups or multi-valued lists.
- **Unnormalized (UNF):** `Student(101, Rahim, {CCE223, MAT211})`
- **Converted to 1NF:**
  - `(101, Rahim, CCE223)`
  - `(101, Rahim, MAT211)`

### 3.2 Second Normal Form (2NF) — No Partial Dependencies
- **Rule:** Must be in **1NF** AND every non-prime attribute must be **fully functionally dependent** on the entire composite primary key.
- **Violation Example:**
  ```math
  \text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}}, \text{Student\_Name}, \text{Project\_Title})
  ```
  - Partial FDs: `Student_ID -> Student_Name` and `Project_ID -> Project_Title`.
- **2NF Decomposition:**
  1. $`\text{Student}(\underline{\text{Student\_ID}}, \text{Student\_Name})`$
  2. $`\text{Project}(\underline{\text{Project\_ID}}, \text{Project\_Title})`$
  3. $`\text{Student\_Project}(\underline{\text{Student\_ID, Project\_ID}})`$

### 3.3 Third Normal Form (3NF) — No Transitive Dependencies
- **Rule:** Must be in **2NF** AND for every non-trivial FD $X \to Y$, either:
  1. $X$ is a **Superkey**, OR
  2. $Y$ is a **Prime Attribute** (part of a candidate key).
- **Violation Example:**
  ```math
  \text{Student\_Dept}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID}, \text{Dept\_Name}, \text{Dept\_Head})
  ```
  - Transitive FD: `Roll_No -> Dept_ID -> Dept_Name, Dept_Head`.
- **3NF Decomposition:**
  1. $`\text{Student}(\underline{\text{Roll\_No}}, \text{Name}, \text{Dept\_ID})`$
  2. $`\text{Department}(\underline{\text{Dept\_ID}}, \text{Dept\_Name}, \text{Dept\_Head})`$

### 3.4 Boyce–Codd Normal Form (BCNF)
*(Emphasized across Slides 16–19 of `Database Design Using the E-R Model 7-7-26.pptx`!)*
- **Definition:** A relation is in **BCNF** if and only if for **every** non-trivial functional dependency $X \to Y$, **$X$ is a Superkey**.
- **Rule:** *"Every determinant must be a superkey."*
- **Classic 3NF-but-not-BCNF Example:** `Student_Advisor(Student, Subject, Advisor)`
  - FDs: `(Student, Subject) -> Advisor` and `Advisor -> Subject`.
  - Candidate keys: `(Student, Subject)` and `(Student, Advisor)`.
  - In `Advisor -> Subject`, `Subject` is prime (so it passes 3NF), **but** `Advisor` is **NOT** a superkey (violates BCNF!).
- **BCNF Decomposition:**
  1. $`\text{Advisor\_Subject}(\underline{\text{Advisor}}, \text{Subject})`$
  2. $`\text{Student\_Advisor}(\underline{\text{Student, Advisor}})`$

### 3.5 Fourth Normal Form (4NF) — Multivalued Dependencies (MVD)
- **Multivalued Dependency ($\alpha \twoheadrightarrow \beta$):** Occurs when a single key determines two or more independent multi-valued attributes.
- **4NF Rule:** In **BCNF** AND for every non-trivial MVD $\alpha \twoheadrightarrow \beta$, $\alpha$ must be a **Superkey**.
- **Example:** `Instructor(ID, Mobile_No, Hobby)` has `ID ->> Mobile_No` and `ID ->> Hobby` (independent!).
- **4NF Decomposition:** `Instructor_Mobile(ID, Mobile_No)` and `Instructor_Hobby(ID, Hobby)`.

### 3.6 Fifth Normal Form (5NF / Projection-Join Normal Form — PJ/NF)
*(Specifically highlighted in `Normalization 29-6-26.ppt`!)*
- **Definition:** A relation is in **5NF (PJ/NF)** if it is in **4NF** and cannot be losslessly decomposed into **three or more** smaller tables (every **Join Dependency** is implied by candidate keys).
- **Real-Life Example:** `Supplier_Part_Project(Supplier, Part, Project)` where a rule says: *"If Supplier `S` supplies Part `P`, Supplier `S` works with Project `J`, and Project `J` uses Part `P`, then `S` supplies `P` to `J`."*
- **5NF Decomposition (3 Projections):**
  1. `SP(Supplier, Part)`
  2. `PJ(Part, Project)`
  3. `SJ(Supplier, Project)`
  - Joining all three (`SP ⋈ PJ ⋈ SJ`) reconstructs the exact original relation with **no loss of information** and eliminates 3-way redundancy!

---

## 4. Quick Normal Forms Comparison Table

| Normal Form | Prerequisite | Eliminates | Key Condition |
|---|---|---|---|
| **1NF** | Raw table | Multi-valued / repeating groups | Every cell is **atomic** |
| **2NF** | 1NF | **Partial Dependencies** | Non-prime attributes depend on **full PK** |
| **3NF** | 2NF | **Transitive Dependencies** | For $X \to Y$: $X$ is superkey OR $Y$ is prime |
| **BCNF** | 3NF | Overlapping candidate key anomalies | For **every** $X \to Y$: **$X$ is a superkey** |
| **4NF** | BCNF | **Multivalued Dependencies** | For every $\alpha \twoheadrightarrow \beta$: $\alpha$ is a superkey |
| **5NF (PJ/NF)** | 4NF | **Join Dependencies** | Cannot be losslessly split into 3+ tables |
