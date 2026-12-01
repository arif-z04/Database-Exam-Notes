# Note 02: Conceptual Modeling — Entity-Relationship (ER) Model, Attributes & Relationships [Murad Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Golam Md. Muradul Bashir: `Entity in Database 28-6-26.pptx`, `Attributes types with real example 28-6-26.pptx`, `Relationship and set with real example 28-6-26.pptx`, `Entity-Relationship Model vs Diagram 1-7-26.pptx`, `The cardinality ratio of a relationship can affect the placement of relationship attributes 8-9-26.pptx`, `Weak_Entity_Loan_Payment_Explanation 9-9-26.pptx`  
> - Prof. Dr. Md. Samsuzzaman: `Introduction to Database.pptx.pdf`  
> **Exam Coverage:** Final 2020 (Q4[A], Q6[A][i]), Final 2022 (Q1[C], Q6[B]), Final 2024 (Q1[C], Q4[A], Q5[B][a,b,c])

---

## 1. Core Theoretical Concepts

### 1.1 ER Model vs. ER Diagram [Murad Sir]
- **Entity-Relationship (ER) Model:** A high-level, abstract conceptual data model framework proposed by Peter Chen (1976) that perceives the real-world enterprise as a collection of basic objects (entities) and relationships among these objects.
- **Entity-Relationship Diagram (ERD):** The graphical representation and visual language used to depict the conceptual schema designed under the ER model.

---

### 1.2 Entities & Entity Sets [Murad Sir]
- **Entity:** An object or thing in the real world that is distinguishable from all other objects (e.g., a specific student named *Rahim*, a bank account *A-101*).
- **Entity Set:** A collection of all entities of the same type that share the same properties or attributes (e.g., the `STUDENT` entity set, the `INSTRUCTOR` entity set).

---

### 1.3 Comprehensive Taxonomy of Attribute Types [Murad Sir]

```mermaid
classDiagram
    class Attribute {
        +Scalar or Component Structure
        +Single or Multiple Values
        +Stored vs Dynamically Computed
    }
    Attribute <|-- Simple_vs_Composite
    Attribute <|-- SingleValued_vs_MultiValued
    Attribute <|-- Stored_vs_Derived
    Attribute <|-- Key_Attribute

    class Simple_vs_Composite {
        Simple: Atomic indivisible (Age, Salary)
        Composite: Sub-divided into components (Name, Address)
    }
    class SingleValued_vs_MultiValued {
        Single-Valued: Exactly one value per entity (DOB, RegNo)
        Multi-Valued: Set of multiple values (Phone, Degrees)
    }
    class Stored_vs_Derived {
        Stored: Physically saved on disk (Date_of_Birth)
        Derived: Calculated on-the-fly (Age = CurrentDate - DOB)
    }
    class Key_Attribute {
        Underlined: Uniquely identifies entity (Student_ID)
    }
```

1. **Simple vs. Composite Attributes:**
   - **Simple (Atomic):** Cannot be divided into smaller sub-components. *Example:* `Salary`, `Gender`.
   - **Composite:** Can be divided into smaller sub-parts that represent more basic attributes with independent meanings. *Example:* `Name` $\to$ (`First_Name`, `Middle_Name`, `Last_Name`); `Address` $\to$ (`Street`, `City`, `State`, `Postal_Code`).
2. **Single-Valued vs. Multi-Valued Attributes:**
   - **Single-Valued:** Has only a single scalar value for a particular entity instance. *Example:* `Student_ID`, `Date_of_Birth`.
   - **Multi-Valued:** May have a set or collection of values for the same entity instance. Represented in ER diagrams by a **Double Oval**. *Example:* `Phone_Number` (a person can have home, work, mobile numbers), `College_Degree` (B.Sc., M.Sc.).
3. **Stored vs. Derived Attributes:**
   - **Stored:** Base attributes whose values are physically stored and persisted in the database. *Example:* `Date_of_Birth`.
   - **Derived:** Attributes whose values are not stored physically, but dynamically computed from stored attributes or system state. Represented in ER diagrams by a **Dashed Oval**. *Example:* `Age` is derived via $`\text{Current\_Date} - \text{Date\_of\_Birth}`$; `Total_Score` derived from sum of exam marks.
