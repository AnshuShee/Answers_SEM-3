# DBMS Theory Question Bank — Section B: 3-Mark Questions (40)

> **Quick Exam Tip:** Short, simple, one-line points for fast revision. **Bold words** = main keywords for full marks! All differences are in **strictly 2-column tables**.

---

## Q1. Define entity, attribute and relationship in the ER model.

1. **Entity:** A real-world object stored in a database (e.g., `Student`, `Teacher`).
2. **Entity Symbol:** Drawn as a **rectangle**.
3. **Attribute:** A property of an entity (e.g., `roll_no`, `name`, `age`).
4. **Attribute Symbol:** Drawn as an **oval**; primary key is **underlined**.
5. **Relationship:** A link between two or more entities (e.g., `Student` *enrolls* `Course`).
6. **Relationship Symbol:** Drawn as a **diamond**.
7. **Example:** `Student` (entity) + `name` (attribute) + `Enrolls` (relationship) + `Course` (entity).

---

## Q2. Differentiate between a strong entity and a weak entity.

| Strong Entity | Weak Entity |
| :--- | :--- |
| **1. Primary Key:** Has its **own** primary key. | **1. Primary Key:** Has **no** full primary key of its own. |
| **2. Existence:** Exists **alone** (independent). | **2. Existence:** **Depends** on a strong entity. |
| **3. Box Symbol:** **Single** rectangle. | **3. Box Symbol:** **Double** rectangle. |
| **4. Relationship Symbol:** **Single** diamond. | **4. Relationship Symbol:** **Double** diamond. |
| **5. Key Line:** **Solid** underline. | **5. Key Line:** **Dashed** underline (partial key). |
| **6. Participation:** Can be partial or total. | **6. Participation:** Always **total** (double line). |
| **7. Example:** `Employee`. | **7. Example:** `Dependent` (family member). |

---

## Q3. Differentiate between DELETE, TRUNCATE and DROP.

**DELETE vs TRUNCATE**

| DELETE | TRUNCATE |
| :--- | :--- |
| **1. Type:** **DML** command. | **1. Type:** **DDL** command. |
| **2. Removes:** **Selected** or all rows. | **2. Removes:** **All** rows only. |
| **3. WHERE:** **Allowed**. | **3. WHERE:** **Not allowed**. |
| **4. Rollback:** **Yes** (easy undo). | **4. Rollback:** Mostly **No** (auto-commit). |
| **5. Speed:** **Slow** (row by row). | **5. Speed:** **Fast**. |
| **6. Triggers:** **Fires** delete triggers. | **6. Triggers:** **Does not** fire triggers. |
| **7. Table Left?:** **Yes**, structure stays. | **7. Table Left?:** **Yes**, empty structure stays. |

**TRUNCATE vs DROP**

| TRUNCATE | DROP |
| :--- | :--- |
| **1. Type:** **DDL** command. | **1. Type:** **DDL** command. |
| **2. Removes:** **Only data** (all rows). | **2. Removes:** **Data + whole table**. |
| **3. WHERE:** **Not allowed**. | **3. WHERE:** **Not allowed**. |
| **4. Rollback:** Mostly **No** (auto-commit). | **4. Rollback:** Mostly **No** (auto-commit). |
| **5. Speed:** **Fast**. | **5. Speed:** **Very fast**. |
| **6. Triggers:** **Does not** fire. | **6. Triggers:** **Does not** fire. |
| **7. Table Left?:** **Yes** (empty table exists). | **7. Table Left?:** **No** (table is gone). |

---

## Q4. Differentiate between the WHERE and HAVING clauses.

| WHERE | HAVING |
| :--- | :--- |
| **1. Filters:** Individual **rows**. | **1. Filters:** **Groups** of rows. |
| **2. Order:** Runs **before** `GROUP BY`. | **2. Order:** Runs **after** `GROUP BY`. |
| **3. Aggregates:** **No** (`SUM`, `AVG`, `COUNT`). | **3. Aggregates:** **Yes**, allowed. |
| **4. Needs GROUP BY?:** **No**. | **4. Needs GROUP BY?:** Usually **Yes**. |
| **5. Used With:** `SELECT`, `UPDATE`, `DELETE`. | **5. Used With:** Only `SELECT`. |
| **6. Speed:** **Faster** (filters early). | **6. Speed:** Filters later. |
| **7. Example:** `WHERE salary > 20000` | **7. Example:** `HAVING COUNT(*) > 5` |

