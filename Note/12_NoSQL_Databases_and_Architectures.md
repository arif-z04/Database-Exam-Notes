# Note 12: Introduction to NoSQL Databases, CAP Theorem, Consistency & Polyglot Persistence [Sobuz Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Source Material:**  
> - Prof. Dr. Md. Samsuzzaman ("Sobuz Sir"): `unit1 NOSQL.pptx` (Unit 1 — Introduction to NoSQL, 89 Slides)  
> **Key Themes:** NoSQL Fundamentals, 4+2 Data Models, CAP Theorem, RDBMS vs. NoSQL, Inverted Indexes, Multi-Model DBs, Distributed Consistency Methods, ACID vs. BASE, Polyglot Persistence

---

## 1. Understanding NoSQL Databases [Sobuz Sir]

### 1.1 What Is a NoSQL Database? [Sobuz Sir]
- **NoSQL** stands for **"Not Only SQL"** — a broad family of database systems that do not rely exclusively on the traditional rigid row-and-column relational model.
- Built to store, manage, and retrieve **semi-structured, unstructured, and rapidly evolving data** at massive web scale.
- Instead of strict ACID transactions on a single vertical server, most NoSQL systems embrace **horizontal scaling across distributed clusters**, prioritizing **Availability** and **Partition Tolerance** (guided by the CAP theorem).
- **Popular Examples:** MongoDB, Apache Cassandra, Redis, Amazon DynamoDB, Neo4j, Elasticsearch.

### 1.2 Brief History of NoSQL [Sobuz Sir]
| Era | Milestone |
|---|---|
| **1970s – Early 2000s** | Relational Databases (RDBMS) dominated with normalized tables and ACID transactions. |
| **Mid-2000s** | Web-scale giants (Google, Amazon, Facebook) hit severe RDBMS bottlenecks under billions of users and massive data growth. |
| **2006** | **Google Bigtable** paper introduced distributed wide-column storage (inspired HBase & Cassandra). |
| **2007** | **Amazon Dynamo** paper introduced a highly available, eventually consistent key-value store (inspired DynamoDB, Riak, Cassandra). |
| **2009** | The term **"NoSQL"** was popularized at an open-source distributed databases meetup. |
| **2010s – Present** | Mature ecosystem supporting Big Data, real-time analytics, cloud-native apps, **Multi-Model NoSQL**, and **NewSQL** systems. |

### 1.3 Core Features: Scalability, Cost & Flexibility [Sobuz Sir]
1. **Schema Flexibility (Dynamic / Schema-less):** Records in the same collection can have different fields; new attributes can be added without expensive downtime or `ALTER TABLE` migrations.
   - *Real-World Case (**Airbnb + MongoDB**):* Rapidly evolved property listing and booking structures during agile sprints without redesigning database schemas for every new feature.
2. **Horizontal Scalability (Scale-Out):** Instead of buying one mega-expensive server (*vertical scaling / scale-up*), NoSQL grows by adding low-cost **commodity servers** to a cluster using **sharding (data partitioning)** and **peer-to-peer replication**.
   - *Real-World Case (**Netflix + Cassandra**):* Handles billions of writes per day globally with zero single point of failure, adding nodes seamlessly during traffic spikes (like major show launches). Cloud NoSQL (DynamoDB, Firestore) also offers automatic elastic scaling.
3. **Cost Efficiency:** Open-source licensing, commodity hardware, and pay-as-you-go cloud pricing avoid steep proprietary RDBMS licensing costs—*though teams must weigh this against the operational expertise needed to run distributed clusters.*
4. **High Availability & Fault Tolerance:** Built-in data replication across multiple nodes/data centers keeps the system running even if individual servers fail.
5. **Model-Tailored APIs:** Specialized query interfaces optimized for documents, key lookups, full-text search, or graph traversals.

---

## 2. Business Drivers & Classification of NoSQL Databases [Sobuz Sir]