4. **Key Attributes:**
   - Attributes whose values are distinct for each individual entity in an entity set, uniquely identifying it. Represented by **Underlined Text**. *Example:* `Student_ID`, `National_ID`.

---

### 1.4 Relationships, Mapping Cardinalities & Participation [Murad Sir]

1. **Relationship Set:** A mathematical relation among $n \ge 2$ entities:

```math
R \subseteq \{ (e_1, e_2, \dots, e_n) \mid e_1 \in E_1, e_2 \in E_2, \dots, e_n \in E_n \}
```
2. **Degree of Relationship:**
   - **Unary (Recursive):** An entity set related to itself (e.g., `Employee` *manages* `Employee`).
   - **Binary (Degree 2):** Two entity sets related (e.g., `Student` *enrolls in* `Course`).
   - **Ternary (Degree 3):** Three entity sets participating simultaneously.
3. **Mapping Cardinality Ratios (Binary):**
   - **One-to-One ($1:1$):** An entity in A is associated with at most one entity in B, and vice versa.
   - **One-to-Many ($1:N$):** An entity in A is associated with any number of entities in B; an entity in B is associated with at most one entity in A.
   - **Many-to-One ($N:1$):** Many entities in A associate with at most one entity in B.
   - **Many-to-Many ($M:N$):** An entity in A is associated with many entities in B, and vice versa.
4. **Participation Constraints:**
   - **Total Participation (Mandatory):** Every entity in the entity set **must** participate in at least one relationship instance. Represented by a **Double Line**.
   - **Partial Participation (Optional):** Some entities in the entity set may not participate in any relationship instance. Represented by a **Single Line**.

---

