# Murad Sir Note 06: PL/SQL Programming — Blocks, Variables, Control Structures & Cursors

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `PL-SQL -Procedural Language-SQL.pptx` & `PL-SQL -Procedural Language-SQL1.pptx`  
> - `PL-SQL Blocks & Variables.txt`  
> - `PL-SQL -Procedural Language-SQL  Implicit এবং Explicit Cursors6-8-26.pptx` & `.pdf`  
> - `Implicit Cursor-এর উদাহরণ 6-8-26.txt`  
> - `Implicit Cursor-Explicit Cursor-এর উদাহরণ 6-8-26.txt`  
> - `Implicit Cursor-Explicit Cursor 11-8-26.txt`

---

## 1. Introduction to PL/SQL Blocks & Variables

**PL/SQL (Procedural Language/SQL)** is Oracle's procedural extension to SQL that adds variables, `IF-THEN-ELSE` branching, loops, exception handling, and cursors directly inside the database.

### 1.1 Standard PL/SQL Block Structure
- Always enable screen output once per SQL*Plus session: **`SET SERVEROUTPUT ON;`**
- Every PL/SQL block has up to 3 sections (and ends with `/` on its own line in SQL*Plus):
  1. **`DECLARE`** *(Optional)* — declare variables, constants, cursors.
  2. **`BEGIN ... END;`** *(Mandatory)* — executable SQL & procedural logic.
  3. **`EXCEPTION`** *(Optional)* — runtime error handling (e.g., `NO_DATA_FOUND`).

```sql
SET SERVEROUTPUT ON;

DECLARE
    v_message VARCHAR2(50) := 'Hello World, Welcome to PL/SQL!';
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_message);
END;
/
```

### 1.2 Anchored Data Types (`%TYPE`) & `SELECT INTO`
Using **`TableName.ColumnName%TYPE`** automatically copies the exact data type and size of a table column—so your PL/SQL code never breaks if the column width later changes!

```sql
SET SERVEROUTPUT ON;

DECLARE
    v_emp_id   NUMBER := 101;
    v_salary   NUMBER(8, 2) := 55000.50;
    v_emp_name Employees1.NAME%TYPE; -- Copies NAME column's exact data type!
BEGIN
    SELECT NAME INTO v_emp_name
    FROM Employees1
    WHERE ID = v_emp_id;

    DBMS_OUTPUT.PUT_LINE('Employee Name: ' || v_emp_name || ' | Salary: ' || v_salary);
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee found with ID ' || v_emp_id);
END;
/
```

---

## 2. Control Structures: Conditional (`IF`) & Loops

### 2.1 Conditional Statements (`IF-THEN-ELSIF-ELSE`)
```sql
IF v_salary >= 60000 THEN
    DBMS_OUTPUT.PUT_LINE('Grade: Senior');
ELSIF v_salary >= 45000 THEN
    DBMS_OUTPUT.PUT_LINE('Grade: Mid-Level');
ELSE
    DBMS_OUTPUT.PUT_LINE('Grade: Junior');
END IF;
```

### 2.2 Three Types of Loops in PL/SQL
1. **Basic Loop (`LOOP ... EXIT WHEN ... END LOOP;`):**
   ```sql
   LOOP
       v_counter := v_counter + 1;
       DBMS_OUTPUT.PUT_LINE('Count: ' || v_counter);
       EXIT WHEN v_counter >= 5;
   END LOOP;
   ```
2. **While Loop (`WHILE condition LOOP ... END LOOP;`):**
   ```sql
   WHILE v_counter <= 5 LOOP
       DBMS_OUTPUT.PUT_LINE('Counter: ' || v_counter);
       v_counter := v_counter + 1;
   END LOOP;
   ```
3. **Numeric For Loop (`FOR i IN 1..5 LOOP ... END LOOP;`):**
   ```sql
   FOR i IN 1..5 LOOP
       DBMS_OUTPUT.PUT_LINE('Iteration: ' || i);
   END LOOP;
   ```

---

## 3. Cursors: Implicit vs. Explicit Cursors

A **Cursor** is a pointer to a private SQL work area (Context Area) in memory that holds the result set of a SQL statement so PL/SQL can inspect or process rows one by one.

