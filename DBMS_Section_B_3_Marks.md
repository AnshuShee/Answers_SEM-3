# DBMS Theory Question Bank — Section B: 3-Mark Questions (40)

> **Exam Tip:** Every answer below has **6–8 clear, easy-to-remember points** with **bold keywords**. All **difference questions** are formatted in **side-by-side tables with a dividing line** — copy the same 2-column format with a center line in your exam!

---

## Q1. Define entity, attribute and relationship in the ER model.

1. **Entity:** A real-world object or thing that can be easily identified and stored in a database (e.g., `Student`, `Employee`, `Car`).
2. **Entity Representation:** Shown as a **rectangle** in an ER diagram.
3. **Attribute:** A property or characteristic that describes an entity (e.g., `Student` has `roll_no`, `name`, `age`).
4. **Attribute Representation:** Shown as an **oval (ellipse)** connected to its entity; the primary key attribute is **underlined**.
5. **Relationship:** A logical connection or association between two or more entities (e.g., `Student` *enrolls in* `Course`).
6. **Relationship Representation:** Shown as a **diamond** connected by lines to the participating entities.
7. **Simple Example:** In a college database, `Student` and `Course` are entities, `name` and `course_id` are attributes, and `Enrolls` is the relationship.

---

## Q2. Differentiate between a strong entity and a weak entity.

| Strong Entity | Weak Entity |
| :--- | :--- |
| **1. Primary Key:** Has its **own** primary key. | **1. Primary Key:** Does **not** have a complete primary key of its own. |
| **2. Dependency:** Exists **independently**. | **2. Dependency:** **Depends on a strong (owner) entity** to exist. |
| **3. ER Notation:** Drawn with a **single rectangle**. | **3. ER Notation:** Drawn with a **double rectangle**. |
| **4. Relationship Symbol:** Connected using a **single diamond**. | **4. Relationship Symbol:** Connected using a **double diamond** (identifying relationship). |
| **5. Key Attribute:** Uses a **primary key** (solid underline). | **5. Key Attribute:** Uses a **partial key / discriminator** (dashed underline). |
| **6. Participation:** May have partial or total participation. | **6. Participation:** Always has **total participation** (double line). |
| **7. Example:** `Employee` entity. | **7. Example:** `Dependent` (family member) entity belonging to an `Employee`. |

---

## Q3. Differentiate between DELETE, TRUNCATE and DROP.

**DELETE vs TRUNCATE**

| DELETE | TRUNCATE |
| :--- | :--- |
| **1. Command Type:** **DML** (Data Manipulation). | **1. Command Type:** **DDL** (Data Definition). |
| **2. What It Removes:** **Selected rows** (or all rows). | **2. What It Removes:** **All rows** from the table. |
| **3. WHERE Clause:** **Supported** (filters rows). | **3. WHERE Clause:** **Not supported**. |
| **4. Rollback:** Can be **rolled back** inside a transaction. | **4. Rollback:** Usually auto-committed (rollback supported in PostgreSQL). |
| **5. Speed:** **Slowest** (row-by-row logging). | **5. Speed:** **Very fast** (deallocates pages). |
| **6. Triggers:** **Fires** delete triggers. | **6. Triggers:** Does **not** fire row delete triggers. |
| **7. Table Structure:** **Remains intact**. | **7. Table Structure:** **Remains intact** (empty table). |

**TRUNCATE vs DROP**

| TRUNCATE | DROP |
| :--- | :--- |
| **1. Command Type:** **DDL** (Data Definition). | **1. Command Type:** **DDL** (Data Definition). |
| **2. What It Removes:** **All rows** from the table. | **2. What It Removes:** **Both data and table structure**. |
| **3. WHERE Clause:** **Not supported**. | **3. WHERE Clause:** **Not supported**. |
| **4. Rollback:** Usually auto-committed (rollback supported in PostgreSQL). | **4. Rollback:** Usually auto-committed (rollback supported in PostgreSQL). |
| **5. Speed:** **Very fast** (deallocates pages). | **5. Speed:** **Very fast** (removes metadata). |
| **6. Triggers:** Does **not** fire row delete triggers. | **6. Triggers:** Does **not** fire row delete triggers. |
| **7. Table Structure:** **Remains intact** (empty table). | **7. Table Structure:** **Completely deleted** from DB. |

---

## Q4. Differentiate between the WHERE and HAVING clauses.

| WHERE | HAVING |
| :--- | :--- |
| **1. Purpose:** Filters **individual rows**. | **1. Purpose:** Filters **groups of rows**. |
| **2. When Applied:** Applied **before** `GROUP BY`. | **2. When Applied:** Applied **after** `GROUP BY`. |
| **3. Aggregate Functions:** **Cannot** use `SUM`, `AVG`, `COUNT`, etc. | **3. Aggregate Functions:** **Can** use aggregate functions. |
| **4. Dependency on GROUP BY:** Works **without** `GROUP BY`. | **4. Dependency on GROUP BY:** Normally used **with** `GROUP BY`. |
| **5. SQL Statements:** Used with `SELECT`, `UPDATE`, `DELETE`. | **5. SQL Statements:** Used **only** with `SELECT`. |
| **6. Performance:** Reduces rows early (**faster**). | **6. Performance:** Filters after grouping (slightly later). |
| **7. Example:** `WHERE salary > 20000` | **7. Example:** `HAVING COUNT(*) > 5` |

