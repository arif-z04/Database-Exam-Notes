# Note 08: Event-Driven Architecture — Database Triggers & Auditing [Murad Sir]

> **Course:** CCE 223 / CCE 224 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Golam Md. Muradul Bashir: `CHAPTER 30_23-9-18.ppt` (Kevin Loney: *Oracle Complete Reference*), `Trigger part1.txt`, `Trigger part2.txt`, `Trigger part3.txt`, `Trigger part4.txt`  
> **Exam Coverage:** Final 2020 (Q5[B]), Final 2022 (Q6[A]), Final 2024 (Q3[A]), Sessional Final 2024 (Q3) — **100% Guaranteed Recurrence**

---

## 1. Core Theoretical Foundations

### 1.1 Trigger Definition & Architectural Concept [Murad Sir]
- **Definition:** A database trigger is a named PL/SQL or SQL procedural block that is stored in the database catalog and **automatically executed (fired)** by the DBMS engine whenever a specified database event occurs.
- **Triggers vs. Stored Procedures:**
  - *Stored Procedure:* Explicitly executed by an application program or user query via `EXEC procedure_name()`.
  - *Trigger:* Implicitly fired by the database kernel in response to DML operations (`INSERT`, `UPDATE`, `DELETE`) or system events.

---

### 1.2 System Privileges Required to Create Triggers [Murad Sir]
*(Final Exam 2020, Q5[B] — 3 Marks)*

To create and manage database triggers in Oracle:
1. **`CREATE TRIGGER` Privilege:** Required to create a trigger in the user's own schema.
2. **`CREATE ANY TRIGGER` Privilege:** Required to create triggers in other users' schemas.
3. **Table Alteration Privilege:** The user must either own the table or possess `ALTER` privilege or `ALTER ANY TABLE` system privilege on the target table.
4. **`RESOURCE` Role:** The `CREATE TRIGGER` privilege is part of the standard `RESOURCE` role provided with Oracle.

---

### 1.3 Classification & Typology of Triggers [Murad Sir]

```mermaid
graph TD
    Trigger["Database Triggers"]
    Timing["By Timing"]
    Level["By Level"]
    Event["By Event"]

    Timing --> Before["BEFORE Trigger<br>Fires prior to data write<br>(Validation, Coercion)"]
    Timing --> After["AFTER Trigger<br>Fires following data write<br>(Auditing, Logging)"]

    Level --> Row["Row-Level ('FOR EACH ROW')<br>Fires for every impacted row<br>Supports :NEW and :OLD"]
    Level --> Stmt["Statement-Level<br>Fires ONCE per SQL statement<br>(Table-wide restrictions)"]

    Event --> Ins["INSERT"]
    Event --> Upd["UPDATE [OF column]"]
    Event --> Del["DELETE"]

    Trigger --> Timing
    Trigger --> Level
    Trigger --> Event
```

---

### 1.4 Correlation Names / Pseudo-Records (`:NEW` and `:OLD`) [Murad Sir]
Inside **Row-Level Triggers** (`FOR EACH ROW`), the DBMS provides access to column values before and after the modification:

| Operation | `:OLD.column_name` | `:NEW.column_name` | Use Case |
|---|---|---|---|
| **`INSERT`** | `NULL` | Valid (Incoming value to be inserted) | Validating or modifying incoming data |
| **`UPDATE`** | Valid (Value before modification) | Valid (New value being written) | Capturing salary history audit trails |
| **`DELETE`** | Valid (Value of row being deleted) | `NULL` | Archiving deleted records |

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2022, Q6[A]] — Statement-Level BEFORE DELETE Trigger with Day & ID Verification [Murad Sir]
> **Question:** Give an example which shows a statement-level `BEFORE DELETE` trigger on the `BOOKSHELF` table. When a user attempts to delete a record from the `BOOKSHELF` table, this trigger is executed and checks two system conditions: that the day of the week is neither Friday nor Saturday, and that the Oracle username of the account performing the delete includes the student ID's 3rd and 4th digits equal to "02" in respect of PSTU ID management. **[7 Marks — Advanced Exam Question]**

**Complete Solution:**