---

## Q5. Differentiate between INNER JOIN and LEFT JOIN.

| INNER JOIN | LEFT JOIN |
| :--- | :--- |
| **1. Returns:** **Only matching** rows. | **1. Returns:** **All left** rows + matching right rows. |
| **2. Unmatched Rows:** **Dropped**. | **2. Unmatched Rows:** Left rows **kept**. |
| **3. NULL Values:** No extra `NULL`s. | **3. NULL Values:** Right side gets **`NULL`**. |
| **4. Row Count:** **Less** or equal. | **4. Row Count:** **More** or equal. |
| **5. Use Case:** Only valid pairs. | **5. Use Case:** Find **missing** matches (`IS NULL`). |
| **6. Table Order:** Order does **not** matter. | **6. Table Order:** Order **matters**. |
| **7. Example:** `Emp INNER JOIN Dept` | **7. Example:** `Dept LEFT JOIN Emp` |

---

## Q6. What is normalization? Why is it needed?

1. **Definition:** Organizing data into clean tables to **reduce duplicate data**.
2. **Method:** Splits big tables into smaller tables using **keys** (`1NF, 2NF, 3NF, BCNF`).
3. **Saves Space:** Removes repeated values (**low redundancy**).
4. **No Insert Problem:** Add new data anytime (e.g., new dept with no staff).
5. **No Delete Problem:** Deleting one row does **not** lose other info.
6. **No Update Problem:** Change a value in **one place** only (**consistency**).
7. **Easy to Manage:** Clean tables are easier to query and maintain.

---

## Q7. Define 2NF and 3NF.

1. **Memory Trick:** **`2NF` = No Partial**, **`3NF` = No Transitive**.
2. **2NF Rule:** Must be in **1NF** + **no partial dependency**.
3. **Partial Means:** Non-key column depends on **only part** of a composite key.
4. **2NF Shortcut:** Single-column PK in 1NF = **automatically 2NF**.
5. **3NF Rule:** Must be in **2NF** + **no transitive dependency**.
6. **Transitive Means:** Non-key column depends on **another non-key column** (`PK → X → Y`).
7. **3NF Example:** `emp_id → dept_id → dept_name` → move `(dept_id, dept_name)` to a new table.

---

## Q8. What is a functional dependency? Give an example.

1. **Definition:** A rule where one column **uniquely decides** another column.
2. **Symbol:** **`X → Y`** (read: `X` determines `Y`).
3. **Names:** `X` = **determinant**, `Y` = **dependent**.
4. **Rule:** Same `X` value = **must have same `Y`** value.
5. **Use:** Helps find **candidate keys** and check **normal forms**.
6. **Example:** `roll_no → name` (one roll no = one student name).
7. **Reverse Note:** `name → roll_no` is **false** (two students can have same name).

---

## Q9. Define the ACID properties.

1. **Purpose:** Four rules that keep database **transactions safe and reliable**.
2. **A — Atomicity:** **All or nothing** (all steps succeed, or all undo).
3. **C — Consistency:** Database stays **valid** before and after the transaction.
4. **I — Isolation:** Parallel transactions do **not disturb** each other.
5. **D — Durability:** Once **committed**, data stays saved even after a **crash**.
6. **Example:** Bank transfer — debit & credit happen together (**A**), total money same (**C**), hidden until done (**I**), saved forever (**D**).

---

## Q10. What is an index? Differentiate between clustered and non-clustered indexes.