### 2.1 Five Core Business Drivers of NoSQL Adoption [Sobuz Sir]
1. **Volume:** Storing and processing terabytes to petabytes of data from web apps, social media, and IoT sensors.
2. **Velocity:** Ingesting and querying streaming data in real time (e.g., fraud detection, ride matching, live recommendations).
3. **Variety:** Handling diverse data formats—JSON documents, logs, time-series metrics, multimedia, and social graphs—that do not fit flat tables.
4. **Agility:** Short agile release cycles demand databases that evolve quickly without rigid schema migrations.
5. **Cost Pressure:** Reducing Total Cost of Ownership (TCO) via open-source software and cheap commodity hardware.

### 2.2 Classification & Comparison of the Four Primary NoSQL Models [Sobuz Sir]

```mermaid
graph TD
    NoSQL["NoSQL Database Ecosystem"]
    KV["Key-Value Stores<br>(Redis, DynamoDB, Riak)"]
    Doc["Document Databases<br>(MongoDB, Couchbase)"]
    Col["Column-Family / Columnar<br>(Cassandra, HBase)"]
    Graph["Graph & Triple Stores<br>(Neo4j, Neptune, Jena)"]
    Search["Search Engines<br>(Elasticsearch, Solr)"]
    Multi["Hybrid / Multi-Model<br>(ArangoDB, Cosmos DB)"]

    NoSQL --> KV
    NoSQL --> Doc
    NoSQL --> Col
    NoSQL --> Graph
    NoSQL --> Search
    NoSQL --> Multi
```

| Category | Data Structure | Representative Systems | Best Use Cases | Main Trade-Off |
|---|---|---|---|---|
| **Key-Value** | Unique `Key -> Opaque Value` pairs | Redis, DynamoDB, Riak, Voldemort | Caching, user sessions, shopping carts, leaderboards | Ultra-fast ($< 1$ ms), but limited querying beyond key lookup |
| **Document** | Self-describing JSON / BSON / XML documents grouped in collections | MongoDB, Couchbase, DocumentDB | CMS, user profiles, e-commerce catalogs, agile web apps | Rich nested queries & indexing, but cross-document joins are costly |
| **Column-Family (Columnar)** | Rows grouped into wide, sparse **Column Families** (`RowKey + Family + Qualifier`) | Apache Cassandra, HBase, Bigtable | Write-heavy time-series, IoT logs, streaming analytics | Massive write throughput & compression, but requires careful query-first modeling |
| **Graph** | **Nodes** (entities) + **Edges** (relationships) + properties | Neo4j, Amazon Neptune | Social networks, fraud rings, recommendation engines | Blazing-fast multi-hop traversals, not meant for bulk transactional writes |

- **Industry Selection Cases:**
  - **Uber:** Uses low-latency key-value stores for millisecond driver–rider matching alongside specialized stores for geospatial and billing workloads.
  - **LinkedIn:** Built **Voldemort** (key-value) for fast lookups, used document approaches for evolving content feeds, and evaluated column-family stores for billions of daily analytics events—benchmarking empirically using frameworks like **YCSB (Yahoo Cloud Serving Benchmark)**.

---

## 3. CAP Theorem & RDBMS vs. NoSQL [Sobuz Sir]

### 3.1 The CAP Theorem (Eric Brewer, 2000) [Sobuz Sir]
A distributed data store can simultaneously guarantee **at most two** of the following three properties:

```mermaid
graph TD
    C["C: Consistency<br>(Every read gets the latest write or an error)"]
    A["A: Availability<br>(Every request gets a non-error response)"]
    P["P: Partition Tolerance<br>(System keeps working despite network splits)"]

    C ---|"CA: Single-node RDBMS<br>(Not partition-tolerant)"| A
    C ---|"CP: HBase, MongoDB<br>(Sacrifices availability during split)"| P
    A ---|"AP: Cassandra, DynamoDB<br>(Uses eventual consistency)"| P
```

