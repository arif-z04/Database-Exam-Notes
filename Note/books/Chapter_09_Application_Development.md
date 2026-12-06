# Chapter 9: Application Development (Easy Study Note)

> **Book:** *Database System Concepts* (7th Edition) — Abraham Silberschatz, Henry F. Korth, S. Sudarshan  
> **Pages:** 403 – 454 | **Style:** Easy vocabulary, everyday analogies, diagrams, security examples, and exam cheat sheets  

---

## 9.1 Application Programs and User Interfaces

Most real users never type raw SQL commands. Instead, they click buttons and fill out forms in a **web browser** or **mobile app**!
- **Old Way:** Thick desktop programs installed on every computer (hard to update!).
- **Modern Way (Web & Mobile Apps):**
  - **Front End (Client):** Web browser or mobile app (shows the UI).
  - **Middle Tier (Application Server):** Runs business logic, checks security, and talks to the database.
  - **Back End (Database Server):** Stores and queries persistent data safely.

---

## 9.2 Web Fundamentals

### 9.2.1 URLs (Uniform Resource Locators)
A **URL** is the web address of a page or service:
```
https://www.pstu.ac.bd:443/students/search?dept=CCE
  │            │        │        │             │
Protocol    Server    Port   Resource Path   Query Parameters
```

### 9.2.2 HTML (HyperText Markup Language)
- **HTML** tells the browser **how to display** headings, tables, links (`<a>`), and interactive **Forms** (`<form>`).
- **Forms** let users type data (like a login box or search box) and submit it to the web server using HTTP:
  - **`GET`:** Sends parameters inside the URL (`?dept=CCE`) — good for searches/reads (bookmarkable, NOT for passwords!).
  - **`POST`:** Sends data hidden inside the HTTP request body — used for logins, uploads, and database updates!

### 9.2.3 Web Servers, HTTP, and Sessions (Cookies!)
- **HTTP is Stateless:** By default, a web server has **amnesia**—it forgets who you are as soon as it finishes sending one page!
- **Problem:** How does an online shop remember your login and shopping cart across 10 different clicks?
- **Solution — Sessions & Cookies:**
  1. When you log in, the server creates a **Session** with a random secret **Session ID** (e.g., `SID=9f8a7b...`).
  2. The server sends that Session ID to your browser inside a tiny piece of text called a **Cookie**.
  3. On every future click, your browser automatically sends the Cookie back so the server remembers *"Oh, this is Tanvir!"*

---

## 9.3 Servlets (Java Web Server Programs)

Early web servers used **CGI**, which launched a brand-new OS process for every single click—super slow under heavy traffic!

### 9.3.1 – 9.3.4 How Java Servlets Fix This
- A **Servlet** is a Java program that runs **inside** the web/application server process itself (using lightweight threads instead of heavy OS processes!).
- **Key Methods:** `doGet(request, response)` handles `GET` clicks; `doPost(request, response)` handles `POST` form submissions.
- **Sessions in Servlets:** Uses `HttpSession` (`session.setAttribute("userid", id)`) to automatically manage cookies and store user state on the server.
- **Servlet Life Cycle:** `init()` (once on startup) $\to$ `service()` / `doGet()` / `doPost()` (for every request) $\to$ `destroy()` (once on shutdown).
- **Application Server:** Software (like Apache Tomcat, WildFly) that hosts servlets, manages threads, security, and **database connection pools**.

---

## 9.4 Alternative Server-Side Frameworks

Writing raw HTML inside Java `out.println("<html>...")` gets messy fast! Modern developers use cleaner tools:

### 9.4.1 Server-Side Scripting
Mixes code right inside HTML templates, executed on the server before sending plain HTML to the browser:
- **JSP (JavaServer Pages)**, **PHP**, **ASP.NET**.

### 9.4.2 & 9.4.3 Web Application Frameworks (e.g., Django)
Frameworks eliminate repetitive boilerplate (routing URLs, database access, HTML templates, authentication, and security protections):
- **Examples:** **Django** (Python), Ruby on Rails, Spring Boot (Java), Express/Next.js (JavaScript).
- **Django's MVT Pattern:**
  - **Model:** Python classes describing database tables (Django auto-generates the SQL!).
  - **View:** Python functions handling user requests and business logic.
  - **Template:** Clean HTML files with placeholders (`{{ student.name }}`) showing data.

---

## 9.5 Client-Side Code and Web Services

### 9.5.1 JavaScript & AJAX (Fast Interactive Pages)
- **JavaScript** runs directly **inside the user's browser** (client-side) — letting pages validate forms, animate menus, and update parts of the screen instantly without reloading the entire page!
- **AJAX (`fetch` / `XMLHttpRequest`):** Lets JavaScript quietly talk to the server in the background and swap in fresh **JSON** data (like autocomplete search suggestions or infinite scroll!).

