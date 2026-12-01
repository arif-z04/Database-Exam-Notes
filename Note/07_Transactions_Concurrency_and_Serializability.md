# Note 07: Transaction Processing, ACID Properties & Concurrency Control [Sobuz Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Dr. Md. Samsuzzaman: `ch17(1).pptx.pdf` (Module 17: Transactions)  
> **Exam Coverage:** Final 2020 (Q1[B], Q2[B], Q2[C]), Final 2022 (Q3[B], Q3[C], Q3[D]), Final 2024 (Q3[C], Q3[D]) — **100% Guaranteed Recurrence (14 Marks)**

---

## 1. Core Theoretical Foundations

### 1.1 The Transaction Concept [Sobuz Sir]
- **Definition:** A transaction is a single logical unit of program execution that accesses and possibly updates various data items.
- **The Classic Fund Transfer Transaction ($T_1$ transferring <span>$</span>50 from Account $A$ to Account $B$):**
  ```sql
  read(A);
  A := A - 50;
  write(A);
  read(B);
  B := B + 50;
  write(B);
  ```

---

### 1.2 ACID Properties (Deep Mathematical Analysis) [Sobuz Sir]
*(Final Exam 2022 Q3[C] & Final Exam 2024 Q3[C] — 4 Marks)*

```mermaid
graph TD
    ACID["ACID Properties"]
    A["Atomicity<br>'All-or-Nothing'<br>Recovery Manager"]
    C["Consistency<br>Preserves Invariants<br>Application & Constraints"]
    I["Isolation<br>No Interleaved Interference<br>Concurrency Control"]
    D["Durability<br>Persists Across Crashes<br>WAL & Log Manager"]

    ACID --> A
    ACID --> C
    ACID --> I
    ACID --> D
```

1. **Atomicity ("All-or-Nothing"):**
   - Either all operations of the transaction are reflected properly in the database, or none are.
   - If a failure occurs between `write(A)` and `write(B)`, the DBMS **Recovery Manager** rolls back the transaction, restoring $A$'s balance so money does not vanish into thin air.
2. **Consistency (Preservation of Invariants):**
   - Execution of a transaction in isolation preserves database consistency.
   - *Invariant Example:* Total balance across accounts must remain constant:

```math
\text{Balance}(A) + \text{Balance}(B) = \text{Invariant}
```

   - Before: \$1000 + \$2000 = \$3000. After: \$950 + \$2050 = \$3000.
3. **Isolation (Independent Concurrency):**
   - Even if multiple transactions execute concurrently, the system guarantees that for every pair of transactions $`T_i, T_j`$, it appears to $T_i$ that $T_j$ either finished before $T_i$ began, or started after $T_i$ finished.
   - Intermediate uncommitted states (where <span>$</span>50 is deducted from $A$ but not yet credited to $B$) must be completely invisible to concurrent transactions.
4. **Durability (Survivability):**
   - After a transaction completes successfully and commits, the changes it has made to the database persist permanently in non-volatile storage, even if the system crashes immediately thereafter.
   - Handled via **Write-Ahead Logging (WAL)** and database checkpoints.

---

### 1.3 Transaction State Machine & Transitions [Sobuz Sir]
*(Final Exam 2022, Q3[B] — 4 Marks)*

```mermaid
stateDiagram-v2
    [*] --> Active: Begin Transaction
    Active --> Partially_Committed: Final statement executed
    Active --> Failed: Error / abort / deadlock
    Partially_Committed --> Committed: Log records flushed to disk
    Partially_Committed --> Failed: System crash before log flush
    Failed --> Aborted: Rollback & undo changes
    Aborted --> [*]
    Committed --> [*]
```

1. **Active:** The initial state; the transaction remains in this state while executing its read/write statements.
2. **Partially Committed:** Entered after the final statement has been executed. However, actual data pages or log records may still reside in volatile main memory buffers.
3. **Failed:** Entered after the system discovers that normal execution can no longer proceed (e.g., hardware crash, constraint violation, deadlock detection).
4. **Aborted:** The transaction has been rolled back and the database restored to its pre-transaction state. The system may restart the transaction or kill it.
5. **Committed:** Entered after all commit log records are safely written to non-volatile disk. The transaction has completed successfully.

---

### 1.4 Serializability Theory & Precedence Graphs [Sobuz Sir]
*(Final Exam 2022 Q3[D] & Final Exam 2024 Q3[D] — Tested Every Year)*

1. **Conflicting Operations:** Two operations $I_i$ and $I_j$ of transactions $T_i$ and $T_j$ conflict if and only if:
   - They belong to different transactions ($i \neq j$),
   - They access the **same data item** $Q$, and
   - At least one of the operations is a **`write(Q)`**.
   - *Conflict Pairs:*
     - $Read(Q) \longleftrightarrow Write(Q)$
     - $Write(Q) \longleftrightarrow Read(Q)$
     - $Write(Q) \longleftrightarrow Write(Q)$
     *(Two Reads do NOT conflict).*