---

## Q5. Differentiate between INNER JOIN and LEFT JOIN.

| INNER JOIN | LEFT JOIN (LEFT OUTER JOIN) |
| :--- | :--- |
| **1. Result Rows:** Returns **only matching rows** from both tables. | **1. Result Rows:** Returns **all rows from left table** + matching right rows. |
| **2. Unmatched Rows:** **Drops** unmatched rows from both tables. | **2. Unmatched Rows:** **Keeps** unmatched rows from the left table. |
| **3. NULL Values:** Does **not** insert `NULL` for non-matches. | **3. NULL Values:** Fills **right-table columns with `NULL`** when unmatched. |
| **4. Row Count:** Returns **fewer or equal** rows than LEFT JOIN. | **4. Row Count:** Returns **greater or equal** rows than INNER JOIN. |
| **5. Best Use Case:** Getting only valid matched pairs (e.g., employees with depts). | **5. Best Use Case:** Finding **missing matches** (e.g., depts with `WHERE e.emp_id IS NULL`). |
| **6. Symmetry:** Order of tables does **not** change the result. | **6. Symmetry:** Order of tables **matters** (left vs right). |
| **7. Example:** `FROM Emp e INNER JOIN Dept d ON e.dept_id = d.dept_id` | **7. Example:** `FROM Dept d LEFT JOIN Emp e ON d.dept_id = e.dept_id` |

---

## Q6. What is normalization? Why is it needed?

1. **Definition:** **Normalization** is the step-by-step process of organizing tables and columns in a database to reduce **data redundancy** and improve **data integrity**.
2. **How It Works:** It splits large, messy tables into smaller, well-structured tables using **primary keys** and **foreign keys** (based on normal forms like 1NF, 2NF, 3NF, BCNF).
3. **Removes Redundancy:** Avoids storing the same data repeatedly in multiple rows, which saves **storage space**.
4. **Prevents Insertion Anomaly:** Lets us insert new data independently (e.g., adding a new department even before hiring any employee).
5. **Prevents Deletion Anomaly:** Deleting one record does not accidentally erase other useful data.
6. **Prevents Update Anomaly:** Updating a value (like a city or department name) happens in **one place**, preventing mismatched/inconsistent data.
7. **Easier Maintenance:** Clean, modular tables are easier to understand, query, and maintain.

---

## Q7. Define 2NF and 3NF.

1. **Second Normal Form (2NF):** A table is in **2NF** if it is already in **1NF** and has **no partial dependency**.
2. **Meaning of Partial Dependency:** No non-prime attribute should depend on only **a part of a composite candidate key**.
3. **2NF Example:** If `(student_id, course_id)` is the primary key, `student_name` depends only on `student_id`, so move `(student_id, student_name)` to a separate `Student` table.
4. **Quick Rule for 2NF:** Any table in 1NF with a **single-attribute primary key** is automatically in 2NF.
5. **Third Normal Form (3NF):** A table is in **3NF** if it is already in **2NF** and has **no transitive dependency**.
6. **Meaning of Transitive Dependency:** No non-prime attribute should depend on another **non-prime attribute** (`PK → X → Y` is not allowed).
7. **3NF Example:** In `Employee(emp_id, dept_id, dept_name)`, `emp_id → dept_id → dept_name` is transitive; move `(dept_id, dept_name)` into a separate `Department` table.

---

## Q8. What is a functional dependency? Give an example.

1. **Definition:** A **functional dependency (FD)** is a rule or relationship between two sets of attributes in a table where one attribute **uniquely determines** another.
2. **Notation:** Written as **`X → Y`**, read as "`X` functionally determines `Y`" (here `X` is the **determinant** and `Y` is the **dependent**).
3. **Exact Meaning:** If two rows have the **same value of `X`**, they must have the **same value of `Y`**.
4. **Key Role:** Functional dependencies are used to find **candidate keys** and check **normal forms** (2NF, 3NF, BCNF).
5. **Simple Example:** In `Student(roll_no, name, age)`, **`roll_no → name`** and **`roll_no → age`** because each roll number belongs to only one student.
6. **Reverse May Be False:** `name → roll_no` is **not** always true, because two different students can share the same name.
7. **Types:** Common types include **trivial**, **non-trivial**, **partial**, and **transitive** dependencies.

---

## Q9. Define the ACID properties.

1. **Purpose:** **ACID** is a set of four properties that guarantee database **transactions** are reliable and keep data correct even during crashes or parallel access.
2. **A — Atomicity ("All or Nothing"):** Either **all steps** of a transaction succeed together, or **none** of them take effect (if one fails, everything rolls back).
3. **C — Consistency:** A transaction always moves the database from one **valid state** to another valid state, obeying all rules and constraints.
4. **I — Isolation:** Transactions running at the same time do **not interfere** with each other; each behaves as if running alone.
5. **D — Durability:** Once a transaction is **committed**, its changes are **permanently saved** even if power fails or the system crashes.
6. **Example:** In a bank transfer of ₹500 from A to B, both debit and credit must happen together (Atomicity), total money stays the same (Consistency), other transfers cannot see half-done data (Isolation), and the updated balance survives a crash (Durability).

