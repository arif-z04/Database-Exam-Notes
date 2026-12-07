# Murad Sir Note 05: Advanced SQL Concepts & Analytical / Window Functions

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `Advance SQL Concepts.txt`  
> - `Analytical-Window Functions.txt`  
> - `Core RDBMS & SQL 21-7-26.pptx` (Slides 6–12)

---

## 1. Advanced SQL Concepts (`Advance SQL Concepts.txt`)

### 1.1 Lab Schema & Sample Data
```sql
CREATE TABLE DEPARTMENTS (
    dept_id   NUMBER PRIMARY KEY,
    dept_name VARCHAR2(50) NOT NULL
);

CREATE TABLE EMPLOYEES (
    emp_id     NUMBER PRIMARY KEY,
    emp_name   VARCHAR2(50) NOT NULL,
    salary     NUMBER(10, 2),
    dept_id    NUMBER,
    manager_id NUMBER,
    CONSTRAINT fk_department FOREIGN KEY (dept_id)    REFERENCES DEPARTMENTS(dept_id),
    CONSTRAINT fk_manager    FOREIGN KEY (manager_id) REFERENCES EMPLOYEES(emp_id)
);

-- Departments
INSERT INTO DEPARTMENTS VALUES (10, 'Administration');
INSERT INTO DEPARTMENTS VALUES (20, 'Software Engineering');
INSERT INTO DEPARTMENTS VALUES (30, 'Finance & Accounting');
INSERT INTO DEPARTMENTS VALUES (40, 'Human Resources');
INSERT INTO DEPARTMENTS VALUES (50, 'Marketing');

-- Employees (Self-referencing manager hierarchy)
INSERT INTO EMPLOYEES VALUES (101, 'Rahim Chowdhury', 120000.00, 10, NULL); -- CEO
INSERT INTO EMPLOYEES VALUES (102, 'Karim Hasan',      85000.00, 20, 101);  -- Lead
INSERT INTO EMPLOYEES VALUES (103, 'Nusrat Jahan',     75000.00, 30, 101);  -- Accounts Head
INSERT INTO EMPLOYEES VALUES (104, 'Tanvir Ahmed',     45000.00, 20, 102);  -- Junior Dev
INSERT INTO EMPLOYEES VALUES (105, 'Sultana Razia',    50000.00, 40, 101);  -- HR Executive
COMMIT;
```

---

### 1.2 Subqueries (Query Inside a Query)
Find employees earning **more than the average salary**:
```sql
SELECT emp_id, emp_name, salary
FROM EMPLOYEES
WHERE salary > (SELECT AVG(salary) FROM EMPLOYEES);
```

### 1.3 Joins (Inner, Outer & Self-Join)
1. **INNER JOIN** (only employees with a matching department):
   ```sql
   SELECT e.emp_name, d.dept_name
   FROM EMPLOYEES e
   INNER JOIN DEPARTMENTS d ON e.dept_id = d.dept_id;
   ```
2. **LEFT OUTER JOIN** (keeps all employees even if `dept_id` is `NULL`):
   ```sql
   SELECT e.emp_name, d.dept_name
   FROM EMPLOYEES e
   LEFT OUTER JOIN DEPARTMENTS d ON e.dept_id = d.dept_id;
   ```
3. **SELF JOIN** (Employee–Manager hierarchy by joining `EMPLOYEES` with itself!):
   ```sql
   SELECT e.emp_name AS Employee, m.emp_name AS Manager
   FROM EMPLOYEES e
   LEFT JOIN EMPLOYEES m ON e.manager_id = m.emp_id;
   ```
   *(Using `LEFT JOIN` ensures the CEO `Rahim Chowdhury` with `manager_id = NULL` still appears!)*

### 1.4 Set Operators (`UNION`, `UNION ALL`, `INTERSECT`, `MINUS`)
```sql
-- Employees in Department 20 OR Department 30 (removes duplicates)
SELECT emp_name, salary FROM EMPLOYEES WHERE dept_id = 20
UNION
SELECT emp_name, salary FROM EMPLOYEES WHERE dept_id = 30;
```
- `UNION`: Combines distinct rows from both queries.
- `UNION ALL`: Combines all rows without removing duplicates (faster).
- `INTERSECT`: Returns rows common to both queries.
- `MINUS` *(Oracle)*: Returns rows in the first query that are not in the second.

