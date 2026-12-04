# Chapter 2: Introduction to the Relational Model (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 37 – 59 | **Style:** Easy vocabulary, everyday examples, visual diagrams, and GitHub-ready MathJax  

---

## 2.1 Structure of Relational Databases

The **Relational Model** is the most popular way to organize data in databases today because it is simple: **everything is stored in tables** (just like clean spreadsheets!).

### Everyday Vocabulary vs. Database Words

Look at this small `instructor` table from the textbook:

| `ID` | `name` | `dept_name` | `salary` |
|---|---|---|---|
| `10101` | Srinivasan | Comp. Sci. | 65000 |
| `12121` | Wu | Finance | 90000 |
| `15151` | Mozart | Music | 40000 |
| `22222` | Einstein | Physics | 95000 |

| Everyday Word | Formal Database Term | Meaning in Our Example |
|---|---|---|
| **Table** | **Relation** | The whole `instructor` table |
| **Row** | **Tuple** | One single teacher's record, e.g., `(22222, Einstein, Physics, 95000)` |
| **Column** | **Attribute** | One piece of info: `ID`, `name`, `dept_name`, or `salary` |
| **Table data right now** | **Relation Instance** | The 4 rows currently sitting inside the table |
| **Allowed values in a column** | **Domain** | All valid values for a column (e.g., `salary` must be a number $\ge 0$) |

### Four Important Rules of a Relational Table
1. **Atomic Domains (Indivisible Values):** Every cell holds **one single, indivisible value**—never a list of values crammed into one box.
   - *Good:* One cell stores `'Physics'`.
   - *Bad:* One cell stores `'01711-000111, 01819-222333'` (a list of two phone numbers in one cell).
2. **Null Values (`NULL`):** A special value that belongs to every domain and means **"unknown"** or **"does not exist"** (e.g., a student who has no phone number yet). *Try to avoid `NULL`s when possible because they complicate searches.*
3. **Order of Rows Does NOT Matter:** A table is mathematically a **set** of rows—shuffling the rows up or down does not change the table's meaning at all.
4. **No Duplicate Rows:** Because a relation is a set, two completely identical rows cannot exist in the same table.

---

## 2.2 Database Schema

Always keep **Schema** and **Instance** straight—think of a **variable type** vs. its **current value** in C++/Java:

- **Relation Schema:** The blueprint/header of one table (table name + column names), written like:
  - `instructor(ID, name, dept_name, salary)`
  - `department(dept_name, building, budget)`
- **Relation Instance:** The actual rows inside that table at one moment in time.
- **Database Schema:** The blueprint of **all** tables in the whole database.
- **Database Instance:** A snapshot of **all** actual data across all tables right now.

### Why Split Data into Multiple Tables?
Suppose we combined `instructor` and `department` into one giant table `inst_dept(ID, name, salary, dept_name, building, budget)`:
- Every Comp. Sci. teacher would repeat the exact same building (`Taylor`) and budget (`100000`) over and over!
- If the Comp. Sci. budget changes, we would have to edit every Comp. Sci. teacher's row (easy to miss one and create conflicting data!).
- Splitting them into two clean tables—`instructor` and `department`—keeps each fact in **one single place**.

### The Textbook's University Database Schema (Used Throughout the Book)
- `classroom(building, room_number, capacity)`
- `department(dept_name, building, budget)`
- `course(course_id, title, dept_name, credits)`
- `instructor(ID, name, dept_name, salary)`
- `section(course_id, sec_id, semester, year, building, room_number, time_slot_id)`
- `teaches(ID, course_id, sec_id, semester, year)`
- `student(ID, name, dept_name, tot_cred)`
- `takes(ID, course_id, sec_id, semester, year, grade)`
- `advisor(s_ID, i_ID)`
- `time_slot(time_slot_id, day, start_time, end_time)`
- `prereq(course_id, prereq_id)`

---

## 2.3 Keys

We need a reliable way to tell rows apart—even if two teachers have the exact same name! That is what **Keys** are for.

```mermaid
flowchart TD
    SK["Superkey<br>Any column(s) that uniquely identify a row<br>e.g. {ID}, {ID, name}, {ID, name, salary}"]
    CK["Candidate Key<br>Smallest (minimal) superkey — no extra columns<br>e.g. {ID} or {reg_no}"]
    PK["Primary Key<br>The ONE candidate key chosen as the main ID<br>e.g. {ID} (underlined in schema)"]
    FK["Foreign Key<br>Column in Table A pointing to Primary Key of Table B<br>e.g. instructor.dept_name -> department.dept_name"]

    SK -->|"Remove extra columns"| CK
    CK -->|"Designer picks ONE"| PK
    PK -.->|"Referenced by"| FK
```

