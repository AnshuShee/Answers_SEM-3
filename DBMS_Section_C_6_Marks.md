# DBMS Theory Question Bank — Section C: 6-Mark Questions (26)

> **Note:** Your question bank heading says `(25)`, but it actually lists **26 questions** (Q1 to Q26). All **26 questions** are answered below.
> **Exam Tip:** Every answer has **12–14 clear, easy-to-remember numbered points** with bold keywords, SQL examples, step-by-step derivations, and neat diagrams you can copy directly in your exam.

---

## Q1. Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System.

1. **ER Model Overview:** The **Entity-Relationship (ER) model** is a high-level conceptual diagram used to design a database visually before creating actual tables.
2. **Entity & Strong Entity (`[ Rectangle ]`):** A real-world object that exists independently and has its own primary key (e.g., `Patient`, `Doctor`, `Room`).
3. **Weak Entity (`[[ Double Rectangle ]]`):** An entity that cannot exist without a strong (owner) entity and lacks its own full primary key (e.g., `Prescription` or `BillItem`).
4. **Attribute (`( Oval )`):** Describes properties of an entity (e.g., `name`, `age`, `phone`).
5. **Key Attribute (`( <u>Underlined Oval</u> )`):** Uniquely identifies each entity instance (e.g., `patient_id`, `doctor_id`).
6. **Composite & Multivalued Attributes:** A **composite attribute** splits into sub-parts (like `Address → city, state`), drawn as ovals connected to a parent oval. A **multivalued attribute** holds multiple values (like `phone_no`), drawn as a **double oval**.
7. **Derived Attribute (`( Dashed Oval )`):** Calculated from another attribute and not stored directly (e.g., `age` calculated from `dob`).
8. **Relationship (`< Diamond >`):** Shows how two or more entities are connected (e.g., `Doctor` *treats* `Patient`). Weak entities use a **double diamond** (identifying relationship).
9. **Cardinality Ratio (`1:1`, `1:N`, `M:N`):** Labels on lines show how many entities can link together (e.g., `1` Doctor treats `N` Patients).
10. **Participation Constraints:** A **single line** means *partial participation* (optional), and a **double line** means *total participation* (every entity must participate).
11. **Hospital Entities Used:** In our Hospital Management System, the main entities are **`Patient`**, **`Doctor`**, **`Appointment`**, **`Room`**, and **`Bill`**.
12. **Hospital Relationships Explained:** A `Doctor` handles many `Appointments` (**1:N**); a `Patient` books many `Appointments` (**1:N**); a `Patient` can be admitted to a `Room` (**N:1**); a `Patient` generates one or more `Bills` (**1:N**); and a `Doctor` treats many `Patients` (**M:N**).
13. **ER Diagram — Hospital Management System:**

```mermaid
flowchart LR
    P["PATIENT"]
    D["DOCTOR"]
    A["APPOINTMENT"]
    R["ROOM"]
    B["BILL"]
    R1{"books"}
    R2{"attends"}
    R3{"admitted_to"}
    R4{"pays"}
    R5{"treats"}
    P ---|"1"| R1
    R1 ---|"N"| A
    D ---|"1"| R2
    R2 ---|"N"| A
    P ---|"N"| R3
    R3 ---|"1"| R
    P ---|"1"| R4
    R4 ---|"N"| B
    D ---|"M"| R5
    R5 ---|"N"| P
```

| Entity | Attributes *(**Bold** = Primary Key)* |
| :--- | :--- |
| **PATIENT** | **`patient_id`**, `name`, `dob`, `age` *(derived)*, `phone` *(multivalued)* |
| **DOCTOR** | **`doctor_id`**, `name`, `specialization`, `phone` |
| **APPOINTMENT** | **`appt_id`**, `appt_date`, `time_slot` |
| **ROOM** | **`room_no`**, `room_type`, `charge_per_day` |
| **BILL** | **`bill_id`**, `total_amount`, `bill_date`, `status` |

> **Tip for drawing on paper:** Draw `PATIENT`, `DOCTOR`, `ROOM`, `APPOINTMENT`, `BILL` as **rectangles**; `books`, `attends`, `admitted_to`, `pays`, `treats` as **diamonds**; attributes as **ovals** (underline PKs, dashed oval for derived `age`, double oval for multiple `phone` numbers).

---

## Q2. For `Employee(emp_id, name, salary, dept_id)` and `Department(dept_id, dept_name)`, write SQL queries.

1. **Schema Understanding:** `Employee` stores worker details and holds **`dept_id`** as a **foreign key** referencing `Department(dept_id)` (the **primary key**).
2. **Query 1 — Goal:** List every employee along with their department name using an **`INNER JOIN`** on `dept_id`.
3. **Query 1 — SQL:**
   ```sql
   SELECT e.emp_id, e.name, d.dept_name
   FROM Employee e
   INNER JOIN Department d ON e.dept_id = d.dept_id;
   ```
4. **Query 2 — Goal:** Group employees by department using **`GROUP BY`** and calculate average salary with **`AVG(salary)`**.
5. **Query 2 — SQL:**
   ```sql
   SELECT d.dept_name, AVG(e.salary) AS avg_salary
   FROM Employee e
   INNER JOIN Department d ON e.dept_id = d.dept_id
   GROUP BY d.dept_id, d.dept_name;
   ```
6. **Query 3 — Goal:** Show departments having **more than 5 employees** by filtering grouped results with **`HAVING COUNT(*) > 5`** (not `WHERE`).
7. **Query 3 — SQL:**
   ```sql
   SELECT d.dept_name, COUNT(e.emp_id) AS emp_count
   FROM Employee e
   INNER JOIN Department d ON e.dept_id = d.dept_id
   GROUP BY d.dept_id, d.dept_name
   HAVING COUNT(e.emp_id) > 5;
   ```
8. **Query 4 — Goal:** Find the **second highest salary** cleanly using a subquery that finds the maximum salary strictly smaller than the highest salary (also handles ties properly!).
9. **Query 4 — SQL:**
   ```sql
   SELECT MAX(salary) AS second_highest_salary
   FROM Employee
   WHERE salary < (SELECT MAX(salary) FROM Employee);
   ```
10. **Query 4 — Alternative (PostgreSQL/MySQL):**
    ```sql
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1;
    ```
11. **Query 5 — Goal:** List departments with **no employees** using a **`LEFT JOIN`** from `Department` to `Employee` and keeping rows where `e.emp_id IS NULL`.
12. **Query 5 — SQL:**
    ```sql
    SELECT d.dept_id, d.dept_name
    FROM Department d
    LEFT JOIN Employee e ON d.dept_id = e.dept_id
    WHERE e.emp_id IS NULL;
    ```
13. **Exam Tip:** Always use **table aliases** (`e`, `d`) in joins, use `HAVING` for aggregate conditions, and mention why `MAX(...) WHERE salary < (MAX)` handles duplicate top salaries safely.

---

## Q3. Explain the different types of SQL joins (INNER, LEFT, RIGHT, FULL, CROSS, SELF) and subqueries (correlated and non-correlated) with examples.

1. **What is a JOIN?** A SQL **`JOIN`** combines rows from two or more tables based on a related column (usually a foreign key matching a primary key).
2. **INNER JOIN:** Returns **only matching rows** from both tables; unmatched rows are ignored.
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e INNER JOIN Department d ON e.dept_id = d.dept_id;
   ```
3. **LEFT JOIN (LEFT OUTER JOIN):** Returns **all rows from the left table** plus matching rows from the right table; unmatched right columns show **`NULL`**.
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e LEFT JOIN Department d ON e.dept_id = d.dept_id;
   ```
4. **RIGHT JOIN (RIGHT OUTER JOIN):** Opposite of Left Join — returns **all rows from the right table** plus matching rows from the left table; unmatched left columns show **`NULL`**.
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e RIGHT JOIN Department d ON e.dept_id = d.dept_id;
   ```
5. **FULL JOIN (FULL OUTER JOIN):** Returns **all rows from both tables**; matching rows are paired, and unmatched rows get `NULL` on the missing side.
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e FULL OUTER JOIN Department d ON e.dept_id = d.dept_id;
   ```
6. **CROSS JOIN:** Produces the **Cartesian product** — every row of Table A is paired with every row of Table B (no `ON` condition). Example: 4 colors × 3 sizes = 12 rows.
   ```sql
   SELECT c.color, s.size FROM Colors c CROSS JOIN Sizes s;
   ```
7. **SELF JOIN:** Joins a table **with itself** using two different aliases (useful for hierarchies like employee and manager in the same table).
   ```sql
   SELECT e.name AS employee, m.name AS manager
   FROM Employee e LEFT JOIN Employee m ON e.manager_id = m.emp_id;
   ```
8. **What is a Subquery?** A **subquery** (inner/nested query) is a SQL query written **inside another SQL query** (`SELECT`, `FROM`, or `WHERE`).
9. **Non-Correlated Subquery:** Completely **independent** of the outer query. It executes **only once**, and its result is passed to the outer query.
10. **Non-Correlated Example (employees earning above overall average):**
    ```sql
    SELECT name, salary FROM Employee
    WHERE salary > (SELECT AVG(salary) FROM Employee);
    ```
