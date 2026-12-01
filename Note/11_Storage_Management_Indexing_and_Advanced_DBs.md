# Note 11: Storage Management, Indexing Structures & Advanced Database Systems [Murad Sir & Sobuz Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Golam Md. Muradul Bashir: `Storage_Management_and_Indexing_4-10-26.pdf`, `Advanced_Database_Systems_4-10-26.pdf`  
> - Prof. Dr. Md. Samsuzzaman: `ch9.pptx.pdf` (Application Dev & Security)  
> **Exam Coverage:** Theory & Physical DB Internals

---

## 1. Storage Management & File Organization [Murad Sir]

### 1.1 Physical Storage Hierarchy [Murad Sir]
```
                   ▲  Fastest / Smallest / Most Expensive / Volatile
                  ╱ ╲
                 ╱   ╲   1. Cache Memory
                ╱     ╲  2. Main Memory (RAM)
               ╱       ╲ --------------------------------- Volatile Boundary
              ╱         ╲ 3. Flash Memory / Solid State Drives (SSD)
             ╱           ╲ 4. Magnetic Disks (HDD)
            ╱             ╲ 5. Optical Storage / Magnetic Tapes
           ─────────────────
           ▼  Slowest / Largest / Cheapest / Non-Volatile (Archival)
```

---

### 1.2 Layered Storage Architecture [Murad Sir]

```math
\text{Database} \longrightarrow \text{Files} \longrightarrow \text{Pages / Blocks} \longrightarrow \text{Records} \longrightarrow \text{Fields}
```

- **Disk Page (Block):** Fixed contiguous byte allocation unit (typically 4 KB to 8 KB). Disk I/O occurs **exclusively in whole blocks**, never single bytes.
- **Slotted-Page Architecture (for Variable-Length Records):**
  - **Block Header:** Contains total number of record entries, a pointer to the start of free space, and an array of slot entries.
  - **Slot Entry:** Stores `(Record_Offset, Record_Length)`.
  - **Growth Dynamic:** Slot entries grow from the top of the block downward; actual records are written from the bottom of the block upward. When a record is deleted or modified, records are shifted upward and free space defragmented without changing external record IDs (which point to slot numbers).

```
┌────────────────────────────────────────────────────────┐
│ Header: [Num Slots: 3] [End of Free Space Pointer]     │
├──────────────┬──────────────┬──────────────┬───────────┤
│ Slot 1 (Off) │ Slot 2 (Off) │ Slot 3 (Off) │           │
├──────────────┴──────────────┴──────────────┴───────────┤
│                     FREE SPACE                         │
│                         ▲                              │
│                         │                              │
│ ┌───────────────────────┴────────────────────────────┐ │
│ │ Record 3                                           │ │
│ ├────────────────────────────────────────────────────┤ │
│ │ Record 2                                           │ │
│ ├────────────────────────────────────────────────────┤ │
│ │ Record 1                                           │ │
│ └────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────┘
```

---

### 1.3 File Organizations Compared [Murad Sir]

| File Organization | Record Placement | Search Performance | Insert Performance | Delete Performance |
|---|---|---|---|---|
| **Heap File** | Placed anywhere free space is available (no order). | $O(N)$ full linear table scan. | $O(1)$ ultra-fast (appends at end of file). | $O(1)$ once found (mark deleted). |
| **Sequential File** | Sorted by search key. | $O(\log_2 N)$ binary search. | Slow; requires overflow blocks or file reorganization. | Requires pointer adjustments. |
| **Hash File** | Placed into bucket determined by hash function $h(k)$. | $O(1)$ expected for equality queries; cannot do range scans. | $O(1)$ expected. | $O(1)$ expected. |

---

## 2. Indexing Structures [Murad Sir]

### 2.1 Indexing Classifications [Murad Sir]
- **Primary (Clustering) Index:** An index whose search key specifies the physical sequential storage order of the underlying data file. A file can have **at most one** primary index.
- **Secondary (Non-clustering) Index:** An index whose search key specifies an order different from the physical storage order of the file. A file can have **multiple** secondary indexes.
- **Dense Index:** An index record appears for **every search-key value** in the file.
- **Sparse Index:** An index record appears for only **some search-key values** (usually one per disk page block).
  - *Critical Rule:* A sparse index **can only be constructed on a file that is physically sorted on the search key (Primary Index)**. It cannot be used on secondary un-ordered files!

---

### 2.2 B+ Tree Index Files [Murad Sir]

```mermaid
graph TD
    Root["Root Node: [ 50 | * ]"]
    Internal1["Internal: [ 20 | 35 ]"]
    Internal2["Internal: [ 65 | 80 ]"]

    Leaf1["Leaf 1: [ 10 | 15 ] ->"]
    Leaf2["Leaf 2: [ 20 | 25 | 30 ] ->"]
    Leaf3["Leaf 3: [ 35 | 40 | 45 ] ->"]
    Leaf4["Leaf 4: [ 50 | 55 | 60 ] ->"]
    Leaf5["Leaf 5: [ 65 | 70 | 75 ] ->"]
    Leaf6["Leaf 6: [ 80 | 85 | 90 ]"]

    Root --> Internal1
    Root --> Internal2

    Internal1 --> Leaf1
    Internal1 --> Leaf2
    Internal1 --> Leaf3

    Internal2 --> Leaf4
    Internal2 --> Leaf5
    Internal2 --> Leaf6

    Leaf1 -.-> Leaf2
    Leaf2 -.-> Leaf3
    Leaf3 -.-> Leaf4
    Leaf4 -.-> Leaf5
    Leaf5 -.-> Leaf6
```