---

## Q10. What is an index? Differentiate between clustered and non-clustered indexes.

> **Index:** A special data structure (usually a **B-tree**) that speeds up `SELECT` searches, just like an index at the back of a book helps locate topics quickly.

| Clustered Index | Non-Clustered Index |
| :--- | :--- |
| **1. Physical Order:** **Sorts the actual physical order** of table rows. | **1. Physical Order:** Does **not** change the physical order of table rows. |
| **2. Count per Table:** **Only 1** per table. | **2. Count per Table:** **Multiple** allowed per table. |
| **3. Leaf Nodes Store:** **Actual table data rows**. | **3. Leaf Nodes Store:** **Index key + pointer** to the actual row. |
| **4. Search Speed:** **Faster** (especially for range queries `BETWEEN`, `<`, `>`). | **4. Search Speed:** Slightly slower (needs an extra lookup to fetch the row). |
| **5. Extra Disk Space:** Needs very **little extra space**. | **5. Extra Disk Space:** Needs **separate storage space** for the index. |
| **6. Real-World Example:** Alphabetical word order in a **dictionary**. | **6. Real-World Example:** **Topic index** at the back of a textbook. |

---

## Q11. State two disadvantages of creating too many indexes.

1. **Slower Write Operations:** Every `INSERT`, `UPDATE`, and `DELETE` becomes **slower**, because the database must update the table **and every index** on it.
2. **Extra Disk Storage:** Each index stores a separate copy of indexed column values and pointers, consuming significant **disk space**.
3. **Higher Maintenance Overhead:** Indexes need periodic rebuilding, vacuuming, and **memory (RAM/cache)** to stay fast.
4. **Slower Query Planning:** With too many indexes, the **query optimizer** spends extra time checking which index to use.
5. **Diminishing Returns:** Indexes on small tables or columns with very few unique values (e.g., `gender`) give almost **no speedup**.
6. **Exam Takeaway:** Create indexes only on columns frequently used in `WHERE`, `JOIN`, `ORDER BY`, or `GROUP BY` clauses.

---

## Q12. Explain COMMIT, ROLLBACK and SAVEPOINT.

1. **Category:** `COMMIT`, `ROLLBACK`, and `SAVEPOINT` are **TCL** (Transaction Control Language) commands used to manage transactions.
2. **COMMIT:** **Permanently saves** all changes made during the current transaction into the database.
3. **Effect of COMMIT:** Once committed, changes become visible to other users and **cannot be undone** with `ROLLBACK`.
4. **ROLLBACK:** **Undoes** all uncommitted changes made since the start of the transaction (or since a savepoint) and restores the previous safe state.
5. **When ROLLBACK is Used:** Used when an **error occurs**, a rule fails, or a user cancels the operation.
6. **SAVEPOINT:** Creates a named **checkpoint/bookmark** inside a transaction so you can roll back **only part** of the transaction without losing earlier work.
7. **Example:**
   `BEGIN; INSERT ...; SAVEPOINT sp1; DELETE ...; ROLLBACK TO sp1; COMMIT;`

---

## Q13. What is a transaction? Name its states.

1. **Definition:** A **transaction** is a single **logical unit of work** made up of one or more database operations (read, insert, update, delete) that must succeed or fail together.
2. **Example:** Transferring money from Account A to Account B (debit A, then credit B) is one transaction.
3. **State 1 — Active:** The initial state where the transaction is currently **executing** its SQL operations.
4. **State 2 — Partially Committed:** The last statement has executed, and results are still in **memory** (not yet permanently written to disk).
5. **State 3 — Failed:** Normal execution cannot continue due to a **hardware crash, software error, or constraint violation**.
6. **State 4 — Aborted:** The transaction has been **rolled back** to undo all changes and restore the database to its prior consistent state.
7. **State 5 — Committed:** All changes are **permanently saved** to the database and cannot be rolled back.
8. **State 6 — Terminated:** The final state after the transaction finishes (either from Committed or Aborted) and leaves the system.

---

## Q14. What is database clustering?

1. **Definition:** **Database clustering** is the technique of connecting **multiple database servers (nodes)** together so they work as a **single unified database system**.
2. **High Availability (HA):** If one server fails, another server automatically takes over (**failover**), reducing downtime to near zero.
3. **Load Balancing:** Incoming read/write requests are **distributed** across multiple nodes so no single server gets overloaded.
4. **Data Replication:** Data is **copied/synchronized** across cluster nodes so every node has up-to-date data.
5. **Scalability:** Makes it easy to handle **more users and traffic** by adding extra nodes (**horizontal scaling**).
6. **Types:** Common architectures are **Active-Passive** (one works, one waits as backup) and **Active-Active** (all nodes handle requests together).
7. **Example:** E-commerce apps like Amazon and banking systems use database clustering to stay online 24×7.

---

## Q15. Differentiate between partitioning and sharding.