### 1.5 Group Functions (`GROUP BY`)
Count employees and sum salaries **per department**:
```sql
SELECT dept_id,
       COUNT(emp_id) AS Total_Employees,
       SUM(salary)   AS Total_Salary
FROM EMPLOYEES
GROUP BY dept_id;
```

### 1.6 Views (`CREATE VIEW`)
Create a reusable virtual table of high-earning employees (`salary > 50000`):
```sql
CREATE VIEW high_salary_emp AS
SELECT emp_id, emp_name, salary
FROM EMPLOYEES
WHERE salary > 50000;

-- Query the view like a normal table
SELECT * FROM high_salary_emp;
```

---

## 2. Analytical / Window Functions (`Analytical-Window Functions.txt`)

**Window Functions** calculate rankings, running totals, or comparisons across a "window" of rows using `OVER (...)` **without collapsing rows** like `GROUP BY` does!

### 2.1 Lab Table (`Employees1`)
```sql
CREATE TABLE Employees1 (
    ID         NUMBER(5) PRIMARY KEY,
    NAME       VARCHAR2(50) NOT NULL,
    DEPARTMENT VARCHAR2(30),
    SALARY     NUMBER(10, 2)
);

INSERT INTO Employees1 VALUES (101, 'Rahim Islam',     'IT',      50000);
INSERT INTO Employees1 VALUES (102, 'Karim Hassan',    'IT',      50000);
INSERT INTO Employees1 VALUES (103, 'Nusrat Jahan',    'HR',      45000);
INSERT INTO Employees1 VALUES (104, 'Tanvir Hossain',  'HR',      40000);
INSERT INTO Employees1 VALUES (105, 'Ayesha Siddiqua', 'Finance', 60000);
COMMIT;
```

### 2.2 Comparing `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, and `LAG()`

```sql
-- 1. ROW_NUMBER(): Strictly sequential integers (1, 2, 3, 4, 5) ignoring ties
SELECT ID, Name, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC) AS Row_Num
FROM Employees1;

-- 2. RANK(): Ties get same rank, then SKIPS the next number (1, 2, 2, 4, 5)
SELECT ID, Name, Salary,
       RANK() OVER (ORDER BY Salary DESC) AS Salary_Rank
FROM Employees1;

-- 3. DENSE_RANK(): Ties get same rank, NO GAPS (1, 2, 2, 3, 4)
SELECT ID, Name, Salary,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS Dense_Salary_Rank
FROM Employees1;

-- 4. LAG(col, 1): Peeks at the PREVIOUS row's salary (without a self-join!)
SELECT Name, Salary,
       LAG(Salary, 1) OVER (ORDER BY Salary DESC) AS Previous_Salary
FROM Employees1;
```

#### Exact Output Comparison (On `Employees1` Above)

| `ID` | `NAME` | `SALARY` | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` | `LAG(Salary, 1)` |
|---|---|---|---|---|---|---|
| 105 | Ayesha Siddiqua | 60000 | 1 | 1 | 1 | `NULL` |
| 101 | Rahim Islam | 50000 | 2 | **2** | **2** | 60000 |
| 102 | Karim Hassan | 50000 | 3 | **2** | **2** | 50000 |
| 103 | Nusrat Jahan | 45000 | 4 | **4** *(gap!)* | **3** *(no gap!)* | 50000 |
| 104 | Tanvir Hossain | 40000 | 5 | 5 | 4 | 45000 |

### 2.3 Department-Wise Ranking with `PARTITION BY`
Restarts ranking independently inside **each department**:
```sql
SELECT ID, Name, Department, Salary,
       DENSE_RANK() OVER (PARTITION BY Department ORDER BY Salary DESC) AS Dept_Rank
FROM Employees1;
```
**Output:**
| `ID` | `NAME` | `DEPARTMENT` | `SALARY` | `DEPT_RANK` |
|---|---|---|---|---|
| 105 | Ayesha Siddiqua | Finance | 60000 | 1 |
| 103 | Nusrat Jahan | HR | 45000 | 1 |
| 104 | Tanvir Hossain | HR | 40000 | 2 |
| 101 | Rahim Islam | IT | 50000 | 1 |
| 102 | Karim Hassan | IT | 50000 | 1 |
