# Chapter 17: Transactions (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 799 – 830 | **Style:** Easy vocabulary, step-by-step bank examples, Mermaid diagrams, and exam cheat sheets  

---

## 17.1 Transaction Concept & ACID Properties

A **Transaction** is a group of database operations treated as **one single indivisible job**—for example, transferring <span>$</span>50 from Account $A$ to Account $B$.

Even if the power cuts out or 10,000 people use the bank at the exact same second, a DBMS protects every transaction using four famous guarantees called **ACID**:

| Letter | Property | Simple Everyday Meaning | Who Enforces It? |
|---|---|---|---|
| **A** | **Atomicity** | **"All or Nothing"** — either *every* step finishes, or *none* of them happen. | Recovery Manager |
| **C** | **Consistency** | **Rules stay true** — the database moves from one valid state to another valid state. | Application + Constraints |
| **I** | **Isolation** | **No interference** — running together gives the same result as running one by one. | Concurrency Control Manager |
| **D** | **Durability** | **Saved forever** — once committed, changes survive power cuts and crashes. | Recovery Manager (WAL Logs) |

---

## 17.2 A Simple Transaction Model (The Classic Bank Transfer)

We simplify database actions into just two commands:
- **`read(X)`:** Copies data item `X` from the database into the transaction's local memory.
- **`write(X)`:** Copies the updated local value of `X` back into the database.

### Classic Example: Transferring <span>$</span>50 from Account $A$ (<span>$</span>1000) to Account $B$ (<span>$</span>2000)

```text
Transaction T1:
  1. read(A);
  2. A := A - 50;
  3. write(A);
  4. read(B);
  5. B := B + 50;
  6. write(B);
```

See how **ACID** protects `T1`:
- **Atomicity:** If the server crashes right after step 3 (`write(A)`), <span>$</span>50 was taken from $A$ (`950`) but never added to $B$ (`2000`). Atomicity **undoes** step 3 so $A$ goes back to `1000`—money never vanishes!
- **Consistency:** The total money in the bank must stay constant: $A + B = 3000$. Before `T1`: $1000 + 2000 = 3000$. After `T1`: $950 + 2050 = 3000$. *(Temporarily during steps 3–5, `A + B = 2950`, which is an **inconsistent state**—so nobody else may see it!)*
- **Isolation:** If another transaction `T2` checks the total balance ($A + B$) while `T1` is halfway done, `T2` must **not** see `2950`! It must see either `3000` (before `T1`) or `3000` (after `T1`).
- **Durability:** Once `T1` finishes and confirms *"Transfer Successful!"*, the new balances (`950` and `2050`) must **never be lost**, even if the server crashes 1 second later.

---

## 17.3 Storage Structure (Where Data Lives)

Not all computer memory survives a crash equally well. Databases think in **3 storage types**:

1. **Volatile Storage (RAM, CPU Cache):**
   - Super fast, **but** wipes out completely the instant power goes off.
2. **Non-Volatile Storage (HDD, SSD, Flash):**
   - Keeps data even when power goes off, **but** can still be destroyed by a disk head crash, fire, or hardware failure.
3. **Stable Storage:**
   - An ideal "indestructible" storage that **never** loses data.
   - In the real world, we approximate stable storage by writing **multiple copies** across independent disks (**RAID**) and mirroring backups to remote data centers!

---

## 17.4 Transaction Atomicity and Durability (Transaction States)

Every transaction travels through a clear **life cycle of 5 states** (ending in either `Committed` or `Aborted`, both of which are **Terminated**):

```mermaid
stateDiagram-v2
    [*] --> Active: Start
    Active --> Partially_Committed: Final statement executed
    Active --> Failed: Error / crash / deadlock
    Partially_Committed --> Committed: Changes safely written to disk
    Partially_Committed --> Failed: Crash before disk flush
    Failed --> Aborted: Changes rolled back (undone)
    Committed --> [*]
    Aborted --> [*]
```

