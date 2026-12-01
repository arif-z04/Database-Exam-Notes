# Note 09: Database Administration (DBA), Security & Oracle User Profiles [Murad Sir & Sobuz Sir]

> **Course:** CCE 223 / CCE 224 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Golam Md. Muradul Bashir: `DCL.txt`, `Core RDBMS & SQL 21-7-26.pptx`  
> - Sessional Exams: `Page-3.pdf` (Pages 10–11), `Data base Question.pdf` (Page 1)  
> **Exam Coverage:** Final 2020 (Q6[A][ii]), Final 2022 (Q3[A], Q5[A]), Final 2024 (Q6[B]), Sessional Final 2024 (Q4)

---

## 1. Core Theoretical Foundations

### 1.1 Secure Password Storage Architecture [Sobuz Sir & Murad Sir]
*(Final Exam 2022, Q3[A] — 4 Marks)*

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant App as Authentication Subsystem
    participant DB as Database Catalog (DBA_USERS)

    Note over U,DB: Phase 1: User Registration
    U->>App: Submits Plaintext Password ('MySecret123')
    App->>App: Generates Cryptographic Random Salt (e.g., 128-bit)
    App->>App: Computes Hash := SHA-256(Password + Salt)
    App->>DB: Stores (Username, Salt, Hash) [Plaintext discarded]

    Note over U,DB: Phase 2: User Login Verification
    U->>App: Attempts Login with Username & Password ('MySecret123')
    App->>DB: Looks up Salt and Stored_Hash for Username
    App->>App: Computes Candidate_Hash := SHA-256(Input_Password + Salt)
    alt Candidate_Hash == Stored_Hash
        App-->>U: Login Successful (Authentication Granted)
    else Mismatch
        App-->>U: Login Denied (Invalid Credentials)
    end
```

- **Core Scheme:** Passwords must **never** be stored in plaintext. The database stores only a one-way cryptographic hash combined with a per-user random salt:

```math
\text{Stored\_Hash} = \text{HashFunction}(\text{Plaintext\_Password} \,\|\, \text{Salt})
```
- **Verification on Login:** When the user supplies a candidate password, the system retrieves their salt, hashes the candidate password with the salt, and compares the resulting hash with the stored hash. If they match, access is granted.

---

### 1.2 Oracle Profiles & Account Management [Murad Sir]

An Oracle **Profile** is a set of resource and password limits assigned to database users to control system resources and enforce security policies.

```sql
CREATE PROFILE secure_user_profile LIMIT
    FAILED_LOGIN_ATTEMPTS 5             -- Lock account after 5 bad passwords
    PASSWORD_LOCK_TIME 1                -- Keep locked for 1 day
    PASSWORD_LIFE_TIME 45               -- Password expires after 45 days
    PASSWORD_GRACE_TIME 5               -- 5 days warning before complete lock
    PASSWORD_REUSE_TIME 365             -- Cannot reuse old password within 365 days
    PASSWORD_REUSE_MAX UNLIMITED;
