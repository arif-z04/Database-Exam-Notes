# Chapter 1: Introduction — Practice Exercises Solutions

> **Textbook:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, and S. Sudarshan  
> **Chapter:** Chapter 1 — *Introduction* (Practice Exercises 1.1 – 1.15, Pages 31–32)  
> **Source PDF:** [Henry_F_Korth_Abraham_Silberschatz_S_Sudarshan_Database_system_concepts.pdf](file:///home/noir/Desktop/4th/Database/Henry_F_Korth_Abraham_Silberschatz_S_Sudarshan_Database_system_concepts.pdf)

---

## Practice Exercise 1.1
> **Question:** This chapter has described several major advantages of a database system. What are two disadvantages?

**Solution:**

1. **High Setup, Hardware, and Operational Cost:**
   - Acquiring commercial DBMS licenses, enterprise server hardware, storage infrastructure, and hiring specialized Database Administrators (DBAs) requires significant upfront and ongoing investment.
2. **Complexity and Performance Overhead:**
   - A general-purpose DBMS is a massive, complex software system. Features such as concurrency control (locking), transaction logging (WAL), integrity verification, and query optimization introduce CPU/memory/I/O overhead that can be unnecessary or slower than simple flat files for small, single-user, or specialized real-time embedded applications.
3. *(Additional notable drawback)* **Centralized Point of Failure & Vulnerability:** Consolidating all organizational data into one central system increases the impact of system downtime or security breaches if proper replication, backups, and access controls are not maintained.

---

## Practice Exercise 1.2
> **Question:** List five ways in which the type declaration system of a language such as Java or C++ differs from the data definition language used in a database.

**Solution:**

1. **Persistence & Disk Storage Specification:**
   - Java/C++ type declarations define transient in-memory data structures that vanish when a program terminates. A database DDL defines **persistent** schemas stored permanently on secondary storage along with physical storage structures (tablespaces, partitions, indexes).
2. **Declarative Integrity Constraints:**
   - Database DDL natively declares and enforces global semantic rules across stored data—such as `PRIMARY KEY`, `FOREIGN KEY` (referential integrity), `UNIQUE`, `NOT NULL`, and `CHECK` predicates—whereas Java/C++ types lack built-in multi-record declarative integrity enforcement.
3. **Authorization & Access Control:**
   - Database DDL specifies fine-grained security privileges (`GRANT`, `REVOKE`) and logical **Views** controlling which users or roles can read or modify specific tables/columns. Java/C++ visibility modifiers (`public`, `private`, `protected`) control compile-time code scoping rather than multi-user runtime data security.
4. **System Catalog / Metadata Management:**
   - Executing DDL statements automatically populates and updates a queryable **Data Dictionary (System Catalog)** stored inside the database itself, whereas compiled Java/C++ type definitions are used primarily at compile time (or limited runtime reflection).
5. **Data Abstraction & Schema Evolution (Views and Data Independence):**
   - Database DDL supports multiple abstraction levels (physical, logical, and view schemas), allowing physical storage changes (`CREATE INDEX`, partitioning) or logical additions (`ALTER TABLE`) without recompiling every client application—unlike changing a C++/Java class or struct layout, which typically requires recompiling dependent code.

---

## Practice Exercise 1.3
> **Question:** List six major steps that you would take in setting up a database for a particular enterprise.

**Solution:**

1. **Requirements Analysis (Specification of User Requirements):**
   - Interview enterprise stakeholders and end-users to determine what data must be stored, what transactions/queries will run, and what business rules and performance/security needs apply.
2. **Conceptual Database Design:**
   - Translate requirements into a high-level conceptual schema (typically using the **Entity-Relationship (ER) Model**), identifying entities, attributes, relationships, cardinalities, and constraints.
3. **Logical Database Design (Schema Mapping & Normalization):**
   - Map the conceptual ER schema into the implementation data model (e.g., **Relational Model** tables) and apply **Normalization** (1NF–BCNF) to eliminate redundancy and update anomalies.
4. **Physical Database Design:**
   - Decide physical storage parameters, file organizations, **indexes** (e.g., B+ trees, hash indexes), partitioning, and clustering to meet expected query and transaction workloads.
5. **Database Implementation, Security & View Definition:**
   - Execute DDL (`CREATE TABLE`, constraints, indexes), define customized **Views** for different user groups, configure roles/privileges (`GRANT`/`REVOKE`), and establish backup/recovery policies.
6. **Data Population, Application Integration, Testing & Tuning:**
   - Migrate/load initial enterprise data, connect application programs/web interfaces, validate integrity and concurrency under load, and continuously monitor and tune performance.

---

## Practice Exercise 1.4
> **Question:** Suppose you want to build a video site similar to YouTube. Consider each of the points listed in Section 1.2 as disadvantages of keeping data in a file-processing system. Discuss the relevance of each of these points to the storage of actual video data, and to metadata about the video, such as title, the user who uploaded it, tags, and which users viewed it.

**Solution:**

Section 1.2 lists **seven** disadvantages of file-processing systems. Below is their relevance to **(a) Actual Video Data** (large immutable binary blobs) vs. **(b) Video Metadata** (structured, frequently queried/updated records):

| # | Section 1.2 Disadvantage | Relevance to **Actual Video Data** (Binary Files) | Relevance to **Video Metadata** (Title, Uploader, Tags, Views) |
|---|---|---|---|
| **1** | **Data redundancy and inconsistency** | **Low/Moderate:** Videos are huge binary blobs; storing them in a distributed file/object store (with intentional CDN replication) is actually preferred over stuffing them inside relational tables. Inconsistency rarely occurs because uploaded video streams are mostly immutable. | **Very High:** Metadata (uploader username, video title, channel info, tags) appears across feeds, recommendations, and search indexes. Without a DBMS, renaming a channel or video title causes widespread inconsistency. |
| **2** | **Difficulty in accessing data** | **Low:** Video access is simple key-based streaming by `video_id` (and byte range), which file systems and CDNs handle efficiently without ad-hoc querying. | **Very High:** Users constantly run complex ad-hoc queries (search by tags, filter by category/date, rank top trending videos, retrieve user watch history), which require a DBMS query engine and indexes. |
| **3** | **Data isolation** | **Low:** Each video file is self-contained in a standard codec/container format (MP4/WebM) and fetched by its URL/object key. | **Very High:** Joining users, subscriptions, videos, comments, likes, and view histories across scattered flat files in different formats would be unmanageable. |
| **4** | **Integrity problems** | **Low:** Video files mainly need checksum verification and format validation on upload, not cross-record relational constraints. | **Very High:** Strict referential integrity is essential (e.g., every video must link to a valid uploader account; deleting a video must cleanly handle associated comments, likes, and playlist entries; view counts must be $\ge 0$). |
| **5** | **Atomicity problems** | **Moderate:** Partial/interrupted uploads must not leave corrupted video files visible; handled by staging uploads and only committing metadata once upload completes. | **Very High:** Publishing a video, deleting an account, or updating monetization/view-billing records must happen atomically—a crash mid-operation must never leave orphaned metadata or half-credited creator earnings. |
| **6** | **Concurrent-access anomalies** | **Low:** Videos are written once and read concurrently by millions (read-only streaming does not cause write-write conflicts). | **Very High:** Millions of users simultaneously increment `view_count`, add `likes`, post comments, and subscribe to a channel. Without concurrency control, lost updates would corrupt counts and user actions. |
| **7** | **Security problems** | **High:** Private, unlisted, age-restricted, or paid videos must be protected via signed URLs/access tokens so unauthorized users cannot download raw files. | **Very High:** Strict authorization is required so only the video owner can edit/delete metadata, private viewing history remains confidential, and admin/moderation actions are restricted. |

> **Architectural Takeaway:** Real-world systems like YouTube use a **hybrid architecture**: store **actual video files** in scalable distributed object/file storage + CDNs, while storing **video metadata, user accounts, comments, and watch histories** in a **DBMS**.

---

## Practice Exercise 1.5
> **Question:** Keyword queries used in web search are quite different from database queries. List key differences between the two, in terms of the way the queries are specified and in terms of what is the result of a query.

**Solution:**

| Dimension | Web Search Keyword Queries | Database Queries (e.g., SQL) |
|---|---|---|
| **How Queries Are Specified** | Unstructured list of free-text keywords (e.g., `pstu database syllabus`); no formal grammar or knowledge of any schema is required. | Formal, structured declarative syntax (SQL) requiring knowledge of exact table names, column names, join conditions, and predicates (`SELECT ... FROM ... WHERE ...`). |
| **Precision & Semantics** | Approximate/ambiguous intent; relies on natural language processing, synonyms, and heuristics. | Exact, mathematically well-defined Boolean logic and relational algebra semantics. |
| **Structure of the Result** | Ranked list of links/documents (HTML pages, PDFs) ordered by estimated **relevance** (PageRank, BM25, ML ranking). | Exact **relation (table of tuples)** satisfying the query predicate; every returned row strictly matches the conditions (unordered unless `ORDER BY` is specified). |
| **Completeness Expectation** | Users inspect only the top few results; returning some irrelevant links or missing minor pages is acceptable. | **100% accuracy and completeness** are required (missing a single bank transaction or returning a wrong grade is unacceptable). |
| **Operations Supported** | Primarily text/document retrieval and filtering. | Complex joins, aggregations (`SUM`, `AVG`, `GROUP BY`), nested subqueries, and transactional updates (`INSERT`, `UPDATE`, `DELETE`). |

---

## Practice Exercise 1.6
> **Question:** List four applications you have used that most likely employed a database system to store persistent data.

**Solution:**

1. **Online Banking / Mobile Financial Services (e.g., bKash, Nagad, Rupali Bank online banking):** Stores customer accounts, balances, PIN hashes, and atomic transaction histories.
2. **University Academic Portal (e.g., PSTU student registration & result portal):** Stores student profiles, course enrollments, attendance, exam marks, and semester CGPA transcripts.
3. **E-Commerce Platforms (e.g., Daraz, Amazon):** Stores product catalogs, warehouse inventory counts, shopping carts, orders, shipping statuses, and user reviews.
4. **Social Media & Messaging Platforms (e.g., Facebook, Instagram, YouTube, WhatsApp):** Stores user profiles, friend/follower graphs, posts, comments, likes, and message histories.

---

## Practice Exercise 1.7
> **Question:** List four significant differences between a file-processing system and a DBMS.

**Solution:**

1. **Data Redundancy & Consistency:**
   - *File-Processing System:* Different applications maintain separate duplicate files, leading to wasted space and inconsistent updates.
   - *DBMS:* Centralizes and normalizes data into shared tables, minimizing redundancy and keeping updates consistent across all applications.
2. **Data Abstraction & Independence:**
   - *File-Processing System:* Physical file layouts are hard-coded inside application programs; changing a record format breaks programs.
   - *DBMS:* Provides three levels of abstraction (physical, logical, view) and **data independence**, isolating applications from storage changes.
3. **Flexible Querying & Data Access:**
   - *File-Processing System:* Every new unanticipated query requires writing a brand-new custom application program.
   - *DBMS:* Supports ad-hoc declarative querying (SQL) with automatic query optimization.
4. **Concurrency Control, Crash Recovery & Integrity/Security:**
   - *File-Processing System:* Lacks built-in ACID transactions, multi-user concurrency control, automated crash recovery, and fine-grained declarative integrity/security rules.
   - *DBMS:* Enforces ACID properties (locking/MVCC, Write-Ahead Logging), declarative constraints (`PK`, `FK`, `CHECK`), and centralized role-based access control.

---

## Practice Exercise 1.8
> **Question:** Explain the concept of physical data independence and its importance in database systems.

**Solution:**

- **Definition:** **Physical data independence** is the ability to modify the **physical schema** (how data is physically stored on disk—such as changing file organizations, adding or dropping B+ tree/hash indexes, compressing pages, partitioning tables, or moving data across storage devices) **without having to rewrite or modify the logical schema or any application programs**.
- **Why It Is Important:**
  1. **Continuous Performance Tuning:** DBAs can add indexes, reorganize storage, or upgrade hardware as data volume grows without breaking a single line of existing application code.
  2. **Lower Maintenance Cost:** Applications remain insulated from low-level storage details, drastically reducing software engineering effort and bug risk.
  3. **Longevity of Enterprise Applications:** Business applications can run unchanged for years even as underlying storage technology evolves (e.g., migrating from HDDs to SSDs or cloud storage).

---

## Practice Exercise 1.9
> **Question:** List five responsibilities of a database-management system. For each responsibility, explain the problems that would arise if the responsibility were not discharged.

**Solution:**

1. **Interaction with the File Manager (Storage Management):**
   - *Problem if Undischarged:* Applications would directly manipulate raw disk files and byte offsets, losing physical data independence, suffering severe I/O inefficiency, and breaking whenever storage structures change.
2. **Integrity Enforcement:**
   - *Problem if Undischarged:* Corrupted and invalid data (such as negative balances, duplicate primary keys, or orphaned foreign-key references) would enter the database and produce wrong business results.
3. **Security Enforcement:**
   - *Problem if Undischarged:* Unauthorized users could inspect confidential data (salaries, medical/academic records) or maliciously tamper with/delete critical enterprise records.
4. **Backup and Recovery:**
   - *Problem if Undischarged:* Hardware crashes, power failures, or aborted operations would leave partial, inconsistent updates on disk (violating atomicity) and cause permanent loss of committed data (violating durability).
5. **Concurrency Control:**
   - *Problem if Undischarged:* Simultaneous updates by multiple users would interfere with one another, causing **lost updates**, **dirty reads**, and **inconsistent database states** (e.g., double-booking the same seat or losing bank deposits).

---

## Practice Exercise 1.10
> **Question:** List at least two reasons why database systems support data manipulation using a declarative query language such as SQL, instead of just providing a library of C or C++ functions to carry out data manipulation.

**Solution:**

1. **Automatic Query Optimization:**
   - With a declarative language (SQL), users specify **what** data they want rather than **how** to access it. The DBMS **Query Optimizer** analyzes indexes, table sizes, and data distributions to automatically select the fastest execution plan (e.g., choosing index lookup vs. hash join). A C/C++ procedural library forces programmers to manually hard-code access paths, which is tedious and quickly becomes suboptimal as data changes.
2. **Physical Data Independence & Productivity:**
   - Declarative queries remain completely valid even if physical storage structures or indexes change, whereas procedural C/C++ access code must be rewritten and recompiled.
   - Writing a 3-line declarative SQL query is vastly faster, less error-prone, and easier for both developers and non-programmer analysts to read and maintain than writing dozens of lines of C/C++ loops, memory management, and join logic.

---

## Practice Exercise 1.11
> **Question:** Assume that two students are trying to register for a course in which there is only one open seat. What component of a database system prevents both students from being given that last seat?

**Solution:**

- **Component:** The **Concurrency Control Manager** (a sub-component of the **Transaction Manager**, working with the **Lock Manager**).
- **How It Works:**
  - When Student 1 ($T_1$) and Student 2 ($T_2$) attempt to register concurrently, the Concurrency Control Manager isolates their transactions (e.g., by granting an **Exclusive Lock** on the course's open-seat record to $T_1$ and blocking $T_2$ until $T_1$ commits).
  - $T_1$ reads `open_seats = 1`, decrements it to `0`, registers Student 1, and commits.
  - Once the lock is released, $T_2$ reads `open_seats = 0`, fails the seat check, and is prevented from registering—guaranteeing that only **one** student receives the last seat.

---

## Practice Exercise 1.12
> **Question:** Explain the difference between two-tier and three-tier application architectures. Which is better suited for web applications? Why?

**Solution:**

```mermaid
flowchart LR
    subgraph TwoTier["(a) Two-Tier Architecture"]
        direction TB
        U1["User"] --> C1["Client Machine<br>(UI + Business Logic + Direct DB Calls)"]
        C1 -->|"SQL / JDBC / ODBC over Network"| DB1[("Database Server")]
    end

    subgraph ThreeTier["(b) Three-Tier Architecture"]
        direction TB
        U2["User"] --> C2["Client Machine<br>(Web Browser / Mobile App — UI Only)"]
        C2 -->|"HTTP / HTTPS / REST API"| APP["Application Server<br>(Centralized Business Logic + Auth)"]
        APP -->|"SQL Queries"| DB2[("Database Server")]
    end
```

| Feature | Two-Tier Architecture | Three-Tier Architecture |
|---|---|---|
| **Structure** | **Tier 1:** Client machine (UI + application business logic + direct SQL calls).<br>**Tier 2:** Database server. | **Tier 1:** Thin client (browser/mobile app — UI only).<br>**Tier 2:** Application server (centralized business logic & auth).<br>**Tier 3:** Database server. |
| **Direct DB Access from Client?** | **Yes** — client connects directly to the database via ODBC/JDBC. | **No** — client only talks to the application server; the DB is hidden behind a firewall. |
| **Business Logic Location** | Distributed/duplicated across every client machine. | Centralized on the application server. |

#### Which Is Better Suited for Web Applications and Why?
The **Three-Tier Architecture** is significantly better suited for web applications because:
1. **Superior Security:** Clients (untrusted browsers on the public internet) never connect directly to the database or hold database credentials; authentication, authorization, and input validation are enforced securely on the application server.
2. **Better Scalability & Performance:** The application server pools database connections, caches frequently accessed data, and can be horizontally load-balanced across many web/app servers to handle millions of concurrent web users.
3. **Centralized Maintenance & Deployment:** Updating business logic only requires updating the application server—no software installation or patching is needed on millions of users' browsers/devices.

---

## Practice Exercise 1.13
> **Question:** List two features developed in the 2000s and that help database systems handle data-analytics workloads.

**Solution:**

According to Section 1.9 (*History of Database Systems — 2000s*):

1. **Column-Store Physical Data Organization (Columnar Storage):**
   - Instead of storing tables row-by-row (which suits OLTP), analytical databases store data **column-by-column**. Since analytical queries aggregate only a few columns across millions of rows (e.g., `SUM(sales)`), column-stores drastically reduce disk I/O and enable superior data compression.
2. **Parallel Data-Processing Frameworks (such as MapReduce):**
   - Developed to handle massive volumes of textual and semi-structured data by letting programmers easily parallelize large-scale analytical computations across clusters of commodity machines (features that later integrated with traditional database systems as well).

---

## Practice Exercise 1.14
> **Question:** Explain why NoSQL systems emerged in the 2000s, and briefly contrast their features with traditional database systems.

**Solution:**

#### Why NoSQL Systems Emerged in the 2000s
- Rapidly growing web companies, social networks, and startups faced **massive data volumes**, **semi-structured / rapidly changing data formats** (posts, JSON documents, user graphs) that did not fit rigidly into flat relational tables, and demands for **rapid application development** and **massive horizontal scalability with high availability** across distributed clusters.
- NoSQL ("originally no SQL", now often *"Not Only SQL"*) emerged as lightweight, flexible distributed data stores tailored to these workloads.

#### Contrast: Traditional RDBMS vs. NoSQL Systems

| Feature | Traditional Relational DBMS (SQL) | NoSQL Systems (2000s Era) |
|---|---|---|
| **Data Model & Schema** | Rigid predefined relational schema (tables, rows, columns). | Schema-less / flexible models (key-value, document/JSON, wide-column, graph). |
| **Query Language** | Standardized high-level declarative **SQL** with rich joins and aggregations. | Originally lacked SQL; offered programmatic APIs or specialized query languages (though many later added SQL-like interfaces). |
| **Consistency Model** | Strict **ACID** transactions and strong consistency. | Often favored **eventual consistency** (BASE) to maximize availability and partition tolerance across distributed nodes. |
| **Scalability** | Primarily scaled vertically (bigger servers), with complex distributed sharding. | Designed from the ground up for **horizontal scaling** across large clusters of commodity servers. |

---

## Practice Exercise 1.15
> **Question:** Describe at least three tables that might be used to store information in a social-networking system such as Facebook.

**Solution:**

Below are **four** core relational tables (at least three required) for a Facebook-like social network:

1. **`Users` Table:** Stores profile information for each registered user.
   - *Schema:* `Users(user_id PK, full_name, email UNIQUE, password_hash, date_of_birth, bio, created_at)`
2. **`Friendships` Table:** Stores symmetric or directed social connections/friend requests between users (an $M:N$ self-relationship on `Users`).
   - *Schema:* `Friendships(user_id_1 FK, user_id_2 FK, status, since_date, PK(user_id_1, user_id_2))`
3. **`Posts` Table:** Stores content published by users (text, media links, visibility level, timestamp).
   - *Schema:* `Posts(post_id PK, author_id FK -> Users.user_id, content_text, media_url, visibility, created_at)`
4. **`Comments` (or `Likes`) Table:** Stores user interactions/comments on specific posts.
   - *Schema:* `Comments(comment_id PK, post_id FK -> Posts.post_id, user_id FK -> Users.user_id, comment_text, created_at)`

#### Sample SQL Schema Implementation
```sql
CREATE TABLE Users (
    user_id       BIGINT PRIMARY KEY,
    full_name     VARCHAR(100) NOT NULL,
    email         VARCHAR(150) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    date_of_birth DATE,
    created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Friendships (
    user_id_1  BIGINT NOT NULL,
    user_id_2  BIGINT NOT NULL,
    status     VARCHAR(20) CHECK (status IN ('Pending', 'Accepted', 'Blocked')),
    since_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id_1, user_id_2),
    FOREIGN KEY (user_id_1) REFERENCES Users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id_2) REFERENCES Users(user_id) ON DELETE CASCADE
);

CREATE TABLE Posts (
    post_id      BIGINT PRIMARY KEY,
    author_id    BIGINT NOT NULL,
    content_text TEXT,
    media_url    VARCHAR(500),
    visibility   VARCHAR(20) DEFAULT 'Public' CHECK (visibility IN ('Public', 'Friends', 'OnlyMe')),
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES Users(user_id) ON DELETE CASCADE
);

CREATE TABLE Comments (
    comment_id   BIGINT PRIMARY KEY,
    post_id      BIGINT NOT NULL,
    user_id      BIGINT NOT NULL,
    comment_text TEXT NOT NULL,
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES Posts(post_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES Users(user_id) ON DELETE CASCADE
);
```
