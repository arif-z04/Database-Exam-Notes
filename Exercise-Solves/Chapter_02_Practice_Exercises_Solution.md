# Chapter 2: Introduction to the Relational Model — Practice Exercises Solutions

> **Textbook:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, and S. Sudarshan  
> **Chapter:** Chapter 2 — *Introduction to the Relational Model* (Practice Exercises 2.1 – 2.9, Pages 60–61)  
> **Easy Chapter Note:** [Chapter_02_Introduction_to_the_Relational_Model.md](file:///home/noir/Documents/GITHUB_REPOS/Database-Exam-Notes/Note/books/Chapter_02_Introduction_to_the_Relational_Model.md)

---

### Reference Schemas Used in Chapter 2 Practice Exercises

**Figure 2.17 — Employee Database:**
- `employee(person_name, street, city)` *(Note: Exercise 2.8 assumes an `ID` attribute: `employee(ID, person_name, street, city)` and `works(ID, company_name, salary)`.)*
- `works(person_name, company_name, salary)`
- `company(company_name, city)`

**Figure 2.18 — Bank Database:**
- `branch(branch_name, branch_city, assets)`
- `customer(ID, customer_name, customer_street, customer_city)`
- `loan(loan_number, branch_name, amount)`
- `borrower(ID, loan_number)`
- `account(account_number, branch_name, balance)`
- `depositor(ID, account_number)`

---

## Practice Exercise 2.1
> **Question:** Consider the employee database of Figure 2.17. What are the appropriate primary keys?

**Solution:**

Assuming `person_name` uniquely identifies each employee and `company_name` uniquely identifies each company in this schema:

1. **`employee`:** $`\underline{\text{person\_name}}`$
   - *(Note: In real-world systems where two employees can share the same name, an artificial unique `ID` attribute is preferred.)*
2. **`works`:**
   - **If each employee works for at most one company:** $`\underline{\text{person\_name}}`$
   - **If an employee can work for multiple companies simultaneously:** $`(\underline{\text{person\_name, company\_name}})`$
3. **`company`:** $`\underline{\text{company\_name}}`$

---

## Practice Exercise 2.2
> **Question:** Consider the foreign-key constraint from the `dept_name` attribute of `instructor` to the `department` relation. Give examples of inserts and deletes to these relations that can cause a violation of the foreign-key constraint.

**Solution:**

The foreign-key constraint requires that every non-null `dept_name` appearing in `instructor` (referencing/child relation) must match an existing `dept_name` in `department` (referenced/parent relation).

1. **Insert Violation (into `instructor`):**
   - Inserting the tuple `('99101', 'Dr. Hasan', 'Robotics', 82000)` into `instructor` when `'Robotics'` does **not** exist in the `department` relation.
   - *Why it violates:* The new `instructor` row references a nonexistent department.
   - *(Note: Inserting into `department` can never violate this foreign-key constraint.)*

2. **Delete Violation (from `department`):**
   - Deleting the tuple `('Physics', 'Watson', 70000)` from `department` while at least one instructor (such as Einstein, `ID = '22222'`) still has `dept_name = 'Physics'` in `instructor`.
   - *Why it violates:* Deleting the parent department leaves orphaned `instructor` tuples referencing a nonexistent department (unless `ON DELETE CASCADE` or `ON DELETE SET NULL` is specified).
   - *(Note: Deleting from `instructor` can never violate this foreign-key constraint.)*

---

## Practice Exercise 2.3
> **Question:** Consider the `time_slot` relation. Given that a particular time slot can meet more than once in a week, explain why `day` and `start_time` are part of the primary key of this relation, while `end_time` is not.

**Solution:**

Recall the schema: $`\text{time\_slot}(\underline{\text{time\_slot\_id, day, start\_time}}, \text{end\_time})`$.

1. **Why `day` must be in the Primary Key:**
   - A single time slot (e.g., `time_slot_id = 'A'`) typically meets on **multiple days** of the week (e.g., Monday, Wednesday, and Friday). Therefore, `time_slot_id` alone repeats across rows and cannot uniquely identify a tuple.
2. **Why `start_time` must be in the Primary Key:**
   - A single time slot might even meet **more than once on the same day** (for example, a lecture at 9:00 AM and a lab/recitation at 2:00 PM on Monday). Therefore, `(time_slot_id, day)` alone could still repeat.
3. **Why `end_time` is NOT part of the Primary Key:**
   - A single time slot cannot legitimately have **two different meetings starting on the exact same `day` at the exact same `start_time`** with two different `end_time` values (those sessions would completely overlap!).
   - Thus, `(time_slot_id, day, start_time)` already uniquely identifies every tuple in `time_slot`. Because a Primary Key must be a **minimal superkey (candidate key)**, adding `end_time` would make the key unnecessarily large (non-minimal).

---

## Practice Exercise 2.4
> **Question:** In the instance of `instructor` shown in Figure 2.1, no two instructors have the same name. From this, can we conclude that `name` can be used as a superkey (or primary key) of `instructor`?

**Solution:**

**No.**

- Whether an attribute is a superkey or primary key is a property of the **relation schema**—it must hold across **all possible valid instances** of the database (past, present, and future), based on real-world enterprise rules, **not** just one particular snapshot/instance.
- Even though no two instructors happen to share the same name in Figure 2.1 right now, nothing prevents the university from hiring two different instructors with the exact same name (e.g., two people named `"John Smith"`) in the future.
- Therefore, `name` is **not** a valid superkey or primary key for `instructor`.

---

## Practice Exercise 2.5
> **Question:** What is the result of first performing the Cartesian product of `student` and `advisor`, and then performing a selection operation on the result with the predicate `s_id = ID`? (Using the symbolic notation of relational algebra, this query can be written as $`\sigma_{\text{s\_id}=\text{ID}}(\text{student} \times \text{advisor})`$).

**Solution:**

- **Step 1 (`student × advisor`):** Forms every possible pair combining each row of `student(ID, name, dept_name, tot_cred)` with each row of `advisor(s_id, i_id)`.
- **Step 2 ($`\sigma_{\text{s\_id}=\text{ID}}`$):** Filters out all mismatched pairs, keeping **only** those combined tuples where the student's `ID` equals `advisor.s_id`.
- **Resulting Relation:**
  - **Schema:** `(ID, name, dept_name, tot_cred, s_id, i_id)` *(Note: both `ID` and `s_id` remain in the output with equal values because Cartesian product + select does not drop columns).*
  - **Contents:** One tuple for each student **who has an advisor**, containing all of that student's attributes together with their advisor's instructor ID (`i_id`).
  - **Edge Cases:** Students who do **not** have an advisor in the `advisor` table are **excluded** from the result. If a student had multiple advisors, that student would appear once per advisor.

---

## Practice Exercise 2.6
> **Question:** Consider the employee database of Figure 2.17. Give an expression in the relational algebra to express each of the following queries:  
> a. Find the name of each employee who lives in city `"Miami"`.  
> b. Find the name of each employee whose salary is greater than \$100000.  
> c. Find the name of each employee who lives in `"Miami"` and whose salary is greater than \$100000.

**Solution:**

#### a. Name of each employee who lives in city `"Miami"`

```math
\Pi_{\text{person\_name}}\left(\sigma_{\text{city} = \text{'Miami'}}(\text{employee})\right)
```

#### b. Name of each employee whose salary is greater than \$100,000

```math
\Pi_{\text{person\_name}}\left(\sigma_{\text{salary} > 100000}(\text{works})\right)
```

#### c. Name of each employee who lives in `"Miami"` and whose salary is greater than \$100,000

```math
\Pi_{\text{person\_name}}\left(\sigma_{\text{city} = \text{'Miami'} \;\land\; \text{salary} > 100000}(\text{employee} \bowtie \text{works})\right)
```

*(Equivalent alternative using Set Intersection:)*

```math
\Pi_{\text{person\_name}}\left(\sigma_{\text{city} = \text{'Miami'}}(\text{employee})\right)
\;\cap\;
\Pi_{\text{person\_name}}\left(\sigma_{\text{salary} > 100000}(\text{works})\right)
```

---

## Practice Exercise 2.7
> **Question:** Consider the bank database of Figure 2.18. Give an expression in the relational algebra for each of the following queries:  
> a. Find the name of each branch located in `"Chicago"`.  
> b. Find the ID of each borrower who has a loan in branch `"Downtown"`.

**Solution:**

#### a. Name of each branch located in `"Chicago"`

```math
\Pi_{\text{branch\_name}}\left(\sigma_{\text{branch\_city} = \text{'Chicago'}}(\text{branch})\right)
```

#### b. ID of each borrower who has a loan in branch `"Downtown"`

```math
\Pi_{\text{ID}}\left(\sigma_{\text{branch\_name} = \text{'Downtown'}}(\text{borrower} \bowtie \text{loan})\right)
```

*(Equivalent optimized form—filter `loan` before joining:)*

```math
\Pi_{\text{ID}}\left(\text{borrower} \bowtie \sigma_{\text{branch\_name} = \text{'Downtown'}}(\text{loan})\right)
```

---

## Practice Exercise 2.8
> **Question:** Consider the employee database of Figure 2.17. Give an expression in the relational algebra to express each of the following queries:  
> a. Find the ID and name of each employee who does not work for `"BigBank"`.  
> b. Find the ID and name of each employee who earns at least as much as every employee in the database.

> **Textbook Schema Note:** Exercise 2.8 asks for `ID` and `person_name` (corresponding to the updated 7th-edition schema `employee(ID, person_name, street, city)` and `works(ID, company_name, salary)`). If your instructor uses Figure 2.17 without `ID`, simply replace `ID, person_name` with `person_name`.

**Solution:**

#### a. ID and name of each employee who does NOT work for `"BigBank"`

```math
\begin{aligned}
\text{All\_Emp} &\leftarrow \Pi_{\text{ID, person\_name}}(\text{employee}) \\
\text{BigBank\_Emp} &\leftarrow \Pi_{\text{ID, person\_name}}\left(\sigma_{\text{company\_name} = \text{'BigBank'}}(\text{employee} \bowtie \text{works})\right) \\
\text{Result} &= \text{All\_Emp} - \text{BigBank\_Emp}
\end{aligned}
```

*Why Set Difference (`-`) instead of `company_name != 'BigBank'`?*
- Using `All_Emp - BigBank_Emp` accurately includes employees who are currently **unemployed** (not in `works`) AND properly excludes employees who work for **both** `"BigBank"` and another company.

#### b. ID and name of each employee who earns at least as much as every employee in the database (Maximum Salary)

*Idea:* Find every employee who earns **strictly less** than *at least one* other employee (using Rename $\rho_d(\text{works})$ to compare `works` against itself), and subtract them from all employees in `works`:

```math
\begin{aligned}
\text{Not\_Max\_IDs} &\leftarrow \Pi_{\text{works.ID}}\left(\sigma_{\text{works.salary} < \text{d.salary}}\left(\text{works} \times \rho_{d}(\text{works})\right)\right) \\
\text{Max\_IDs} &\leftarrow \Pi_{\text{ID}}(\text{works}) - \text{Not\_Max\_IDs} \\
\text{Result} &= \Pi_{\text{ID, person\_name}}(\text{employee} \bowtie \text{Max\_IDs})
\end{aligned}
```

*(Note: If multiple employees tie for the highest salary, none of them appears in `Not_Max_IDs`, so **all** top earners are correctly returned!)*

---

## Practice Exercise 2.9
> **Question:** Given the definition of the division operator $\div$:  
> a. Write a relational algebra expression using the division operator to find the IDs of all students who have taken all Comp. Sci. courses.  
> b. Show how to write the above query in relational algebra, without using division.

**Solution:**

#### a. Using the Division Operator ($\div$)

1. Project `takes` onto `(ID, course_id)` to get all `(student, course)` pairs actually taken.
2. Select all `course_id`s from `course` where `dept_name = 'Comp. Sci.'`.
3. Divide the first relation by the second:

```math
\Pi_{\text{ID, course\_id}}(\text{takes}) \;\div\; \Pi_{\text{course\_id}}\left(\sigma_{\text{dept\_name} = \text{'Comp. Sci.'}}(\text{course})\right)
```

---

#### b. Rewriting Without Using Division (Using Only $\Pi, \sigma, \times, -$)

**Intuition in 3 Simple Steps:**
1. Build the **"ideal wish list"**: pair every student `ID` with **every** Comp. Sci. course ($`T_1 \times S_{\text{cs}}`$).
2. **Subtract** the `(ID, course_id)` pairs that students actually took $\implies$ what remains are the **missing** Comp. Sci. courses for each student!
3. Take all student `ID`s and **subtract** every student who is missing at least one Comp. Sci. course $\implies$ only students who took **ALL** Comp. Sci. courses remain!

```math
\begin{aligned}
R_{\text{taken}} &\leftarrow \Pi_{\text{ID, course\_id}}(\text{takes}) \\
S_{\text{cs}} &\leftarrow \Pi_{\text{course\_id}}\left(\sigma_{\text{dept\_name} = \text{'Comp. Sci.'}}(\text{course})\right) \\
T_1 &\leftarrow \Pi_{\text{ID}}(R_{\text{taken}}) \\
\text{Missing\_Pairs} &\leftarrow (T_1 \times S_{\text{cs}}) - R_{\text{taken}} \\
\text{Incomplete\_Students} &\leftarrow \Pi_{\text{ID}}(\text{Missing\_Pairs}) \\
\text{Result} &= T_1 - \text{Incomplete\_Students}
\end{aligned}
```

**Single Combined Expression (General Definition of Division $r \div s$):**

```math
\Pi_{\text{ID}}(R_{\text{taken}}) \;-\; \Pi_{\text{ID}}\left(\left(\Pi_{\text{ID}}(R_{\text{taken}}) \times S_{\text{cs}}\right) - R_{\text{taken}}\right)
```

In general, for any $r(R)$ and $s(S)$ with $S \subseteq R$:

```math
r \div s \;=\; \Pi_{R - S}(r) \;-\; \Pi_{R - S}\left(\left(\Pi_{R - S}(r) \times s\right) - \Pi_{R - S, S}(r)\right)
```

This proves that division ($\div$) is a **derived operator** expressible purely in terms of the fundamental relational algebra operations ($\Pi, \times, -$).