```sql
CREATE OR REPLACE TRIGGER trg_bookshelf_bef_del_stmt
BEFORE DELETE ON BOOKSHELF
DECLARE
    v_day       VARCHAR2(20);
    v_user      VARCHAR2(50);
    v_faculty   VARCHAR2(2);
BEGIN
    -- 1. Extract the current day of the week in English
    v_day := TRIM(TO_CHAR(SYSDATE, 'DAY', 'NLS_DATE_LANGUAGE=ENGLISH'));
    
    -- 2. Extract current logged-in Oracle username
    v_user := USER;
    
    -- 3. Extract 3rd and 4th characters of the username (PSTU faculty code)
    v_faculty := SUBSTR(v_user, 3, 2);

    -- Condition 1: Check if today is Friday or Saturday (Weekend maintenance)
    IF v_day IN ('FRIDAY', 'SATURDAY') THEN
        RAISE_APPLICATION_ERROR(-20001, 
            'Deletion Rejected: Deletion from BOOKSHELF is prohibited on Friday and Saturday.');
    END IF;

    -- Condition 2: Check if user is from CSE Faculty (3rd and 4th digits must equal '02')
    IF v_faculty <> '02' OR LENGTH(v_user) < 4 THEN
        RAISE_APPLICATION_ERROR(-20002, 
            'Access Denied: Only PSTU CSE students (Faculty Code 02) are authorized to delete from BOOKSHELF.');
    END IF;
END;
/
```

**Technical Walkthrough:**
1. **Statement-Level:** Note the absence of `FOR EACH ROW`. This trigger fires **exactly once** before any delete statement begins touching table rows.
2. `USER` function returns the Oracle schema account executing the query (e.g., `'2102027'`).
3. `SUBSTR(v_user, 3, 2)` extracts `'02'` (representing CSE faculty at PSTU).
4. `RAISE_APPLICATION_ERROR(error_num, message)` aborts the transaction cleanly, rolling back any partial deletion.

---

### [Final Exam 2024, Q3[A]] — Trigger Implementation in MySQL [Sobuz Sir & Murad Sir]
> **Question:** What is a trigger in MySQL? How do you implement it? **[4 Marks]**

**Answer:**
- **In MySQL:** A trigger is a named database object associated with a table that is activated when an `INSERT`, `UPDATE`, or `DELETE` statement occurs.
- **MySQL Implementation Syntax:**
  ```sql
  DELIMITER //

  CREATE TRIGGER trg_before_employee_insert
  BEFORE INSERT ON employee
  FOR EACH ROW
  BEGIN
      -- Enforce minimum base salary of 20000
      IF NEW.salary < 20000 THEN
          SET NEW.salary = 20000;
      END IF;
  END //

  DELIMITER ;
  ```
  *(Note: In MySQL, `NEW.column` and `OLD.column` do not use colons, and statements require `DELIMITER //` to allow internal semicolons).*

---

### [Sessional Final Exam 2024, Q3] — Salary Audit History Trigger [Murad Sir]
> **Question:** Write a trigger that automatically inserts a row into a table named `salary_audit` every time an instructor's salary is updated in the `instructor` table. The audit record should store: the instructor ID, old salary, new salary, and the date/time of the update. **[20 Marks]**

**Complete Solution:**

```sql
-- Step 1: Create the audit log table
CREATE TABLE salary_audit (
    audit_id        NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    instructor_id   VARCHAR2(5),
    old_salary      NUMBER(8, 2),
    new_salary      NUMBER(8, 2),
    change_datetime DATE
);

-- Step 2: Create the row-level AFTER UPDATE trigger
CREATE OR REPLACE TRIGGER trg_salary_audit
AFTER UPDATE OF salary ON instructor
FOR EACH ROW
BEGIN
    INSERT INTO salary_audit (
        instructor_id,
        old_salary,
        new_salary,
        change_datetime
    ) VALUES (
        :OLD.ID,
        :OLD.salary,
        :NEW.salary,
        SYSDATE
    );
END;
/
```

---

### [From Prof. Murad Bashir's Lab Series: `Trigger part4.txt`] — BEFORE Trigger for Value Coercion [Murad Sir]
> **Scenario:** If an employee is inserted with salary $< 20000$, automatically coerce the salary to $20000$ before saving to disk.

```sql
CREATE OR REPLACE TRIGGER trg_before_employee_salary
BEFORE INSERT ON employee
FOR EACH ROW
BEGIN
    IF :NEW.salary < 20000 THEN
        :NEW.salary := 20000;
    END IF;
END;
/
```
*Why BEFORE is essential here:* An `AFTER` trigger cannot modify `:NEW` values because the row has already been persisted to disk blocks. Only a `BEFORE` trigger can intercept and modify incoming data in-flight.
