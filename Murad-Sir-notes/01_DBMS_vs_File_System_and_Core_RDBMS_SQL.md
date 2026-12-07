# Murad Sir Note 01: DBMS vs. File System, Core RDBMS & Oracle SQL Sublanguages

> **Instructor:** Prof. Golam Md. Muradul Bashir ("Murad Sir")  
> **Source Files Covered:**  
> - `DBMS vs File System 2-7-26.pptx`  
> - `Core RDBMS & SQL 21-7-26.pptx`  
> - `oracle practice 21-7-26.pptx`  
> - `DDL.txt`, `DML.txt`, `DCL.txt`, `DTL.txt`, `Tables.txt`  
> - `ওরাকল (Oracle) প্রজেক্ট.pptx`

---

## 1. DBMS vs. File-Based System (10-Point Comparison)

*(Directly from `DBMS vs File System 2-7-26.pptx`)*

| # | Dimension | DBMS (Database Management System) | File-Based System |
|---|---|---|---|
| **1** | **Data Storage** | Stored in a single **centralized database** (e.g., all student records in one DB). | Stored in **separate files** (e.g., `students.txt`, `results.txt`, `fees.txt`). |
| **2** | **Data Management** | Managed by specialized DBMS software (**Oracle, MySQL, PostgreSQL**). | Managed manually via individual files (`.txt`, `.xlsx`, `.csv`) without a DBMS. |
| **3** | **Data Redundancy** | **Minimizes duplicate data** (a student's address is stored once). | **High duplication** (same student's address repeated across multiple files). |
| **4** | **Data Consistency** | **Consistent:** Updating a student's phone number updates it everywhere. | **Inconsistent:** Updating one file while forgetting another causes conflicts. |
| **5** | **Multi-User Access** | **Concurrent access:** Teachers and office staff update records simultaneously. | **Limited:** One person editing an Excel/text file locks out others. |
| **6** | **Security** | Strong **authentication & RBAC** (e.g., only DBA/admin can delete records). | **Weak:** Anyone with file access can edit or delete data. |
| **7** | **Backup & Recovery** | **Automatic** backup and crash recovery built into the DBMS. | **Manual:** Users must remember to copy files to another drive. |
| **8** | **Data Sharing** | Easy to share across departments (library, accounts, admissions share 1 DB). | Difficult to share; every department maintains isolated files. |
| **9** | **Query Processing** | Uses declarative **SQL** (`SELECT * FROM Students WHERE CGPA > 3.5;`). | No standard query language; manual filtering/searching in files. |
| **10** | **Application Size** | Ideal for **large, complex** enterprise systems (banks, hospitals, airlines). | Suitable only for **small, simple** single-user tasks (a small shop in Excel). |

---

## 2. Core SQL Sublanguages (DDL, DML, DCL, DTL/TCL)

*(From `Core RDBMS & SQL 21-7-26.pptx` and `DDL.txt`, `DML.txt`, `DCL.txt`, `DTL.txt`)*

```mermaid
graph TD
    SQL["Oracle SQL Sublanguages"]
    DDL["DDL (Data Definition Language)<br>Structure: CREATE, ALTER, DROP, TRUNCATE, RENAME"]
    DML["DML (Data Manipulation Language)<br>Data: SELECT, INSERT, UPDATE, DELETE"]
    DCL["DCL (Data Control Language)<br>Security: GRANT, REVOKE"]
    DTL["DTL / TCL (Transaction Control)<br>Transactions: COMMIT, ROLLBACK, SAVEPOINT"]

    SQL --> DDL
    SQL --> DML
    SQL --> DCL
    SQL --> DTL
```

### 2.1 DDL — Data Definition Language (`DDL.txt`)
Defines and modifies **table structures** (implicitly auto-commits in Oracle):
- **`CREATE TABLE`:** Creates a new table.
- **`ALTER TABLE`:** Adds, modifies, or drops columns/constraints.
- **`DROP TABLE`:** Permanently deletes both data and table structure.
- **`TRUNCATE TABLE`:** Removes all rows instantly while keeping table structure.
- **`RENAME`:** Renames a table (`RENAME Students TO Learners;`).

```sql
CREATE TABLE Students (
    ID    NUMBER PRIMARY KEY,
    NAME  VARCHAR2(50) NOT NULL,
    AGE   NUMBER,
    EMAIL VARCHAR2(80)
);

-- Rename table
RENAME Students TO Learners;
RENAME Learners TO Students;
```

### 2.2 DML — Data Manipulation Language (`DML.txt`)
Reads and modifies **data rows** inside tables:
```sql
-- 1. INSERT rows
INSERT INTO Students (ID, NAME, AGE, EMAIL)
VALUES (1, 'Rahim Islam', 22, 'rahim@gmail.com');

INSERT INTO Students (ID, NAME, AGE, EMAIL)
VALUES (2, 'Karim Hassan', 25, 'karim@yahoo.com');

INSERT INTO Students (ID, NAME, AGE, EMAIL)
VALUES (3, 'Nusrat Jahan', 20, 'nusrat@gmail.com');

INSERT INTO Students (ID, NAME, AGE, EMAIL)
VALUES (4, 'Tanvir Hossain', 28, 'tanvir@outlook.com');

INSERT INTO Students (ID, NAME, AGE, EMAIL)
VALUES (5, 'Ayesha Siddiqua', 23, 'ayesha@gmail.com');

-- 2. UPDATE existing row
UPDATE Students
SET AGE = 23, EMAIL = 'rahim_new@gmail.com'
WHERE ID = 1;

-- 3. SELECT rows
SELECT * FROM Students;

-- 4. DELETE specific row
DELETE FROM Students
WHERE ID = 1;
```