| Partitioning | Sharding |
| :--- | :--- |
| **1. Location:** Splits a table inside a **single database server**. | **1. Location:** Splits data across **multiple separate servers**. |
| **2. Scaling Type:** Improves **single-node performance & management**. | **2. Scaling Type:** Provides true **horizontal scaling** (more CPU/RAM/disk). |
| **3. Complexity:** **Simpler** to set up and maintain. | **3. Complexity:** **More complex** (routing, rebalancing, cross-shard ops). |
| **4. Query Routing:** Handled **automatically** by DBMS on one server. | **4. Query Routing:** Requires a **shard key** and routing logic. |
| **5. Joins & Transactions:** Local joins & ACID transactions are **easy and fast**. | **5. Joins & Transactions:** Cross-shard joins & distributed transactions are **hard and slow**. |
| **6. Fault Tolerance:** If server crashes, **all partitions** go down. | **6. Fault Tolerance:** If one shard crashes, **other shards keep working**. |
| **7. Example:** Splitting `Orders` by year on one PostgreSQL server. | **7. Example:** Indian users on Server 1, US users on Server 2. |

---

## Q16. What is a shard key? Why is its choice important?

1. **Definition:** A **shard key** is the specific column (or set of columns) used to decide **which shard (server)** stores each row of data (e.g., `user_id`, `region`, `order_date`).
2. **Routing Role:** Every read and write query uses the shard key to jump directly to the **correct shard** instead of searching all servers.
3. **Avoids Hotspots:** A good shard key spreads data and traffic **evenly** across all shards; a bad key puts too much load on one server (called a **hotspot**).
4. **Better Performance:** Choosing a column frequently used in `WHERE` queries ensures **single-shard queries**, which are very fast.
5. **Avoids Costly Cross-Shard Queries:** Poor shard keys force queries to scan **every shard** (scatter-gather), making them slow.
6. **Hard to Change Later:** Changing a shard key after data grows to terabytes requires **massive data migration and downtime**.
7. **Example:** `country` can cause skew if 90% of users are from one country; `user_id` with hash sharding gives a much more **balanced distribution**.

---

## Q17. Name the types of partitioning (range, list, hash) with one line each.

1. **Purpose:** Partitioning divides a large table into smaller, faster, and easier-to-manage pieces called **partitions**.
2. **Range Partitioning:** Splits rows based on a **continuous range of values** (such as dates or numbers), e.g., `Orders` split by year `2024`, `2025`, `2026`.
3. **List Partitioning:** Splits rows based on a **fixed list of specific values**, e.g., `Customers` split by region `('North', 'South')` and `('East', 'West')`.
4. **Hash Partitioning:** Applies a **hash function** to a column value and distributes rows **evenly** across partitions using the remainder (`modulus`).
5. **Range Best For:** Time-series data, logs, and easy archiving/dropping of old data.
6. **List Best For:** Categorical data like country, department, or status.
7. **Hash Best For:** Evenly balancing load when there is no natural range or category (e.g., `user_id`).

---

## Q18. What is PostgreSQL? Name two of its key features.

1. **Definition:** **PostgreSQL** is a powerful, **open-source, object-relational database management system (ORDBMS)** known for reliability, data integrity, and SQL standards compliance.
2. **License:** It is completely **free** to use, modify, and distribute under the permissive PostgreSQL License.
3. **Platform Support:** Runs on all major operating systems (Windows, Linux, macOS).
4. **Key Feature 1 — ACID & MVCC:** Fully **ACID compliant** and uses **MVCC** (Multi-Version Concurrency Control) so readers never block writers and writers never block readers.
5. **Key Feature 2 — Rich Data Types & Extensibility:** Supports `JSONB`, arrays, geometric types, custom functions, and powerful **extensions** like **PostGIS** (for maps/GPS).
6. **Other Features:** Also supports advanced indexing (`GIN`, `GiST`, `BRIN`), window functions, CTEs, and declarative partitioning.
7. **Usage:** Widely used in web apps, fintech, analytics, and geospatial applications.

---

## Q19. State the purpose of VACUUM in PostgreSQL.

1. **Why It Is Needed:** Due to **MVCC**, when a row is updated or deleted in PostgreSQL, the old version (**dead tuple**) is not removed immediately—it stays on disk.
2. **Reclaims Disk Space:** `VACUUM` removes dead tuples and marks that space **available for reuse** by future inserts/updates.
3. **Prevents Table Bloat:** Stops tables and indexes from growing unnecessarily huge over time.
4. **Prevents Transaction ID Wraparound:** Freezes old transaction IDs so PostgreSQL does not hit the 32-bit transaction ID limit and shut down.
5. **Updates Optimizer Statistics:** `VACUUM ANALYZE` refreshes table statistics so the query planner chooses **faster execution plans**.
6. **Improves Index Scans:** Updates the **Visibility Map**, enabling faster **Index-Only Scans**.
7. **Automatic Operation:** PostgreSQL runs **`autovacuum`** automatically in the background; `VACUUM FULL` shrinks the file back to the OS (but locks the table).

---

## Q20. Differentiate between JSON and JSONB in PostgreSQL.

