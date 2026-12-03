# Chapter 1: Introduction to Database Systems (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 1 – 30 | **Style:** Simple vocabulary, clear analogies, and exam-friendly takeaways  
> **Practice Exercise Solutions:** [Chapter_01_Practice_Exercises_Solution.md](file:///home/noir/Desktop/4th/Database/Exercise-Solves/Chapter_01_Practice_Exercises_Solution.md)

---

## 1.1 Database-System Applications

### What is a DBMS?
- A **Database** is simply an organized collection of related data (like all student, teacher, and course records of a university).
- A **Database Management System (DBMS)** is the software that stores that data safely and lets people add, search, update, and delete it **easily and fast** (examples: Oracle, MySQL, PostgreSQL, SQL Server).

### Why are Databases So Important?
Databases handle data that is:
1. **Valuable** (imagine a bank losing everyone's account balance!).
2. **Large** (millions or billions of records).
3. **Shared** (many people and apps using it at the exact same time).

### Everyday Examples of Databases
- **Universities:** Student profiles, course registration, exam grades.
- **Banks & Mobile Banking:** Accounts, loans, ATM/bKash/card transactions.
- **Airlines:** Flight schedules and seat bookings.
- **E-Commerce (Daraz, Amazon):** Products, stock counts, shopping carts, orders.
- **Social Media (Facebook, YouTube):** Users, friends, posts, comments, likes.
- **Telecom & Maps:** Call/data bills, GPS roads and locations.

### Two Main Ways Databases Are Used
1. **OLTP (Online Transaction Processing):** Day-to-day small, fast tasks done by thousands of users at once (e.g., withdrawing cash, buying a ticket, registering for a class).
2. **Data Analytics (OLAP):** Studying huge amounts of past data to spot trends and make smart business decisions (e.g., *"Which product sold best last winter?"*).

---

## 1.2 Purpose of Database Systems (Why Not Just Use Regular Files?)

Before DBMS existed, companies kept data in plain computer files (called a **File-Processing System**) and wrote separate programs to read/write each file. That caused **7 big problems**:

| # | Problem | Simple Explanation | Everyday Example |
|---|---|---|---|
| **1** | **Data Redundancy & Inconsistency** | The same data gets copied into many files. Updating one copy but forgetting another creates conflicting facts. | A student changes their phone number in the CSE file, but the Hall file still has the old number. |
| **2** | **Difficulty in Accessing Data** | Every time someone wants a new kind of search, a programmer has to write a brand-new program. | A clerk wants all students from *Patuakhali*—there's no button for it, so they must wait for a programmer. |
| **3** | **Data Isolation** | Data is scattered across many files in different formats, making it hard to combine them. | Grades are in a `.txt` file, fees in a `.csv` file, and attendance in a custom binary file. |
| **4** | **Integrity Problems** | Rules (like *"account balance cannot go below 0"*) have to be coded inside every program separately. Adding a new rule means editing every program. | A new rule says CGPA must be between 0.00 and 4.00—hard to enforce everywhere in plain files. |
| **5** | **Atomicity Problems** | If the computer crashes halfway through a task, data is left half-finished and broken. | Money is deducted from Account A, power cuts out before adding to Account B—money vanishes! |
| **6** | **Concurrent-Access Anomalies** | When two people edit the same file at the exact same time, they can overwrite each other's work. | Two students book the last 1 seat at the same instant—both get registered! |
| **7** | **Security Problems** | It is hard to hide parts of a file from people who shouldn't see them. | Payroll staff should see salaries, not student grades—hard to control cleanly in plain files. |

> **Main Point:** A DBMS solves **all 7 problems** automatically!

---

## 1.3 View of Data

A database hides messy technical storage details behind simple views—just like **driving a car**: you only need to use the steering wheel and pedals, without knowing how the engine works inside. This idea is called **Abstraction**.

### 1.3.1 Data Models
A **Data Model** is a set of tools used to describe how data is structured and connected:
1. **Relational Model:** Stores data in simple **tables** (rows and columns). *(Most popular—used in SQL databases.)*
2. **Entity-Relationship (ER) Model:** Uses **entities** (real-world objects like `Student`, `Course`) and **relationships** (`enrolls in`)—mainly used as a drawing/blueprint before building the tables.
3. **Semi-Structured Data Model (JSON, XML):** Flexible format where items of the same type don't all need the exact same fields (common on the web).
4. **Object-Based Data Model:** Combines object-oriented programming ideas (objects, methods, inheritance) with databases.

### 1.3.2 Relational Data Model (Quick Look)
- Data lives in **tables** (called *relations*).
- Each **row** (called a *tuple*) is one record (e.g., one student).
- Each **column** (called an *attribute*) is one property (e.g., `ID`, `name`, `dept_name`).

### 1.3.3 Three Levels of Data Abstraction

```mermaid
flowchart TB
    V1["View 1: Student Portal<br>(Sees only own grades)"]
    V2["View 2: Payroll Clerk<br>(Sees only salaries)"]
    V3["View 3: Admin<br>(Sees summary reports)"]
    L["Logical Level<br>(What data is stored: tables, columns, relationships)"]
    P["Physical Level<br>(How data is actually stored on disk: bytes, blocks, indexes)"]

    V1 --> L
    V2 --> L
    V3 --> L
    L --> P
```

1. **Physical Level (Lowest):** Describes **how** data is actually stored on the hard drive (bytes, disk blocks, indexes).
2. **Logical Level (Middle):** Describes **what** data is stored and how tables relate (e.g., `student(ID, name, dept_name)`). Used by DBAs and developers.
3. **View Level (Highest):** Shows only the specific part of the database a particular user needs, hiding the rest for simplicity and security.

- **Physical Data Independence:** You can change how data is stored on disk (for example, add an index or switch to an SSD) **without** changing any application code or table definitions.

### 1.3.4 Instances and Schemas
Think of a **house blueprint** vs. **the actual furniture inside the house today**:
- **Schema:** The **overall design/structure** of the database (table names and column names). It rarely changes.
- **Instance:** The **actual data stored at a specific moment** in time. It changes constantly as rows are inserted, updated, or deleted.

---

## 1.4 Database Languages

A DBMS gives you two main types of language commands (both are part of **SQL**):

### 1.4.1 & 1.4.2 Data-Definition Language (DDL)
Used to **create and define** the database structure (tables, columns, rules).
- Example:
  ```sql
  CREATE TABLE department (
      dept_name VARCHAR(20) PRIMARY KEY,
      building  VARCHAR(15),
      budget    NUMERIC(12, 2) CHECK (budget >= 0)
  );
  ```
- **Data Dictionary (System Catalog):** When you run DDL, the DBMS saves the structure details (*metadata* = "data about data") in a special internal dictionary.
- **Integrity Constraints (Rules enforced by DDL):**
  - *Domain Constraints:* Valid data type & range (e.g., `salary > 0`).
  - *Referential Integrity (Foreign Key):* Every `dept_name` in `instructor` must exist in `department`.
  - *Authorization:* Controls who can Read, Insert, Update, or Delete data.

### 1.4.3 & 1.4.4 Data-Manipulation Language (DML)
Used to **access and change** the actual data inside tables:
- Retrieve data (`SELECT`)
- Insert new data (`INSERT`)
- Delete data (`DELETE`)
- Modify existing data (`UPDATE`)

**Two styles of DML:**
1. **Procedural DML:** User tells the computer **what** data to get **AND step-by-step how** to get it (harder to write).
2. **Declarative (Non-Procedural) DML:** User only says **what** data they want—the DBMS figures out the fastest way automatically! **SQL is declarative.**
   ```sql
   SELECT name FROM instructor WHERE dept_name = 'Physics';
   ```

### 1.4.5 Database Access from Application Programs
Websites and apps written in Java, Python, C#, or PHP talk to databases by sending SQL commands through standard bridges/APIs like **JDBC** (Java) or **ODBC** (C/C++/general).

---

## 1.5 Database Design

Building a good database happens in clear stages:
1. **Requirements Analysis:** Talk to users to understand what data and features the organization needs.
2. **Conceptual Design:** Draw a high-level blueprint (usually an **ER Diagram**) showing entities and relationships.
3. **Logical Design:** Turn the ER diagram into real relational tables and apply **Normalization** (fixing bad table designs that repeat data or cause update bugs).
4. **Physical Design:** Choose indexes and storage layouts so queries run fast.

> **Bad Design Example:** Putting `department` building and budget inside every `instructor` row repeats the same department info for 50 teachers and makes updating the budget error-prone. Splitting into two clean tables (`instructor` and `department`) fixes this!

---

## 1.6 Database Engine (Inside a DBMS)

A DBMS is huge software split into **three main engines**:

```mermaid
flowchart TD
    Users["Users & Applications"] --> QP["Query Processor<br>(Understands & optimizes SQL)"]
    QP --> SM["Storage Manager<br>(Reads/writes disk blocks & buffers)"]
    QP --> TM["Transaction Manager<br>(Ensures ACID: Recovery + Concurrency)"]
    TM --> SM
    SM --> Disk[("Disk Storage<br>(Data Files, Data Dictionary, Indices)")]
```

### 1.6.1 Storage Manager
The bridge between the low-level disk files and the queries submitted to the system. Its parts are:
- **Authorization & Integrity Manager:** Checks user permissions and constraint rules.
- **Transaction Manager:** Keeps the database safe during crashes and simultaneous users.
- **File Manager:** Manages disk space and file layout.
- **Buffer Manager:** Decides which disk pages to keep in fast RAM memory.

**What it stores on disk:**
- *Data files* (the actual database records)
- *Data dictionary* (metadata / table definitions)
- *Indices* (fast lookup shortcuts, like the index at the back of a textbook)

### 1.6.2 Query Processor
Turns your SQL into fast results:
1. **DDL Interpreter:** Reads `CREATE`/`ALTER` commands and records them in the Data Dictionary.
2. **DML Compiler:** Translates SQL queries into low-level steps AND **optimizes** them (picks the fastest plan).
3. **Query Evaluation Engine:** Actually runs those low-level steps to produce the answer.

### 1.6.3 Transaction Management
A **Transaction** is a single logical task made of multiple steps (e.g., transferring money from Account A to Account B). The DBMS guarantees **ACID** properties using two managers:
- **Recovery Manager:** Ensures **Atomicity** (*all steps happen, or none do*) and **Durability** (*once saved/committed, data survives crashes*).
- **Concurrency-Control Manager:** Ensures **Isolation** so multiple users running at the same time never mess up each other's data.

---

## 1.7 Database and Application Architecture

### Server Architectures
- **Centralized:** Runs on one server machine (with multiple CPU cores sharing memory).
- **Parallel / Distributed:** Spreads data and work across many connected servers to handle huge traffic and big data.

### Two-Tier vs. Three-Tier Application Architecture

```mermaid
flowchart LR
    subgraph T2["Two-Tier Architecture"]
        direction TB
        C1["Client<br>(UI + App Logic)"] -->|"Direct SQL"| DB1[("Database Server")]
    end

    subgraph T3["Three-Tier Architecture (Best for Web Apps)"]
        direction TB
        C2["Thin Client<br>(Web Browser / Mobile App)"] -->|"HTTP / API"| APP["Application Server<br>(Business Logic + Security)"]
        APP -->|"SQL"| DB2[("Database Server")]
    end
```

- **Two-Tier:** The app on the user's computer talks **directly** to the database server using SQL. *(Older desktop apps.)*
- **Three-Tier:** The user only uses a **browser or mobile app** (Tier 1), which talks to an **Application Server** (Tier 2), which then talks to the **Database Server** (Tier 3).
  - *Why Three-Tier wins for the web:* Much **safer** (users never touch the DB directly), **faster/scalable** (app servers can cache and scale), and **easier to update** (fix code in one place, not on millions of user PCs).

---

## 1.8 Database Users and Administrators

### 1.8.1 Four Types of Database Users
1. **Naïve Users:** Everyday users who click buttons and fill out web/mobile forms without knowing SQL (e.g., a student registering for classes online, or an ATM user).
2. **Application Programmers:** Software engineers who build the web/mobile apps and forms that naïve users use.
3. **Sophisticated Users:** Analysts, scientists, or engineers who write their own SQL queries or use analytics tools directly without writing full programs.
4. **Specialized Users:** Developers who build special non-standard database applications (like CAD, GIS maps, multimedia, or AI systems).

### 1.8.2 Database Administrator (DBA)
The **DBA** is the "super-user" who has central control over both the data and the DBMS. Main jobs:
1. **Schema Definition:** Creates the initial database tables and structure.
2. **Storage Structure & Access-Method Definition:** Tunes indexes and disk storage for speed.
3. **Schema & Physical-Organization Modification:** Updates tables/storage as company needs grow.
4. **Granting Authorization:** Controls which users can access which parts of the database.
5. **Routine Maintenance:**
   - Regular backups (to prevent data loss)
   - Ensuring enough free disk space
   - Monitoring performance so queries stay fast

---

## 1.9 History of Database Systems (Quick Timeline)

| Era | What Happened (In Simple Words) |
|---|---|
| **1950s–1960s** | Data stored on magnetic tapes and punched cards (read sequentially). Early hard disks allowed random access; **Network** and **Hierarchical** databases appeared. |
| **1970s** | **Edgar F. Codd (1970)** invented the **Relational Model** (tables!). First prototypes (IBM System R, Ingres) and **SQL** were born; Peter Chen introduced the **ER Model** (1976). |
| **1980s** | Relational databases (Oracle, IBM DB2) became the industry standard; SQL became an official ANSI/ISO standard; **parallel & distributed** database research boomed. |
| **1990s** | The **World Wide Web** exploded! Databases needed 24×7 uptime, web interfaces, high speed, and **data analysis / decision support** tools. |
| **2000s** | Rise of **XML & JSON** (semi-structured data), open-source DBs (**MySQL, PostgreSQL**), **column-stores** & **MapReduce** for analytics, **graph databases** for social media, and **NoSQL** systems (flexible schemas, huge scale, eventual consistency). |
| **2010s+** | Convergence: NoSQL added stronger consistency & SQL-like querying, while traditional SQL databases added JSON support, distributed scaling, and **Big Data / Cloud / In-memory** capabilities. |

---

## 1.10 One-Minute Exam Revision Cheat Sheet

- **DBMS Goal:** Store and retrieve large, shared data **conveniently, efficiently, and safely**.
- **7 File-System Flaws:** Redundancy/inconsistency, hard access, data isolation, integrity problems, atomicity failures, concurrency anomalies, weak security.
- **3 Abstraction Levels:** Physical (*how stored*) $\to$ Logical (*what stored*) $\to$ View (*what each user sees*).
- **Schema vs. Instance:** Schema = *blueprint* (stable); Instance = *actual data right now* (changes often).
- **DDL vs. DML:** DDL defines *structure* (`CREATE`, `ALTER`); DML works with *data* (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
- **3 Engine Parts:** Query Processor + Storage Manager + Transaction Manager (Recovery + Concurrency Control).
- **Best Web Architecture:** **Three-Tier** (Client $\to$ App Server $\to$ DB Server) for security, scale, and easy updates.
- **4 User Types:** Naïve, Application Programmers, Sophisticated, Specialized (+ **DBA** as central controller).