### 2.3 DCL — Data Control Language (`DCL.txt`)
Controls **security and user privileges**:
- **`GRANT`:** Gives a user/role permission (`SELECT`, `INSERT`, `UPDATE`, `ALL`) on a table.
- **`REVOKE`:** Removes previously granted privileges.

> **Oracle 12c / 21c / 23ai / 26ai CDB Note (from Murad Sir's lab):**  
> In Oracle Container Databases (CDB), common usernames must start with **`C##`** (e.g., `C##User1`), otherwise Oracle raises `ORA-01917` if you grant to `User1` without the prefix!

```sql
-- Create common user in Oracle
CREATE USER C##User1 IDENTIFIED BY password123;

-- Grant specific or all privileges
GRANT SELECT, INSERT ON Students TO C##User1;
GRANT ALL ON Students TO C##User1;

-- Revoke privileges
REVOKE SELECT ON Students FROM C##User1;
REVOKE ALL ON Students FROM C##User1;
```

### 2.4 DTL / TCL — Data Transaction Control Language (`DTL.txt`)
Manages **DML transactions** (saving permanently or undoing mistakes):
- **`COMMIT`:** Saves all pending DML changes permanently (cannot be undone afterward).
- **`ROLLBACK`:** Undoes all changes since the last `COMMIT`.
- **`SAVEPOINT`:** Places a named bookmark mid-transaction so you can undo **only** back to that bookmark without losing earlier work!

```sql
-- Permanent Save
UPDATE Students SET AGE = 25 WHERE ID = 1;
COMMIT;

-- Full Undo
DELETE FROM Students WHERE ID = 1;
ROLLBACK;  -- Restores ID = 1!

-- Partial Undo using SAVEPOINT
INSERT INTO Students VALUES (1, 'Rahim', 20, 'rahim@gmail.com');
SAVEPOINT point1;

INSERT INTO Students VALUES (2, 'Wrong Name', 0, 'wrong@gmail.com');
ROLLBACK TO point1;  -- Undoes ONLY the wrong row (ID = 2)!
COMMIT;              -- Permanently saves ID = 1!
```

---

## 3. Oracle Library Management Mini-Project & Tech Stacks

*(From `ওরাকল (Oracle) প্রজেক্ট.pptx` and `Tables.txt`)*

### 3.1 Three-Step Basic Oracle Project (Library System)
1. **Step 1 — Create Tables with Primary & Foreign Keys:**
   ```sql
   CREATE TABLE books (
       book_id NUMBER PRIMARY KEY,
       title   VARCHAR2(100),
       author  VARCHAR2(50)
   );

   CREATE TABLE members (
       member_id NUMBER PRIMARY KEY,
       name      VARCHAR2(50),
       email     VARCHAR2(50)
   );

   CREATE TABLE borrow_records (
       record_id   NUMBER PRIMARY KEY,
       book_id     NUMBER,
       member_id   NUMBER,
       borrow_date DATE,
       FOREIGN KEY (book_id)   REFERENCES books(book_id),
       FOREIGN KEY (member_id) REFERENCES members(member_id)
   );
   ```
2. **Step 2 — Insert Sample Data:**
   ```sql
   INSERT INTO books VALUES (1, 'Harry Potter', 'J.K. Rowling');
   INSERT INTO books VALUES (2, 'The Hobbit',   'J.R.R. Tolkien');

   INSERT INTO members VALUES (101, 'Rahim Ahmed',  'rahim@email.com');
   INSERT INTO members VALUES (102, 'Sumaiya Khan', 'sumaiya@email.com');

   INSERT INTO borrow_records VALUES (501, 1, 101, SYSDATE);
   ```
3. **Step 3 — Multi-Table Join Report Query:**
   ```sql
   SELECT m.name AS Member_Name, b.title AS Book_Title, r.borrow_date
   FROM borrow_records r
   JOIN members m ON r.member_id = m.member_id
   JOIN books   b ON r.book_id   = b.book_id;
   ```

### 3.2 Five Recommended Project Implementation Stacks
1. **Oracle APEX** *(Easiest & recommended if building purely with SQL/PLSQL)*
2. **Java Stack** *(Enterprise standard — Spring Boot / JDBC)*
3. **Python Stack** *(Modern & fast — Django / Flask + `oracledb`)*
4. **Node.js Stack** *(For JavaScript developers)*
5. **PHP Stack** *(Traditional & simple web stack)*

> **Reference Script (`Tables.txt`):** Contains the complete Kevin Loney *Oracle Complete Reference* sample dataset (`BOOKSHELF`, `BOOKSHELF_AUDIT`, `BOOKSHELF_AUTHOR`, `BOOKSHELF_CHECKOUT`, `BORROWER`, `CATEGORY`, `AUTHOR`, `CUSTOMER`, `LOCATION`, `NEWSPAPER`, `COMFORT`, etc.) used in Oracle lab practice and Chapter 30 Trigger demonstrations.