1. **Architecture:**
   - Balanced search tree; every path from root to leaf has the exact same height $h \le \lceil \log_{\lceil n/2 \rceil}(K) \rceil$.
   - **Internal Nodes:** Contain search keys $`K_1 < K_2 < \dots < K_{n-1}`$ and child pointers $`P_1, \dots, P_n`$. They contain **no data record pointers**, allowing massive fan-out ($n \approx 100 \text{ to } 500$).
   - **Leaf Nodes:** Contain search keys and actual data record pointers (or bucket pointers).
   - **Leaf Sibling Links:** All leaf nodes are linked sequentially via pointers (`next_leaf`), enabling ultra-fast $O(1)$ sequential range scans (`WHERE salary BETWEEN 30000 AND 60000`) without traversing back up the tree.
2. **Why B+ Trees Outperform B-Trees for Databases:**
   - In B-Trees, data pointers are stored inside internal nodes, severely reducing internal node capacity and tree fan-out (requiring deeper trees and more disk I/O).
   - B+ Trees store all data pointers at the leaves, giving internal nodes huge fan-out (tree height rarely exceeds 3 or 4 levels for millions of records).
   - Range queries in B-Trees require expensive in-order tree traversals; in B+ Trees, range queries simply traverse the linked list of leaf pages.

---

### 2.3 Bitmap Indices [Murad Sir]
- **Concept:** Designed for attributes with **low cardinality** (few distinct values, e.g., `Gender` (M, F), `Marital_Status`, `Blood_Group`).
- **Construction:** A bit vector (array of bits) is maintained for each distinct value, where bit $i = 1$ if tuple $i$ has that value:

```
Record ID   Gender   Marital_Status
1           M        Single
2           F        Married
3           M        Married
4           F        Single

Bitmap for Gender = 'M':            [ 1, 0, 1, 0 ]
Bitmap for Marital_Status = 'Single': [ 1, 0, 0, 1 ]
```

- **Query Execution via CPU Bitwise Operations:**
  - Query: `WHERE Gender = 'M' AND Marital_Status = 'Single'`
  - DBMS executes CPU hardware bitwise `AND`:

```math
[1, 0, 1, 0] \text{ AND } [1, 0, 0, 1] = [1, 0, 0, 0]
```
  - Result: Only Record 1 matches! Evaluated in a single CPU clock cycle across thousands of rows.

---

## 3. Advanced Database Systems [Murad Sir]

### 3.1 Distributed Database Systems (DDBMS) [Murad Sir]
- **Definition:** Data is stored across multiple geographically separated sites (e.g., Dhaka, Chattogram, Patuakhali) connected via a network, but managed so users perceive it as a single unified logical database.
- **Data Fragmentation:**
  - *Horizontal Fragmentation:* Splitting rows across sites based on selection predicates (e.g., `Dhaka_Branch` stores rows where `city = 'Dhaka'`).
  - *Vertical Fragmentation:* Splitting columns across sites based on projection (e.g., medical records vs. billing records).
  - *Mixed Fragmentation:* Combination of both.
- **Data Replication:** Full or partial duplication of tables across sites to maximize availability and read performance at the expense of update synchronization overhead.

---

### 3.2 Parallel Database Systems [Murad Sir]
- **Goal:** Improve performance through parallel execution of data operations using multiple CPUs and disks.
- **Architectures:**
  1. **Shared Memory:** All processors share common RAM and disk via a high-speed bus.
  2. **Shared Disk:** Each processor has private RAM, but all share common disk storage (SAN/NAS).
  3. **Shared Nothing (MPP):** Each node possesses private CPU, private RAM, and private disk. Scales to thousands of nodes.
- **Performance Metrics:**
  - **Speedup:** More processors running a fixed job in less time ($`T_1 / T_N = N`$).
  - **Scaleup:** More processors running proportionally larger jobs in the same time.

---

### 3.3 Data Warehousing & Data Mining [Murad Sir]
- **OLTP vs. OLAP:**
  - **OLTP (Online Transaction Processing):** Day-to-day operational transactions (inserts, updates), highly normalized, short queries, strict ACID.
  - **OLAP (Online Analytical Processing):** Complex multidimensional aggregation queries, historical trend analysis, denormalized star/snowflake schemas.
- **Data Warehouse:** Central, subject-oriented, integrated, time-variant, non-volatile repository fed by **ETL (Extract, Transform, Load)** pipelines.
- **Data Mining:** Automated extraction of predictive hidden patterns from massive datasets (Association Rule Mining, Classification, Clustering).

---

### 3.4 Database Application Security: SQL Injection (SQLi) [Sobuz Sir]
*(From Prof. Sobuz Sir's `ch9.pptx.pdf`)*

- **Vulnerability Mechanism:** Untrusted user input dynamically concatenated directly into an SQL string:
  ```java
  // VULNERABLE CODE:
  String query = "SELECT * FROM users WHERE username = '" + userInput + "' AND pass = '" + pass + "'";
  ```
  If attacker inputs: `' OR '1'='1`
  The query becomes:
  ```sql
  SELECT * FROM users WHERE username = '' OR '1'='1' AND pass = '...'
  ```
  The condition `'1'='1'` evaluates to `TRUE`, granting unauthorized authentication!
- **Definitive Mitigation (Prepared Statements / Parameterized Queries):**
  ```java
  // SECURE CODE:
  String sql = "SELECT * FROM users WHERE username = ? AND pass = ?";
  PreparedStatement pstmt = conn.prepareStatement(sql);
  pstmt.setString(1, userInput);
  pstmt.setString(2, pass);
  ResultSet rs = pstmt.executeQuery();
  ```
  The DBMS compiles the SQL Abstract Syntax Tree (AST) **before** binding user parameters; input is treated strictly as literal data, completely neutralizing code injection.
