# Note 10: Advanced SQL Analytics, Window Functions & PL/SQL Procedural Programming [Murad Sir]

> **Course:** CCE 223 / CCE 224 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Golam Md. Muradul Bashir: `Advance SQL Concepts.txt`, `Analytical-Window Functions.txt`, `PL-SQL Blocks & Variables.txt`, `Implicit Cursor-Explicit Cursor 11-8-26.txt`, `PL-SQL... Cursors6-8-26.pdf`  
> **Exam Coverage:** Sessional Final Exams (2021, 2024), Final Exam Advanced SQL Sub-questions

---

## 1. Advanced SQL Concepts [Murad Sir]

### 1.1 Organizational Self-Joins (Employee-Manager Hierarchy) [Murad Sir]
A self-join joins a relation with itself by aliasing it into two distinct roles:

```sql
-- Schema from Advance SQL Concepts.txt
CREATE TABLE EMPLOYEES (
    emp_id     NUMBER PRIMARY KEY,
    emp_name   VARCHAR2(50) NOT NULL,
    salary     NUMBER,
    dept_id    NUMBER,
    manager_id NUMBER
);

-- Find each employee alongside their direct manager's name
SELECT 
    e.emp_name AS Employee, 
    m.emp_name AS Manager
FROM EMPLOYEES e
LEFT JOIN EMPLOYEES m ON e.manager_id = m.emp_id;
```
*(Left Join ensures the CEO, who has `manager_id = NULL`, is not dropped from results).*

---

### 1.2 Set Operators in Oracle [Murad Sir]
- `UNION`: Combines distinct rows from both queries (removes duplicates, performs disk sort).
- `UNION ALL`: Combines rows without removing duplicates (faster, no sorting).
- `INTERSECT`: Returns rows common to both queries.
- `MINUS`: Returns rows in the first query that are not in the second query.

---

## 2. Analytical & Window Functions (SQL OLAP Operations) [Murad Sir]
*(From `Analytical-Window Functions.txt`)*

Window functions compute aggregate-like calculations over a specified set of table rows (a "window") without collapsing the rows into a single summary tuple!

```sql
SELECT 
    ID, 
    Name, 
    Department, 
    Salary,
    ROW_NUMBER() OVER (ORDER BY Salary DESC) AS Row_Num,
    RANK()       OVER (ORDER BY Salary DESC) AS Salary_Rank,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS Dense_Salary_Rank,
    LAG(Salary, 1) OVER (ORDER BY Salary DESC) AS Previous_Salary,
    DENSE_RANK() OVER (PARTITION BY Department ORDER BY Salary DESC) AS Dept_Rank
FROM Employees1;
```

### 2.1 The Critical Differences Between Ranking Functions [Murad Sir]

| Name | Salary | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` | Explanation |
|---|---|---|---|---|---|
| Sakib | 50000 | 1 | 1 | 1 | Highest salary |
| Jamal | 45000 | 2 | 2 | 2 | Second |
| Hasan | 40000 | 3 | 3 | 3 | Third |
| Karim | 35000 | 4 | 4 | 4 | Fourth |
| Rahim | 35000 | 5 | 4 | 4 | Duplicate tie! |
| Rony  | 20000 | 6 | **6** | **5** | Note: `RANK` skips to 6; `DENSE_RANK` assigns 5! |

- **`ROW_NUMBER()`:** Strictly assigns consecutive integers ($1, 2, 3, 4, 5, 6$) regardless of ties.
- **`RANK()`:** Assigns identical rank to ties, but **leaves gaps** in subsequent ranks ($1, 2, 3, 4, 4, \mathbf{6}$).
- **`DENSE_RANK()`:** Assigns identical rank to ties, but **leaves NO gaps** ($1, 2, 3, 4, 4, \mathbf{5}$).
- **`LAG(column, n)`:** Accesses the value of `column` $n$ rows prior to the current row within the window (calculating differences without self-joins).

---

## 3. Procedural SQL (PL/SQL) Programming [Murad Sir]

### 3.1 PL/SQL Block Structure [Murad Sir]
```sql
SET SERVEROUTPUT ON;

DECLARE
    -- Variable declaration with anchored type %TYPE
    v_emp_name   EMPLOYEES.emp_name%TYPE;
    v_salary     EMPLOYEES.salary%TYPE;
BEGIN
    SELECT emp_name, salary INTO v_emp_name, v_salary
    FROM EMPLOYEES
    WHERE emp_id = 101;

    DBMS_OUTPUT.PUT_LINE('Employee: ' || v_emp_name || ' | Salary: ' || v_salary);

    -- Conditional structure
    IF v_salary > 40000 THEN
        DBMS_OUTPUT.PUT_LINE('Category: Senior Level');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Category: Junior Level');
    END IF;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: Employee does not exist.');