### 9.5.2 Web Services (REST & SOAP)
A **Web Service** lets one program call functions on another server over HTTP—returning machine-readable data (**JSON** or **XML**) instead of human web pages!
- **REST (Representational State Transfer):** The modern standard—uses simple URLs (`/api/students/101`), HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`), and lightweight **JSON**.
- **SOAP:** Older, heavier XML-based protocol with strict WSDL contracts.

### 9.5.3 & 9.5.4 Disconnected Operation & Mobile Apps
- Mobile phones (Android/iOS) often lose internet signal!
- Apps therefore keep a tiny local **embedded database** (like **SQLite**) on the phone so users can view/edit data offline, and **synchronize** changes back to the central server when internet returns (handling sync conflicts if two edits happen offline).

---

## 9.6 Application Architectures

### 9.6.1 Business-Logic Layer & MVC (Model–View–Controller)

Big applications split code cleanly into **3 separate roles** so designers, backend engineers, and database developers don't step on each other's toes:

```mermaid
flowchart LR
    User["User (Browser / App)"] -->|"1. Clicks / Sends Request"| C["Controller<br>(Decides what action to take)"]
    C -->|"2. Updates / Queries"| M["Model<br>(Business Logic + Data / DB)"]
    M -->|"3. Returns Data"| V["View<br>(HTML / UI Display)"]
    V -->|"4. Shows Page"| User
```

- **Model:** Holds the data and business rules (e.g., *"Can this student enroll in CCE-223?"*).
- **View:** Controls how information looks on screen (HTML/CSS/Mobile UI).
- **Controller:** Receives user clicks/inputs, tells the Model what to do, and picks which View to display.
- **Workflows:** Multi-step business processes (like *Loan Application $\to$ Manager Approval $\to$ Bank Disbursement*) that span days and multiple people.

### 9.6.2 Data-Access Layer & ORM (Object-Relational Mapping)
- **Impedance Mismatch Problem:** Programs work with **Objects** (like `Student` with a list of `Courses`), while relational databases store flat **Tables**! Writing manual SQL-to-Object glue code everywhere is boring and error-prone.
- **ORM (Object-Relational Mapping):** Automatically maps programming classes to database tables and objects to rows!
  - *Popular ORMs:* **Hibernate** (Java), **Django ORM** (Python), **Prisma / Sequelize** (Node.js).
  - *Example:* Instead of writing `INSERT INTO student ...`, you simply call `student.save()`!

---

## 9.7 Application Performance (Making Apps Fast!)

### 9.7.1 Reducing Overhead by Caching
Opening database connections and running repeated queries from scratch is expensive. Three classic speedups:

1. **Connection Pooling:** Opening a brand-new DB connection for every web click is super slow. A **Connection Pool** keeps a ready group of open DB connections alive and lends them out to requests in milliseconds!
2. **Query / Object Caching (Redis, Memcached):** Keep frequently requested data (like homepage news or product catalogs) in ultra-fast **RAM** memory so the database doesn't get hammered repeatedly.
   - *Watch out:* Whenever the real database is updated, stale cache entries must be **invalidated / refreshed**!
3. **Web Page / CDN Caching:** Cache static images, CSS, JS, and public pages on servers geographically close to users.

### 9.7.2 Parallel Processing
When one server isn't enough for millions of users:
- Run **multiple web/application servers** behind a **Load Balancer**.
- Use **Read Replicas** (copies of the database for heavy `SELECT` reads) or **Sharding/Partitioning** (splitting tables across multiple DB servers).

---

## 9.8 Application Security (High-Priority Exam Section!)

Web apps are exposed to the entire internet, making security **critical**. Know these **6 major threats and defenses**:

### 9.8.1 SQL Injection (SQLi)
- **What it is:** Attacker types sneaky SQL code into a form box (like `' OR '1'='1` or `'; DROP TABLE student; --`) that gets glued directly into your SQL string!
- **How to Stop It 100%:** **ALWAYS use Prepared Statements / Parameterized Queries** (`?` placeholders) so user input is treated strictly as literal data, **never** as executable SQL code!

### 9.8.2 Cross-Site Scripting (XSS) & Cross-Site Request Forgery (CSRF)
| Attack | Simple Explanation | How to Defend |
|---|---|---|
| **XSS (Cross-Site Scripting)** | Attacker posts malicious `<script>...</script>` JavaScript (e.g., inside a comment). When a victim views the page, their browser runs the attacker's script and steals their **Session Cookie**! | **Escape/sanitize** all user-supplied HTML (`<` $\to$ `&lt;`) before displaying it, and mark session cookies **`HttpOnly`**! |
| **CSRF (Cross-Site Request Forgery)** | Victim is logged into their bank. Attacker tricks them into visiting a malicious site that secretly submits a hidden `POST` transfer request to the bank—and the browser automatically attaches the victim's bank cookie! | Embed a secret, random per-session **CSRF Token** in every form and verify it on the server (`SameSite` cookies also help!). |

### 9.8.3 Password Leakage (Secure Password Storage!)
- **NEVER** store passwords in plaintext (and never use plain unsalted hashes, which fail against precomputed **Rainbow Tables**!).
- **Best Practice (Salted One-Way Cryptographic Hash):**
  1. Generate a unique random **Salt** for every user.
  2. Store `Hash(password || salt)` using a slow hash function (e.g., **Argon2 / bcrypt / PBKDF2**).
  3. On login, hash `(entered_password || user_salt)` and compare with the stored hash!