### Understanding Each State
1. **Active:** The starting state; the transaction is currently reading and writing data.
2. **Partially Committed:** The transaction finished its very last command, **but** its updates may still be sitting in volatile RAM waiting to be flushed safely to disk.
3. **Failed:** Something went wrong (power loss, divide-by-zero, constraint error, deadlock) so normal execution cannot continue.
4. **Aborted:** All partial changes have been **rolled back** (undone), restoring the database to its exact state before the transaction started. Now the DBMS has two choices:
   - **Restart** the transaction (if it failed due to a temporary hardware glitch or deadlock).
   - **Kill** the transaction (if it failed due to bad input or a logic bug—restarting would just fail again).
5. **Committed:** All updates are safely stored on non-volatile disk!

> **Two Real-World Details:**
> - **Compensating Transaction:** Once a transaction is **Committed**, you can never "rollback" it. To fix a mistake (like an accidental transfer), you must run a brand-new opposite transaction (e.g., transfer <span>$</span>50 back = a *refund*).
> - **Observable External Writes:** Actions the DBMS cannot undo—like dispensing cash at an ATM or sending an email—must **wait until after the transaction commits**!

---

## 17.5 Transaction Isolation (Why Run Transactions Concurrently?)

Running transactions strictly one after another (**Serial Execution**) is safe, **but** very slow! Running multiple transactions at the same time (**Concurrent Execution**) gives **two huge benefits**:
1. **Better Throughput & Resource Utilization:** While `T1` waits for a slow disk read, the CPU can run `T2` instead of sitting idle!
2. **Faster Average Response Time:** A tiny 1-millisecond ATM balance check doesn't get stuck waiting behind a 10-minute monthly payroll job!

### Schedules (Order of Execution)
A **Schedule** is the timeline showing the exact order in which instructions from concurrent transactions execute:
- **Serial Schedule:** Transactions run completely one after another with zero overlap (e.g., all of `T1`, then all of `T2`). **Always consistent!**
- **Concurrent (Interleaved) Schedule:** Steps of `T1` and `T2` take turns. Safe **only if** its final effect equals some serial schedule!

---

## 17.6 Serializability (Testing If a Concurrent Schedule Is Safe!)

A concurrent schedule is **Serializable** if its end result is equivalent to running the transactions in *some* serial order (either $`T_1 \to T_2`$ or $`T_2 \to T_1`$).

### 1. When Do Two Operations Conflict?
Two instructions $I_i$ (from $T_i$) and $I_j$ (from $T_j$) **conflict** if and only if **ALL THREE** are true:
1. They belong to **different transactions** ($i \neq j$).
2. They touch the **exact same data item** $Q$.
3. **At least one** of them is a **`write(Q)`**!

| Operation Pair (on same item $Q$) | Conflict? | Why? |
|---|---|---|
| `read(Q)` and `read(Q)` | **NO** | Reading doesn't change anything—order doesn't matter! |
| `read(Q)` and `write(Q)` (`RW`) | **YES** | Swapping them changes whether the read sees the old or new value. |
| `write(Q)` and `read(Q)` (`WR`) | **YES** | Swapping them changes what the read sees. |
| `write(Q)` and `write(Q)` (`WW`) | **YES** | Swapping them changes which final value stays in the database. |

### 2. Conflict Equivalence & Conflict Serializability
- Two schedules are **Conflict Equivalent** if you can turn one into the other by swapping adjacent **non-conflicting** steps.
- A schedule is **Conflict Serializable** if it is conflict equivalent to a **serial schedule**.

### 3. Testing Serializability with a Precedence Graph (Guaranteed Exam Question!)
Build a directed graph $G = (V, E)$:
1. Draw one circle (**vertex**) for each transaction ($`T_1, T_2, T_3, \dots`$).
2. Whenever an operation of $T_i$ appears **before** and **conflicts with** an operation of $T_j$, draw a **directed arrow**: $`T_i \longrightarrow T_j`$.
3. **Check for cycles:**