END;
/
```

### 3.2 Iterative Control Structures (Loops in PL/SQL) [Murad Sir]
1. **Basic Loop:**
   ```sql
   LOOP
       v_counter := v_counter + 1;
       EXIT WHEN v_counter > 5;
   END LOOP;
   ```
2. **While Loop:**
   ```sql
   WHILE v_counter <= 5 LOOP
       DBMS_OUTPUT.PUT_LINE('Counter: ' || v_counter);
       v_counter := v_counter + 1;
   END LOOP;
   ```
3. **Numeric For Loop:**
   ```sql
   FOR i IN 1..5 LOOP
       DBMS_OUTPUT.PUT_LINE('Iteration: ' || i);
   END LOOP;
   ```

---

## 4. Cursor Management: Implicit vs. Explicit Cursors [Murad Sir]

```mermaid
graph TD
    Cursor["Cursors in PL/SQL"]
    Implicit["Implicit Cursor (SQL%)<br>Automatically created for DML & SELECT INTO<br>Attributes: SQL%FOUND, SQL%ROWCOUNT"]
    Explicit["Explicit Cursor<br>Programmer declared for multi-row queries<br>Lifecycle: DECLARE -> OPEN -> FETCH -> CLOSE"]

    Cursor --> Implicit
    Cursor --> Explicit
```

---

### 4.1 Implicit Cursors & Attribute Verification [Murad Sir]
*(From `Implicit Cursor-Explicit Cursor 11-8-26.txt`)*

When any DML statement (`UPDATE`, `DELETE`, `INSERT`) executes, Oracle automatically opens an internal cursor accessible via `SQL%`:

```sql
SET SERVEROUTPUT ON;

DECLARE
    v_rows_updated NUMBER;
BEGIN
    -- Increment salaries of IT Department by 10%
    UPDATE Employees 
    SET salary = salary * 1.10 
    WHERE department = 'IT';

    -- Check implicit cursor attributes
    IF SQL%FOUND THEN
        v_rows_updated := SQL%ROWCOUNT;
        DBMS_OUTPUT.PUT_LINE('Success: ' || v_rows_updated || ' IT employees received salary increment.');
        COMMIT;
    ELSE
        DBMS_OUTPUT.PUT_LINE('Notice: No employees found in IT department.');
    END IF;
END;
/
```
- `SQL%FOUND`: Returns `TRUE` if at least 1 row was updated.
- `SQL%ROWCOUNT`: Returns the exact number of impacted rows.

---

### 4.2 Explicit Cursors: Lifecycle & Multi-Row Fetching [Murad Sir]
When a `SELECT` statement returns multiple rows, an explicit cursor must be declared:

```sql
SET SERVEROUTPUT ON;

DECLARE
    -- 1. Declare the cursor
    CURSOR c_emp IS 
        SELECT emp_id, emp_name, salary 
        FROM EMPLOYEES 
        WHERE salary > 30000;
        
    v_id     EMPLOYEES.emp_id%TYPE;
    v_name   EMPLOYEES.emp_name%TYPE;
    v_sal    EMPLOYEES.salary%TYPE;
BEGIN
    -- 2. Open the cursor (allocates memory, populates active set)
    OPEN c_emp;
    
    LOOP
        -- 3. Fetch row into variables
        FETCH c_emp INTO v_id, v_name, v_sal;
        EXIT WHEN c_emp%NOTFOUND; -- Terminate when all rows consumed
        
        DBMS_OUTPUT.PUT_LINE('ID: ' || v_id || ' | Name: ' || v_name || ' | Salary: ' || v_sal);
    END LOOP;
    
    -- 4. Close the cursor (releases memory)
    CLOSE c_emp;
END;
/
```

---

### 4.3 Cursor FOR Loops (The Best-Practice Pattern) [Murad Sir]
Oracle provides an automated Cursor FOR Loop that eliminates the manual `OPEN`, `FETCH`, `%NOTFOUND` check, and `CLOSE`:

```sql
SET SERVEROUTPUT ON;

BEGIN
    -- Oracle automatically opens, fetches record-by-record, and closes cursor!
    FOR emp_rec IN (SELECT emp_id, emp_name, salary FROM EMPLOYEES WHERE salary > 30000) LOOP
        DBMS_OUTPUT.PUT_LINE('ID: ' || emp_rec.emp_id || ' | Name: ' || emp_rec.emp_name);
    END LOOP;
END;
/
```