| JSON | JSONB |
| :--- | :--- |
| **1. Storage Format:** Stored as **exact plain text**. | **1. Storage Format:** Stored in **decomposed binary format**. |
| **2. Insert Speed:** **Faster** to insert (no parsing conversion). | **2. Insert Speed:** **Slightly slower** to insert (converts to binary). |
| **3. Query Speed:** **Slower** (re-parses text on every query). | **3. Query Speed:** **Much faster** (already parsed). |
| **4. GIN Indexing:** **Not directly supported**. | **4. GIN Indexing:** **Fully supported** (very fast key/value search). |
| **5. Spaces & Key Order:** **Preserves** whitespace, key order, and duplicate keys. | **5. Spaces & Key Order:** **Removes** whitespace; ignores order; keeps **last duplicate key**. |
| **6. Operators:** Basic JSON extraction operators only. | **6. Operators:** Supports extra operators like **`@>`** (contains) & **`?`** (key exists). |
| **7. Recommendation:** Use only if exact raw text order must be kept. | **7. Recommendation:** **Recommended** for almost all real-world apps. |

---

## Q21. Name four index types supported by PostgreSQL.

1. **Purpose:** PostgreSQL provides multiple index types because different data types and query patterns need different search structures.
2. **B-tree Index (Default):** Best for **equality (`=`)** and **range (`<`, `>`, `BETWEEN`)** queries on numbers, strings, and dates.
3. **Hash Index:** Optimized **only for simple equality (`=`)** comparisons; does not support range queries.
4. **GIN (Generalized Inverted Index):** Best for **composite/multi-value data** such as `JSONB`, **arrays**, and **full-text search**.
5. **GiST (Generalized Search Tree):** Used for **complex data** like geometric shapes, maps (**PostGIS**), ranges, and nearest-neighbor searches.
6. **Bonus — BRIN (Block Range Index):** Very tiny index suited for **huge, naturally sorted tables** (like timestamped logs).

---

## Q22. State the purpose of EXPLAIN ANALYZE in PostgreSQL.

1. **Definition:** `EXPLAIN ANALYZE` is a diagnostic command that shows the **execution plan** of a SQL query **and actually runs it** to report real performance timings.
2. **Difference from EXPLAIN:** Plain `EXPLAIN` only shows **estimated** cost and rows; `EXPLAIN ANALYZE` shows **both estimated and actual** execution time and row counts.
3. **Shows Scan Type:** Tells whether PostgreSQL used a **Seq Scan** (full table scan), **Index Scan**, or **Bitmap Scan**.
4. **Shows Join Method:** Reveals the join strategy chosen (Nested Loop, Hash Join, or Merge Join).
5. **Finds Bottlenecks:** Helps identify **slow steps**, missing indexes, or inaccurate row estimates causing bad plans.
6. **Measures Total Time:** Displays **`Planning Time`** and **`Execution Time`** in milliseconds.
7. **Safety Note:** Since it **actually executes** the query, wrap `DELETE`/`UPDATE` inside `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;`.

---

## Q23. Define microservices architecture.

1. **Definition:** **Microservices architecture** is a software design style that builds an application as a collection of **small, independent, loosely coupled services**.
2. **Single Responsibility:** Each service handles **one specific business function** (e.g., User Service, Order Service, Payment Service).
3. **Independent Deployment:** Every service can be **developed, tested, deployed, and updated separately** without restarting the whole app.
4. **Independent Scaling:** Heavy services (like Search or Checkout) can be scaled independently without scaling the entire application.
5. **Own Database:** Each microservice typically owns its **own database** (**Database-per-Service** pattern) to stay decoupled.
6. **Communication:** Services talk to each other over the network using lightweight APIs (**REST/gRPC**) or **message brokers** (Kafka, RabbitMQ).
7. **Fault Isolation:** If one service crashes (e.g., Notification Service), the rest of the system (like Login or Checkout) keeps working.

---

## Q24. What is the role of an API gateway?

1. **Definition:** An **API gateway** is a **single entry point** that sits between external clients (web/mobile apps) and backend microservices.
2. **Request Routing:** Receives client requests and forwards them to the **correct microservice** (e.g., `/orders` → Order Service).
3. **Authentication & Security:** Checks login tokens (JWT/OAuth), enforces permissions, and blocks unauthorized traffic in one central place.
4. **Rate Limiting:** Limits the number of requests per user/IP to prevent abuse, overload, or DDoS attacks.
5. **Load Balancing:** Spreads incoming traffic evenly across multiple instances of a microservice.
6. **Protocol Translation & Aggregation:** Converts client requests and can **combine data** from multiple microservices into one response.
7. **Logging & Monitoring:** Centrally records request logs, metrics, and errors for easier debugging.

---

## Q25. Give two differences between monolithic and microservices architecture.

| Monolithic Architecture | Microservices Architecture |
| :--- | :--- |
| **1. Structure:** Built as **one single combined unit/codebase**. | **1. Structure:** Split into **many small independent services**. |
| **2. Deployment:** Tiny change needs **redeploying the whole app**. | **2. Deployment:** **Only the changed service** is redeployed. |
| **3. Scaling:** Scales the **entire application** together. | **3. Scaling:** Scales **only busy services** independently. |
| **4. Database:** Uses **one single shared database**. | **4. Database:** Uses **separate DB per service** (*Database-per-Service*). |
| **5. Fault Tolerance:** One major bug can crash the **entire app**. | **5. Fault Tolerance:** Failure is **isolated** to one service. |
| **6. Tech Stack:** Usually **one language/framework**. | **6. Tech Stack:** **Different languages/DBs** allowed per service. |
| **7. Best For:** Small apps, startups, simple MVPs. | **7. Best For:** Large teams & high-traffic apps (Amazon, Netflix). |