2. **Conflict Serializability:** A schedule $S$ is conflict serializable if it is conflict equivalent to a serial schedule (can be transformed via swapping non-conflicting adjacent operations).
3. **Precedence / Serialization Graph ($G = (V, E)$):**
   - Vertices $V$: All transactions participating in the schedule.
   - Directed Edge $`T_i \longrightarrow T_j`$: Drawn if an operation of $T_i$ precedes and conflicts with an operation of $T_j$.
4. **The Serializability Theorem:**

```math
\text{Schedule } S \text{ is Conflict Serializable} \iff \text{Precedence Graph } G \text{ is ACYCLIC (contains NO directed cycles)}
```
   - If acyclic, topological sorting of $G$ produces an equivalent serial execution order.

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2024, Q3[D]] — Conflict Serializability Testing of Concurrent Schedules [Sobuz Sir]
> **Question:** Consider the schedule of transactions:  
>
> | Schedule (a) | | | | Schedule (b) | | |
> |---|---|---|---|---|---|---|
> | **T1** | **T2** | **T3** | | **T1** | **T2** | **T3** |
> | R(A) | | | | | | R(A) |
> | R(C) | | | | | R(A) | |
> | | R(B) | | | | | W(A) |
> | W(A) | | | | | R(B) | |
> | | | R(A) | | | W(B) | |
> | | | W(C) | | R(B) | | |
> | | W(B) | | | | | W(B) |
>
> Is this schedule: serializable? Conflict serializable? Or both? Explain your answer. **[3 Marks]**

**Complete Analysis & Answer:**

#### Analysis of Schedule (a):
Let us trace conflicting operations on shared data items $A, B, C$:
1. **On Item $A$:**
   - $T_1$ performs $W(A)$.
   - Later, $T_3$ performs $R(A)$.
   - Conflicting pair: $W_1(A)$ before $R_3(A) \implies$ **Edge $`T_1 \longrightarrow T_3`$**.
2. **On Item $C$:**
   - $T_1$ performs $R(C)$.
   - Later, $T_3$ performs $W(C)$.
   - Conflicting pair: $R_1(C)$ before $W_3(C) \implies$ **Edge $`T_1 \longrightarrow T_3`$**.
3. **On Item $B$:**
   - $T_2$ performs $R(B)$ then $W(B)$. Neither $T_1$ nor $T_3$ touches $B$.
   - No cross-transaction conflicts on $B$.

**Precedence Graph for (a):**

```math
V = \{ T_1, T_2, T_3 \}, \quad E = \{ T_1 \longrightarrow T_3 \}
```
- **Cycle Detection:** The graph contains **NO cycles**.
- **Conclusion for Schedule (a):**
  - It is **Conflict Serializable**.
  - Equivalent serial ordering: $`\langle T_1, T_2, T_3 \rangle`$ or $`\langle T_2, T_1, T_3 \rangle`$.
  - Since every conflict serializable schedule is also view serializable, it is **Both Serializable and Conflict Serializable**.

---

#### Analysis of Schedule (b):
Let us trace conflicting operations:
1. **On Item $A$:**
   - $T_3$ performs $R_3(A)$ then $W_3(A)$.
   - $T_2$ performs $R_2(A)$ before $W_3(A) \implies$ Conflicting pair $R_2(A)$ before $W_3(A) \implies$ **Edge $`T_2 \longrightarrow T_3`$**.
2. **On Item $B$:**
   - $T_2$ performs $R_2(B)$ and $W_2(B)$.
   - $T_1$ performs $R_1(B)$ after $W_2(B) \implies$ Conflicting pair $W_2(B)$ before $R_1(B) \implies$ **Edge $`T_2 \longrightarrow T_1`$**.
   - $T_3$ performs $W_3(B)$ after $R_1(B) \implies$ Conflicting pair $R_1(B)$ before $W_3(B) \implies$ **Edge $`T_1 \longrightarrow T_3`$**.
   - Also $W_2(B)$ before $W_3(B) \implies$ Edge $`T_2 \longrightarrow T_3`$.

**Precedence Graph for (b):**

```math
V = \{ T_1, T_2, T_3 \}, \quad E = \{ T_2 \longrightarrow T_1, \; T_1 \longrightarrow T_3, \; T_2 \longrightarrow T_3 \}
```
- **Cycle Detection:** Edges form a strict DAG ($`T_2 \to T_1 \to T_3`$). There are **NO cycles**.
- **Conclusion for Schedule (b):**
  - It is **Conflict Serializable**.
  - Unique topological sort serial order: $`\langle T_2, T_1, T_3 \rangle`$.
  - It is **Both Serializable and Conflict Serializable**.

---

### [Final Exam 2022, Q3[D]] — Conflict Serializability of 2-Transaction Schedule [Sobuz Sir]
> **Question:** Consider this schedule:  
>
> | T1 | T2 |
> |---|---|
> | Read(X) | |
> | | Read(X) |
> | | Write(Y) |
> | Write(Y) | |
> | Commit | |
> | | Commit |
>
> Is this schedule serializable? Conflict serializable? Explain. **[2 Marks]**