```math
\text{Schedule } S \text{ is Conflict Serializable} \iff \text{Precedence Graph } G \text{ has NO directed cycles (is acyclic)}
```

- **If NO cycle exists:** Find an equivalent serial order using **Topological Sort** (follow the arrows from start to finish!).
- **If a cycle exists** (like $`T_1 \to T_2 \to T_1`$): The schedule is **NOT conflict serializable**!

```mermaid
graph LR
    subgraph Safe["Acyclic -> Conflict Serializable (Order: T2, T1, T3)"]
        A2((T2)) --> A1((T1))
        A1 --> A3((T3))
        A2 --> A3
    end
    subgraph Unsafe["Cycle -> NOT Conflict Serializable"]
        B1((T1)) --> B2((T2))
        B2 --> B1
    end
```

---

## 17.7 Transaction Isolation and Atomicity (Handling Crashes Mid-Schedule)

Even a serializable schedule can break if a transaction **aborts** halfway through! We need two extra safety properties:

### 17.7.1 Recoverable Schedules
- **Rule:** If transaction $T_j$ reads a value written by transaction $T_i$, then **$T_i$ MUST commit BEFORE $T_j$ commits**!
- **Why?** Suppose $T_1$ writes `A`, then $T_2$ reads `A` and immediately **commits** (`T2` tells the user *"Done!"*). One second later, `T1` crashes and rolls back! Now `T2` committed based on fake data that never existed—and since `T2` already committed, we **cannot** undo it (**Non-recoverable schedule**!).

### 17.7.2 Cascadeless Schedules (No Domino-Effect Rollbacks!)
- **Cascading Rollback:** Even in a recoverable schedule, if $T_1$ writes `A`, $T_2$ reads it, $T_3$ reads from $T_2$, and then $T_1$ aborts—all of $T_1$, $T_2$, and $T_3$ have to roll back like falling dominoes, wasting tons of work!
- **Cascadeless Schedule Rule:** A transaction $T_j$ is **only allowed to read data written by $T_i$ AFTER $T_i$ has committed** (i.e., **zero dirty reads**!).
- **Bonus:** Every **Cascadeless** schedule is automatically **Recoverable**!

---

## 17.8 Transaction Isolation Levels (Speed vs. Safety Trade-off)

Strict serializability is the safest, **but** can slow down busy websites. So SQL lets developers pick from **4 Isolation Levels** (from weakest/fastest to strongest/safest):

| Isolation Level | Dirty Read? *(reading uncommitted data)* | Non-Repeatable Read? *(re-reading row gives new value)* | Phantom Read? *(new rows appear in range query)* | Speed |
|---|---|---|---|---|
| **1. `READ UNCOMMITTED`** | Allowed | Allowed | Allowed | Fastest |
| **2. `READ COMMITTED`** | **Prevented** | Allowed | Allowed | Fast *(common default!)* |
| **3. `REPEATABLE READ`** | **Prevented** | **Prevented** | Allowed *(prevented in some DBMS)* | Medium |
| **4. `SERIALIZABLE`** | **Prevented** | **Prevented** | **Prevented** | Safest |

> **Remember the 3 Classic Anomalies:**
> - **Dirty Read:** Reading another transaction's uncommitted change that later rolls back.
> - **Non-Repeatable Read:** Reading row `X` twice in the same transaction and getting two different values because someone updated & committed `X` in between.
> - **Phantom Read:** Running `WHERE salary > 50000` twice and seeing brand-new rows appear the second time because someone inserted a matching row in between!

---

## 17.9 Implementation of Isolation Levels (How DBMSs Enforce Isolation)