### 1.5 Advanced Structural Rule: Placement of Relationship Attributes [Murad Sir]
*(From Prof. Murad Bashir's lecture: `The cardinality ratio of a relationship can affect the placement of relationship attributes 8-9-26.pptx`)*

- **Theoretical Principle:** Where should a descriptive attribute (e.g., `access_date`, `date_hired`, `grade`) be placed?
- **In $1:1$ or $1:N$ Relationships:**
  - Descriptive attributes of $1:1$ or $1:N$ relationship sets can be **migrated directly into one of the participating entity sets** without causing any data redundancy or anomalies.
  - In a $1:N$ relationship, the attribute can be placed in the entity set on the **"Many"** side.
  - *Example:* For `Customer` $1 \longleftrightarrow N$ `Account`, the descriptive attribute `access_date` can be placed directly as an attribute of the `Account` entity.
- **In $M:N$ Relationships:**
  - Descriptive attributes **CANNOT** be moved to either participating entity set without causing gross data redundancy or severe insertion/update anomalies!
  - Descriptive attributes **MUST be placed directly on the Relationship Set** itself.
  - *Example:* `Student` $M \longleftrightarrow N$ `Course`. The attribute `Grade` depends on *both* which student and which course. Placing `Grade` in `Student` duplicates student data for every course; placing it in `Course` duplicates course data for every student. It **must** reside on the `Enrolls` relationship set.

---

### 1.6 Weak Entity Sets (Deep Architectural Analysis) [Murad Sir]
*(From Prof. Murad Bashir's lecture: `Weak_Entity_Loan_Payment_Explanation 9-9-26.pptx`)*

```mermaid
flowchart LR
    L["Loan<br>[Owner Entity]<br><u>loan_number</u>, amount"] === IDR{{"Loan-Payment<br>[Identifying Rel]"}}
    IDR === P[["Payment<br>[Weak Entity]<br>- - payment_number - -<br>payment_date, payment_amount"]]
```

1. **Definition:** An entity set that does not possess sufficient attributes to form a primary key of its own is called a **Weak Entity Set**. Conversely, an entity set with a primary key is a **Strong Entity Set**.
2. **Identifying / Owner Entity Set:** The strong entity set upon whose existence the weak entity set depends.
3. **Identifying Relationship:** The relationship linking the weak entity set to its owner entity set (represented by a **Double Diamond**).
4. **Discriminator (Partial Key):** The attribute subset of a weak entity set that distinguishes among all entities that depend on the same owner entity. Represented by a **Dashed Underline**.
5. **Primary Key Formulation:**

```math
\text{Primary Key of Weak Entity} = [\text{Primary Key of Owner Entity}] \cup [\text{Discriminator}]
```
6. **Case Study (Loan–Payment System):**
   - **Strong Entity:** `Loan` with primary key `loan_number`.
   - **Weak Entity:** `Payment` with discriminator `payment_number`.
   - **Identifying Relationship:** `Loan-Payment`.
   - **Primary Key of Payment:** `(loan_number, payment_number)`.
   - **Why Payment is Weak:** A `payment_number` (e.g., Payment #1, #2, #3) is not globally unique. Loan 1001 has payments 1, 2, 3; Loan 1002 also has payments 1, 2. A payment cannot be identified without knowing its corresponding loan.

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2020 Q4[A], 2022 Q6[B], 2024 Q4[A]] — Attribute Types with Real Examples [Murad Sir]
> **Question:** Describe the various types of attributes with neat sketching and appropriate real-world examples. **[7 Marks — Invariant Question appearing every year]**

**Answer:**

```
1. Simple vs Composite:
   ┌──────────────────────┐         ┌─────────────┐
   │       Student        │─────────│ First_Name  │
   │  ┌────────────────┐  │         ├─────────────┤
   │  │    Name (C)    │──┼─────────│ Middle_Name │
   │  └────────────────┘  │         ├─────────────┤
   │       Age (S)        │         │  Last_Name  │
   └──────────────────────┘         └─────────────┘

2. Single vs Multi-valued:
   ┌──────────────────────┐         ╔═════════════╗
   │       Student        │─────────║ Phone_No(M) ║
   │      DOB (Single)    │         ╚═════════════╝
   └──────────────────────┘

3. Stored vs Derived:
   ┌──────────────────────┐         ┌ - - - - - - ┐
   │       Student        │─────────  Age (D)     
   │    DOB (Stored)      │         └ - - - - - - ┘
   └──────────────────────┘
```

Consider a real-world **University Student Database** entity `Student`:

1. **Simple Attribute:**
   - *Definition:* An atomic value that cannot be split into smaller sub-components.
   - *Example:* `CGPA = 3.85`, `Gender = 'Male'`.
2. **Composite Attribute:**
   - *Definition:* An attribute that can be logically subdivided into smaller component attributes.
   - *Example:* `Student_Name` decomposed into (`First_Name`, `Middle_Name`, `Last_Name`); `Address` decomposed into (`House_No`, `Street`, `City`, `Postal_Code`).
3. **Single-Valued Attribute:**
   - *Definition:* Holds exactly one scalar value for a given student.
   - *Example:* `Date_of_Birth`, `Registration_Number`.
4. **Multi-Valued Attribute (Represented by Double Oval):**
   - *Definition:* May hold multiple distinct values for the same student.
   - *Example:* `Phone_Number` (Student has multiple mobile numbers), `Hobbies` ('Chess', 'Coding').
5. **Stored Attribute:**
   - *Definition:* Persisted physically in database storage blocks.
   - *Example:* `Date_of_Birth = '2004-05-15'`.
6. **Derived Attribute (Represented by Dashed Oval):**
   - *Definition:* Computed dynamically from other stored attributes; not stored physically.
   - *Example:* `Age` computed as $`\text{Floor}((\text{CURRENT\_DATE} - \text{DOB}) / 365.25)`$.
7. **Key Attribute (Represented by Underline):**
   - *Definition:* Uniquely identifies each student entity in the entity set.
   - *Example:* `Student_ID = '2302027'`.

---

### [Final Exam 2020, Q6[A][i]] — Relationships & Participation Constraints [Murad Sir]
> **Question:** Define relationship and relationship set. Specify the total and partial participation in the database management system. **[4 Marks]**

**Answer:**
1. **Relationship:** An association among two or more distinct entities. For instance, student *Rahim* is associated with course *CCE 223* via an enrollment relationship.
2. **Relationship Set:** A set of relationships of the same type. Formally:

```math
R \subseteq \{ (e_1, e_2, \dots, e_n) \mid e_1 \in E_1, e_2 \in E_2, \dots, e_n \in E_n \}
```
3. **Total vs. Partial Participation:**

```
Total Participation (Double Line)         Partial Participation (Single Line)
┌──────────────┐      ╔══════════╗        ┌──────────────┐      ┌──────────┐
│   Student    │======║ Enrolls  ║        │  Instructor  │──────│ Teaches  │
└──────────────┘      ╚══════════╝        └──────────────┘      └──────────┘
(Every student must enroll in >= 1 course) (An instructor may teach 0 courses)
```

- **Total Participation (Mandatory):**
  - Every entity in the entity set must participate in at least one relationship instance in $R$.
  - *Example:* Every `Student` must be enrolled in at least one `Department`. In ER diagrams, represented by a **Double Line** between entity and relationship.
- **Partial Participation (Optional):**
  - Some entities in the entity set may not participate in any relationship instance in $R$.
  - *Example:* An `Instructor` may be on research leave and teach zero courses (`Teaches` relationship). Represented by a **Single Line**.

---

### [Final Exam 2024, Q5[B]] — Entity Concepts, Strong vs. Weak Entities & Entity Identification [Murad Sir]
> **Question:**  
> a) What is an entity in a database? Give two examples. **[2 Marks]**  
> b) Differentiate between strong entity and weak entity with example diagrams. **[3 Marks]**  
> c) Identify the entities from the following description: *"A university keeps records of Students, Courses, and Teachers. Each student enrolls in multiple courses, and each course is taught by one teacher."* **[2 Marks]**