**Answer:**
1. Trace conflicting operations on item $Y$:
   - $T_2$ performs $W_2(Y)$.
   - Later, $T_1$ performs $W_1(Y)$.
   - Conflicting pair: $W_2(Y)$ before $W_1(Y) \implies$ **Directed Edge: $`T_2 \longrightarrow T_1`$**.
2. Are there any operations where $T_1$ precedes and conflicts with $T_2$?
   - On $X$: Both execute reads ($`R_1(X), R_2(X)`$). Reads do **not** conflict.
   - No edges from $T_1$ to $T_2$.
3. **Precedence Graph:** Contains exactly one edge $`T_2 \longrightarrow T_1`$, which is strictly **acyclic**.
4. **Conclusion:** The schedule is **Conflict Serializable** (equivalent serial execution order: $`\langle T_2, T_1 \rangle`$).

---

### [Final Exam 2020, Q2[B]] — The Lost Update Anomaly in Read Committed vs. Repeatable Read [Sobuz Sir]
> **Question:** The lost update anomaly is said to occur if a transaction $T_j$ reads a data item, then another transaction $T_k$ writes the data item (possibly based on a previous read), after which $T_j$ writes the data item, ignoring $T_k$'s write.  
> a. Give an example of a schedule showing the lost update anomaly.  
> b. Show that it is possible with Read Committed isolation level.  
> c. Explain why it is impossible with Repeatable Read isolation level. **[4 Marks]**

**Answer:**

#### a. Schedule Demonstrating Lost Update:
Assume Account balance $`X = \$100`$. Both $T_1$ and $T_2$ want to increment $X$ by <span>$</span>10 and <span>$</span>20:

| Time | Transaction $T_1$ | Transaction $T_2$ | Balance $X$ in DB |
|---|---|---|---|
| $t_1$ | $R_1(X) \to \text{reads } 100$ | | 100 |
| $t_2$ | | $R_2(X) \to \text{reads } 100$ | 100 |
| $t_3$ | | $W_2(X := 120)$ | 120 |
| $t_4$ | | **Commit** | 120 |
| $t_5$ | $W_1(X := 110)$ | | **110** |
| $t_6$ | **Commit** | | **110** |

*Anomaly:* $T_2$'s deposit of <span>$</span>20 is completely lost! Final balance should be <span>$</span>130, but is <span>$</span>110.

#### b. Why Possible in `READ COMMITTED`:
- Under `READ COMMITTED`, a transaction acquires a shared read lock on $X$, reads it, and **immediately releases the lock**.
- Therefore, $T_1$ reads $X$ and releases its read lock. $T_2$ is immediately permitted to acquire a write lock on $X$, write $120$, and commit.
- Later, $T_1$ overwrites $X$ based on its stale initial read of $100$.

#### c. Why Impossible in `REPEATABLE READ`:
- Under `REPEATABLE READ`, any read lock acquired by $T_1$ **must be held until the end of transaction (Commit/Abort)**.
- When $T_2$ attempts to write $X$ at time $t_3$, its write lock request is **blocked** because $T_1$ still holds a shared lock on $X$.
- $T_2$ cannot execute its write until $T_1$ commits. Thus, the lost update anomaly is mathematically prevented.

---

### [Final Exam 2020, Q2[C]] — Snapshot Isolation in Airline Booking Systems [Sobuz Sir]
> **Question:** Consider an airline database using snapshot isolation. Describe a scenario where a non-serializable execution occurs, but the airline accepts it to gain better performance. **[3 Marks]**

**Answer:**
- **Scenario (Write Skew under Snapshot Isolation):**
  - An airplane has an emergency safety constraint: *At least one senior flight engineer must remain on active standby on the aircraft.*
  - Two senior engineers, Alice ($T_1$) and Bob ($T_2$), simultaneously request to take leave.
  - Under Snapshot Isolation:
    - $T_1$ reads its private snapshot: Sees both Alice and Bob are on duty. $T_1$ concludes that Bob is working, so Alice can safely be marked 'On Leave'.
    - $T_2$ reads its private snapshot concurrently: Sees both Alice and Bob are on duty. $T_2$ concludes that Alice is working, so Bob can safely be marked 'On Leave'.
    - Since $T_1$ writes to Alice's row and $T_2$ writes to Bob's row (disjoint write sets), Snapshot Isolation detects **no write-write conflict**. Both commit!
  - *Result:* Non-serializable execution leaving zero engineers on duty.
- **Why Airlines Accept Snapshot Isolation:**
  - Full serializability requires heavy locking, causing massive lock contention, high latency, and transaction timeouts during peak booking windows.
  - Snapshot isolation provides high throughput and readers never block writers. Airlines accept rare race conditions (handling seat overbooking through compensatory vouchers) in exchange for handling millions of ad-hoc queries per second.