1. **Consistency (C):** Every read returns the **most recent write** (or an error); all nodes see the exact same data at the same time.
2. **Availability (A):** Every request to a non-failing node receives a **non-error response** (without guaranteeing it has the absolute latest write).
3. **Partition Tolerance (P):** The system continues operating even if a **network partition** drops or delays messages between clusters/nodes.

> **Practical Reality of CAP:** Network failures are unavoidable in real distributed systems, so **P is mandatory**. When a network partition occurs, architects must choose between:
> - **CP Systems** (*HBase, MongoDB in strict config*): Refuse some reads/writes to avoid returning stale/conflicting data (**choose for banking/finance**).
> - **AP Systems** (*Cassandra, Amazon DynamoDB*): Stay online and accept writes on both sides of the split, reconciling later via **eventual consistency** (**choose for shopping carts/social feeds**).
> - **CA Systems:** Only truly possible on a **non-partitioned single-node** database.
> - *CAP Is a Spectrum:* **Amazon DynamoDB** started as an AP store (so shopping carts never fail), then added optional strongly consistent reads where stale data is unacceptable!

### 3.2 Limitations of Relational Databases & How NoSQL Solves Them [Sobuz Sir]

| Limitation of Traditional RDBMS | How NoSQL Addresses It |
|---|---|
| **Rigid predefined schemas** make evolving apps slow and expensive. | **Dynamic / schema-less** records evolve without downtime or migrations. |
| **Vertical scaling** hits hardware and cost ceilings on a single server. | **Horizontal scaling** adds cheap commodity nodes linearly across clusters. |
| **Expensive `JOIN`s** bottleneck at scale (e.g., **Twitter's early MySQL** social graph struggled with follower JOINs, prompting a move to distributed stores like **Manhattan**). | **Denormalized & embedded data models** (or native graph edges) avoid costly multi-table JOINs. |
| **Poor fit for unstructured / semi-structured data** (JSON, logs, graphs). | **Native JSON/BSON, wide-column, and graph models** store complex data directly. |
| **Strict distributed ACID locking** increases latency and hurts throughput. | **Relaxed / tunable consistency** prioritizes low latency and high availability. |

### 3.3 Direct Comparison: RDBMS vs. NoSQL [Sobuz Sir]

| Dimension | Relational Database (RDBMS) | NoSQL Database |
|---|---|---|
| **Data Model** | Fixed tables (rows & columns) | Key-Value, Document, Column-Family, Graph, Search |
| **Schema** | Rigid, predefined upfront | Dynamic / schema-less |
| **Scaling** | Primarily Vertical (Scale-Up) | Built for Horizontal (Scale-Out / Sharding) |
| **Transaction Model** | Strict **ACID** | Typically **BASE** (or tunable consistency) |
| **Query Language** | Standardized **SQL** | Model-specific APIs, JSON queries, CQL, Cypher, SPARQL |
| **Joins** | Strong, native multi-table JOINs | Avoided via embedding/denormalization (or graph edges) |
| **Ideal For** | Banking, ERP, accounting, strict relational integrity | Real-time web apps, social media, IoT, caching, Big Data |

> **Bridging the Gap — NewSQL:** Systems like **Google Spanner** and **CockroachDB** combine full **ACID relational guarantees** with **NoSQL-style horizontal scalability**.

---

## 4. Deep Dive: Managing Diverse Data Types [Sobuz Sir]

### 4.1 Columnar (Column-Family) Stores [Sobuz Sir]
- Stores data grouped by **columns / column families** (`Row Key` $\to$ `Column Family` $\to$ `Column Qualifier` $\to$ `Value + Timestamp`) instead of full rows.
- **Advantages:** High compression ratio, fast analytical scans over selected columns, handles sparse data cleanly, and supports massive write throughput.
- **Real-World Case (**Spotify + Cassandra**):** Stores billions of sparse, time-stamped listening events and playlist updates across global users with linear horizontal scaling.

### 4.2 Key-Value Stores [Sobuz Sir]
- Simplest model: maps a unique **Key** to an **opaque Value** (string, JSON blob, binary object).
- **Advantages:** Sub-millisecond read/write latency; ideal for caching, session storage, shopping carts, and live leaderboards (**Redis, DynamoDB, Riak**).
- **Limitation:** Because the engine treats values as opaque blobs, querying *inside* values requires external indexing or scanning.

### 4.3 Triple Stores (Semantic Web / RDF) [Sobuz Sir]
- Stores knowledge as **`Subject – Predicate – Object`** statements following the W3C **RDF (Resource Description Framework)** standard (e.g., `'Tanvir' — 'studiesAt' — 'PSTU'`).
- Queried using **SPARQL** (designed for traversing RDF fact graphs).
- **Examples:** Apache Jena, AllegroGraph, Amazon Neptune.
- **Best For:** Knowledge graphs, ontologies, linked open data, and **formal semantic reasoning** (inferring new facts automatically from rules!).

### 4.4 Graph Stores (Property Graphs) [Sobuz Sir]
- Extends simple triples into **Property Graphs** (like **Neo4j**), where both **Nodes** and **Directed Edges** can carry rich key-value attributes.
- **Why Better Than RDBMS for Networks:** Multi-hop queries (*"friends of friends who work at Google"*) traverse direct memory pointers in milliseconds instead of performing exponentially slow self-JOINs.
- **Real-World Case (**LinkedIn Economic Graph**):** Connects hundreds of millions of members, companies, skills, and jobs to power *"People You May Know"* and job recommendations.

---

## 5. Document Databases & Search Engines [Sobuz Sir]

### 5.1 Document Databases [Sobuz Sir]
- Store self-contained hierarchical records in **JSON, BSON, or XML**, grouped into **Collections** (similar to tables, but documents inside a collection do not need identical fields).
- **Key Features:**
  - **Embedding** related data (e.g., author + comments inside one article document) eliminates JOINs.
  - **Secondary indexes** on nested fields allow rich queries beyond primary key lookups.
  - **Sharding** partitions large collections across servers via a *shard key*.
  - **Aggregation Pipelines** (e.g., MongoDB) perform filtering, grouping, and analytics inside the DB.
- **Real-World Case (**Forbes + MongoDB**):** Powered its Content Management System (CMS) to store diverse article formats, embedded media, and version history without schema migrations, absorbing breaking-news traffic spikes effortlessly.

### 5.2 Search Engines as NoSQL Systems [Sobuz Sir]
- Systems like **Elasticsearch** and **Apache Solr** are specialized NoSQL stores built for **fast, relevance-ranked full-text search** across unstructured/semi-structured text.
- **Core Search Mechanics:**
  1. **Inverted Index:** Maps each unique word (term) directly to the list of documents containing it—like the index at the back of a textbook—avoiding slow full-document scans!
  2. **Text Analysis Pipeline:**
     - **Tokenization:** Splits sentences into individual terms.
     - **Stemming / Lemmatization:** Normalizes variants (*"running", "runs", "ran"* $\to$ *"run"*).
     - **Stop-Word Removal:** Drops low-value filler words (*"the", "and", "is"*).
  3. **Relevance Ranking (**TF-IDF** and **BM25**):** Scores documents by how relevant they are to the query (far smarter than exact boolean matching!).
  4. **Faceted Search & Near Real-Time Indexing:** Enables e-commerce sidebar filters (brand, price, rating) and makes newly edited content searchable within seconds.
- **Real-World Cases:** **Wikipedia** (fuzzy full-text article search) and **GitHub** (indexing billions of lines of code in near real time) both rely on **Elasticsearch**.
- **Modern Pattern:** Use a **Document DB** as the *system of record* + **Elasticsearch** as the *search layer*, synced via **Change Data Capture (CDC)** pipelines (and increasingly extended with **Vector / Semantic Search** using ML embeddings!).

---

## 6. Hybrid (Multi-Model) NoSQL & Consistency Methods [Sobuz Sir]

### 6.1 Hybrid / Multi-Model NoSQL Databases [Sobuz Sir]
- Combine **two or more data models** (document + graph + key-value + columnar) inside **one unified database engine** (e.g., **ArangoDB**, **Azure Cosmos DB**).
- **How They Work:** Store data in one shared internal format while exposing multiple query APIs—so the exact same record can be read as a JSON document, looked up by key, or traversed in a graph!
- **Benefit:** Eliminates data duplication and synchronization pipelines between separate databases.
- **Real-World Case (**eBay**):** Combined document storage (product listings) with graph queries (product recommendations) in a unified store, simplifying code and keeping listings and recommendations consistent.

### 6.2 Four Consistency Models in NoSQL [Sobuz Sir]
1. **Strong Consistency:** Every read immediately returns the latest committed write (same as RDBMS).
2. **Eventual Consistency:** Replicas may temporarily disagree, but are guaranteed to **converge** to the same value once updates stop propagating.
3. **Tunable Consistency (*e.g., Cassandra*):** Developers choose the exact consistency level **per query** (e.g., `ONE`, `QUORUM`, `ALL`) to trade latency for accuracy on a case-by-case basis.
4. **Causal Consistency:** Guarantees that **causally related** operations (e.g., a question posted before its reply) are seen in the exact same order by every node, while unrelated operations may appear in different orders.

### 6.3 Five Techniques for Applying Consistency in Distributed Systems [Sobuz Sir]
1. **Quorum Reads & Writes ($R$, $W$, $N$):**
   - For $N$ replicas, a write succeeds when $W$ nodes confirm it, and a read queries $R$ nodes (returning the newest version).
   - **Strong Consistency Formula:**
     ```math
     R + W > N
     ```
     Because the read set and write set are guaranteed to **overlap** on at least one up-to-date replica!
2. **Vector Clocks:** Logical timestamp vectors tracking the causal history of updates across replicas without needing synchronized physical clocks—allowing the system to detect concurrent conflicting writes.
   - *Real-World Case (**Amazon Shopping Cart**):* Uses vector clocks to track simultaneous cart edits across devices and resolves conflicts by taking the **union** of both carts (never losing an item a customer wanted to buy!).
3. **CRDTs (Conflict-Free Replicated Data Types):** Special mathematical data structures (like grow-only counters or sets) that **merge concurrent updates automatically** without conflicts.
4. **Read-Repair:** When a read detects an outdated replica, the system repairs that stale replica in the background.
5. **Hinted Handoff:** If a target node is temporarily down, a neighboring node saves a *"hint"* containing the missed write and replays it automatically once the failed node recovers.

---

## 7. ACID vs. BASE & Polyglot Persistence [Sobuz Sir]

### 7.1 ACID vs. BASE Direct Comparison [Sobuz Sir]

- **ACID:** **A**tomicity, **C**onsistency, **I**solation, **D**urability.
- **BASE:**
  - **B**asically **A**vailable: System guarantees a response even during partial failures.
  - **S**oft state: Internal state may change over time even without new user input (as background sync/replication catches up).
  - **E**ventually consistent: All replicas converge to the same state once updates finish propagating.

| Feature | ACID (Traditional RDBMS) | BASE (Distributed NoSQL) |
|---|---|---|
| **Top Priority** | Strict correctness & strong consistency | High availability, low latency & partition tolerance |
| **Mechanism** | Pessimistic locking / strict isolation | Optimistic replication, conflict resolution, eventual convergence |
| **Temporary Stale Reads?** | Never allowed | Allowed briefly while replicas sync |
| **Scalability** | Harder to scale horizontally | Scales horizontally across global clusters |
| **Examples** | Oracle, PostgreSQL, MySQL | Cassandra, Amazon DynamoDB, Riak |
| **Best Use Cases** | Banking, billing, financial ledgers, inventory deduction | Social feeds, likes/views, shopping carts, live GPS tracking |

### 7.2 Polyglot Persistence [Sobuz Sir]
- **Definition:** Using **multiple different database technologies together within one single application**, matching each microservice/data type to the storage engine best suited for it!
- **Real-World Industry Examples:**

```mermaid
flowchart TD
    NF["Netflix Platform (Polyglot Persistence)"]
    NF --> C["Apache Cassandra<br>(Column-Family / BASE)<br>Billions of Viewing History Writes"]
    NF --> M["MySQL<br>(RDBMS / ACID)<br>Customer Billing & Payments"]
    NF --> E["Elasticsearch<br>(Search Engine)<br>Fast Movie & Show Full-Text Search"]
```

  - **Uber:** Uses **ACID RDBMS** for driver payments & financial accuracy, paired with **BASE NoSQL** for high-velocity real-time GPS location tracking.
  - **Netflix:** Uses **Cassandra** (viewing history), **MySQL** (billing), and **Elasticsearch** (catalog search).
- **Trade-Offs & Advanced Patterns:**
  - *Benefits:* Best performance, scalability, and fit for every workload.
  - *Challenges:* Higher operational complexity, specialized team skills, cross-store data sync (**CDC pipelines**), and distributed transactions across microservices (coordinated via the **Saga Pattern** instead of a single global ACID lock!).

---

## 8. Key Discussion Questions & Exam-Ready Answers [Sobuz Sir]

#### Q1: In a network partition, would you prioritize Consistency (CP) or Availability (AP) for an online banking system? Why?
- **Answer:** Prioritize **Consistency (CP)**. In banking, allowing an account to be double-spent or displaying wrong balances during a network split causes direct financial loss and legal violations. Temporarily rejecting transactions until nodes reconnect is far safer than corrupting account balances.

#### Q2: How do the four major NoSQL models represent relationships differently?
- **Answer:**
  - **Key-Value:** Does not model relationships natively (apps must resolve linked keys manually).
  - **Document:** Uses **embedding** (nesting child objects inside the parent JSON) or manual document ID references.
  - **Column-Family:** Uses **denormalization** (duplicating related attributes into query-specific wide rows).
  - **Graph:** Treats relationships (**edges**) as first-class citizens stored directly with pointers between **nodes**, enabling instant multi-hop traversals.

#### Q3: How does an inverted index speed up full-text search compared to scanning documents?
- **Answer:** Scanning documents checks every word of every document ($O(N \times L)$). An **inverted index** pre-maps each unique term directly to the exact list of document IDs containing it—so looking up a keyword jumps straight to matching documents in near-constant/logarithmic time and immediately ranks them via **BM25 / TF-IDF**.

#### Q4: Why might a company use ACID for one service and BASE for another in the same system?
- **Answer:** Because different features have different tolerance for stale data vs. downtime! For example, at **Uber**, financial driver payouts require **ACID** (zero tolerance for inconsistent money balances), whereas live driver GPS coordinates require **BASE** (slight millisecond lag is harmless, while ultra-high write availability is critical).

#### Q5: What risks come with Polyglot Persistence, and how do Hybrid (Multi-Model) databases or NewSQL help?
- **Answer:** Polyglot persistence increases DevOps complexity, monitoring cost, skill requirements, and cross-database synchronization bugs (requiring CDC and Saga patterns). **Multi-model databases** (*ArangoDB, Cosmos DB*) consolidate multiple models into one engine, while **NewSQL** (*Google Spanner, CockroachDB*) delivers distributed horizontal scaling without sacrificing ACID transactions.