**Answer:**

#### a) Entity Definition & Examples:
An **entity** is a real-world object, person, place, event, or concept that is distinguishable from all other objects and about which data is captured.
- *Example 1:* A specific student entity: $\text{Student}(\text{ID: '2302027'}, \text{Name: 'Tanvir'}, \text{Dept: 'CCE'})$.
- *Example 2:* A specific course entity: $`\text{Course}(\text{Course\_ID: 'CCE 223'}, \text{Title: 'Database Systems'}, \text{Credits: 3})`$.

#### b) Strong Entity vs. Weak Entity:

| Aspect | Strong Entity Set | Weak Entity Set |
|---|---|---|
| **Primary Key** | Has its own independent Primary Key formed from its own attributes. | Lacks a primary key; possesses only a Partial Key / Discriminator. |
| **Existence Dependency** | Independent existence; does not depend on other entities. | Existence-dependent on an Owner / Identifying strong entity set. |
| **Diagram Notation** | Represented by a **Single Rectangle**. | Represented by a **Double Rectangle**. |
| **Relationship** | Connects via normal relationship (Single Diamond). | Connects to owner via Identifying Relationship (**Double Diamond**). |
| **Primary Key Composition** | Simple or composite key of its own. | $[\text{Owner Primary Key}] \cup [\text{Discriminator}]$ |

```
               Strong Entity                         Weak Entity
            ┌──────────────────┐                 ╔══════════════════╗
            │       Loan       │                 ║     Payment      ║
            ├──────────────────┤                 ╠══════════════════╣
            │ <u>loan_number</u>    │                 │ - -payment_no- - │
            │ amount           │                 │ payment_amount   │
            └─────────┬────────┘                 ╚═════════╦════════╝
                      │                                    ║
                      │          ╔══════════════╗          ║
                      └──────────║ Loan-Payment ║══════════╝
                                 ╚══════════════╝
                            Identifying Relationship
```