---

## Q26. Differentiate between a super key and a candidate key.

| Super Key | Candidate Key |
| :--- | :--- |
| **1. Definition:** Any set of attributes that **uniquely identifies** a row. | **1. Definition:** A **minimal super key** with no extra attributes. |
| **2. Extra Attributes:** **May contain** unnecessary attributes. | **2. Extra Attributes:** Contains **no redundant** attributes. |
| **3. Relationship:** Not every super key is a candidate key. | **3. Relationship:** **Every candidate key is a super key**. |
| **4. Removing an Attribute:** May **still** remain unique after removing extras. | **4. Removing an Attribute:** **Breaks uniqueness** if any attribute is removed. |
| **5. Count:** Usually **more** super keys than candidate keys. | **5. Count:** **Fewer** candidate keys. |
| **6. Purpose:** Broad set of unique identifiers. | **6. Purpose:** Pool from which the **Primary Key** is chosen. |
| **7. Example (`Student(roll, email, name)`):** `{roll, name}`, `{roll, email}`, `{roll, email, name}`. | **7. Example (`Student(roll, email, name)`):** `{roll}` and `{email}` only. |

---

## Q27. Differentiate between a primary key and a foreign key.

| Primary Key (PK) | Foreign Key (FK) |
| :--- | :--- |
| **1. Role:** Uniquely identifies rows in **its own table**. | **1. Role:** Links to the **PK of another table**. |
| **2. NULL Values:** **Cannot** contain `NULL`. | **2. NULL Values:** **Can** contain `NULL` (unless `NOT NULL` set). |
| **3. Duplicates:** Must be **strictly unique** (no duplicates). | **3. Duplicates:** **Duplicates allowed**. |
| **4. Count per Table:** **Only 1** per table. | **4. Count per Table:** **Multiple** allowed per table. |
| **5. Integrity Type:** Ensures **entity integrity**. | **5. Integrity Type:** Ensures **referential integrity**. |
| **6. Auto-Index:** Automatically creates a **unique index**. | **6. Auto-Index:** Usually **not** auto-indexed by default. |
| **7. Example:** `dept_id` in `Department` table. | **7. Example:** `dept_id` in `Employee` table. |

---

## Q28. What is cardinality in the ER model? Name its types.

1. **Definition:** **Cardinality** (cardinality ratio) specifies the **maximum number of entities** of one entity set that can be associated with an entity of another entity set through a relationship.
2. **Purpose:** It defines real-world business rules and helps decide where **foreign keys** or **junction tables** go during table conversion.
3. **Type 1 — One-to-One (1:1):** One entity in A connects to **at most one** entity in B, and vice versa (e.g., `Person` — `Passport`).
4. **Type 2 — One-to-Many (1:N):** One entity in A connects to **many** entities in B, but one in B connects to **only one** in A (e.g., `Department` — `Employee`).
5. **Type 3 — Many-to-One (N:1):** Many entities in A connect to **one** entity in B (e.g., `Student` — `College`).
6. **Type 4 — Many-to-Many (M:N):** Many entities in A connect to **many** entities in B (e.g., `Student` — `Course`).
7. **Notation:** Shown using `1`, `N`, `M` labels on the lines connecting entities to the relationship diamond.

---

## Q29. What is a partial dependency? Give an example.

1. **Definition:** A **partial dependency** happens when a **non-prime attribute** depends on **only a part (proper subset)** of a composite candidate key, instead of the **whole** key.
2. **When It Occurs:** It can happen **only** when the table has a **composite primary/candidate key** (2 or more columns).
3. **Problem:** Causes **data redundancy** and update/insert/delete anomalies.
4. **Normal Form Violated:** Partial dependency violates **2NF (Second Normal Form)**.
5. **Example Table:** `Enrollment(student_id, course_id, student_name, marks)` where **`(student_id, course_id)`** is the composite primary key.
6. **Partial FD:** **`student_id → student_name`** is a partial dependency because `student_name` depends only on `student_id`, not on `course_id` (`marks` depends on the whole key).
7. **How to Fix:** Split into `Student(student_id, student_name)` and `Enrollment(student_id, course_id, marks)`.

---

## Q30. What is a transitive dependency? Give an example.

1. **Definition:** A **transitive dependency** occurs when a **non-prime attribute** depends on the primary key **indirectly through another non-prime attribute**.
2. **Pattern:** If **`A → B`** and **`B → C`**, then **`A → C`** is a transitive dependency (where `A` is the key, and `B`, `C` are non-prime attributes).
3. **Problem:** Causes repeated data and **update, insert, and delete anomalies**.
4. **Normal Form Violated:** Transitive dependency violates **3NF (Third Normal Form)**.
5. **Example Table:** `Employee(emp_id, emp_name, dept_id, dept_name)` with PK `emp_id`.
6. **Transitive FD:** `emp_id → dept_id` and `dept_id → dept_name`, so **`emp_id → dept_name`** is transitive (`dept_name` depends on non-key `dept_id`).
7. **How to Fix:** Split into `Employee(emp_id, emp_name, dept_id)` and `Department(dept_id, dept_name)`.

---

## Q31. State the condition for BCNF. How does it differ from 3NF?