```

---

## 2. Solved University Final Exam Questions

---

### [Final Exam 2022, Q5[A][a]] — "Expired" Account vs. "Locked" Account [Murad Sir]
> **Question:** *"An 'expired' account is different from a 'locked' account"* — explain the statement with appropriate examples. **[3.5 Marks]**

**Answer:**

| Dimension | Expired Account (`EXPIRED`) | Locked Account (`LOCKED`) |
|---|---|---|
| **Cause / Trigger** | Triggered when the password exceeds its designated lifespan (`PASSWORD_LIFE_TIME`, e.g., 45 or 90 days), or when a DBA explicitly forces an expiration. | Triggered when a user exceeds the allowable threshold of consecutive bad passwords (`FAILED_LOGIN_ATTEMPTS`), or when a DBA manually locks it for security. |
| **User Login Behavior** | The user **CAN authenticate**, but is immediately forced to supply a new password before any other SQL commands can be executed. | The user is **strictly blocked** from logging in (`ORA-28000: the account is locked`). No password change is permitted. |
| **Self-Remediation** | The user can remediate their own account by supplying the old password and choosing a new compliant password. | The user **cannot** unlock the account themselves; intervention by a DBA (or waiting for `PASSWORD_LOCK_TIME` to lapse) is mandatory. |
| **DBA Command** | `ALTER USER john PASSWORD EXPIRE;` | `ALTER USER john ACCOUNT LOCK;` / `ALTER USER john ACCOUNT UNLOCK;` |

---

### [Final Exam 2022, Q5[A][b]] — Mutual Exclusivity of Password Reuse Parameters [Murad Sir]
> **Question:** *"PASSWORD_REUSE_MAX or PASSWORD_REUSE_TIME are mutually exclusive"* — provide an explanation for this assertion with an appropriate instance. **[3.5 Marks]**

**Answer:**
- **Definitions:**
  - `PASSWORD_REUSE_TIME`: Specifies the minimum number of days that must elapse before an old password can be reused.
  - `PASSWORD_REUSE_MAX`: Specifies the number of password changes that must occur before an old password can be reused.
- **Why They Are Mutually Exclusive:**
  - In Oracle profile architecture, if both parameters are set to numerical integers, Oracle enforces that **one of them must be set to `UNLIMITED`** for the other to take effect logically without conflict.
  - *Conflict Scenario:* Suppose `PASSWORD_REUSE_TIME = 30` (days) and `PASSWORD_REUSE_MAX = 10` (changes). If a user changes their password 10 times in a single day, `PASSWORD_REUSE_MAX` allows reuse, while `PASSWORD_REUSE_TIME` forbids it!
  - *Oracle Rule:* If you specify an integer value for one of these parameters, you must set the other parameter to `UNLIMITED`:
    ```sql
    -- Valid: Time-based restriction
    ALTER PROFILE default_prof LIMIT PASSWORD_REUSE_TIME 365 PASSWORD_REUSE_MAX UNLIMITED;

    -- Valid: Count-based restriction
    ALTER PROFILE default_prof LIMIT PASSWORD_REUSE_MAX 5 PASSWORD_REUSE_TIME UNLIMITED;
    ```

---

### [Final Exam 2020, Q6[A][ii]] — Lock Account After 5 Failed Connection Attempts in Oracle [Murad Sir]
> **Question:** If you want to lock after five consecutive failed connection attempts to the JANE account, what will have to do in Oracle for this? **[3.5 Marks]**

**Answer:**
To lock the `JANE` account after 5 consecutive failed login attempts:

1. **Step 1: Create or alter a profile with `FAILED_LOGIN_ATTEMPTS 5`:**
   ```sql
   CREATE PROFILE lock_after_5 LIMIT
       FAILED_LOGIN_ATTEMPTS 5
       PASSWORD_LOCK_TIME 1; -- Lock for 1 day (or UNLIMITED for DBA unlock only)
   ```
2. **Step 2: Assign the profile to user `JANE`:**
   ```sql
   ALTER USER JANE PROFILE lock_after_5;
   ```
3. **Verification:** If an attacker or user enters an incorrect password 5 consecutive times, Oracle locks the account with error:
   `ORA-28000: the account is locked`.
4. **Unlocking by DBA:**
   ```sql
   ALTER USER JANE ACCOUNT UNLOCK;
   ```

---

### [Final Exam 2024, Q6[B]] — Oracle Data Types, User Profiles & Expiration Views [Murad Sir]
> **Question:**  
> a) What are the different data types available in Oracle? Explain with examples. **[3.5 Marks]**  
> b) How do you display a user profile in Oracle? How can you view the account expiration dates of all users in Oracle? **[3.5 Marks]**

**Answers:**

#### a) Oracle Data Types:
1. **Character / String:**
   - `VARCHAR2(size)`: Variable-length character string (e.g., `VARCHAR2(50)` for names).
   - `CHAR(size)`: Fixed-length character string, blank-padded (e.g., `CHAR(1)` for gender).
2. **Numeric:**
   - `NUMBER(p, s)`: Precision $p$ and scale $s$ (e.g., `NUMBER(8, 2)` for salaries).
3. **Date & Time:**
   - `DATE`: Stores date and time components (century, year, month, day, hour, minute, second).
   - `TIMESTAMP`: Date with fractional seconds precision.
4. **Large Objects (LOB):**
   - `CLOB`: Character Large Object for storing massive text/documents up to 128 TB.
   - `BLOB`: Binary Large Object for raw images, video, and audio files.

#### b) Displaying User Profiles & Viewing Account Expiration Dates:
1. **How to display profile limits for a specific user profile:**
   ```sql
   -- Query DBA_PROFILES to see limits defined for profile 'SECURE_PROFILE'
   SELECT resource_name, resource_type, limit
   FROM dba_profiles
   WHERE profile = 'SECURE_PROFILE';
   ```
2. **How to view account expiration dates of all users in Oracle:**
   - The DBA queries the data dictionary view **`DBA_USERS`**:
   ```sql
   SELECT 
       username,
       account_status,
       created,
       expiry_date,
       profile
   FROM dba_users
   ORDER BY expiry_date ASC;
   ```
   *(Attributes `account_status` displays `OPEN`, `EXPIRED`, `LOCKED`, or `EXPIRED(GRACE)`, while `expiry_date` shows the exact day the password lapses).*

---

### [Sessional Final Exam 2024, Q4] — Complete Oracle Profile Lifecycle Script [Murad Sir]
> **Task:** Create profile `SECURE_PROFILE` to change passwords every 45 days, assign to `CSE`, show expired status, and re-enable user.

```sql
-- a) Create user CSE
CREATE USER CSE IDENTIFIED BY logic123;
GRANT CREATE SESSION, RESOURCE TO CSE;

-- b) Create profile SECURE_PROFILE expiring passwords every 45 days
CREATE PROFILE SECURE_PROFILE LIMIT
    PASSWORD_LIFE_TIME 45
    PASSWORD_GRACE_TIME 5
    FAILED_LOGIN_ATTEMPTS 3
    PASSWORD_LOCK_TIME 1;

-- c) Assign the SECURE_PROFILE to user CSE
ALTER USER CSE PROFILE SECURE_PROFILE;

-- d) Force expiration of user CSE to demonstrate EXPIRED state
ALTER USER CSE PASSWORD EXPIRE;

-- Verify expiration status in catalog
SELECT username, account_status, expiry_date 
FROM dba_users 
WHERE username = 'CSE';
-- Result: account_status will display 'EXPIRED'

-- e) Re-enable user CSE by resetting password
ALTER USER CSE IDENTIFIED BY newLogic456 ACCOUNT UNLOCK;
```