11. **Correlated Subquery:** **Depends on a column from the outer query**, so it cannot run alone. It executes **once for every row** of the outer query.
12. **Correlated Example (employees earning above their own department's average):**
    ```sql
    SELECT e.name, e.salary FROM Employee e
    WHERE e.salary > (
        SELECT AVG(e2.salary) FROM Employee e2
        WHERE e2.dept_id = e.dept_id
    );
    ```
13. **Performance Comparison:** Non-correlated subqueries are usually **faster** (run once), whereas correlated subqueries can be **slower** on huge tables unless indexed or rewritten as joins.

| Non-Correlated Subquery | Correlated Subquery |
| :--- | :--- |
| **1. Dependency:** **Independent** of outer query. | **1. Dependency:** **Depends** on outer query column. |
| **2. Runs How Often:** Runs **only once**. | **2. Runs How Often:** Runs **once per outer row**. |
| **3. Can Run Alone?:** **Yes**. | **3. Can Run Alone?:** **No** (needs outer table alias). |
| **4. Speed:** Usually **faster**. | **4. Speed:** Can be **slower** without indexes. |

---

## Q4. Explain 1NF, 2NF, 3NF and BCNF with a suitable example, showing the decomposition at each step.

1. **Normalization Goal:** Converts a large, redundant table into smaller, clean tables to eliminate **data redundancy** and **insertion/deletion/update anomalies**.
2. **Starting Unnormalized Table (UNF):**
   `StudentData(SID, SName, Phones, Subject, DeptID, DeptName, Teacher)`
   Assume: `Phones` stores **multiple phone numbers** (e.g., `9811, 9822`).
   Business rules: One student takes many subjects; one subject has many teachers; **each teacher teaches only one subject**.
3. **1NF Rule (First Normal Form):** Every column must contain **atomic (single, indivisible) values**, no repeating groups or lists, and each row must be unique.
4. **Decomposition to 1NF:** Separate the multi-valued `Phones` attribute into its own table:
   - `StudentPhones(SID, Phone)` — PK: `(SID, Phone)`
   - `StudentSub(SID, SName, Subject, DeptID, DeptName, Teacher)`
5. **Functional Dependencies in `StudentSub`:**
   - `SID → SName`
   - `Subject → DeptID, DeptName`
   - `DeptID → DeptName`
   - `{SID, Subject} → Teacher` and `Teacher → Subject`
   - **Candidate Keys:** `{SID, Subject}` and `{SID, Teacher}` (all three attributes `SID, Subject, Teacher` are **prime**).
6. **2NF Rule (Second Normal Form):** Must be in **1NF** + **no partial dependency** (no non-prime attribute depends on only *part* of a candidate key).
7. **2NF Violation Found:** `SName` depends only on `SID` (`SID → SName`), and `DeptID, DeptName` depend only on `Subject` (`Subject → DeptID, DeptName`).
8. **Decomposition to 2NF:** Move partially dependent attributes into their own tables:
   - `Student(SID, SName)` — PK: `SID`
   - `SubjectInfo(Subject, DeptID, DeptName)` — PK: `Subject`
   - `Enrollment(SID, Subject, Teacher)` — CKs: `{SID, Subject}` and `{SID, Teacher}`
9. **3NF Rule (Third Normal Form):** Must be in **2NF** + **no transitive dependency** (for every non-trivial FD `X → Y`, either `X` is a **super key** OR `Y` is a **prime attribute**).
10. **3NF Violation Found:** In `SubjectInfo(Subject, DeptID, DeptName)`, `Subject → DeptID` and `DeptID → DeptName` is transitive (`DeptName` is non-prime). Note: `Enrollment` **IS already in 3NF** because `Subject` in `Teacher → Subject` is a **prime** attribute!
11. **Decomposition to 3NF:** Split `SubjectInfo`:
    - `Student(SID, SName)` — PK: `SID`
    - `SubjectDept(Subject, DeptID)` — PK: `Subject`
    - `Department(DeptID, DeptName)` — PK: `DeptID`
    - `Enrollment(SID, Subject, Teacher)` — still in 3NF, **not** yet BCNF!
12. **BCNF Rule (Boyce-Codd Normal Form):** Stricter version of 3NF — for every non-trivial FD **`X → Y`**, **`X` MUST be a super key** (no exception for prime attributes).
13. **BCNF Violation & Final Decomposition:** In `Enrollment`, `Teacher → Subject` violates BCNF because `Teacher` is **not** a super key. Split `Enrollment`:
    - `TeacherSub(Teacher, Subject)` — PK: `Teacher`
    - `StudentTeacher(SID, Teacher)` — PK: `(SID, Teacher)`
    - **Final BCNF Schema:** `StudentPhones`, `Student`, `SubjectDept`, `Department`, `TeacherSub`, `StudentTeacher`. *(Tradeoff: lossless join is kept, though `{SID, Subject} → Teacher` is not stored inside a single table.)*

---

## Q5. Explain functional dependencies and attribute closure. Find the candidate key of R(A, B, C, D) with FDs A → B, B → C, C → D. Also explain insertion, deletion and update anomalies.

1. **Functional Dependency (FD):** Written **`X → Y`**, meaning attribute set `X` uniquely determines attribute set `Y`. If two rows agree on `X`, they must agree on `Y` (e.g., `roll_no → name`).
2. **Types of FDs:** **Trivial** (`AB → A`, right side is subset of left), **Non-trivial** (`A → B`, right side not in left), **Partial** (depends on part of CK), and **Transitive** (`A → B → C`).
3. **Attribute Closure (`X+`):** The set of **all attributes** that can be functionally determined starting from `X` using the given set of FDs `F`.
4. **How to Compute `X+`:** Start with `Result = X`. Repeatedly scan FDs: if an FD's left side is already inside `Result`, add its right side to `Result`. Stop when no new attributes can be added.
5. **Importance of Closure:** Used to find **candidate keys** (if `X+` equals all attributes of `R`, `X` is a super key), check if an FD is implied, and verify lossless/dependency-preserving decompositions.
6. **Given Problem:** Relation **`R(A, B, C, D)`** with FDs: **`F = { A → B, B → C, C → D }`**.
7. **Step 1 — Check Essential Attributes:** Attributes on the RHS of FDs are `{B, C, D}`. Attribute **`A` never appears on the RHS**, so `A` **must** be part of every candidate key.
8. **Step 2 — Compute Closure of `{A}`:**
   - Start: `A+ = {A}`
   - Using `A → B`: `A+ = {A, B}`
   - Using `B → C`: `A+ = {A, B, C}`
   - Using `C → D`: `A+ = {A, B, C, D}` (all attributes of `R`!)
9. **Step 3 — Candidate Key Conclusion:** Since `A+` covers all attributes `{A, B, C, D}` and `A` is a single attribute (cannot be reduced further), **`{A}` is the ONLY Candidate Key** of `R`.
10. **What Are Anomalies?** Problems caused by storing repeated, poorly organized data in an **unnormalized table** (e.g., `EmpDept(emp_id, name, dept_id, dept_name)`).
11. **Insertion Anomaly:** Unable to insert new valid data because some unrelated data is missing (e.g., cannot add a new `Department` until at least one `Employee` joins it).
12. **Deletion Anomaly:** Deleting a record unintentionally destroys other important information (e.g., deleting the **only employee** of a department also deletes the department's name and ID).
13. **Update (Modification) Anomaly:** Updating a repeated value requires changing **many rows**; if one row is missed, the database becomes **inconsistent** (e.g., changing `dept_name` in 9 rows but forgetting the 10th row).
14. **Solution:** **Normalization** (2NF, 3NF, BCNF) eliminates all three anomalies by separating independent facts into separate tables.

---

## Q6. Explain the ACID properties in detail with a bank money-transfer example.

1. **What is a Transaction?** A single logical unit of work containing multiple operations (e.g., transferring **₹1,000** from **Account A** having ₹5,000 to **Account B** having ₹3,000).
2. **Steps of Transfer Transaction `T`:**
   - `Read(A)` → `A = A - 1000` → `Write(A)` (now ₹4,000)
   - `Read(B)` → `B = B + 1000` → `Write(B)` (now ₹4,000)
   - `COMMIT`
3. **Why ACID Is Needed:** Without ACID guarantees, crashes, errors, or simultaneous users could lose money or create fake money.
4. **A — Atomicity ("All or Nothing"):** Either **every operation** of transaction `T` completes, or **none** of them take effect.
5. **Atomicity in Bank Example:** Suppose the server crashes **right after debiting ₹1,000 from A**, before crediting B. Atomicity automatically **rolls back** the debit so A returns to ₹5,000 — ₹1,000 does not vanish!
6. **How DBMS Ensures Atomicity:** Uses **undo logs / Write-Ahead Logging (WAL)** managed by the Recovery Manager.
7. **C — Consistency:** A transaction must take the database from one **valid, consistent state** to another valid state, obeying all constraints and rules (`A + B` invariant).
8. **Consistency in Bank Example:** Before transfer: `A + B = 5000 + 3000 = ₹8,000`. After transfer: `A + B = 4000 + 4000 = ₹8,000`. Total money stays **exactly ₹8,000** (and constraints like `balance >= 0` stay true).
9. **I — Isolation:** When multiple transactions run **concurrently**, the intermediate (half-finished) changes of one transaction must be **hidden** from others. The final result matches running them one by one (serial execution).
10. **Isolation in Bank Example:** While `T` has debited ₹1,000 from A but not yet credited B, another user checking total bank balance (`A + B`) must see either **₹8,000 (before)** or **₹8,000 (after)** — **never ₹7,000**!
11. **How DBMS Ensures Isolation:** Uses **concurrency control** (locking / 2PL, MVCC, and SQL isolation levels).
12. **D — Durability:** Once a transaction executes **`COMMIT`**, its changes are **permanently saved** and cannot be lost even if power fails or the system crashes a second later.
13. **Durability in Bank Example:** After the bank app says *"Transfer Successful!"*, even if the bank server loses power immediately, when it restarts A still has **₹4,000** and B still has **₹4,000**.
14. **How DBMS Ensures Durability:** Writes committed changes to **non-volatile disk logs (WAL / redo logs)** before reporting success.

---

## Q7. Explain the states of a transaction with a state diagram. Describe the concurrency problems: lost update, dirty read, non-repeatable read and phantom read.

1. **Transaction Lifecycle:** A transaction passes through **6 defined states** from start to finish so the DBMS can manage commits, failures, and rollbacks safely.
2. **State Diagram:**

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PartiallyCommitted : Last statement executed
    Active --> Failed : Error / Crash
    PartiallyCommitted --> Committed : Changes written to disk
    PartiallyCommitted --> Failed : Disk/write error
    Failed --> Aborted : Rollback complete
    Committed --> Terminated
    Aborted --> Terminated
    Terminated --> [*]
```

3. **Active State:** The initial state where SQL statements (`READ`, `WRITE`, `UPDATE`) are actively running.
4. **Partially Committed State:** The **final statement has run**, but results are still in **main memory (RAM)** buffer — not yet permanently written to disk.
5. **Failed State:** Normal execution can no longer continue (e.g., power failure, constraint error, deadlock abort).
6. **Aborted State:** The DBMS **rolls back** all changes made by the transaction and restores the database to its consistent state before the transaction began. (It may then be restarted or killed.)
7. **Committed State:** All changes are **safely saved on disk** and can no longer be rolled back (Durability guaranteed).
8. **Terminated State:** Final state after leaving `Committed` or `Aborted`; resources and locks are freed.
9. **Concurrency Problems Intro:** When multiple transactions run **at the same time** without proper isolation, four classic data anomalies can occur:
10. **Lost Update:** Two transactions read the same value (e.g., balance = `1000`), both update it independently (`T1` adds 200 → writes `1200`; `T2` adds 300 → writes `1300`). `T2` **overwrites** `T1`'s update — the `+200` is **lost**!
11. **Dirty Read:** `T1` updates a value (`1000 → 1500`), **`T2` reads `1500`**, and then **`T1` rolls back** to `1000`. Now `T2` used **fake/uncommitted data** that never truly existed!
12. **Non-Repeatable Read (Fuzzy Read):** `T1` reads row X (`1000`). Meanwhile `T2` updates row X to `1500` and **commits**. When `T1` reads row X **again** in the same transaction, it gets a **different value (`1500`)**.
13. **Phantom Read:** `T1` runs a range query (`SELECT * FROM Emp WHERE salary > 50000`) and gets **5 rows**. Meanwhile `T2` **inserts** a new employee with salary `60000` and commits. When `T1` re-runs the same query, it sees **6 rows** (a new "phantom" row appeared!).

---

## Q8. Explain partitioning (horizontal and vertical; range, list and hash) with a PostgreSQL declarative partitioning example.

1. **What is Partitioning?** Splitting a single huge table into smaller, faster, easier-to-manage pieces called **partitions** (all inside the **same database server**). To users and queries, it still behaves like **one logical table**.
2. **Benefits:** Faster queries (**partition pruning** skips irrelevant partitions), easier archiving (dropping an old partition is instant), smaller indexes, and easier maintenance.
3. **Horizontal Partitioning:** Splits a table **by rows** — every partition has the **same columns**, but different subsets of rows (e.g., 2024 orders in one partition, 2025 orders in another).
4. **Vertical Partitioning:** Splits a table **by columns** — keeping frequently used columns (e.g., `emp_id, name, dept`) in one table and large/rarely used columns (e.g., `photo_blob, resume_pdf`) in another table, linked by PK.
5. **Declarative Partitioning Types:** PostgreSQL natively supports three horizontal partitioning methods: **Range**, **List**, and **Hash**.
6. **Range Partitioning:** Splits rows based on a **continuous range of values** such as dates, timestamps, or numeric IDs (e.g., monthly/yearly logs or orders).
7. **Range Example Scenario:** Partition `orders` by `order_date` so each year sits in its own physical table.
8. **List Partitioning:** Splits rows based on a **fixed list of discrete values** such as regions, countries, or departments (e.g., `('North', 'South')` vs `('East', 'West')`).
9. **Hash Partitioning:** Applies a **hash function** to the partition key and uses modulus/remainder (`hash(key) % N`) to spread rows **evenly** across `N` partitions when no natural range/list exists.
10. **PostgreSQL Declarative Partitioning Example (Range):**
    ```sql
    -- Step 1: Create parent partitioned table
    CREATE TABLE orders (
        order_id   INT NOT NULL,
        order_date DATE NOT NULL,
        amount     NUMERIC(10, 2)
    ) PARTITION BY RANGE (order_date);

    -- Step 2: Create yearly child partitions
    CREATE TABLE orders_2025 PARTITION OF orders
        FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

    CREATE TABLE orders_2026 PARTITION OF orders
        FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

    -- Step 3: Default partition (optional safety net)
    CREATE TABLE orders_default PARTITION OF orders DEFAULT;
    ```
11. **Important Rule (Upper Bound):** `FROM` is **inclusive** (`>=`) and `TO` is **exclusive** (`<`), so `'2026-01-01'` goes into `orders_2026`, not `orders_2025`.
12. **List & Hash One-Liner Syntax:**
    - List: `PARTITION BY LIST (region);` → `FOR VALUES IN ('North', 'South');`
    - Hash: `PARTITION BY HASH (user_id);` → `FOR VALUES WITH (MODULUS 4, REMAINDER 0);`
13. **Partition Pruning:** When you run `SELECT * FROM orders WHERE order_date = '2026-03-10';`, PostgreSQL automatically scans **only `orders_2026`** and skips all other partitions!

| Horizontal Partitioning | Vertical Partitioning |
| :--- | :--- |
| **1. Splits By:** **Rows** (same columns in each part). | **1. Splits By:** **Columns** (different column sets). |
| **2. Example:** `orders_2025` vs `orders_2026`. | **2. Example:** Core profile vs large `photo_blob` table. |
| **3. Joining Needed?:** Usually **no** (single partition read). | **3. Joining Needed?:** **Yes** (join via PK if both sets needed). |
| **4. Best For:** Huge tables with millions of rows. | **4. Best For:** Wide tables with heavy/rarely used columns. |

---

## Q9. Explain advanced PostgreSQL features: JSONB, arrays, CTEs, window functions and extensions, with a SQL example for each.

1. **Why PostgreSQL Stands Out:** PostgreSQL is an **ORDBMS** that goes far beyond basic SQL tables, supporting NoSQL-like JSON, arrays, analytics, and plug-in extensions natively.
2. **Feature 1 — `JSONB`:** Stores semi-structured JSON data in an optimized **binary format**. It is fast to query, supports key/containment operators (`->`, `->>`, `@>`, `?`), and can be indexed with **GIN**.
3. **JSONB Example:**
   ```sql
   CREATE TABLE products (id INT, details JSONB);
   INSERT INTO products VALUES (1, '{"brand": "HP", "ram": "16GB"}');

   SELECT details->>'brand' AS brand
   FROM products
   WHERE details @> '{"ram": "16GB"}';
   ```
4. **Feature 2 — Arrays:** Lets a single column store a **list of values of the same data type** (e.g., `TEXT[]`, `INT[]`) without creating a separate table for simple tags/skills.
5. **Array Example:**
   ```sql
   CREATE TABLE users (id INT, name TEXT, skills TEXT[]);
   INSERT INTO users VALUES (1, 'Aman', ARRAY['SQL', 'Python']);

   SELECT name FROM users WHERE 'SQL' = ANY(skills);
   ```
6. **Feature 3 — CTEs (Common Table Expressions):** Temporary named result sets created using **`WITH`** that make long, complex queries **much easier to read** (also supports **`WITH RECURSIVE`** for tree/org hierarchies).
7. **CTE Example:**
   ```sql
   WITH high_paid AS (
       SELECT name, dept_id, salary FROM Employee WHERE salary > 50000
   )
   SELECT dept_id, COUNT(*) FROM high_paid GROUP BY dept_id;
   ```
8. **Feature 4 — Window Functions:** Perform calculations (like ranking, running totals, averages) **across a related group of rows** using `OVER (...)` **without collapsing rows** like `GROUP BY` does.
9. **Window Function Example (rank employees within each department):**
   ```sql
   SELECT name, dept_id, salary,
          RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
   FROM Employee;
   ```
10. **Common Window Functions:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`, `SUM() OVER (...)`.
11. **Feature 5 — Extensions:** PostgreSQL allows adding **new data types, functions, and indexes** without modifying the core database engine.
12. **Extension Example:**
    ```sql
    CREATE EXTENSION IF NOT EXISTS pgcrypto;       -- Hashing & UUIDs
    CREATE EXTENSION IF NOT EXISTS postgis;        -- Maps & GPS queries
    SELECT gen_random_uuid();
    ```
13. **Real-World Value:** Together, these features let developers replace multiple separate tools (NoSQL stores, BI engines, geospatial DBs) with one reliable PostgreSQL instance.

---

## Q10. Explain microservices architecture with its components (services, API gateway, service registry, message broker). Compare it with a monolithic architecture.

1. **Microservices Definition:** An architecture where an application is split into **many small, independent, loosely coupled services**, each focused on **one business capability** (e.g., Auth, Orders, Payments, Notifications).
2. **Component 1 — Microservices:** Individual deployable units, each usually owning its **own database** (*Database-per-Service*) and exposing APIs (REST/gRPC).
3. **Component 2 — API Gateway:** A **single entry point** for all client requests (web/mobile). It handles **routing**, **authentication (JWT)**, **rate limiting**, **load balancing**, and response aggregation.
4. **Component 3 — Service Registry & Discovery:** A dynamic **phonebook** (e.g., Consul, Eureka) where every running service registers its current IP address and port, so other services can find it automatically even when instances scale up/down.
5. **Component 4 — Message Broker:** Enables **asynchronous communication** using queues/topics (e.g., **RabbitMQ, Apache Kafka**). Example: Order Service publishes an `OrderPlaced` event; Email and Inventory services process it later without blocking checkout.
6. **Simple Flow Diagram:**
   `Client → API Gateway → [Service Registry] → Order Service → Message Broker (Kafka) → Notification / Inventory Service`
7. **Monolithic Architecture:** The entire application (UI, business logic, data layer) is built, packaged, and deployed as **one single unit**, usually sharing **one single database**.
8. **Comparison — Deployment:** Monolith = **redeploy entire app** for any tiny change; Microservices = **deploy only the updated service** independently.
9. **Comparison — Scaling:** Monolith = must scale the **whole app** together; Microservices = scale **only busy services** (e.g., Checkout during a sale).
10. **Comparison — Database & Consistency:** Monolith = **single shared DB** (easy ACID joins); Microservices = **separate DB per service** (harder distributed consistency, uses Sagas/eventual consistency).
11. **Comparison — Fault Tolerance:** Monolith = one serious crash can bring down the **whole system**; Microservices = failure is **isolated** to one service.
12. **Comparison — Tech Stack:** Monolith = usually **one language/framework**; Microservices = **polyglot** (best language/DB per service, e.g., Python for ML, Go for API).
13. **Comparison — Complexity & When to Use:** Monolith is **simple to develop and test** (best for startups/small apps); Microservices add **DevOps/network complexity** (best for large teams and massive scale like Netflix, Amazon).

| Monolithic Architecture | Microservices Architecture |
| :--- | :--- |
| **1. Structure:** Single combined codebase/unit. | **1. Structure:** Many small independent services. |
| **2. Deployment:** Redeploy **whole app** for any change. | **2. Deployment:** Deploy **only changed service**. |
| **3. Scaling:** Scales **entire app** together. | **3. Scaling:** Scales **only busy services**. |
| **4. Database:** **One shared database**. | **4. Database:** **Separate DB per service**. |
| **5. Fault Tolerance:** One crash can stop the **whole app**. | **5. Fault Tolerance:** Failure is **isolated** to one service. |
| **6. Tech Stack:** Usually **one language/framework**. | **6. Tech Stack:** **Different stacks** allowed per service. |
| **7. Best For:** Small teams, startups, simple apps. | **7. Best For:** Large teams, high-traffic complex apps. |

---

## Q11. Explain super key, candidate key, primary key, alternate key, composite key and foreign key using a Student–Course example.

1. **Example Schema:** Consider two tables:
   - `Student(student_id, email, aadhaar_no, name, city)`
   - `Course(course_id, course_name)`
   - `Enrollment(student_id, course_id, grade, enroll_date)`
2. **Why Keys Matter:** Keys uniquely identify rows, prevent duplicate records, and create safe relationships between tables.
3. **Super Key — Definition:** **Any combination of one or more attributes** that uniquely identifies every row in a table (extra unnecessary columns are allowed).
4. **Super Key — Example:** In `Student`, `{student_id}`, `{email}`, `{student_id, name}`, `{student_id, email}`, and `{aadhaar_no, city}` are all **super keys**.
5. **Candidate Key — Definition:** A **minimal super key** — uniquely identifies rows with **no redundant attributes** (removing any attribute breaks uniqueness).
6. **Candidate Key — Example:** In `Student`, **`{student_id}`**, **`{email}`**, and **`{aadhaar_no}`** are **candidate keys** (each alone identifies a student uniquely).
7. **Primary Key (PK) — Definition:** The **one candidate key chosen by the designer** as the main identifier for the table. It must be **UNIQUE and NOT NULL**.
8. **Primary Key — Example:** **`student_id`** is chosen as PK in `Student`, and **`course_id`** is chosen as PK in `Course`.
9. **Alternate Key — Definition:** All **remaining candidate keys** that were **not** chosen as the primary key.
10. **Alternate Key — Example:** Since `student_id` is the PK, **`{email}`** and **`{aadhaar_no}`** become **alternate keys** (we put `UNIQUE` constraint on them).
11. **Composite Key — Definition:** A key formed by combining **two or more columns together** to uniquely identify a row when no single column is unique.
12. **Composite Key — Example:** In `Enrollment`, one student takes many courses and one course has many students — neither column is unique alone, so **`(student_id, course_id)`** is the **composite primary key**.
13. **Foreign Key (FK) — Definition & Example:** A column in one table referencing the **primary key of another table** to enforce **referential integrity**. In `Enrollment`, `student_id` is an **FK** referencing `Student(student_id)` and `course_id` is an **FK** referencing `Course(course_id)`.

---

## Q12. Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables.

1. **System Entities:** Main strong entities are **`Book`**, **`Author`**, **`Member`**, and **`Publisher`**.
2. **Weak Entity Included:** **`BookCopy`** (each physical copy of a book on the shelf, e.g., Copy #1, Copy #2) is a **weak entity** owned by **`Book`**. It has a **partial key `copy_no`** and cannot exist without its parent `Book`.
3. **Identifying Relationship:** `has_copy` (**double diamond**) links `Book` to `BookCopy` (**1:N**) with **total participation** (double line) on `BookCopy`.
4. **M:N Relationship Included:** **`writes`** connects **`Author`** and **`Book`** (**M:N**), because one author can write multiple books and one book can be co-authored by multiple authors.
5. **Other Relationships:** **`Publisher`** *publishes* **`Book`** (**1:N**); **`Member`** *borrows* **`BookCopy`** (**M:N** with relationship attributes `issue_date`, `due_date`, `return_date`).
6. **ER Diagram — Library Management System:**

```mermaid
flowchart LR
    PUB["PUBLISHER"]
    BK["BOOK"]
    AU["AUTHOR"]
    BC["BOOK_COPY (Weak Entity)"]
    MB["MEMBER"]
    R1{"publishes"}
    R2{"writes"}
    R3{"has_copy (Identifying)"}
    R4{"borrows"}
    PUB ---|"1"| R1
    R1 ---|"N"| BK
    AU ---|"M"| R2
    R2 ---|"N"| BK
    BK ---|"1"| R3
    R3 ---|"N (Total)"| BC
    MB ---|"M"| R4
    R4 ---|"N"| BC
```

| Entity | Attributes *(**Bold** = Primary Key, *Italic* = Partial Key)* |
| :--- | :--- |
| **PUBLISHER** | **`pub_id`**, `pub_name`, `address` |
| **AUTHOR** | **`author_id`**, `author_name` |
| **BOOK** | **`isbn`**, `title`, `pub_year` |
| **BOOK_COPY** *(Weak)* | *`copy_no`*, `shelf_loc`, `status` |
| **MEMBER** | **`member_id`**, `name`, `phone` |
| **borrows** *(Relationship)* | `issue_date`, `due_date`, `return_date` |

> **Exam Paper Tip:** Draw `BOOK_COPY` with a **double rectangle**, `has_copy` with a **double diamond**, underline `copy_no` with a **dashed line** (partial key), and draw a **double line** between `has_copy` and `BOOK_COPY` (total participation).

7. **Conversion Rule — Strong Entities:** Each strong entity becomes its own table with its PK:
   - `Publisher(pub_id PK, pub_name, address)`
   - `Author(author_id PK, author_name)`
   - `Member(member_id PK, name, phone)`
8. **Conversion Rule — 1:N Relationship (`publishes`):** Add the "1"-side PK (`pub_id`) as a **Foreign Key** inside the "N"-side table (`Book`):
   - `Book(isbn PK, title, pub_year, pub_id FK)`
9. **Conversion Rule — Weak Entity (`BookCopy`):** Create a table combining the **owner's PK (`isbn`)** + its **partial key (`copy_no`)** as a **composite PK**:
   - `BookCopy(isbn FK, copy_no, shelf_loc, status, PK(isbn, copy_no))`
10. **Conversion Rule — M:N Relationship (`writes`):** Create a **junction (bridge) table** containing both PKs as FKs and a composite PK:
    - `BookAuthor(isbn FK, author_id FK, PK(isbn, author_id))`
11. **Conversion Rule — M:N Relationship with Attributes (`borrows`):** Create a junction table holding Member PK, BookCopy's composite PK, and the loan attributes:
    - `Borrow(member_id FK, isbn FK, copy_no FK, issue_date, due_date, return_date, PK(member_id, isbn, copy_no, issue_date))`
12. **Integrity Check:** In `Borrow`, `(isbn, copy_no)` acts as a **composite foreign key** referencing `BookCopy(isbn, copy_no)`, ensuring only real physical copies can be issued.
13. **Final Table Count:** 7 clean relational tables — `Publisher`, `Author`, `Member`, `Book`, `BookCopy`, `BookAuthor`, and `Borrow`.

---

## Q13. For R(A, B, C, D, E) with FDs A → B, B → C and CD → E, find the candidate key using attribute closure, identify the highest normal form and decompose the relation up to 3NF.

1. **Given Relation & FDs:**
   `R(A, B, C, D, E)` with `F = { A → B, B → C, CD → E }`.
2. **Step 1 — Find Essential Attributes:** Attributes on RHS are `{B, C, E}`. Attributes **`A` and `D` NEVER appear on the RHS**, so **every candidate key MUST contain `{A, D}`**.
3. **Step 2 — Compute Attribute Closure `{AD}+`:**
   - Start: `{AD}+ = {A, D}`
   - Apply `A → B`: `{AD}+ = {A, B, D}`
   - Apply `B → C`: `{AD}+ = {A, B, C, D}`
   - Apply `CD → E` (since both `C` and `D` are now in the set!): `{AD}+ = {A, B, C, D, E}` = all attributes!
4. **Step 3 — Candidate Key:** Because `{AD}+` covers all attributes and neither `A+ = {A, B, C}` nor `D+ = {D}` covers `R`, **`{AD}` is the ONLY Candidate Key**.
5. **Step 4 — Prime vs Non-Prime Attributes:**
   - **Prime attributes** (part of CK): **`{A, D}`**
   - **Non-prime attributes:** **`{B, C, E}`**
6. **Step 5 — Check 1NF:** Assuming all columns hold atomic values, `R` is **in 1NF**.
7. **Step 6 — Check 2NF (Partial Dependency Check):**
   - Look at `A → B`: `A` is a **proper subset** of CK `{AD}`, and `B` is **non-prime**!
   - Also by transitivity, `A → C` is another partial dependency (`A` determines non-prime `C`).
   - Therefore `R` is **NOT in 2NF**.
8. **Step 7 — Highest Normal Form:** Since `R` satisfies 1NF but violates 2NF, its **highest normal form is `1NF`**.
9. **Step 8 — Check Minimal (Canonical) Cover of `F`:**
   - All RHS are single attributes (`B, C, E`).
   - In `CD → E`, neither `C` nor `D` is extraneous (`C+={C}`, `D+={D}`).
   - None of the three FDs is redundant.
   - So **`{ A → B, B → C, CD → E }`** is already the minimal cover.
10. **Step 9 — Decompose to 2NF:** Remove attributes partially dependent on `A` (`B` and `C`):
    - `R_temp1(A, B, C)` — PK: `A` *(violates 3NF due to `A → B → C`!)*
    - `R_temp2(A, D, E)` — Wait: `CD → E` is lost if `C` is not with `D, E`! Better to use **3NF synthesis** directly (which guarantees lossless + dependency preserving):
11. **Step 10 — Decompose Directly to 3NF (Bernstein's Synthesis):**
    - From `A → B`: **`R1(A, B)`** — PK: `A`
    - From `B → C`: **`R2(B, C)`** — PK: `B`
    - From `CD → E`: **`R3(C, D, E)`** — PK: `(C, D)`
12. **Step 11 — Candidate Key Check (Crucial Step!):** Does any of `R1`, `R2`, `R3` contain the candidate key **`{A, D}`**? **NO!** To guarantee a **lossless join**, add a table with the candidate key:
    - **`R4(A, D)`** — PK: `(A, D)`
13. **Step 12 — Verify Final 3NF Decomposition:**
    - **Tables:** `R1(A, B)`, `R2(B, C)`, `R3(C, D, E)`, `R4(A, D)`.
    - **Dependency Preserving?** Yes (`A → B` in `R1`, `B → C` in `R2`, `CD → E` in `R3`).
    - **Lossless Join?** Yes (`R4 ⋈ R1 = (A,B,D)`, `⋈ R2 = (A,B,C,D)`, `⋈ R3 = (A,B,C,D,E)`).
    - **In 3NF (and even BCNF)?** Yes — every table's FD has a super key on its left side!

---

## Q14. Explain lossless-join and dependency-preserving decomposition with suitable examples.

1. **What is Decomposition?** Splitting a large relation `R` into smaller sub-relations `R1, R2, ..., Rn` during normalization. A **good** decomposition must satisfy two key properties: **Lossless-Join** and **Dependency Preservation**.
2. **Lossless-Join Decomposition:** Joining the split tables back using **natural join** gives **exactly the original table `R`** — no extra fake (**spurious**) rows and no missing rows: **`R1 ⋈ R2 = R`**.
3. **Why Lossless-Join Is Mandatory:** A **lossy decomposition** produces wrong/extra rows when tables are joined back, permanently ruining query accuracy.
4. **Condition for Binary Lossless Split:** Decomposing `R` into `(R1, R2)` is lossless **if and only if** the common attribute set **`R1 ∩ R2`** is a **super key** of `R1` **OR** `R2` (i.e., `R1 ∩ R2 → R1` or `R1 ∩ R2 → R2`).
5. **Lossless Example:** `Emp(emp_id, name, dept_id, dept_name)` with `emp_id → name, dept_id` and `dept_id → dept_name`.
   - Split into `R1(emp_id, name, dept_id)` and `R2(dept_id, dept_name)`.
   - Common column `R1 ∩ R2 = {dept_id}`, which is a **key of `R2`** (`dept_id → dept_name`).
   - So `R1 ⋈ R2 = Emp` (**Lossless!**).
6. **Lossy Example:** Splitting `Emp(emp_id, name, city)` into `R1(emp_id, city)` and `R2(name, city)`. If two employees (`1, Aman, Delhi` and `2, Neha, Delhi`) live in `Delhi`, joining on `city` creates **4 rows** (adds fake pairs `1-Neha` and `2-Aman`). (**Lossy!**)
7. **Dependency Preservation:** Every functional dependency (FD) from the original set `F` can be verified **locally inside a single sub-table** (or derived from the union of local FDs) **without joining tables**.
8. **Mathematical Condition:** **`(F1 ∪ F2 ∪ ... ∪ Fn)+ = F+`**, where `Fi` is the set of FDs that involve only attributes of `Ri`.
9. **Why Dependency Preservation Matters:** Checking rules on `INSERT`/`UPDATE` stays **fast**, avoiding costly cross-table joins on every write.
10. **Dependency-Preserving Example:** For `R(A, B, C)` with `F = { A → B, B → C }`:
    - Split into `R1(A, B)` and `R2(B, C)`.
    - `R1` holds `A → B`; `R2` holds `B → C`. Both FDs are preserved (**Lossless AND Dependency-Preserving!**).
11. **Non-Preserving Example:** Splitting the same `R(A, B, C)` into `R1(A, B)` and `R2(A, C)`:
    - `R1` checks `A → B`, `R2` checks `A → C`, **but `B → C` is LOST** (cannot be checked without joining `R1` and `R2`).
12. **3NF vs BCNF Summary:** **3NF** decomposition is **always lossless AND dependency-preserving**; **BCNF** is **always lossless**, but **sometimes not dependency-preserving**.

| Lossless-Join Decomposition | Dependency-Preserving Decomposition |
| :--- | :--- |
| **1. Main Goal:** Joining back gives **exact original table** (`R1 ⋈ R2 = R`). | **1. Main Goal:** Every FD checked **without joining** tables. |
| **2. Rule:** `R1 ∩ R2` is a **super key** of `R1` or `R2`. | **2. Rule:** `(F1 ∪ F2 ∪ ... ∪ Fn)+ = F+`. |
| **3. Prevents:** **Spurious (fake)** extra rows. | **3. Prevents:** Expensive joins during `INSERT`/`UPDATE`. |
| **4. 3NF / BCNF:** Guaranteed by **both 3NF and BCNF**. | **4. 3NF / BCNF:** Guaranteed by **3NF**; not always **BCNF**. |

---

## Q15. Explain the steps of query processing (parsing, translation, optimization and execution) with a neat diagram.

1. **What is Query Processing?** The internal pipeline a DBMS uses to convert a user's high-level SQL query into low-level disk/memory instructions and return the result rows.
2. **Diagram — Query Processing Pipeline:**

```mermaid
flowchart TD
    A["SQL Query"] --> B["1. Parser and Translator (Syntax and Catalog Check)"]
    B --> C["Relational Algebra Expression"]
    C --> D["2. Query Optimizer (Cost Estimation using Statistics)"]
    D --> E["Best Execution Plan"]
    E --> F["3. Execution Engine"]
    F --> G[("Database Files and Indexes")]
    F --> H["Query Output / Result"]
```

3. **Step 1 — Parsing (Syntax & Semantic Check):** The **parser** breaks the SQL string into tokens and checks **grammar/syntax** (e.g., spelling of `SELECT`, `FROM`).
4. **Catalog Validation:** Checks the **data dictionary (system catalog)** to confirm tables/columns exist, data types match, and the user has **permission** to run the query.
5. **Step 2 — Translation:** Converts the verified SQL query into an internal tree form called a **relational algebra expression** (e.g., `σ salary>50000 (Employee)`), often using selection (`σ`), projection (`π`), and join (`⋈`).
6. **Step 3 — Query Optimization:** One SQL query can be executed in **dozens of equivalent ways**. The optimizer explores alternative **execution plans**.
7. **Logical Optimization (Rewrite):** Applies algebra rules like **predicate pushdown** (apply `WHERE` filters *before* joining tables to shrink row counts early).
8. **Physical / Cost-Based Optimization:** Uses table **statistics** (row counts, histograms, available indexes) to estimate the **cost (disk I/O + CPU + memory)** of each scan (Seq Scan vs Index Scan) and join method (Nested Loop vs Hash Join vs Merge Join).
9. **Best Plan Selection:** Picks the **lowest-cost execution plan** (you can view it in PostgreSQL with `EXPLAIN` or `EXPLAIN ANALYZE`).
10. **Step 4 — Execution Plan Generation:** Produces concrete operator trees detailing the exact order of operations (e.g., `Index Scan → Filter → Hash Join → Sort`).
11. **Step 5 — Query Execution (Evaluation Engine):** The **execution engine** runs the chosen plan step by step, pulling pages from the **buffer pool (RAM)** or **disk** through the storage manager.
12. **Returning Results:** Final rows are formatted and sent back to the client application.

---

## Q16. For `Student(student_id, name, marks, course_id)` and `Course(course_id, course_name)`, write SQL queries.

1. **Schema Note:** `Student` stores each student's `marks` and links to `Course` via foreign key **`course_id`**.
2. **Query 1 — Display each student with course name:** Use **`INNER JOIN`** on `course_id`.
   ```sql
   SELECT s.student_id, s.name, s.marks, c.course_name
   FROM Student s
   INNER JOIN Course c ON s.course_id = c.course_id;
   ```
3. **Query 2 — Students scoring above average marks:** Use a **non-correlated subquery** computing the overall average marks.
   ```sql
   SELECT student_id, name, marks
   FROM Student
   WHERE marks > (SELECT AVG(marks) FROM Student);
   ```
4. **Query 3 — Idea (Topper per course using correlated subquery):** For each student `s`, compare `s.marks` with the maximum marks **of that student's own course** (`s2.course_id = s.course_id`).
5. **Query 3 — SQL:**
   ```sql
   SELECT s.student_id, s.name, s.course_id, s.marks
   FROM Student s
   WHERE s.marks = (
       SELECT MAX(s2.marks)
       FROM Student s2
       WHERE s2.course_id = s.course_id
   );
   ```
6. **Query 3 — Why Correlated Works Well:** It naturally handles **ties** — if two students share the highest marks in a course, **both** are returned!
7. **Query 4 — Count students in each course:** Use **`LEFT JOIN`** + **`COUNT(s.student_id)`** (NOT `COUNT(*)`) so even courses with `0` students show up correctly as `0`.
8. **Query 4 — SQL:**
   ```sql
   SELECT c.course_id, c.course_name, COUNT(s.student_id) AS student_count
   FROM Course c
   LEFT JOIN Student s ON c.course_id = s.course_id
   GROUP BY c.course_id, c.course_name;
   ```
9. **Query 5 — List courses with no students:** Use **`LEFT JOIN`** from `Course` to `Student` and keep only rows where **`s.student_id IS NULL`**.
10. **Query 5 — SQL:**
    ```sql
    SELECT c.course_id, c.course_name
    FROM Course c
    LEFT JOIN Student s ON c.course_id = s.course_id
    WHERE s.student_id IS NULL;
    ```
11. **Alternative for Query 5:** Using **`NOT EXISTS`** (handles `NULL`s safely too):
    ```sql
    SELECT c.course_id, c.course_name
    FROM Course c
    WHERE NOT EXISTS (
        SELECT 1 FROM Student s WHERE s.course_id = c.course_id
    );
    ```
12. **Exam Tip:** Always double-check `COUNT(s.student_id)` vs `COUNT(*)` in `LEFT JOIN` queries — `COUNT(*)` wrongly returns `1` for empty courses!

---

## Q17. Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used.

1. **What is Indexing?** An **index** is an auxiliary data structure that lets the DBMS locate matching rows **quickly** without scanning the entire table (**Full Table Scan**), just like a book's back-page index.
2. **How It Helps:** Turns `O(n)` slow linear scans into fast **`O(log n)`** (B-tree) or **`O(1)`** (Hash) lookups.
3. **Common Index Types:** **Clustered** (sorts actual table rows; max 1 per table) and **Non-clustered** (separate sorted structure with pointers; many per table).
4. **B-tree Index Structure:** A **self-balancing multi-way search tree** where keys stay **sorted** in leaf nodes linked together for fast scanning. It is the **default** index in PostgreSQL and MySQL.
5. **Hash Index Structure:** Applies a **hash function** to the key to map it directly into a **bucket** storing row pointers. Keys are **not sorted**.
6. **Comparison — Supported Queries:** **B-tree** supports equality (`=`) **AND ranges** (`<`, `>`, `BETWEEN`, `ORDER BY`, `LIKE 'abc%'`). **Hash** supports **only equality (`=`)**.
7. **Comparison — Lookup Speed:** **Hash** can be slightly faster (`O(1)`) for exact-match equality; **B-tree** is `O(log n)` and much more versatile.
8. **Comparison — Sorting & Prefix Match:** **B-tree** handles `ORDER BY` and prefix searches without extra sorting; **Hash** cannot.
9. **Comparison — Partial/Composite Keys:** **B-tree** supports multi-column composite indexes (leftmost prefix rule); **Hash** works on the full key only.
10. **When NOT to Use an Index — Reason 1 (Small Tables):** Scanning a tiny table (a few hundred rows) in RAM is faster than reading an index first.
11. **When NOT to Use — Reason 2 (Write-Heavy Tables):** Tables with constant `INSERT`, `UPDATE`, `DELETE` slow down because **every index must be updated** on every write.
12. **When NOT to Use — Reason 3 (Low Cardinality Columns):** Columns with very few distinct values (e.g., `gender`, `is_active` boolean) return a huge share of rows, so the DBMS ignores the index and does a table scan anyway.
13. **When NOT to Use — Reason 4 (Rarely Queried / Wide Columns):** Never index columns not used in `WHERE`/`JOIN`/`ORDER BY`, or huge `TEXT`/`BLOB` columns — they waste disk space and RAM.

| B-Tree Index | Hash Index |
| :--- | :--- |
| **1. Data Structure:** Self-balancing **sorted tree**. | **1. Data Structure:** **Hash function + buckets** (unsorted). |
| **2. Supported Operators:** `=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `LIKE 'abc%'`. | **2. Supported Operators:** **Only equality (`=`)**. |
| **3. Lookup Speed:** **`O(log n)`**. | **3. Lookup Speed:** **`O(1)`** average for exact match. |
| **4. Sorting (`ORDER BY`):** **Supported** (no extra sort needed). | **4. Sorting (`ORDER BY`):** **Not supported**. |
| **5. Composite Columns:** **Supported** (leftmost prefix rule). | **5. Composite Columns:** Full key match only. |
| **6. Default in DBMS:** **Yes** (PostgreSQL & MySQL default). | **6. Default in DBMS:** No (used only for special equality cases). |

---

## Q18. Explain lock-based concurrency control, Two-Phase Locking (2PL) and Strict 2PL. How are deadlocks detected and prevented?

1. **Lock-Based Concurrency Control:** A technique where a transaction must acquire a **lock** on a data item before reading or writing it, preventing conflicts like lost updates and dirty reads.
2. **Types of Locks:** **Shared lock (`S-lock`)** for reading (multiple transactions allowed together) and **Exclusive lock (`X-lock`)** for writing (only one transaction allowed; blocks all `S` and `X`).
3. **Compatibility Matrix:** `S + S` = Allowed; `S + X`, `X + S`, `X + X` = Blocked (must wait).
4. **Two-Phase Locking (2PL):** A protocol guaranteeing **conflict serializability** by dividing every transaction's locking into **two strict phases**:
5. **Phase 1 — Growing Phase:** The transaction can **acquire new locks**, but **cannot release** any lock.
6. **Phase 2 — Shrinking Phase:** The transaction can **release locks**, but **cannot acquire** any new lock. (The point of peak locks is called the **lock point**.)
7. **Weakness of Basic 2PL:** Can cause **cascading rollbacks** (if `T1` releases an `X-lock` before commit, `T2` reads it, and then `T1` fails — `T2` must also roll back!).
8. **Strict 2PL:** Improves basic 2PL by requiring a transaction to **hold ALL its Exclusive (`X`) locks until it either COMMITS or ABORTS**.
9. **Benefit of Strict 2PL:** Completely prevents **dirty reads** and **cascading rollbacks**, making schedules **strict and recoverable**. (Most real databases use Strict 2PL or MVCC.)
10. **What is a Deadlock?** When `T1` holds lock on A and waits for B, while `T2` holds lock on B and waits for A — both wait **forever**.
11. **Deadlock Detection:** The DBMS builds a **Wait-For Graph** (edge `T1 → T2` means `T1` waits for `T2`). If a **cycle** exists, a deadlock is detected! The DBMS picks a **victim transaction**, rolls it back, and frees its locks. (**Lock timeout** is another simple detection method.)
12. **Deadlock Prevention — Lock Ordering:** Force all transactions to lock resources in a **fixed global order** (e.g., always lock `A` before `B`) so cycles can never form.
13. **Deadlock Prevention — Timestamp Schemes:**
    - **Wait-Die (Non-preemptive):** Older transaction waits for younger; younger requesting older's lock **dies (rolls back)**.
    - **Wound-Wait (Preemptive):** Older transaction forces younger to **abort ("wounds" it)**; younger waits for older.

---

## Q19. Explain database clustering. Compare active-active and active-passive clusters, and describe failover.

1. **Definition:** **Database clustering** connects **multiple database servers (nodes)** over a network so they act together as **one single, reliable, high-availability database system**.
2. **Core Goals:** Eliminates single points of failure, improves **uptime (24×7 availability)**, handles **more user traffic**, and protects data during hardware crashes.
3. **Key Building Blocks:** **Replication** (keeping data synced across nodes), **Load Balancing** (distributing queries), **Health Monitoring (Heartbeat)**, and **Failover** (automatic recovery).
4. **Active-Passive Cluster:** **One Primary (Active)** node handles all client read/write traffic. One or more **Standby (Passive)** nodes stay synced in the background and **do not serve writes** until the primary fails.
5. **Active-Passive Pros & Cons:** **Simple to set up**, strong consistency, no write conflicts — **but** standby hardware sits mostly idle (wasted capacity) and failover may take a few seconds.
6. **Active-Active Cluster:** **All nodes are active** simultaneously and handle **both reads and writes** together, sharing the workload via a load balancer.
7. **Active-Active Pros & Cons:** **Maximum performance, high throughput, near-zero downtime**, and full hardware utilization — **but** complex to manage due to **multi-node synchronization and write conflicts**.
8. **Comparison — Resource Usage:** Active-Passive uses ~50% active capacity; Active-Active uses **100%** of cluster nodes.
9. **Comparison — Cost & Complexity:** Active-Passive is **cheaper and simpler**; Active-Active is **more expensive and harder** to configure (often needs conflict resolution).
10. **Comparison — Best Use Cases:** Active-Passive suits **banking / strict ACID OLTP systems**; Active-Active suits **global e-commerce, social apps, and multi-region systems**.
11. **What is Failover?** **Failover** is the process of **automatically switching traffic** from a failed primary node to a healthy standby node with minimal interruption.
12. **How Failover Works (Heartbeat):** Cluster nodes send periodic **"heartbeat" signals**. If the primary stops responding for a set timeout, the cluster manager declares it dead, **promotes a standby node to Primary**, and updates routing/DNS.
13. **Preventing Split-Brain:** Quorum/voting (**odd number of nodes**, e.g., 3 or 5) ensures two nodes don't both think they are the Primary at the same time (which would corrupt data).

| Active-Passive Cluster | Active-Active Cluster |
| :--- | :--- |
| **1. Node Activity:** **1 active** Primary; others wait on standby. | **1. Node Activity:** **All nodes active** & serve traffic together. |
| **2. Resource Utilization:** Lower (~50% idle standby hardware). | **2. Resource Utilization:** **High (~100% utilized)**. |
| **3. Throughput:** Limited by single Primary for writes. | **3. Throughput:** **Higher** (parallel read/write scaling). |
| **4. Failover Downtime:** Short failover delay (seconds). | **4. Failover Downtime:** **Near-zero downtime**. |
| **5. Cost & Complexity:** **Cheaper and simpler**. | **5. Cost & Complexity:** **Costlier and complex** (conflict handling). |
| **6. Best Use Case:** Banking / strict ACID OLTP systems. | **6. Best Use Case:** Global e-commerce, social & multi-region apps. |

---

## Q20. Explain sharding strategies (range, hash and directory-based) with their advantages and challenges.

1. **What is Sharding?** **Sharding** splits a very large database horizontally across **multiple independent servers (shards)** so each server stores only a fraction of the total rows (**horizontal scaling**).
2. **Shard Key:** Every row is routed to a specific shard using a **shard key** (e.g., `user_id`, `customer_region`).
3. **Strategy 1 — Range-Based Sharding:** Assigns continuous ranges of the shard key to specific shards (e.g., `user_id 1–1M → Shard 1`, `1M–2M → Shard 2`; or by date/alphabet).
4. **Range Pros & Cons:** **Easy to understand** and great for **range queries** (`BETWEEN`). **Risk:** creates **hotspots** if most new sign-ups/traffic hit the latest shard (e.g., newest date shard).
5. **Strategy 2 — Hash-Based Sharding:** Applies a **hash function** (`shard = hash(user_id) % N`) to decide which server holds the row.
6. **Hash Pros & Cons:** Spreads data and traffic **very evenly** across all shards (prevents hotspots!). **Drawback:** Range queries become slow (must scan all shards), and **adding a new shard** changes `N`, forcing massive data migration (**consistent hashing** helps minimize this).
7. **Strategy 3 — Directory-Based (Lookup) Sharding:** Uses a separate **lookup table / directory service** mapping each shard key (or tenant ID) explicitly to its shard server.
8. **Directory Pros & Cons:** **Most flexible** — you can move a heavy customer to a dedicated shard easily without changing hash math. **Drawback:** The lookup service can become a **bottleneck or single point of failure** (needs caching and replication).
9. **Major Advantage 1 — Infinite Horizontal Scale:** Adds cheap commodity servers to store **terabytes/petabytes** and handle millions of requests/sec.
10. **Major Advantage 2 — Fault Isolation:** If Shard 2 crashes, **only users on Shard 2** are affected — Shards 1, 3, and 4 keep working normally.
11. **Major Challenge 1 — Cross-Shard Joins & Transactions:** Joining data across servers is **slow**, and distributed ACID transactions (2PC) add complexity and latency.
12. **Major Challenge 2 — Rebalancing & Shard Key Choice:** Picking a bad shard key causes skew, and **re-sharding** huge live databases is painful and error-prone.
13. **Major Challenge 3 — Global Uniqueness & Backups:** Generating unique IDs across shards (needs UUIDs / Snowflake IDs) and coordinating consistent backups across servers require extra engineering.

---

## Q21. Consider `Employees(employee_id, employee_name, department_id, salary)`. Write queries and explain query optimization.

1. **Table Structure:** `Employees` contains `employee_id`, `employee_name`, `department_id`, and `salary`.
2. **Part 1 — Goal:** Retrieve all employees whose salary is **greater than 30,000**.
3. **Part 1 — SQL Query:**
   ```sql
   SELECT employee_id, employee_name, department_id, salary
   FROM Employees
   WHERE salary > 30000;
   ```
4. **Part 2 — Goal:** Display employees **grouped/ordered department-wise**, with salaries sorted in **descending order** (highest paid first inside each department).
5. **Part 2 — SQL Query:**
   ```sql
   SELECT employee_id, employee_name, department_id, salary
   FROM Employees
   ORDER BY department_id ASC, salary DESC;
   ```
6. **Part 3 — What is Query Optimization?** The DBMS **query optimizer** analyzes multiple possible ways to execute a query and picks the **fastest, lowest-cost execution plan** (minimum disk I/O, CPU, and memory).
7. **Optimization 1 — Index on `salary` (Helps Query 1):** Without an index, the DB runs a slow **Sequential Scan** reading every row. With `CREATE INDEX idx_sal ON Employees(salary);`, it jumps straight to rows `> 30000` via an **Index Range Scan**!
8. **Optimization 2 — Composite Index `(department_id, salary DESC)` (Helps Query 2):**
   ```sql
   CREATE INDEX idx_dept_sal ON Employees(department_id ASC, salary DESC);
   ```
   Since data in the index is **already sorted** in the exact order requested, the DB **skips the expensive `Sort` step**!
9. **Optimization 3 — Covering Index (Index-Only Scan):** Including `employee_id, employee_name` using `INCLUDE (employee_id, employee_name)` lets PostgreSQL answer **without even reading the main table**.
10. **Optimization 4 — Select Only Needed Columns:** Writing explicit columns instead of `SELECT *` reduces **memory, disk I/O, and network transfer**.
11. **Optimization 5 — Accurate Table Statistics:** Running **`ANALYZE Employees;`** helps the optimizer estimate exact row counts so it chooses Index Scan only when selective (e.g., skips index if 95% of employees earn > 30,000).
12. **Optimization 6 — Verify with `EXPLAIN ANALYZE`:** Developers check real execution plans and timings to spot slow `Seq Scan` or `External Merge Sort` operations and tune indexes accordingly.

---

## Q22. Explain the different types of constraints supported by PostgreSQL (PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL and CHECK) with suitable SQL examples. Also explain why constraints are important for maintaining data integrity.

1. **What are Constraints?** **Constraints** are rules enforced **directly by PostgreSQL** on table columns to control what values are allowed during `INSERT` and `UPDATE`.
2. **Constraint 1 — `NOT NULL`:** Guarantees that a column **cannot store a `NULL` (empty/missing)** value. Example: `name VARCHAR(50) NOT NULL`.
3. **Constraint 2 — `UNIQUE`:** Guarantees that **no two rows** can have the same value in that column (allows `NULL`s unless combined with `NOT NULL`). Example: `email VARCHAR(100) UNIQUE`.
4. **Constraint 3 — `PRIMARY KEY`:** Combines **`UNIQUE` + `NOT NULL`** to uniquely identify every row in the table (max **one** per table; auto-creates a unique B-tree index).
5. **Constraint 4 — `FOREIGN KEY`:** Links a column to the `PRIMARY KEY` (or `UNIQUE` column) of another table, preventing invalid/orphan references (**Referential Integrity**). Supports `ON DELETE CASCADE` or `ON DELETE SET NULL`.
6. **Constraint 5 — `CHECK`:** Ensures column values satisfy a **custom logical condition** (boolean expression). Example: `CHECK (salary > 0)` or `CHECK (age >= 18)`.
7. **Complete PostgreSQL SQL Example:**
   ```sql
   CREATE TABLE Department (
       dept_id   INT PRIMARY KEY,
       dept_name VARCHAR(50) NOT NULL UNIQUE
   );

   CREATE TABLE Employee (
       emp_id  INT PRIMARY KEY,
       name    VARCHAR(100) NOT NULL,
       email   VARCHAR(100) UNIQUE,
       age     INT CHECK (age >= 18),
       salary  NUMERIC(10, 2) NOT NULL CHECK (salary > 0),
       dept_id INT REFERENCES Department(dept_id) ON DELETE SET NULL
   );
   ```
8. **Testing Constraint Enforcement:** Inserting `age = 15` or a `dept_id = 999` (that does not exist in `Department`) is **immediately rejected** with an error.
9. **Importance 1 — Entity Integrity:** `PRIMARY KEY` guarantees every row is uniquely identifiable with no duplicate or missing IDs.
10. **Importance 2 — Referential Integrity:** `FOREIGN KEY` ensures relationships stay valid (no employee pointing to a deleted department).
11. **Importance 3 — Domain Integrity:** `CHECK` and `NOT NULL` ensure data stays within valid real-world boundaries (no negative salaries, no blank required names).
12. **Importance 4 — Database-Level Safety:** Even if a bug exists in one app/microservice or someone edits data directly via SQL, PostgreSQL **still protects the data** consistently for all apps.

---

## Q23. Explain the SQL isolation levels and state which concurrency problems each level prevents.

1. **What are Isolation Levels?** Settings defined by the SQL standard that control **how much one transaction can see uncommitted or concurrent changes** made by other running transactions.
2. **Tradeoff:** Higher isolation = **stronger data accuracy**, but **lower concurrency / slower performance** (more locks or retries). Lower isolation = faster, but allows anomalies.
3. **Three Standard Problems Covered:** **Dirty Read** (reading uncommitted data), **Non-Repeatable Read** (same row changes on re-read), and **Phantom Read** (new matching rows appear on re-read).
4. **Level 1 — `READ UNCOMMITTED` (Lowest):** A transaction can read **uncommitted changes** made by other transactions.
5. **`READ UNCOMMITTED` Protections:** Prevents **none** of the three problems — allows Dirty Read, Non-Repeatable Read, and Phantom Read. *(Note: In PostgreSQL, it behaves like `READ COMMITTED`.)*
6. **Level 2 — `READ COMMITTED` (Default in PostgreSQL & Oracle):** A transaction reads **only committed data** — uncommitted writes of others are hidden.
7. **`READ COMMITTED` Protections:** **Prevents Dirty Read.** Still allows **Non-Repeatable Read** and **Phantom Read** (because each SQL statement gets a fresh snapshot).
8. **Level 3 — `REPEATABLE READ` (Default in MySQL InnoDB):** Guarantees that if you read a row once in a transaction, reading it again returns the **same value** (uses a transaction-level snapshot).
9. **`REPEATABLE READ` Protections:** **Prevents Dirty Read and Non-Repeatable Read.** In the ANSI SQL standard, **Phantom Read** is still possible *(note: PostgreSQL's MVCC snapshot implementation prevents Phantom Reads here too!)*.
10. **Level 4 — `SERIALIZABLE` (Strictest):** Makes concurrent transactions behave **exactly as if they ran one after another** in a strict serial order.
11. **`SERIALIZABLE` Protections:** **Prevents ALL three** — Dirty Read, Non-Repeatable Read, and Phantom Read (plus subtle write-skew anomalies). May abort one transaction with a serialization error so the app retries it.
12. **Summary Table (Exam Gold!):**

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| :--- | :---: | :---: | :---: |
| **READ UNCOMMITTED** | Possible | Possible | Possible |
| **READ COMMITTED** | **Prevented** | Possible | Possible |
| **REPEATABLE READ** | **Prevented** | **Prevented** | Possible* |
| **SERIALIZABLE** | **Prevented** | **Prevented** | **Prevented** |

*\*PostgreSQL prevents Phantom Read at `REPEATABLE READ` as well.*

13. **SQL Syntax to Set Level:** `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;`

---

## Q24. Explain database clustering and its working with a suitable real-world example. Also describe the role of replication, load balancing and failover in database clustering.

1. **Definition:** **Database clustering** groups **multiple database servers (nodes)** together so they operate as **one unified, highly available, scalable database system**.
2. **How It Works (Basic Flow):** Clients connect through a single cluster address/load balancer. Behind the scenes, nodes continuously **sync data**, monitor each other's health via **heartbeats**, and route traffic to healthy nodes.
3. **Real-World Example — Online Food Delivery / Banking (e.g., UPI or Amazon):** Millions of users check balances and place orders 24×7. If one data-center server crashes during a festival sale, users **cannot** see "Database Down" — another cluster node takes over instantly!
4. **Role of Replication (Data Sync):** **Replication** copies every write (`INSERT`, `UPDATE`, `DELETE`) from the **Primary node** to **Replica/Standby nodes**.
5. **Sync vs Async Replication:** **Synchronous replication** waits for a replica to confirm saving the data before committing (**zero data loss**, slightly slower); **Asynchronous replication** sends copies in the background (**faster**, tiny risk of losing latest millisecond on crash).
6. **Benefits of Replication:** Protects against disk loss, provides local backups, and lets **read-only queries** run on replicas (Read Scaling).
7. **Role of Load Balancing (Traffic Distribution):** A **load balancer** (e.g., PgBouncer, HAProxy, ProxySQL) sits in front of the cluster and **spreads incoming queries evenly** across healthy nodes.
8. **Read/Write Splitting:** Typically sends **write queries (`INSERT/UPDATE/DELETE`)** to the **Primary** and spreads heavy **read queries (`SELECT`)** across multiple **Read Replicas**.
9. **Benefits of Load Balancing:** Prevents any single server from overloading (CPU/RAM spikes), improves response time, and lets teams add nodes easily during traffic peaks.
10. **Role of Failover (Self-Healing):** If the Primary node crashes due to power/hardware failure, **failover** detects the outage via **missed heartbeats** and **automatically promotes a healthy replica** to be the new Primary.
11. **Zero/Minimal Downtime:** The load balancer immediately redirects new traffic to the promoted Primary so users experience little to no interruption.
12. **Failback:** Once the broken server is repaired, it rejoins the cluster as a replica, catches up via replication logs, and waits ready for future failovers.
13. **Combined Effect:** **Replication** keeps data safe + **Load Balancing** keeps speed high + **Failover** keeps uptime near **99.99%**.

---

## Q25. Consider `Employees(employee_id, employee_name, department_id, salary)`. Write queries and explain how a correlated subquery works.

1. **Table Structure:** `Employees` contains `employee_id`, `employee_name`, `department_id`, and `salary`.
2. **Part 1 — Goal:** Calculate the **average salary of each department** using `GROUP BY department_id` and `AVG(salary)`.
3. **Part 1 — SQL Query:**
   ```sql
   SELECT department_id, AVG(salary) AS avg_salary
   FROM Employees
   GROUP BY department_id;
   ```
4. **Part 2 — Goal:** Retrieve employees whose salary is **greater than the average salary of their own (respective) department** using a **correlated subquery**.
5. **Part 2 — SQL Query:**
   ```sql
   SELECT e.employee_id, e.employee_name, e.department_id, e.salary
   FROM Employees e
   WHERE e.salary > (
       SELECT AVG(e2.salary)
       FROM Employees e2
       WHERE e2.department_id = e.department_id
   );
   ```
6. **Part 3 — How the Correlated Subquery Works (Overview):** A correlated subquery references a column from the **outer query (`e.department_id`)**, so the inner query **cannot run independently**.
7. **Step 1 — Pick Row from Outer Query:** The outer query takes the **first employee row `e`** (e.g., `Aman`, `dept_id = 10`, `salary = 60,000`).
8. **Step 2 — Pass Value to Inner Query:** The value `e.department_id = 10` is passed into the inner query condition `WHERE e2.department_id = 10`.
9. **Step 3 — Compute Inner Result:** The inner query calculates `AVG(e2.salary)` for **only Department 10** (say, `50,000`).
10. **Step 4 — Compare & Filter:** The outer query evaluates `60,000 > 50,000` → **`TRUE`** → **`Aman` is included** in the output!
11. **Step 5 — Repeat for Every Row:** This process **repeats once for every single row** in `Employees` (e.g., if `Neha` is in `dept_id = 20`, the inner query calculates the average for Dept 20).
12. **Performance Note:** On huge tables, running the inner query per row can be slow (`O(n²)`); adding an **index on `(department_id, salary)`** (or rewriting using a `JOIN` / CTE / window function) makes it much faster!

---

## Q26. What is Concurrency control in DBMS? Explain shared locks and exclusive locks with suitable examples. Also describe how locking helps maintain data consistency.

1. **What is Concurrency Control?** The mechanism in a DBMS that **manages multiple transactions running at the same time** so they do not interfere with each other and the database stays **accurate and consistent**.
2. **Why It Is Needed:** Real-world apps (banks, ticket booking, e-commerce) serve thousands of users simultaneously. Without concurrency control, we get **lost updates, dirty reads, non-repeatable reads, and phantom reads**.
3. **What is a Lock?** A temporary permission tag placed on a database item (row, page, or table) telling other transactions whether they can **read** or **modify** it.
4. **Shared Lock (`S-Lock` / Read Lock):** Acquired when a transaction only wants to **READ** data. It **cannot modify** the data under an S-lock.
5. **Shared Lock Rule & Example:** **Multiple transactions can hold S-locks on the same item simultaneously** (`S + S` is compatible). *Example:* 100 students checking the same exam result row at once can all hold **S-locks** safely in parallel.
6. **Shared Lock SQL Syntax (PostgreSQL):**
   `SELECT balance FROM Accounts WHERE acc_id = 101 FOR SHARE;`
7. **Exclusive Lock (`X-Lock` / Write Lock):** Acquired when a transaction wants to **WRITE / MODIFY** data (`INSERT`, `UPDATE`, `DELETE`). The owner can both **read and write**.
8. **Exclusive Lock Rule & Example:** **Only ONE transaction** can hold an X-lock on an item at a time. It blocks **both new S-locks and new X-locks** (`S + X` and `X + X` are incompatible). *Example:* When debiting ₹500 from Account `101`, the transaction holds an **X-lock** so nobody else can update or read the half-changed balance.
9. **Exclusive Lock SQL Syntax (PostgreSQL):**
   `SELECT balance FROM Accounts WHERE acc_id = 101 FOR UPDATE;` *(also acquired automatically by `UPDATE` / `DELETE`)*.
10. **Lock Compatibility Matrix:**

| Requested \ Held | None | Shared (S) | Exclusive (X) |
| :--- | :---: | :---: | :---: |
| **Shared (S)** | Allow | **Allow** | Wait |
| **Exclusive (X)** | Allow | Wait | Wait |

11. **How Locking Maintains Data Consistency — Prevents Lost Updates:** If `T1` and `T2` both try to book the **last movie seat**, `T1` grabs the **X-lock** first, books the seat, and commits. `T2` must wait — when `T2` finally reads, it sees the seat is already booked!
12. **How Locking Maintains Data Consistency — Prevents Dirty Reads:** Holding the **X-lock until `COMMIT` or `ROLLBACK`** (Strict 2PL) ensures no other transaction can read **uncommitted/half-done** values.
13. **How Locking Maintains Data Consistency — Ensures Serializability:** Protocols like **Two-Phase Locking (2PL)** force concurrent transactions to produce the **exact same final result** as if they ran one by one in a clean sequence — preserving database integrity and balancing parallel speed.

| Shared Lock (S-Lock) | Exclusive Lock (X-Lock) |
| :--- | :--- |
| **1. Purpose:** For **reading** data. | **1. Purpose:** For **writing/modifying** data. |
| **2. Multiple Holders:** **Multiple** transactions allowed together. | **2. Multiple Holders:** **Only 1** transaction at a time. |
| **3. Compatibility:** `S + S` allowed; blocked by `X`. | **3. Compatibility:** Blocks **both `S` and `X`**. |
| **4. Access Type:** Read only. | **4. Access Type:** Both Read & Write. |
| **5. SQL Example:** `SELECT ... FOR SHARE;` | **5. SQL Example:** `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE;` |