> **Index:** A shortcut structure (like a book's index) that makes `SELECT` searches **very fast**.

| Clustered Index | Non-Clustered Index |
| :--- | :--- |
| **1. Row Order:** **Sorts** actual table rows. | **1. Row Order:** Does **not** sort table rows. |
| **2. Count:** **Only 1** per table. | **2. Count:** **Many** per table. |
| **3. Leaf Nodes:** Store **actual rows**. | **3. Leaf Nodes:** Store **key + pointer**. |
| **4. Speed:** **Faster** for ranges. | **4. Speed:** Slightly slower (extra lookup). |
| **5. Space:** Very **less** extra space. | **5. Space:** Needs **extra** disk space. |
| **6. Example:** Word order in a **dictionary**. | **6. Example:** **Index page** at back of a book. |

---

## Q11. State two disadvantages of creating too many indexes.

1. **Slow Writes:** `INSERT`, `UPDATE`, `DELETE` become **slower** (every index must update).
2. **More Disk Space:** Indexes take **extra storage** on disk.
3. **Uses More RAM:** Extra indexes eat up **cache memory**.
4. **More Maintenance:** Needs extra cleaning/rebuilding work.
5. **Slow Planning:** Optimizer wastes time choosing between many indexes.
6. **Rule:** Index only columns used often in `WHERE`, `JOIN`, or `ORDER BY`.

---

## Q12. Explain COMMIT, ROLLBACK and SAVEPOINT.

1. **Type:** All three are **TCL** (Transaction Control) commands.
2. **COMMIT:** **Permanently saves** all changes in the database.
3. **After COMMIT:** Changes **cannot** be undone with `ROLLBACK`.
4. **ROLLBACK:** **Undoes** all unsaved changes and restores old state.
5. **When Used:** Used on **error**, crash, or cancel.
6. **SAVEPOINT:** Sets a **bookmark/checkpoint** to undo only **part** of a transaction.
7. **Example:** `BEGIN; INSERT ...; SAVEPOINT sp1; DELETE ...; ROLLBACK TO sp1; COMMIT;`

---

## Q13. What is a transaction? Name its states.

1. **Definition:** A single **unit of work** (one or more SQL steps) done together.
2. **Example:** Bank transfer = debit A + credit B.
3. **1. Active:** Query is currently **running**.
4. **2. Partially Committed:** Last step done, still in **RAM** (not on disk yet).
5. **3. Failed:** Stopped due to **error or crash**.
6. **4. Aborted:** All changes **rolled back** (undone).
7. **5. Committed:** Changes **saved permanently** on disk.
8. **6. Terminated:** Transaction **finished** and closed.

---

## Q14. What is database clustering?

1. **Definition:** Joining **multiple DB servers (nodes)** to act as **one system**.
2. **Always Online:** If one server fails, another takes over (**failover**).
3. **Load Balancing:** Shares user requests across **all servers**.
4. **Replication:** Copies data across nodes so all stay **synced**.
5. **Scaling:** Easy to add more servers when **traffic grows**.
6. **Types:** **Active-Passive** (backup waits) and **Active-Active** (all work).
7. **Example:** Used by banks & Amazon for **24×7 uptime**.

---

## Q15. Differentiate between partitioning and sharding.

| Partitioning | Sharding |
| :--- | :--- |
| **1. Server:** **One** database server. | **1. Server:** **Multiple** separate servers. |
| **2. Goal:** Better **single-server** speed. | **2. Goal:** **Horizontal scaling** (huge data). |
| **3. Setup:** **Easy** and simple. | **3. Setup:** **Complex** to manage. |
| **4. Routing:** Automatic by DBMS. | **4. Routing:** Needs a **shard key**. |
| **5. Joins:** **Easy and fast**. | **5. Joins:** **Slow and hard** across shards. |
| **6. Failure:** Server down = **all down**. | **6. Failure:** Only **one shard** down. |
| **7. Example:** `Orders` by year on 1 PC. | **7. Example:** India on Server 1, US on Server 2. |

---

## Q16. What is a shard key? Why is its choice important?

1. **Definition:** Column used to decide **which server (shard)** stores each row.
2. **Fast Lookup:** Sends queries directly to the **right shard**.
3. **Even Load:** Good key spreads data **evenly** (no server overload).
4. **Avoids Hotspots:** Bad key dumps too much traffic on **one shard**.
5. **Fast Queries:** Avoids scanning **all shards** at once.
6. **Hard to Change:** Changing it later needs **huge data migration**.
7. **Example:** `user_id` is balanced; `country` can be skewed.

---

## Q17. Name the types of partitioning (range, list, hash) with one line each.

1. **Meaning:** Splitting a big table into smaller, faster parts (**partitions**).
2. **Range:** Splits by **value range** (dates/numbers) — e.g., `2024`, `2025`, `2026`.
3. **List:** Splits by **fixed list** of values — e.g., `('North', 'South')`.
4. **Hash:** Splits **evenly** using a **hash function** (`hash % N`).
5. **Use Range For:** Time/date logs & easy deletion of old data.
6. **Use List For:** Fixed groups like country, city, or status.
7. **Use Hash For:** Balancing load evenly (e.g., by `user_id`).

---

## Q18. What is PostgreSQL? Name two of its key features.

1. **Definition:** Free, **open-source object-relational database (ORDBMS)**.
2. **Cost:** Completely **free** under PostgreSQL License.
3. **OS Support:** Works on **Windows, Linux, macOS**.
4. **Feature 1 — ACID & MVCC:** Safe transactions; **readers don't block writers**.
5. **Feature 2 — Advanced Data Types:** Supports **`JSONB`, arrays, and extensions** (e.g., `PostGIS`).
6. **Other Extras:** Supports CTEs, window functions, `GIN`/`GiST` indexes, partitioning.
7. **Used In:** Web apps, banking, maps, and analytics.

---

## Q19. State the purpose of VACUUM in PostgreSQL.

1. **Why Needed:** Updates/deletes leave old unused rows (**dead tuples**) on disk.
2. **Frees Space:** Marks dead tuple space **ready to reuse**.
3. **Stops Bloat:** Keeps table size from **growing huge**.
4. **Prevents ID Wraparound:** Freezes old transaction IDs so DB **never stops**.
5. **Fresh Stats:** `VACUUM ANALYZE` helps optimizer pick **faster plans**.
6. **Faster Indexes:** Updates **Visibility Map** for faster scans.
7. **Auto Mode:** **`autovacuum`** runs automatically in the background.

---

## Q20. Differentiate between JSON and JSONB in PostgreSQL.

| JSON | JSONB |
| :--- | :--- |
| **1. Storage:** Plain **text**. | **1. Storage:** Fast **binary** format. |
| **2. Insert Speed:** **Faster**. | **2. Insert Speed:** Slightly **slower**. |
| **3. Query Speed:** **Slower** (re-parses). | **3. Query Speed:** **Much faster**. |
| **4. GIN Index:** **No**. | **4. GIN Index:** **Yes** (fast search). |
| **5. Spaces & Order:** **Keeps** exact text/order. | **5. Spaces & Order:** **Removes** spaces; drops duplicates. |
| **6. Operators:** Basic only. | **6. Operators:** Extra (`@>`, `?`). |
| **7. Best Choice:** Raw text only. | **7. Best Choice:** **Recommended** for apps. |

---

## Q21. Name four index types supported by PostgreSQL.

1. **Why Many Types?** Different data needs different fast-search methods.
2. **1. B-tree (Default):** Best for **`=`, `<`, `>`, `BETWEEN`** on numbers/text/dates.
3. **2. Hash:** Only for simple **equality (`=`)** checks.
4. **3. GIN:** Best for **`JSONB`, arrays, and full-text search**.
5. **4. GiST:** Best for **maps/shapes (`PostGIS`)** and ranges.
6. **Bonus — BRIN:** Tiny index for **huge sorted tables** (e.g., logs by date).

---

## Q22. State the purpose of EXPLAIN ANALYZE in PostgreSQL.

1. **Definition:** Shows the query **execution plan AND real run time**.
2. **vs EXPLAIN:** `EXPLAIN` = **estimate only**; `EXPLAIN ANALYZE` = **actually runs** it.
3. **Scan Type:** Shows **Seq Scan** vs **Index Scan**.
4. **Join Type:** Shows **Nested Loop**, **Hash Join**, or **Merge Join**.
5. **Finds Slow Spots:** Helps spot **missing indexes** or bottlenecks.
6. **Timing:** Prints **`Planning Time`** and **`Execution Time`** (ms).
7. **Safety:** Wrap `DELETE`/`UPDATE` in `BEGIN; ... ROLLBACK;`!

---

## Q23. Define microservices architecture.

1. **Definition:** App built as **many small, independent services**.
2. **One Job Each:** e.g., `User`, `Order`, `Payment` services.
3. **Separate Deploy:** Update **one service** without restarting the whole app.
4. **Separate Scale:** Scale **only busy services** (e.g., Checkout).
5. **Own Database:** Each service has its **own DB** (*Database-per-Service*).
6. **Talks Via:** **REST/gRPC** APIs or **Kafka/RabbitMQ**.
7. **Fault Isolation:** One service crashes ≠ whole app crashes.

---

## Q24. What is the role of an API gateway?

1. **Definition:** **Single front door** between users and all microservices.
2. **Routing:** Sends `/orders` to Order Service, `/users` to User Service.
3. **Security:** Checks **login tokens (JWT)** in one place.
4. **Rate Limiting:** Blocks spam/too many requests.
5. **Load Balancing:** Spreads traffic across healthy servers.
6. **Combine Data:** Merges results from multiple services into one reply.
7. **Logging:** Records all request logs and errors centrally.

---

## Q25. Give two differences between monolithic and microservices architecture.

| Monolithic Architecture | Microservices Architecture |
| :--- | :--- |
| **1. Structure:** **One single** big app. | **1. Structure:** **Many small** services. |
| **2. Deploy:** Redeploy **whole app**. | **2. Deploy:** Deploy **only 1 service**. |
| **3. Scaling:** Scale **everything** together. | **3. Scaling:** Scale **only busy** service. |
| **4. Database:** **One shared** DB. | **4. Database:** **Separate DB** per service. |
| **5. Failure:** Bug can crash **whole app**. | **5. Failure:** Stays inside **one service**. |
| **6. Tech Stack:** Usually **one** language. | **6. Tech Stack:** **Many** languages allowed. |
| **7. Best For:** Small apps / startups. | **7. Best For:** Big teams / huge traffic. |

---

## Q26. Differentiate between a super key and a candidate key.

| Super Key | Candidate Key |
| :--- | :--- |
| **1. Definition:** Any set that **uniquely identifies** a row. | **1. Definition:** **Smallest (minimal)** super key. |
| **2. Extra Columns:** **Can have** extra columns. | **2. Extra Columns:** **No** extra columns. |
| **3. Rule:** Not all super keys are candidate keys. | **3. Rule:** **Every** candidate key is a super key. |
| **4. Remove 1 Col:** May **still** stay unique. | **4. Remove 1 Col:** **Loses** uniqueness. |
| **5. Count:** Usually **more**. | **5. Count:** Usually **fewer**. |
| **6. Use:** Broad unique identifier set. | **6. Use:** Used to pick the **Primary Key**. |
| **7. Example (`roll, email, name`):** `{roll, name}`, `{roll, email}`. | **7. Example (`roll, email, name`):** `{roll}`, `{email}`. |

---

## Q27. Differentiate between a primary key and a foreign key.

| Primary Key (PK) | Foreign Key (FK) |
| :--- | :--- |
| **1. Job:** Uniquely identifies rows in **own table**. | **1. Job:** Links to **PK of another table**. |
| **2. NULL?:** **No `NULL`** allowed. | **2. NULL?:** **`NULL` allowed**. |
| **3. Duplicates?:** **No duplicates**. | **3. Duplicates?:** **Duplicates allowed**. |
| **4. Count:** **Only 1** per table. | **4. Count:** **Many** per table. |
| **5. Integrity:** **Entity** integrity. | **5. Integrity:** **Referential** integrity. |
| **6. Auto-Index:** **Yes**, created automatically. | **6. Auto-Index:** Usually **No**. |
| **7. Example:** `dept_id` in `Department`. | **7. Example:** `dept_id` in `Employee`. |

---

## Q28. What is cardinality in the ER model? Name its types.

1. **Definition:** Shows **how many** rows of one table can link to another.
2. **Use:** Helps place **foreign keys** and **junction tables** correctly.
3. **1. One-to-One (`1:1`):** 1 links to 1 (e.g., `Person` — `Passport`).
4. **2. One-to-Many (`1:N`):** 1 links to many (e.g., `Dept` — `Employees`).
5. **3. Many-to-One (`N:1`):** Many link to 1 (e.g., `Students` — `College`).
6. **4. Many-to-Many (`M:N`):** Many link to many (e.g., `Students` — `Courses`).
7. **Symbol:** Written as `1`, `N`, `M` on lines beside the diamond.

---

## Q29. What is a partial dependency? Give an example.

1. **Definition:** A non-key column depends on **only part** of a composite key.
2. **When?:** Happens **only** with a **2+ column primary key**.
3. **Problem:** Causes **duplicate data** and update errors.
4. **Violates:** Breaks **2NF**.
5. **Example Table:** `Enroll(student_id, course_id, student_name, marks)` with PK `(student_id, course_id)`.
6. **Partial FD:** `student_id → student_name` (does not need `course_id`!).
7. **Fix:** Split into `Student(student_id, student_name)` and `Enroll(student_id, course_id, marks)`.

---

## Q30. What is a transitive dependency? Give an example.

1. **Definition:** A non-key column depends on PK **through another non-key column**.
2. **Pattern:** **`A → B`** and **`B → C`**, so **`A → C`**.
3. **Problem:** Causes **repeated data** and anomalies.
4. **Violates:** Breaks **3NF**.
5. **Example Table:** `Emp(emp_id, name, dept_id, dept_name)` with PK `emp_id`.
6. **Transitive FD:** `emp_id → dept_id → dept_name` (`dept_name` depends on `dept_id`).
7. **Fix:** Split into `Emp(emp_id, name, dept_id)` and `Dept(dept_id, dept_name)`.

---

## Q31. State the condition for BCNF. How does it differ from 3NF?

> **BCNF Rule:** For every non-trivial FD **`X → Y`**, **`X` MUST be a super key**.

| 3NF | BCNF |
| :--- | :--- |
| **1. Rule (`X → Y`):** `X` is super key **OR** `Y` is **prime**. | **1. Rule (`X → Y`):** `X` **MUST** be a super key. |
| **2. Strictness:** Less strict. | **2. Strictness:** **Stricter** than 3NF. |
| **3. Prime Exception:** **Allowed**. | **3. Prime Exception:** **Not allowed**. |
| **4. Keeps All FDs?:** **Always Yes**. | **4. Keeps All FDs?:** **Sometimes No**. |
| **5. Lossless Join?:** **Always Yes**. | **5. Lossless Join?:** **Always Yes**. |
| **6. Redundancy:** Small chance remains. | **6. Redundancy:** **Zero** FD redundancy. |

---

## Q32. What is a lossless-join decomposition?

1. **Definition:** Joining split tables back gives the **exact original table** (`R1 ⋈ R2 = R`).
2. **No Fake Rows:** Zero extra (**spurious**) rows and zero lost rows.
3. **Why Needed:** Wrong joins give **wrong query answers**.
4. **Rule:** Common column **`(R1 ∩ R2)`** must be a **super key** of `R1` or `R2`.
5. **Good Example:** `Emp(emp_id, name, dept_id)` + `Dept(dept_id, dept_name)` (`dept_id` is PK of `Dept`).
6. **Bad Example:** Splitting on non-unique `city` creates **fake pairs** (lossy).
7. **Guarantee:** Always true in **3NF and BCNF**.

---

## Q33. What is dependency preservation in decomposition?

1. **Definition:** Every FD rule can be checked inside **one split table** (no join needed).
2. **Formula:** **`(F1 ∪ F2 ∪ ... ∪ Fn)+ = F+`**.
3. **Why Needed:** Fast `INSERT`/`UPDATE` checks without slow joins.
4. **Good Example:** `R(A,B,C)` with `A→B, B→C` → `R1(A,B)` + `R2(B,C)` (**both kept**).
5. **Bad Example:** `R1(A,B)` + `R2(A,C)` (**loses `B→C`**).
6. **3NF vs BCNF:** **3NF always** preserves FDs; **BCNF may not**.

---

## Q34. List the steps of query processing.

1. **Meaning:** How DBMS turns SQL text into final answer rows.
2. **1. Parsing:** Checks **syntax** and confirms tables/columns exist.
3. **2. Translation:** Converts SQL into **relational algebra**.
4. **3. Optimization:** Picks the **fastest, lowest-cost** plan.
5. **4. Plan Generation:** Builds step-by-step instructions (Scan → Join → Sort).
6. **5. Execution:** Runs the plan on disk/RAM and **returns rows**.

---

## Q35. What is query optimization? Why is it needed?

1. **Definition:** Picking the **fastest execution plan** out of many options.
2. **Same Answer:** Different plans give the same rows, at **very different speeds**.
3. **Saves Time:** Cuts query time from **minutes to milliseconds**.
4. **Saves Resources:** Uses less **CPU, RAM, and disk I/O**.
5. **Better Concurrency:** Finishes fast, so **locks release early**.
6. **How It Decides:** Uses **table stats & indexes** (e.g., filters `WHERE` early).

---

## Q36. What is a correlated subquery? Give an example.

1. **Definition:** Inner query that **uses a column from the outer query**.
2. **Runs:** **Once per row** of the outer query (normal subquery runs once total).
3. **Alone?:** **Cannot** run by itself.
4. **Common With:** `EXISTS`, `NOT EXISTS`, `>`, `=`.
5. **Speed:** Can be **slow** without indexes.
6. **Example (salary > own dept average):**
   ```sql
   SELECT name, salary FROM Employee e
   WHERE salary > (SELECT AVG(salary) FROM Employee e2 WHERE e2.dept_id = e.dept_id);
   ```
7. **Key Link:** `e2.dept_id = e.dept_id` connects inner to outer.

---

## Q37. Differentiate between the IN and EXISTS operators.

| IN | EXISTS |
| :--- | :--- |
| **1. Checks:** Matches a **list / values**. | **1. Checks:** **At least 1 row** exists (`TRUE`/`FALSE`). |
| **2. Stop Rule:** Scans **full list**. | **2. Stop Rule:** **Stops** at first match. |
| **3. Type:** Mostly **non-correlated**. | **3. Type:** Mostly **correlated**. |
| **4. NULLs:** **`NOT IN`** breaks on `NULL`! | **4. NULLs:** **`NOT EXISTS`** is safe. |
| **5. Faster When:** Subquery result is **small**. | **5. Faster When:** Subquery table is **large**. |
| **6. SELECT:** Needs a **column** (`dept_id`). | **6. SELECT:** Anything (`SELECT 1`). |
| **7. Example:** `dept_id IN (SELECT dept_id ...)` | **7. Example:** `EXISTS (SELECT 1 ... WHERE ...)` |

---

## Q38. What is a composite index? When is it useful?

1. **Definition:** One index on **2 or more columns** — e.g., `(dept_id, salary)`.
2. **Leftmost Rule:** Works best when filtering the **first column** (`dept_id`).
3. **Not Good For:** Searching **only the 2nd column** (`salary`).
4. **Use 1:** Multi-condition `WHERE dept_id = 10 AND salary > 50000`.
5. **Use 2:** `WHERE dept_id = 10 ORDER BY salary` (skips sorting!).
6. **Use 3:** **Covering index** → answers without opening main table.
7. **Tip:** Put **`=` column first**, range (`<, >`) column **last**.

---

## Q39. What is a deadlock? State one method to handle it.

1. **Definition:** Two+ transactions **wait forever** for each other's locks.
2. **Example:** `T1` holds `A` wants `B`; `T2` holds `B` wants `A`.
3. **Effect:** Both get **stuck forever** and block other users.
4. **Sign:** A **cycle** in the **Wait-For Graph** (`T1 → T2 → T1`).
5. **Handling Method — Detection & Rollback:** Find cycle → abort one **victim** transaction → free its locks.
6. **Other Methods:** **Lock timeout**, or **Wait-Die / Wound-Wait** prevention.

---

## Q40. Differentiate between a shared lock and an exclusive lock.

| Shared Lock (S-Lock) | Exclusive Lock (X-Lock) |
| :--- | :--- |
| **1. Use:** For **reading** data. | **1. Use:** For **writing/changing** data. |
| **2. Users:** **Many** at the same time. | **2. Users:** **Only 1** at a time. |
| **3. Rule:** `S + S` **OK**; `S + X` blocked. | **3. Rule:** Blocks **both `S` and `X`**. |
| **4. Access:** **Read only**. | **4. Access:** **Read + Write**. |
| **5. SQL:** `SELECT ... FOR SHARE;` | **5. SQL:** `UPDATE`, `DELETE`, `FOR UPDATE`. |
| **6. Goal:** Safe **parallel reads**. | **6. Goal:** Stop **dirty reads & lost updates**. |