- Also enforce **account lockouts** after repeated failed attempts (stops brute-force guessing) and use **HTTPS** so passwords aren't sniffed on Wi-Fi.

### 9.8.4 & 9.8.5 Application-Level Authentication & Authorization
- **Why not create a real SQL database user for all 10 million Facebook users?** Managing millions of DB accounts breaks connection pooling and SQL `GRANT` is too coarse (table-level, not row-level!).
- **How real web apps do it:** The application server logs into the database using **one shared application DB account**, handles user login (**Authentication** — passwords, OTP/2FA, OAuth/SSO), and checks per-row permissions (**Application-Level Authorization**) inside its own code (e.g., *"Only let user `U` edit posts where `post.author_id == U`"*).

### 9.8.6 & 9.8.7 Audit Trails & Privacy
- **Audit Trail:** A tamper-proof log recording **who** did **what**, **when**, and on **which record**—crucial for catching insider fraud and investigating breaches.
- **Privacy:** Collect only necessary personal data, anonymize data shared for research/analytics, and ensure removing names alone isn't enough (combining ZIP code + birthdate + gender can still re-identify people!).

---

## 9.9 Encryption and Its Applications

**Encryption** scrambles readable **plaintext** into unreadable **ciphertext** using a secret **key**, so stolen files or sniffed network traffic are useless to attackers.

### 9.9.1 Two Types of Encryption

| Feature | Symmetric-Key Encryption | Public-Key (Asymmetric) Encryption |
|---|---|---|
| **Keys Used** | **One shared secret key** for both encrypting and decrypting. | **A key pair:** Public Key (shared openly) + Private Key (kept strictly secret). |
| **Speed** | **Very fast** (great for huge files & databases). | **Slow** (heavy math). |
| **Examples** | **AES**, DES | **RSA**, ECC |
| **Main Challenge** | How to safely share the secret key over the internet? | Solved! Anyone can encrypt with your Public Key; only your Private Key can decrypt it. |

> **Hybrid Encryption (How HTTPS/TLS Works):** Use slow **Public-Key** encryption at the start just to safely exchange a temporary **Symmetric session key**, then switch to ultra-fast **Symmetric (AES)** encryption for all the actual data!

### 9.9.2 Encryption Support in Databases
- **What can be encrypted?** Entire disk/database (**TDE — Transparent Data Encryption**), individual tables, or sensitive columns (like credit card numbers).
- **Trade-off with Column Encryption:** Encrypted values look random, so **range queries (`WHERE salary > 50000`) and normal B+ tree indexes stop working** on encrypted columns unless decrypted first!
- **Key Management:** Never store the encryption key right next to the encrypted database—keep keys in a secure **Hardware Security Module (HSM)** or separate Key Vault!

### 9.9.3 Digital Signatures, Certificates & Challenge–Response
- **Digital Signature:** Encrypt a hash of a message with your **Private Key** $\to$ anyone can verify with your **Public Key** that the message really came from you and wasn't tampered with (*authentication + integrity + non-repudiation*).
- **Digital Certificate & CA:** How do you know a website's Public Key really belongs to your bank and not a hacker? A trusted **Certificate Authority (CA)** digitally signs a **Digital Certificate** binding `"rupali-bank.com"` to its Public Key!
- **Challenge–Response Authentication:** Instead of sending a secret password over the network, the server sends a random number (*challenge*), the user encrypts/hashes it with their secret key (*response*), proving identity without ever exposing the secret!

---

## 9.10 One-Minute Exam Revision Cheat Sheet

1. **HTTP & Sessions:** HTTP is stateless $\to$ **Cookies** + **Sessions** keep users logged in across clicks (`GET` for reads, `POST` for logins/writes).
2. **Server Side:** **Servlets** (fast threads inside server, unlike slow CGI), **JSP/PHP**, **Django/Spring** frameworks.
3. **Client Side:** **JavaScript + AJAX** (updates pages without reload), **REST Web Services** (JSON over HTTP), **SQLite** for offline mobile sync.
4. **Architecture:** **MVC** separates **Model** (data/logic), **View** (UI), **Controller** (routing); **ORM** (Hibernate/Django) maps objects to relational tables automatically.
5. **Performance:** **Connection Pooling** (reuse DB connections), **RAM Caching** (Redis/Memcached + cache invalidation), **Parallel Load Balancing / Replicas**.
6. **Top Security Attacks & Fixes:**
   - **SQL Injection** $\to$ **Prepared Statements** (`?` parameters).
   - **XSS** $\to$ **HTML output escaping** + `HttpOnly` cookies.
   - **CSRF** $\to$ **Secret CSRF Tokens** + `SameSite` cookies.
   - **Password Storage** $\to$ **Per-user Salt + Slow One-Way Hash** (`Hash(password || salt)`).
7. **Encryption:** **Symmetric (AES)** = fast, 1 shared key; **Asymmetric (RSA)** = Public + Private key pair; **HTTPS** combines both + **CA Digital Certificates**.
