# Murad Sir Note 03: Placement of Relationship Attributes & Weak Entity Sets (Loan–Payment)

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `The cardinality ratio of a relationship can affect the placement of relationship attributes 8-9-26.pptx`  
> - `Weak_Entity_Loan_Payment_Explanation 9-9-26.pptx`

---

## 1. How Cardinality Ratio Affects Placement of Relationship Attributes

*(Directly from `The cardinality ratio of a relationship can affect the placement of relationship attributes 8-9-26.pptx` — appeared verbatim in Final Exam 2023 Q6[A][a]!)*

A relationship set can have its own **descriptive attributes** (such as `access-date` on `depositor`, or `grade` on `enrolls`). Where that attribute should live in the ER model depends directly on the **cardinality ratio** of the relationship:

### 1.1 Case 1: One-to-One ($1:1$) Relationships
- Each entity in set $A$ relates to at most one entity in set $B$, and vice versa.
- **Placement Rule:** A descriptive attribute can be safely migrated onto **either** participating entity set ($A$ or $B$) without causing any redundancy.
- *Example:* `Employee` $1 \longleftrightarrow 1$ `Department` (`manages`, attribute `start_date`) $\implies$ `start_date` can be stored in either `Employee` or `Department`.

### 1.2 Case 2: One-to-Many ($1:N$) Relationships
- Suppose `depositor` is a **$1:N$ relationship** between `customer` (1-side) and `account` ($N$-side): one customer may have several accounts, **but** each account is held by **only one** customer.
- **Placement Rule:** The descriptive attribute `access-date` (when the customer last accessed the account) **can be placed directly on the "Many" ($N$) side (`account`)**, because every account belongs to only one customer!
- *Why NOT the $1$-side (`customer`)?* A customer can hold multiple accounts, so placing `access-date` on `customer` wouldn't tell you *which* account was accessed on that date!
- *(Designer's choice: The designer may still keep `access-date` on the `depositor` relationship diamond if they want to emphasize that the access happens at the point of interaction between customer and account.)*

### 1.3 Case 3: Many-to-Many ($M:N$) Relationships (Strict Rule!)
- Now consider the realistic case where `depositor` is an **$M:N$ relationship**: a customer can hold multiple accounts, **AND** a joint account can be held by multiple customers!
- **Placement Rule:** `access-date` **MUST stay on the `depositor` relationship set** — it **cannot** be placed on `customer` or on `account`!
- **Why?**
  - If `access-date` were placed on `account`, we could **not tell which customer** made the most recent access to a joint account!
  - If `access-date` were placed on `customer`, we could **not tell which account** that customer accessed!
- **Golden Rule:** *Whenever a descriptive attribute is determined by the **combination** of both participating entities (as in $M:N$), it **MUST** belong to the relationship set.*

| Cardinality Ratio | Where Can Descriptive Attribute Be Placed? | Example |
|---|---|---|
| **$1:1$** | Either entity set OR the relationship set | `Employee` — `Department` (`start_date`) |
| **$1:N$** | The **"Many" ($N$) side entity set** OR the relationship set | `Customer` $1:N$ `Account` $\to$ `access-date` on `Account` |
| **$M:N$** | **MUST remain on the relationship set** | `Customer` $M:N$ `Account` $\to$ `access-date` on `depositor` |

---

## 2. Weak Entity Sets — Complete Loan–Payment Analysis

*(Directly from `Weak_Entity_Loan_Payment_Explanation 9-9-26.pptx` — appeared in Final Exam 2023 Q5[B] & Final Exam 2024 Q5[B]!)*

### 2.1 Core Components of the Loan–Payment ER Diagram

```
     (loan-number)    (amount)                 (payment-number)  (payment-date)  (payment-amount)
     [solid underline]                         [dashed underline]
           \             /                            \                |                /
        ┌───────────────────┐       ╔══════════════╗      ╔═════════════════════════════════╗
        │       LOAN        │───1───║ Loan-Payment ║===N==║             PAYMENT             ║
        └───────────────────┘       ╚══════════════╝      ╚═════════════════════════════════╝
           (Strong Entity)          (Identifying Rel.)       (Weak Entity: Double Rectangle)
          [Single Rectangle]        [Double Diamond]        [Double Line = Total Participation]
```

1. **Strong (Owner) Entity — `Loan`:**
   - Has its own independent Primary Key: **`loan-number`** (shown with a **solid underline**).
   - Non-key attribute: `amount`.
   - Can be uniquely identified all by itself.
2. **Weak Entity — `Payment`:**
   - Represented by a **Double Rectangle**.
   - Does **NOT** have a complete Primary Key of its own.
   - **`payment-number`** is a **Discriminator (Partial Key)**, shown with a **dashed underline**.
   - Descriptive attributes: `payment-date`, `payment-amount`.
   - Becomes uniquely identifiable **only** when paired with its owner `Loan`.
3. **Identifying Relationship — `Loan-Payment`:**
   - Represented by a **Double Diamond**.
   - Connects the weak entity `Payment` (with **total participation / double line**) to its strong owner `Loan`.
   - Contributes the owner's Primary Key (`loan-number`) to identify each payment.

### 2.2 Composite Primary Key Formula for a Weak Entity

```math
\text{Primary Key of Weak Entity} = [\text{Primary Key of Owner Entity}] \cup [\text{Discriminator (Partial Key)}]
```

For `Payment`:
- Owner's Primary Key: `loan-number`
- Discriminator: `payment-number`
- **Full Composite Primary Key of `Payment`:** `(loan-number, payment-number)`

### 2.3 Concrete Numerical Example (From Murad Sir's Slide 7)
- Suppose **Loan 1001** has payments `1, 2, 3`.
- Suppose **Loan 1002** also has payments `1, 2`.
- Notice that `payment-number = 1` repeats across loans — it is **NOT** globally unique!
- Combining `loan-number` + `payment-number` yields globally unique composite keys:
  - `(1001, 1)`, `(1001, 2)`, `(1001, 3)`, `(1002, 1)`, `(1002, 2)`.

### 2.4 Strong Entity vs. Weak Entity Summary Table

| Feature | Strong Entity (`Loan`) | Weak Entity (`Payment`) |
|---|---|---|
| **Primary Key** | Independent PK (`loan-number`, solid underline) | Partial Key / Discriminator (`payment-number`, dashed underline) |
| **Existence** | Independent | Existence-dependent on Owner entity |
| **ER Box** | Single Rectangle | **Double Rectangle** |
| **Relationship** | Single Diamond | **Double Diamond** (Identifying Relationship) |
| **Participation** | Partial or Total | Always **Total Participation** (Double Line) |
| **Full Key** | Own Primary Key | `(Owner PK, Discriminator)` = `(loan-number, payment-number)` |
