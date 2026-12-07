# Murad Sir Note 07: Database Triggers & Oracle Chapter 30 (Kevin Loney)

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `CHAPTER 30_23-9-18.ppt` (*Oracle: The Complete Reference*, Chapter 30 — Triggers)  
> - `Trigger part1.txt`, `Trigger part2.txt`, `Trigger part3.txt`, `Trigger part4.txt`

---

## 1. Core Trigger Theory & System Privileges (`CHAPTER 30_23-9-18.ppt`)

### 1.1 What Is a Database Trigger?
- A **Trigger** is a named PL/SQL block stored in the database that **fires automatically (implicitly)** whenever a specified DML event (`INSERT`, `UPDATE`, `DELETE`) occurs on a table.
- **Timing:**
  - **`BEFORE` Trigger:** Executes *before* the DML write hits the table (ideal for validation, rejecting illegal actions, or auto-fixing `:NEW` values).
  - **`AFTER` Trigger:** Executes *after* the DML write succeeds (ideal for audit logging).
- **Level:**
  - **Row-Level (`FOR EACH ROW`):** Fires once for every impacted row; gives access to **`:OLD`** and **`:NEW`** record values.
  - **Statement-Level (no `FOR EACH ROW`):** Fires **once per SQL statement** regardless of how many rows are affected (ideal for day-of-week or user-ID security restrictions).

### 1.2 `:OLD` vs. `:NEW` Availability Matrix
| DML Event | `:OLD` Available? | `:NEW` Available? |
|---|---|---|
| **`INSERT`** | No (`NULL`) | **Yes** (newly inserted row) |
| **`UPDATE`** | **Yes** (value before update) | **Yes** (value after update) |
| **`DELETE`** | **Yes** (deleted row) | No (`NULL`) |

### 1.3 Required System Privileges to Create, Alter, Enable & Disable Triggers
*(Verbatim from `CHAPTER 30_23-9-18.ppt` — Final Exam 2020 Q5[B]!)*

1. **Table Alteration Requirement:** To create a trigger on a table, you must be able to alter that table:
   - Own the table, **OR** hold `ALTER` privilege on the table, **OR** hold `ALTER ANY TABLE` system privilege.