> **BCNF Condition:** A relation is in **BCNF** if for every non-trivial functional dependency **`X → Y`**, **`X` MUST be a super key**.

| 3NF | BCNF |
| :--- | :--- |
| **1. Condition (`X → Y`):** `X` is a super key **OR** `Y` is a **prime attribute**. | **1. Condition (`X → Y`):** **`X` MUST be a super key** (no exception). |
| **2. Strictness:** Less strict than BCNF. | **2. Strictness:** **Stricter** than 3NF (every BCNF is 3NF). |
| **3. Prime Attribute Rule:** Allows non-super-key LHS if RHS is **prime**. | **3. Prime Attribute Rule:** **Does not allow** non-super-key LHS at all. |
| **4. Dependency Preservation:** **Always** dependency-preserving. | **4. Dependency Preservation:** **May lose** some functional dependencies. |
| **5. Lossless Join:** **Always** lossless. | **5. Lossless Join:** **Always** lossless. |
| **6. Redundancy:** May still keep small FD-based redundancy. | **6. Redundancy:** Removes **all** FD-based redundancy. |

---

## Q32. What is a lossless-join decomposition?

1. **Definition:** A decomposition of table `R` into `R1` and `R2` is **lossless-join** if joining them back using a **natural join (`R1 ⋈ R2`)** gives back the **exact original table `R`** with **no extra (spurious/fake) rows** and **no missing rows**.
2. **Formula:** `R1 ⋈ R2 = R` (not a superset containing wrong tuples).
3. **Why It Matters:** Without lossless join, querying combined data produces **false combinations** of rows, corrupting query results.
4. **Condition for Binary Split:** Decomposition of `R` into `(R1, R2)` is lossless **if and only if** the common attributes **`(R1 ∩ R2)` form a super key** of either `R1` or `R2`.
5. **Simple Example:** `Emp(emp_id, name, dept_id, dept_name)` split into `R1(emp_id, name, dept_id)` and `R2(dept_id, dept_name)` is **lossless** because `R1 ∩ R2 = {dept_id}` is the primary key of `R2`.
6. **Bad Example:** Splitting on a non-unique column like `city` causes fake matches between unrelated rows (**lossy join**).
7. **Guarantee:** Always mandatory during normalization (both 3NF and BCNF guarantee lossless-join).

---

## Q33. What is dependency preservation in decomposition?

1. **Definition:** A decomposition of `R` into `R1, R2, ..., Rn` is **dependency-preserving** if **every functional dependency (FD)** in the original set `F` can be checked **inside a single decomposed table** (or derived from their union) **without joining tables**.
2. **Formula:** The union of FDs projected onto each sub-table has the same closure as `F`: **`(F1 ∪ F2 ∪ ... ∪ Fn)+ = F+`**.
3. **Why It Matters:** Checking constraints during `INSERT`/`UPDATE` becomes **fast**, because the database does **not** need expensive multi-table joins.
4. **Example:** If `R(A, B, C)` has `A → B` and `B → C`, splitting into `R1(A, B)` and `R2(B, C)` **preserves both FDs** (`A → B` in `R1`, `B → C` in `R2`).
5. **Non-Preserving Example:** Splitting the same table into `R1(A, B)` and `R2(A, C)` **loses** `B → C`, because `B` and `C` are no longer in the same table.
6. **3NF vs BCNF:** **3NF** always guarantees dependency preservation; **BCNF** sometimes has to sacrifice it to achieve stricter normalization.

---

## Q34. List the steps of query processing.

1. **Definition:** **Query processing** is the series of steps a DBMS follows to convert a user's high-level SQL query into low-level operations and return the result.
2. **Step 1 — Parsing:** Checks SQL **syntax** (grammar) and verifies that table names, column names, and user permissions exist in the **data dictionary (catalog)**.
3. **Step 2 — Translation:** Converts the validated SQL query into an internal tree/representation called **relational algebra expression**.
4. **Step 3 — Query Optimization:** Generates multiple equivalent execution plans, estimates their **cost** (disk I/O, CPU, rows), and picks the **fastest/cheapest plan**.
5. **Step 4 — Query Execution Plan Generation:** Creates the final step-by-step instructions (e.g., Index Scan → Hash Join → Sort).
6. **Step 5 — Evaluation / Execution:** The **execution engine** runs the plan on actual database files/buffer pool and returns the final rows to the user.

---

## Q35. What is query optimization? Why is it needed?

1. **Definition:** **Query optimization** is the process of choosing the **most efficient (lowest-cost) execution plan** among many possible ways to run a SQL query.
2. **Same Result, Different Speeds:** A single SQL query can be executed in many ways (different join orders, index vs table scan), all returning the **same answer**, but with huge speed differences.
3. **Saves Time:** Reduces **response time** from minutes or hours down to milliseconds.
4. **Reduces Resource Usage:** Minimizes **disk I/O, CPU usage, memory, and network traffic**.
5. **Better Concurrency:** Faster queries release **locks sooner**, allowing more users to work smoothly at the same time.
6. **Uses Statistics:** The **cost-based optimizer** uses table size, indexes, and value distributions to pick the best plan automatically (e.g., filter rows early with `WHERE` before joining).

---

## Q36. What is a correlated subquery? Give an example.