### 17.9.1 Locking (Most Common Method)
Transactions lock items before touching them:
- **Shared Lock (`S`-lock):** Needed for **reading**. Multiple transactions can hold `S`-locks on the same item at once.
- **Exclusive Lock (`X`-lock):** Needed for **writing** (and reading). Only **ONE** transaction can hold an `X`-lock; everyone else must wait!
- **Two-Phase Locking (2PL):** Phase 1 = acquire locks (never release); Phase 2 = release locks (never acquire new ones). **Guarantees conflict serializability!**
- **Strict 2PL:** Hold all `X`-locks until `COMMIT`/`ABORT` (also prevents cascading rollbacks!).
- **How SQL levels use locks:** `READ COMMITTED` releases `S`-locks right after reading; `REPEATABLE READ` holds `S`-locks until commit! *(Note: Locking can cause **Deadlocks** where $T_1$ waits for $T_2$ and $T_2$ waits for $T_1$ — solved by aborting one of them.)*

### 17.9.2 Timestamps
- Every transaction gets a unique start timestamp $TS(T_i)$ when it begins.
- Every data item tracks the latest read timestamp and write timestamp.
- If a transaction tries to read/write out of timestamp order, it is **aborted and restarted** with a fresh timestamp (no locks and no deadlocks!).

### 17.9.3 Multiple Versions (MVCC) & Snapshot Isolation
- Instead of overwriting old values in place, the database keeps **multiple historical versions** of each row!
- **Snapshot Isolation:**
  - When $T_i$ starts, it receives a consistent **private snapshot** of all committed data as of its start time.
  - **Huge Speed Win:** **Readers NEVER block writers, and writers NEVER block readers!**
  - **Conflict Rule (First-Committer-Wins):** If two concurrent transactions update the **exact same row**, the first one to commit succeeds and the second one aborts!
  - **Catch (Write Skew):** If $T_1$ and $T_2$ read the same snapshot and update **two different rows** that together violate a rule (e.g., both doctors on call taking leave at once!), Snapshot Isolation commits both—making it **non-serializable** (though fast enough that many systems accept it, or use *Serializable Snapshot Isolation* to catch write skew!).

---

## 17.10 Transactions as SQL Statements

In SQL, a transaction begins implicitly when you run a query, and ends when you run:
- `COMMIT WORK;` *(save permanently)*
- `ROLLBACK WORK;` *(undo everything)*

You can also choose the isolation level and access mode for a transaction:
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SET TRANSACTION READ ONLY;   -- optimization hint: this transaction only runs SELECTs
```

---

## 17.11 One-Minute Exam Revision Cheat Sheet

- **ACID:** **A**tomicity (all-or-nothing), **C**onsistency (invariants preserved), **I**solation (no concurrency interference), **D**urability (survives crashes).
- **3 Storage Types:** Volatile (RAM) $\to$ Non-volatile (HDD/SSD) $\to$ Stable (replicated/RAID).
- **5 Transaction States:** `Active` $\to$ `Partially Committed` $\to$ `Committed` (or $\to$ `Failed` $\to$ `Aborted`).
- **Conflicting Pairs (same item, different txns):** `RW`, `WR`, `WW` conflict; **`RR` NEVER conflicts!**
- **Serializability Test:** Build **Precedence Graph** ($`T_i \to T_j`$ on conflicts) $\implies$ **No Cycle = Conflict Serializable!** Topological sort gives the serial order.
- **Recoverable vs. Cascadeless:**
  - *Recoverable:* Writer commits before reader commits.
  - *Cascadeless:* Reader only reads **committed** data (no dirty reads, no domino aborts!).
- **4 SQL Isolation Levels:** `READ UNCOMMITTED` < `READ COMMITTED` < `REPEATABLE READ` < `SERIALIZABLE`.
- **3 Concurrency Mechanisms:** **Locking** (`S`/`X` locks, Strict 2PL), **Timestamps**, and **MVCC / Snapshot Isolation** (readers never block writers; First-Committer-Wins; watch for Write Skew!).