```mermaid
graph TD
    C["PL/SQL Cursors"]
    Imp["Implicit Cursor (SQL%)<br>Auto-created by Oracle for DML & SELECT INTO<br>Attributes: SQL%FOUND, SQL%NOTFOUND, SQL%ROWCOUNT"]
    Exp["Explicit Cursor<br>Programmer-declared for Multi-Row SELECT<br>4 Steps: DECLARE -> OPEN -> FETCH -> CLOSE<br>(Or automated via Cursor FOR Loop!)"]

    C --> Imp
    C --> Exp
```

| Feature | Implicit Cursor (`SQL%`) | Explicit Cursor |
|---|---|---|
| **Created By** | Oracle **automatically** | Programmer **manually** in `DECLARE` |
| **Used For** | DML (`INSERT`, `UPDATE`, `DELETE`) & single-row `SELECT INTO` | Multi-row `SELECT` queries |
| **Control** | Oracle handles open/fetch/close automatically | Programmer controls `DECLARE` $\to$ `OPEN` $\to$ `FETCH` $\to$ `CLOSE` |
| **Key Attributes** | `SQL%FOUND`, `SQL%NOTFOUND`, `SQL%ROWCOUNT` | `c%FOUND`, `c%NOTFOUND`, `c%ROWCOUNT`, `c%ISOPEN` |

---

### 3.1 Implicit Cursor Lab Example (10% IT Salary Raise)
*(From `Implicit Cursor-Explicit Cursor 11-8-26.txt`)*

```sql
SET SERVEROUTPUT ON;

DECLARE
    v_rows_updated NUMBER;
BEGIN
    -- Give all IT department employees a 10% raise
    UPDATE Employees
    SET Salary = Salary + (Salary * 0.10)
    WHERE Department = 'IT';

    -- Inspect Oracle's automatic implicit cursor attributes
    IF SQL%FOUND THEN
        v_rows_updated := SQL%ROWCOUNT;
        DBMS_OUTPUT.PUT_LINE(v_rows_updated || ' IT employee(s) updated successfully.');
    ELSE
        DBMS_OUTPUT.PUT_LINE('No employees found in IT department.');
    END IF;

    COMMIT;
END;
/
```

---

### 3.2 Explicit Cursor Lab Example (4-Step Manual Lifecycle)
*(From `Implicit Cursor-Explicit Cursor 11-8-26.txt`)*

```sql
SET SERVEROUTPUT ON;

DECLARE
    -- Step 1: DECLARE cursor for multi-row SELECT
    CURSOR c_emp IS
        SELECT ID, Name, Salary
        FROM Employees
        WHERE Department = 'IT';

    v_id     Employees.ID%TYPE;
    v_name   Employees.Name%TYPE;
    v_salary Employees.Salary%TYPE;
BEGIN
    -- Step 2: OPEN cursor (executes query and populates active set)
    OPEN c_emp;

    LOOP
        -- Step 3: FETCH one row at a time into variables
        FETCH c_emp INTO v_id, v_name, v_salary;
        EXIT WHEN c_emp%NOTFOUND; -- Stop when no more rows remain

        DBMS_OUTPUT.PUT_LINE('ID: ' || v_id || ' | Name: ' || v_name || ' | Salary: ' || v_salary);
    END LOOP;

    -- Step 4: CLOSE cursor (releases memory)
    CLOSE c_emp;
END;
/
```
**Sample Output:**
```text
ID: 101 | Name: Rahim Islam | Salary: 55000
ID: 102 | Name: Karim Hassan | Salary: 55000
```

---

### 3.3 Modern Explicit Cursor with `FOR LOOP` (Recommended Pattern)
Oracle's **Cursor FOR Loop** automatically handles `OPEN`, record declaration, `FETCH`, `%NOTFOUND` exit, and `CLOSE`!

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR c_emp IS
        SELECT ID, Name, Salary FROM Employees;
BEGIN
    FOR emp_record IN c_emp LOOP
        DBMS_OUTPUT.PUT_LINE('Name: ' || emp_record.Name || ' - Salary: ' || emp_record.Salary);
    END LOOP;
END;
/
```
**Sample Output:**
```text
Name: Rahim Islam - Salary: 55000
Name: Karim Hassan - Salary: 55000
Name: Nusrat Jahan - Salary: 45000
Name: Tanvir Hossain - Salary: 40000
Name: Ayesha Siddiqua - Salary: 60000
```