1. **Definition:** A **correlated subquery** is an inner query that **depends on a column value from the outer query** to run.
2. **Execution Behavior:** Unlike a normal subquery (which runs **once**), a correlated subquery runs **once for every row** processed by the outer query.
3. **Cannot Run Alone:** You cannot execute the inner query by itself because it refers to an alias/column of the outer query.
4. **Common Operators:** Often used with **`EXISTS`**, **`NOT EXISTS`**, or comparison operators (`>`, `=`, `<`).
5. **Performance Note:** Can be **slow** on very large tables unless properly indexed or rewritten as a `JOIN` / window function.
6. **Example (employees earning more than their own department's average):**
   ```sql
   SELECT name, salary FROM Employee e
   WHERE salary > (
       SELECT AVG(salary) FROM Employee e2
       WHERE e2.dept_id = e.dept_id
   );
   ```
7. **Link:** Here `e2.dept_id = e.dept_id` connects the inner query to the current row of the outer query.

---

## Q37. Differentiate between the IN and EXISTS operators.

| IN | EXISTS |
| :--- | :--- |
| **1. What It Checks:** Compares column against a **list or subquery values**. | **1. What It Checks:** Checks if subquery returns **at least one row** (`TRUE`/`FALSE`). |
| **2. Stop Behavior:** Usually scans the **full list/subquery**. | **2. Stop Behavior:** **Stops early** on the first matching row. |
| **3. Subquery Type:** Mostly used with **non-correlated** subqueries. | **3. Subquery Type:** Mostly used with **correlated** subqueries. |
| **4. NULL Handling:** **`NOT IN`** breaks if subquery has **any `NULL`**. | **4. NULL Handling:** **`NOT EXISTS`** handles `NULL`s **safely**. |
| **5. Performance:** Faster when **subquery result is small**. | **5. Performance:** Faster when **subquery table is large** & indexed. |
| **6. SELECT Column:** Needs a **specific column** (`SELECT dept_id`). | **6. SELECT Column:** Ignores column (`SELECT 1` is enough). |
| **7. Example:** `WHERE dept_id IN (SELECT dept_id FROM Dept)` | **7. Example:** `WHERE EXISTS (SELECT 1 FROM Emp e WHERE e.dept_id = d.dept_id)` |

---

## Q38. What is a composite index? When is it useful?

1. **Definition:** A **composite index** (multi-column index) is a single index created on **two or more columns together**, e.g., `CREATE INDEX idx_dept_sal ON Employee(dept_id, salary);`.
2. **Order Matters (Leftmost Prefix Rule):** The index works best when queries filter using the **leading (first) column** (e.g., `dept_id`, or `dept_id` AND `salary`).
3. **When Not Used:** Querying only the **second column** (`salary` alone) usually **cannot** efficiently use `(dept_id, salary)` in a standard B-tree.
4. **Useful Case 1 — Multi-Condition WHERE:** Speeds up queries like `WHERE dept_id = 10 AND salary > 50000`.
5. **Useful Case 2 — WHERE + ORDER BY:** Filtering by `dept_id` and sorting by `salary` avoids an extra sort step.
6. **Useful Case 3 — Covering Index:** If all selected columns are inside the index, the DBMS answers using an **Index-Only Scan** without touching the main table.
7. **Guideline:** Put the **equality (`=`)** column first and the **range (`<`, `>`)** column last.

---

## Q39. What is a deadlock? State one method to handle it.

1. **Definition:** A **deadlock** is a permanent stuck situation where **two or more transactions wait forever** for locks held by each other.
2. **Simple Example:** Transaction `T1` holds Lock on **Row A** and waits for **Row B**; Transaction `T2` holds Lock on **Row B** and waits for **Row A** — neither can proceed.
3. **Result:** Without database intervention, both transactions hang indefinitely and block other users.
4. **Wait-for Graph:** A deadlock exists when there is a **cycle** in the transaction wait-for graph (`T1 → T2 → T1`).
5. **Method to Handle — Deadlock Detection & Rollback:** The DBMS periodically checks for cycles in the wait-for graph; when found, it picks one transaction as a **victim**, **rolls it back (aborts)**, releases its locks, and lets the other finish.
6. **Other Methods (for reference):** **Lock timeout** (abort if waiting too long) and **Deadlock prevention** (Wait-Die / Wound-Wait timestamps or locking resources in a fixed order).

---

## Q40. Differentiate between a shared lock and an exclusive lock.

| Shared Lock (S-Lock) | Exclusive Lock (X-Lock) |
| :--- | :--- |
| **1. Purpose:** Used for **reading** data. | **1. Purpose:** Used for **writing/modifying** data. |
| **2. Multiple Users:** **Multiple transactions** can hold it together. | **2. Multiple Users:** **Only 1 transaction** can hold it at a time. |
| **3. Compatibility:** **`S + S`** is allowed; `S + X` is blocked. | **3. Compatibility:** Blocks **both `S` and `X`** locks from others. |
| **4. Access Allowed:** **Read only** (cannot modify). | **4. Access Allowed:** **Both Read and Write**. |
| **5. SQL Example:** `SELECT ... FOR SHARE;` | **5. SQL Example:** `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE;` |
| **6. Main Goal:** Safe **parallel reading**. | **6. Main Goal:** Prevents **dirty reads & lost updates**. |
