# Murad Sir Note 02: Conceptual ER Modeling — Entities, Attributes, Relationships & Diagrams

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `Entity-Relationship Model vs Diagram 1-7-26 (1).pptx` & `(2).pptx`  
> - `Entity in Database 28-6-26.pptx`  
> - `Attributes types with real example 28-6-26.pptx`  
> - `Relationship and set with real example 28-6-26.pptx`

---

## 1. ER Model vs. ER Diagram (ERD)

*(Directly from `Entity-Relationship Model vs Diagram 1-7-26.pptx`)*

| Aspect | Entity-Relationship (ER) Model | Entity-Relationship Diagram (ERD) |
|---|---|---|
| **Definition** | A **conceptual model** used to design the logical structure of a database. | A **graphical representation** (visual blueprint) of the ER Model. |
| **Purpose** | Defines entities, attributes, relationships, and constraints. | Visually illustrates entities, attributes, and relationships. |
| **Nature** | Conceptual and theoretical. | Visual and diagrammatic. |
| **Representation** | Describes database design in words and mathematical concepts. | Uses standard symbols: **rectangles, ovals, diamonds, and lines**. |
| **Main Use** | Helps in planning and designing the database structure. | Helps in understanding, communicating, and implementing the design. |

---

## 2. Entities & Entity Sets

*(From `Entity in Database 28-6-26.pptx`)*

- **Entity:** A real-world object, person, place, event, or concept that is distinguishable from all other objects and about which we store data.
  - *Examples:* Student *Rahim* (`ID: 2302001`), Course *CCE-223*, Bank Account *A-101*.
- **Entity Set:** A collection of similar entities that share the exact same set of attributes (e.g., the set of all `STUDENTS`, all `COURSES`, all `EMPLOYEES`).
- **Strong vs. Weak Entity:**
  - **Strong Entity:** Has its own independent Primary Key (**Single Rectangle**).
  - **Weak Entity:** Lacks a full Primary Key of its own and depends on an Owner Entity (**Double Rectangle** — covered in full detail in [Note 03](./03_Attribute_Placement_and_Weak_Entity_Sets.md)).

---

## 3. Taxonomy of Attribute Types with Real Examples

*(From `Attributes types with real example 28-6-26.pptx` — 100% Guaranteed Final Exam Question!)*

```
                  ( First_Name )    ( Last_Name )
                         \               /
                          (    Name     )           <-- Composite Attribute
                                 |
   (( Phone_No )) ───── ┌─────────────────┐ ───── (  Student_ID  ) [Underlined = Key]
    (Multi-valued)      │     STUDENT     │
                        └─────────────────┘
                         /               \
                ( Date_of_Birth )      ( - Age - )  <-- Dashed Oval = Derived
                    (Stored)
```

| # | Attribute Type | Definition | ER Symbol | Real-World Example |
|---|---|---|---|---|
| **1** | **Simple (Atomic)** | Cannot be broken down into smaller meaningful sub-parts. | Single Oval | `Gender`, `CGPA`, `Roll_No` |
| **2** | **Composite** | Can be divided into smaller sub-attributes with independent meanings. | Oval branching to child ovals | `Name` $\to$ (`First_Name`, `Middle_Name`, `Last_Name`); `Address` $\to$ (`Street`, `City`, `Zip`) |
| **3** | **Single-Valued** | Holds at most **one** value for each entity instance. | Single Oval | `NID`, `Date_of_Birth`, `Blood_Group` |
| **4** | **Multi-Valued** | Can hold **multiple** values simultaneously for one entity. | **Double Oval** | `Phone_Numbers` (`{01711..., 01819...}`), `Skills`, `Degrees` |
| **5** | **Stored** | Physically saved on disk in the database. | Solid Oval | `Date_of_Birth`, `Joining_Date`, `Base_Salary` |
| **6** | **Derived** | Not stored physically; dynamically computed from stored attributes. | **Dashed Oval** | `Age` = $`\text{Current\_Date} - \text{Date\_of\_Birth}`$; `Years_of_Service` |
| **7** | **Key Attribute** | Uniquely identifies every entity in an entity set. | **Underlined Oval** | `Student_ID`, `Account_No`, `Employee_ID` |
| **8** | **Null Attribute** | Holds `NULL` when value is unknown, missing, or not applicable. | *(Domain property)* | `Middle_Name` (if none), `Spouse_Name` (if unmarried) |

---

## 4. Relationships, Relationship Sets, Cardinality & Participation

*(From `Relationship and set with real example 28-6-26.pptx`)*

### 4.1 Relationship vs. Relationship Set
- **Relationship:** An association among two or more individual entities (e.g., Student *Rahim* **enrolls in** Course *CCE-223*).
- **Relationship Set:** A collection of similar relationships among $n \ge 2$ entity sets $`E_1, E_2, \dots, E_n`$:

```math
R \subseteq \{ (e_1, e_2, \dots, e_n) \mid e_1 \in E_1, e_2 \in E_2, \dots, e_n \in E_n \}
```

### 4.2 Degree of a Relationship
- **Unary (Recursive, Degree 1):** An entity set related to itself (e.g., `Employee` *manages* `Employee`).
- **Binary (Degree 2):** Connects two entity sets (e.g., `Customer` *borrows* `Loan`) — most common.
- **Ternary (Degree 3):** Connects three entity sets simultaneously (e.g., `Supplier` *supplies* `Part` to `Project`).

### 4.3 Mapping Cardinality Ratios (Binary Relationships)
1. **One-to-One ($1:1$):** One entity in $A$ associates with at most one entity in $B$, and vice versa (e.g., `Person` — `Passport`, `Department` — `Dept_Head`).
2. **One-to-Many ($1:N$):** One entity in $A$ associates with many entities in $B$; each entity in $B$ associates with at most one in $A$ (e.g., `Department` — `Student`).
3. **Many-to-One ($N:1$):** Many entities in $A$ associate with at most one entity in $B$ (e.g., `Employee` — `Department`).
4. **Many-to-Many ($M:N$):** Many entities in $A$ associate with many entities in $B$, and vice versa (e.g., `Student` — `Course`, `Customer` — `Account`).

### 4.4 Participation Constraints (Total vs. Partial)

```
Total Participation (Double Line)           Partial Participation (Single Line)
┌──────────────┐       ╔══════════╗         ┌──────────────┐       ┌──────────┐
│   Student    │=======║ Belongs  ║         │  Instructor  │───────│ Teaches  │
└──────────────┘       ╚══════════╝         └──────────────┘       └──────────┘
(Every student MUST belong to a Dept)       (An instructor MAY teach 0 courses)
```

- **Total Participation (Mandatory — Double Line `===`):** Every entity in the entity set **must** participate in at least one relationship instance.
- **Partial Participation (Optional — Single Line `---`):** Some entities in the entity set may **not** participate in any relationship instance.

---

## 5. Quick ER Diagram Symbol Reference

| ER Symbol | Represents |
|---|---|
| **Single Rectangle** | Strong Entity Set |
| **Double Rectangle** | Weak Entity Set |
| **Single Oval** | Simple / Single-Valued / Stored Attribute |
| **Double Oval** | Multi-Valued Attribute |
| **Dashed Oval** | Derived Attribute |
| **Underlined Text in Oval** | Primary Key Attribute |
| **Dashed Underline in Oval** | Discriminator (Partial Key of Weak Entity) |
| **Single Diamond** | Normal Relationship Set |
| **Double Diamond** | Identifying Relationship Set (for Weak Entity) |
| **Single Line / Double Line** | Partial / Total Participation |