#### c) Entity Identification from Description:
From the text: *"A university keeps records of Students, Courses, and Teachers. Each student enrolls in multiple courses, and each course is taught by one teacher."*
- **Entities Identified:**
  1. **`Student`** (Attributes: `Student_ID`, `Student_Name`)
  2. **`Course`** (Attributes: `Course_ID`, `Course_Title`, `Credits`)
  3. **`Teacher`** (Attributes: `Teacher_ID`, `Teacher_Name`, `Department`)
- **Relationships Identified:**
  - `Enrolls`: Many-to-Many ($M:N$) between `Student` and `Course`.
  - `Teaches`: One-to-Many ($1:N$) between `Teacher` and `Course` (each course taught by 1 teacher; a teacher can teach multiple courses).

---

### [Final Exam 2024, Q1[C]] — ER Diagram: Hospital Management System [Murad Sir & Sobuz Sir]
> **Question:** Propose an Entity-Relationship (ER) model for a Hospital Management System, clearly defining the entities, attributes, and relationships. **[3 Marks]**

**Answer:**

```mermaid
erDiagram
    PATIENT ||--o{ APPOINTMENT : books
    DOCTOR ||--o{ APPOINTMENT : examines
    DOCTOR ||--o{ ROOM : assigned
    PATIENT ||--o{ BILL : incurs

    PATIENT {
        string patient_id PK
        string name
        int age
        string gender
        string phone
    }

    DOCTOR {
        string doctor_id PK
        string name
        string specialization
        decimal consultation_fee
    }

    APPOINTMENT {
        string appointment_id PK
        date appointment_date
        time appointment_time
        string diagnosis
    }

    ROOM {
        int room_number PK
        string room_type
        decimal daily_rate
    }

    BILL {
        string bill_id PK
        decimal total_amount
        string payment_status
        date billing_date
    }
```

1. **Entities & Attributes:**
   - **`PATIENT`**: `patient_id` (PK), `name` (Composite: `first_name`, `last_name`), `age`, `gender`, `phone` (Multi-valued).
   - **`DOCTOR`**: `doctor_id` (PK), `name`, `specialization`, `consultation_fee`.
   - **`APPOINTMENT`**: `appointment_id` (PK), `appointment_date`, `appointment_time`, `diagnosis`.
   - **`ROOM`**: `room_number` (PK), `room_type`, `daily_rate`.
   - **`BILL`**: `bill_id` (PK), `total_amount`, `payment_status`, `billing_date`.
2. **Relationships & Cardinalities:**
   - `Books`: $1:N$ between `PATIENT` and `APPOINTMENT` (A patient can book multiple appointments; each appointment is for 1 patient).
   - `Examines`: $1:N$ between `DOCTOR` and `APPOINTMENT` (A doctor conducts many appointments; each appointment is handled by 1 doctor).
   - `Incurs`: $1:N$ between `PATIENT` and `BILL`.

---

### [Final Exam 2022, Q1[C]] — ER Diagram: 18th Batch Management System [Murad Sir]
> **Question:** Draw the ER diagram of your 18 batch management system. **[3 Marks]**

**Answer:**

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLS : participates
    COURSE ||--o{ ENROLLS : includes
    STUDENT }|--|| SECTION : belongs_to
    TEACHER ||--o{ COURSE : conducts

    STUDENT {
        string reg_no PK
        string student_name
        string session
        decimal cgpa
    }

    SECTION {
        string section_id PK
        string batch_name
        string classroom
    }

    COURSE {
        string course_code PK
        string course_title
        int credit_hours
    }

    TEACHER {
        string teacher_id PK
        string name
        string designation
    }

    ENROLLS {
        decimal mid_marks
        decimal final_marks
        string grade
    }
```

- **Entities:** `STUDENT` (18th Batch), `SECTION` (e.g., Section A/B), `COURSE` (e.g., CCE 223), `TEACHER`.
- **Relationships:**
  - `Belongs_To` ($N:1$): Many students belong to one 18th batch section.
  - `Enrolls` ($M:N$): Students enroll in courses. The descriptive attributes `mid_marks`, `final_marks`, and `grade` reside on the `ENROLLS` relationship set (following the $M:N$ attribute placement rule).
  - `Conducts` ($1:N$): A teacher conducts courses.