2. **Trigger Creation Privileges:**
   - **`CREATE TRIGGER`** system privilege — create triggers in your **own schema** *(included in Oracle's standard **`RESOURCE`** role)*.
   - **`CREATE ANY TRIGGER`** system privilege — create triggers in **another user's schema**.
3. **Altering / Enabling / Disabling Triggers:**
   - Must own the trigger or hold `ALTER ANY TRIGGER` system privilege.
   - Or enable/disable via `ALTER TABLE`:
     ```sql
     ALTER TRIGGER trg_student_insert DISABLE;
     ALTER TRIGGER trg_student_insert ENABLE;
     ALTER TABLE BOOKSHELF DISABLE ALL TRIGGERS;
     ```

---

## 2. Murad Sir's 4-Part Practical Trigger Lab (`Trigger part1–4.txt`)

### 2.1 Part 1 — `AFTER INSERT` Audit Trigger (`Trigger part1.txt`)
Automatically logs every newly inserted `student` into `student_log`:
```sql
CREATE TABLE student (
    student_id NUMBER,
    name       VARCHAR2(50),
    age        NUMBER
);

CREATE TABLE student_log (
    student_id NUMBER,
    name       VARCHAR2(50),
    log_date   DATE
);

CREATE OR REPLACE TRIGGER trg_student_insert
AFTER INSERT ON student
FOR EACH ROW
BEGIN
    INSERT INTO student_log
    VALUES (:NEW.student_id, :NEW.name, SYSDATE);
END;
/

-- Test:
INSERT INTO student VALUES (102, 'Rahim', 75);
SELECT * FROM student_log;  -- Automatically contains (102, 'Rahim', today)!
```

### 2.2 Part 2 — `AFTER UPDATE OF salary` Audit Trigger (`Trigger part2.txt`)
Records `:OLD.salary` and `:NEW.salary` whenever an employee's salary is updated:
```sql
CREATE TABLE employee (
    emp_id NUMBER,
    name   VARCHAR2(50),
    salary NUMBER
);

CREATE TABLE salary_log (
    emp_id      NUMBER,
    old_salary  NUMBER,
    new_salary  NUMBER,
    change_date DATE
);

CREATE OR REPLACE TRIGGER trg_salary_update
AFTER UPDATE OF salary ON employee
FOR EACH ROW
BEGIN
    INSERT INTO salary_log
    VALUES (:OLD.emp_id, :OLD.salary, :NEW.salary, SYSDATE);
END;
/

-- Test:
UPDATE employee SET salary = 50000 WHERE emp_id = 101;
SELECT * FROM salary_log;
```

### 2.3 Part 3 — `BEFORE DELETE` Audit Trigger (`Trigger part3.txt`)
Logs deleted employee data (`:NEW` does not exist on `DELETE`, so `new_salary` is stored as `NULL`):
```sql
CREATE OR REPLACE TRIGGER trg_employee_delete
BEFORE DELETE ON employee
FOR EACH ROW
BEGIN
    INSERT INTO salary_log
    VALUES (:OLD.emp_id, :OLD.salary, NULL, SYSDATE);
END;
/

DELETE FROM employee WHERE emp_id = 101;
SELECT * FROM salary_log;
```

### 2.4 Part 4 — `BEFORE INSERT` Value-Coercion Trigger (`Trigger part4.txt`)
If someone inserts an employee with `salary < 20000`, automatically bump `:NEW.salary` up to `20000` *before* saving to disk!
```sql
CREATE OR REPLACE TRIGGER trg_before_employee
BEFORE INSERT ON employee
FOR EACH ROW
BEGIN
    IF :NEW.salary < 20000 THEN
        :NEW.salary := 20000;
    END IF;
END;
/

-- Test: User inserts 15000 -> BEFORE trigger coerces it to 20000!
INSERT INTO employee VALUES (106, 'Rony', 15000);
SELECT * FROM employee WHERE emp_id = 106;
-- Output: (106, 'Rony', 20000)
```

---

## 3. Chapter 30 Textbook Triggers on `BOOKSHELF` (`CHAPTER 30_23-9-18.ppt`)

### 3.1 Combined `BEFORE INSERT OR UPDATE OF Rating` Audit Trigger
Uses Oracle's built-in **`INSERTING`** and **`UPDATING`** predicates to handle multiple events in one trigger:
```sql
CREATE TABLE BOOKSHELF_AUDIT (
    Title        VARCHAR2(100),
    Publisher    VARCHAR2(20),
    CategoryName VARCHAR2(20),
    Old_Rating   VARCHAR2(2),
    New_Rating   VARCHAR2(2),
    Audit_Date   DATE
);

CREATE OR REPLACE TRIGGER BOOKSHELF_BEF_UPD_INS_ROW
BEFORE INSERT OR UPDATE OF Rating ON BOOKSHELF
FOR EACH ROW
BEGIN
    IF INSERTING THEN
        INSERT INTO BOOKSHELF_AUDIT
            (Title, Publisher, CategoryName, Old_Rating, New_Rating, Audit_Date)
        VALUES
            (:NEW.Title, :NEW.Publisher, :NEW.CategoryName, NULL, :NEW.Rating, SYSDATE);
    ELSE
        -- UPDATING Rating
        INSERT INTO BOOKSHELF_AUDIT
            (Title, Publisher, CategoryName, Old_Rating, New_Rating, Audit_Date)
        VALUES
            (:OLD.Title, :OLD.Publisher, :OLD.CategoryName, :OLD.Rating, :NEW.Rating, SYSDATE);
    END IF;
END;
/
```

### 3.2 Statement-Level `BEFORE DELETE` Security Trigger on `BOOKSHELF`
*(Classic PSTU Exam Pattern — Final Exam 2022 Q6[A]!)*
Blocks deletion on weekends (Friday/Saturday) OR by non-authorized users (e.g., PSTU CSE students whose 3rd & 4th ID digits = `'02'`):
```sql
CREATE OR REPLACE TRIGGER BOOKSHELF_BEF_DEL_STMT
BEFORE DELETE ON BOOKSHELF
-- Statement-level (NO "FOR EACH ROW")
BEGIN
    IF TRIM(UPPER(TO_CHAR(SYSDATE, 'DAY'))) IN ('FRIDAY', 'SATURDAY') THEN
        RAISE_APPLICATION_ERROR(-20001, 'Deletes on BOOKSHELF are blocked on Friday and Saturday.');
    END IF;

    IF SUBSTR(USER, 3, 2) <> '02' THEN
        RAISE_APPLICATION_ERROR(-20002, 'Only PSTU CSE accounts (digits 3-4 = 02) may delete.');
    END IF;
END;
/
```