### 1. Superkey
- A column (or group of columns) that **uniquely identifies every row** in a table.
- *Example in `instructor`:* `{ID}` is a superkey. `{ID, name}` is ALSO a superkey (adding `name` doesn't stop it from being unique).
- *Watch out:* `{name}` is **NOT** a superkey, because two different teachers could both be named `"Smith"` in the future! *(Keys are decided by real-world rules, NOT just by checking today's sample rows.)*

### 2. Candidate Key
- A **minimal superkey**—meaning if you drop even one column from it, it stops being unique.
- *Example:* `{ID}` is a candidate key, while `{ID, name}` is NOT (because you can drop `name` and `{ID}` is still unique!).

### 3. Primary Key
- The **one candidate key** chosen by the database designer to be the official main ID of the table.
- **Good habit:** Pick a key whose value **never or rarely changes** (an ID number is much better than an address or phone number).
- In written schemas, the Primary Key is **underlined** (and usually listed first), e.g., $`\text{instructor}(\underline{\text{ID}}, \text{name}, \text{dept\_name}, \text{salary})`$.

### 4. Foreign Key & Referential Integrity
- **Foreign Key Constraint:** A column (or set of columns) in Table 1 (**referencing relation**) whose values must match the **Primary Key** of Table 2 (**referenced relation**).
  - *Example:* `dept_name` in `instructor` is a foreign key referencing `department(dept_name)`. Every teacher's department **must actually exist** in the `department` table!
- **Referential Integrity Constraint (More General):** Requires that values in Table 1 appear in specified columns of Table 2—even if those columns in Table 2 are **not** the entire Primary Key.
  - *Textbook Example:* `section.time_slot_id` must exist in `time_slot.time_slot_id`, even though `time_slot`'s full Primary Key is `(time_slot_id, day, start_time)`.

---

## 2.4 Schema Diagrams

A **Schema Diagram** is a visual map of the whole database showing:
- **Boxes** = Tables (Relations)
- **Underlined column(s)** = Primary Key (PK)
- **Arrows (`-->`)** = Foreign Keys pointing from the child table to the parent table's Primary Key

```mermaid
erDiagram
    DEPARTMENT {
        string dept_name PK
        string building
        decimal budget
    }
    INSTRUCTOR {
        string ID PK
        string name
        string dept_name FK
        decimal salary
    }
    STUDENT {
        string ID PK
        string name
        string dept_name FK
        int tot_cred
    }
    COURSE {
        string course_id PK
        string title
        string dept_name FK
        int credits
    }
    ADVISOR {
        string s_ID PK, FK
        string i_ID FK
    }

    DEPARTMENT ||--o{ INSTRUCTOR : "employs"
    DEPARTMENT ||--o{ STUDENT : "enrolls"
    DEPARTMENT ||--o{ COURSE : "offers"
    STUDENT ||--o| ADVISOR : "s_ID"
    INSTRUCTOR ||--o{ ADVISOR : "i_ID"
```

*(Schema diagrams make it super easy to see how tables connect at a single glance!)*

---

## 2.5 Relational Query Languages

A **Query Language** is the language used to ask the database for information. Languages come in three flavors:

1. **Imperative:** You write step-by-step instructions changing variables/state (like loops in C/Java).
2. **Functional:** You pass tables into mathematical functions that return new tables (**Relational Algebra** is functional!).
3. **Declarative:** You just describe **what** result you want without saying **how** to compute it (**Tuple Relational Calculus**, **Domain Relational Calculus**, and **SQL**).

> **Pure vs. Real-World:** **Relational Algebra** is a *pure* mathematical language—short, clean, and the foundation that real-world **SQL** is built on!

---

## 2.6 The Relational Algebra

**Relational Algebra** is a toolkit of operations that take **1 or 2 tables as input** and always produce a **new table as output**. Because the output is always a table, you can chain operations together just like math formulas!

---

### 2.6.1 The Select Operation ($\sigma$) — *Picking Rows*
- **Symbol:** Lowercase Greek sigma ($\sigma$).
- **Job:** Filters **rows** that match a condition (called a *predicate*).
- **Allowed comparisons:** $=$, $\neq$, $<$, $\le$, $>$, $\ge$, combined with AND ($\land$), OR ($\lor$), NOT ($\neg$).
- **Example:** Find all instructors in the Physics department with salary > 90,000:

```math
\sigma_{\text{dept\_name} = \text{'Physics'} \;\land\; \text{salary} > 90000}(\text{instructor})
```

> **Easy Trick to Remember:** **S**elect ($\sigma$) slices **horizontal rows**.

---

### 2.6.2 The Project Operation ($\Pi$) — *Picking Columns*
- **Symbol:** Uppercase Greek pi ($\Pi$).
- **Job:** Keeps **only the columns** you list and drops the rest.
- **Important Bonus:** Because relations are sets, **duplicate rows are automatically removed**!
- **Example:** List only the `ID`, `name`, and `salary` of every instructor:

```math
\Pi_{\text{ID, name, salary}}(\text{instructor})
```

> **Easy Trick to Remember:** **P**roject ($\Pi$) picks **vertical columns**.

---

### 2.6.3 Composition of Relational Operations — *Chaining Steps*
Since every operation outputs a table, you can put one inside another!
- **Example:** Find the **names** of all instructors in the **Physics** department:
  1. First filter rows with $\sigma$ (Physics instructors).
  2. Then pick just the `name` column with $\Pi$.

```math
\Pi_{\text{name}}\left(\sigma_{\text{dept\_name} = \text{'Physics'}}(\text{instructor})\right)
```

---

### 2.6.4 The Cartesian-Product Operation ($\times$) — *Pairing Every Row with Every Row*
- **Symbol:** $\times$
- **Job:** Combines **every row** of Table 1 with **every row** of Table 2.
- If Table 1 has $m$ rows and Table 2 has $n$ rows, $`r_1 \times r_2`$ has $m \times n$ rows!
- **Same Column Name Rule:** If both `instructor` and `teaches` have a column called `ID`, we prefix the table name with a dot to avoid confusion: `instructor.ID` and `teaches.ID`.
- **Example:** Match each instructor with the courses they actually teach by filtering the Cartesian product:

```math
\sigma_{\text{instructor.ID} = \text{teaches.ID}}(\text{instructor} \times \text{teaches})
```

---

### 2.6.5 The Join Operation ($\bowtie$) — *Smart Shortcut for Combine + Filter*
Writing $\sigma_{\text{condition}}(r \times s)$ every time is long and tedious, so Relational Algebra gives us the **Join** operator ($\bowtie$):

1. **Theta-Join / Condition Join ($r \bowtie_\theta s$):** Combines $\times$ and $\sigma_\theta$ into one clean step!

```math
\text{instructor} \bowtie_{\text{instructor.ID} = \text{teaches.ID}} \text{teaches}
```

2. **Natural Join ($r \bowtie s$):** Automatically matches rows where **all identically named columns are equal**, and keeps only **one copy** of each common column (no duplicate `ID` column!).

```math
\text{instructor} \bowtie \text{teaches}
```

---

### 2.6.6 Set Operations ($\cup$, $\cap$, $-$)

Just like sets in high-school math!
1. **Union ($r \cup s$):** Rows in $r$, OR in $s$, OR in both (duplicates removed).
   - *Example:* Courses offered in Fall 2017 **or** Spring 2018:

```math
\Pi_{\text{course\_id}}\left(\sigma_{\text{semester}=\text{'Fall'} \land \text{year}=2017}(\text{section})\right)
\;\cup\;
\Pi_{\text{course\_id}}\left(\sigma_{\text{semester}=\text{'Spring'} \land \text{year}=2018}(\text{section})\right)
```

2. **Set Intersection ($r \cap s$):** Rows that appear in **both** $r$ and $s$.
   - *Example:* Courses offered in **both** Fall 2017 and Spring 2018.
   - *(Note: $r \cap s$ is equivalent to $r - (r - s)$.)*

3. **Set Difference ($r - s$):** Rows that are in $r$ **but NOT** in $s$.
   - *Example:* Courses offered in Fall 2017 **but not** in Spring 2018.

> **Two Strict Rules for $\cup$, $\cap$, and $-$ (Union Compatibility):**
> 1. Both tables must have the **exact same number of columns** (same *arity*).
> 2. Each matching pair of columns must have **compatible domains** (e.g., you cannot union `student_name` with `salary`!).

---

### 2.6.7 The Assignment Operation ($\leftarrow$) — *Temporary Variables*
- **Symbol:** $\leftarrow$
- **Job:** Saves an intermediate query result into a temporary name so long queries stay neat and readable—just like storing a value in a variable in Python or C!
- **Example:** Find courses offered in Fall 2017 but NOT in Spring 2018:

```math
\begin{aligned}
\text{Fall\_2017} &\leftarrow \Pi_{\text{course\_id}}\left(\sigma_{\text{semester}=\text{'Fall'} \land \text{year}=2017}(\text{section})\right) \\
\text{Spring\_2018} &\leftarrow \Pi_{\text{course\_id}}\left(\sigma_{\text{semester}=\text{'Spring'} \land \text{year}=2018}(\text{section})\right) \\
\text{Result} &= \text{Fall\_2017} - \text{Spring\_2018}
\end{aligned}
```

---

### 2.6.8 The Rename Operation ($\rho$) — *Giving Names to Results or Copies*
- **Symbol:** Lowercase Greek rho ($\rho$).
- **Job:** Gives a name to a query result—or renames a table and its columns.
- **Two forms:**
  1. Rename only the table: $\rho_{x}(E)$
  2. Rename the table AND all its columns: $`\rho_{x(A_1, A_2, \dots, A_n)}(E)`$
- **Why do we need it?** Whenever you have to **compare a table against itself**!
  - *Classic Example:* Find the **largest salary** in the university (compare every salary against another copy of `instructor` renamed to `d` to find all *non-maximum* salaries, then subtract them from all salaries!):

```math
\Pi_{\text{salary}}(\text{instructor}) \;-\; \Pi_{\text{instructor.salary}}\left(\sigma_{\text{instructor.salary} < \text{d.salary}}\left(\text{instructor} \times \rho_{d}(\text{instructor})\right)\right)
```

---

### 2.6.9 Equivalent Queries — *Same Answer, Smarter Speed!*
Often, **two different relational algebra expressions always produce the exact same answer** on every database. Look at these two ways to find courses taught by Physics instructors:

1. **Join first, filter later (Slower):**
```math
\sigma_{\text{dept\_name} = \text{'Physics'}}\left(\text{instructor} \bowtie_{\text{instructor.ID} = \text{teaches.ID}} \text{teaches}\right)
```

2. **Filter first, join later (Much Faster!):**
```math
\left(\sigma_{\text{dept\_name} = \text{'Physics'}}(\text{instructor})\right) \bowtie_{\text{instructor.ID} = \text{teaches.ID}} \text{teaches}
```

Both queries are **equivalent**, but #2 is vastly faster because it throws away all non-Physics teachers *before* doing the expensive join! This exact idea is how a DBMS **Query Optimizer** speeds up your SQL queries automatically.

---

## 2.7 Quick Revision Cheat Sheet

### Relational Algebra Operator Table

| Symbol | Name | Plain-English Meaning | Example |
|---|---|---|---|
| $\sigma_p(r)$ | **Select** | Filter **rows** matching condition $p$ | $\sigma_{\text{salary} > 50000}(\text{instructor})$ |
| $\Pi_A(r)$ | **Project** | Pick **columns** $A$ (removes duplicates) | $\Pi_{\text{ID, name}}(\text{instructor})$ |
| $r \times s$ | **Cartesian Product** | Pair every row of $r$ with every row of $s$ | $\text{instructor} \times \text{teaches}$ |
| $r \bowtie s$ | **Natural Join** | Match rows on common columns automatically | $\text{instructor} \bowtie \text{teaches}$ |
| $r \bowtie_\theta s$ | **Theta / Condition Join** | Join rows that satisfy custom condition $\theta$ | $`\text{instructor} \bowtie_{\text{instructor.ID}=\text{teaches.ID}} \text{teaches}`$ |
| $r \cup s$ | **Union** | Rows in $r$ OR $s$ *(must be union-compatible)* | $r \cup s$ |
| $r \cap s$ | **Intersection** | Rows in BOTH $r$ AND $s$ | $r \cap s$ |
| $r - s$ | **Set Difference** | Rows in $r$ but NOT in $s$ | $r - s$ |
| $\leftarrow$ | **Assignment** | Store intermediate result in a temporary variable | $\text{Temp} \leftarrow \sigma_p(r)$ |
| $\rho_x(E)$ | **Rename** | Give a new name $x$ to relation/expression $E$ | $\rho_d(\text{instructor})$ |

### Key Takeaways to Remember for Exams
- **Relation = Table**, **Tuple = Row**, **Attribute = Column**, **Domain = Allowed values** (must be **atomic**).
- **Schema** = fixed blueprint; **Instance** = live snapshot of rows today.
- **Superkey** (any unique set) $\supseteq$ **Candidate Key** (minimal unique set) $\supseteq$ **Primary Key** (the 1 chosen main key).
- **Foreign Key** links a child table to a parent table's Primary Key to guarantee **Referential Integrity**.
- **Select ($\sigma$)** filters **rows**; **Project ($\Pi$)** picks **columns** and removes duplicate rows.
- **Set operations ($\cup, \cap, -$)** require the **same number of columns** and **compatible domains**.
- **Equivalent queries** give the exact same result—filtering with $\sigma$ **before** joining ($\bowtie$) is the secret behind fast query optimization!
