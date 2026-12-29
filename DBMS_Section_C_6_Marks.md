# DBMS Theory Question Bank — Section C: 6-Mark Questions (26)

> **Note:** Your bank heading said `(25)`, but it lists **26 questions** (Q1–Q26). All **26** are answered below.
> **Quick Exam Tip:** Short, simple, easy-to-memorize points (**12–14 points each**). **Bold words** = exam keywords for full marks! All comparison tables are **strictly 2 columns**.

---

## Q1. Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System.

1. **ER Model:** Visual blueprint of a database before creating tables.
2. **Strong Entity:** Real-world object with its own PK. Symbol: **single rectangle**.
3. **Weak Entity:** Depends on a strong entity; no full PK. Symbol: **double rectangle**.
4. **Attribute:** Property of an entity (e.g., `name`, `dob`). Symbol: **oval**.
5. **Key Attribute:** Uniquely identifies an entity. Symbol: **underlined oval**.
6. **Composite Attribute:** Splits into sub-parts (e.g., `Address → city, state`).
7. **Multivalued Attribute:** Holds many values (e.g., `phone`). Symbol: **double oval**.
8. **Derived Attribute:** Calculated, not stored (e.g., `age` from `dob`). Symbol: **dashed oval**.
9. **Relationship:** Link between entities (e.g., `Doctor` *treats* `Patient`). Symbol: **diamond** (**double diamond** for weak entity).
10. **Cardinality (`1:1`, `1:N`, `M:N`):** Shows how many entities link together.
11. **Participation:** **Single line** = partial (optional); **double line** = total (must join).
12. **Hospital Entities:** `PATIENT`, `DOCTOR`, `APPOINTMENT`, `ROOM`, `BILL`.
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

> **Paper Tip:** Draw entities = **rectangles**, relationships = **diamonds**, attributes = **ovals**.

---

## Q2. For `Employee(emp_id, name, salary, dept_id)` and `Department(dept_id, dept_name)`, write SQL queries.

1. **Table Link:** `Employee.dept_id` (FK) links to `Department.dept_id` (PK).
2. **Query 1 Idea:** Use `INNER JOIN` to show employee with department name.
3. **Query 1 — SQL:**
   ```sql
   SELECT e.emp_id, e.name, d.dept_name
   FROM Employee e
   INNER JOIN Department d ON e.dept_id = d.dept_id;
   ```
4. **Query 2 Idea:** Use `GROUP BY` + `AVG(salary)` for dept-wise average.
5. **Query 2 — SQL:**
   ```sql
   SELECT d.dept_name, AVG(e.salary) AS avg_salary
   FROM Employee e
   INNER JOIN Department d ON e.dept_id = d.dept_id
   GROUP BY d.dept_id, d.dept_name;
   ```
6. **Query 3 Idea:** Use `HAVING COUNT(*) > 5` (never `WHERE`) to filter groups.
7. **Query 3 — SQL:**
   ```sql
   SELECT d.dept_name, COUNT(e.emp_id) AS emp_count
   FROM Employee e
   INNER JOIN Department d ON e.dept_id = d.dept_id
   GROUP BY d.dept_id, d.dept_name
   HAVING COUNT(e.emp_id) > 5;
   ```
8. **Query 4 Idea:** Find highest salary strictly less than overall `MAX(salary)` (handles ties!).
9. **Query 4 — SQL:**
   ```sql
   SELECT MAX(salary) AS second_highest_salary
   FROM Employee
   WHERE salary < (SELECT MAX(salary) FROM Employee);
   ```
10. **Query 4 — Shortcut (PostgreSQL/MySQL):**
    ```sql
    SELECT DISTINCT salary FROM Employee
    ORDER BY salary DESC LIMIT 1 OFFSET 1;
    ```
11. **Query 5 Idea:** Use `LEFT JOIN` from `Department` and keep `e.emp_id IS NULL`.
12. **Query 5 — SQL:**
    ```sql
    SELECT d.dept_id, d.dept_name
    FROM Department d
    LEFT JOIN Employee e ON d.dept_id = e.dept_id
    WHERE e.emp_id IS NULL;
    ```
13. **Quick Tip:** Use aliases (`e`, `d`), `HAVING` for group filters, and `IS NULL` for missing matches.

---

## Q3. Explain the different types of SQL joins (INNER, LEFT, RIGHT, FULL, CROSS, SELF) and subqueries (correlated and non-correlated) with examples.

1. **JOIN:** Combines rows from two tables using a matching column (PK–FK).
2. **INNER JOIN:** Only **matching rows** from both tables.
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e INNER JOIN Department d ON e.dept_id = d.dept_id;
   ```
3. **LEFT JOIN:** **All left** rows + matching right rows (`NULL` if no match).
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e LEFT JOIN Department d ON e.dept_id = d.dept_id;
   ```
4. **RIGHT JOIN:** **All right** rows + matching left rows (`NULL` if no match).
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e RIGHT JOIN Department d ON e.dept_id = d.dept_id;
   ```
5. **FULL JOIN:** **All rows from both** tables (`NULL` where missing).
   ```sql
   SELECT e.name, d.dept_name
   FROM Employee e FULL OUTER JOIN Department d ON e.dept_id = d.dept_id;
   ```
6. **CROSS JOIN:** Pairs **every row of A with every row of B** (no `ON` rule).
   ```sql
   SELECT c.color, s.size FROM Colors c CROSS JOIN Sizes s;
   ```
7. **SELF JOIN:** Joins a table **with itself** (e.g., employee and manager).
   ```sql
   SELECT e.name AS emp, m.name AS mgr
   FROM Employee e LEFT JOIN Employee m ON e.manager_id = m.emp_id;
   ```
8. **Subquery:** A query written **inside another query**.
9. **Non-Correlated Subquery:** **Independent**; runs **only once**.
10. **Non-Correlated Example (salary > overall avg):**
    ```sql
    SELECT name, salary FROM Employee
    WHERE salary > (SELECT AVG(salary) FROM Employee);
    ```
11. **Correlated Subquery:** **Uses outer query column**; runs **once per outer row**.
12. **Correlated Example (salary > own dept avg):**
    ```sql
    SELECT e.name, e.salary FROM Employee e
    WHERE e.salary > (SELECT AVG(e2.salary) FROM Employee e2 WHERE e2.dept_id = e.dept_id);
    ```
13. **Quick Comparison:**

| Non-Correlated Subquery | Correlated Subquery |
| :--- | :--- |
| **1. Dependency:** **Independent** of outer query. | **1. Dependency:** **Depends** on outer query. |
| **2. Runs:** **Only once**. | **2. Runs:** **Once per row**. |
| **3. Run Alone?:** **Yes**. | **3. Run Alone?:** **No**. |
| **4. Speed:** Usually **faster**. | **4. Speed:** Can be **slower**. |

---

## Q4. Explain 1NF, 2NF, 3NF and BCNF with a suitable example, showing the decomposition at each step.

1. **Goal:** Remove **duplicate data** and anomalies by splitting tables step by step.
2. **Starting Table (UNF):** `StudentData(SID, SName, Phones, Subject, DeptID, DeptName, Teacher)` (`Phones` has multiple numbers like `9811, 9822`).
3. **1NF Rule:** Only **single (atomic) values** per cell; no lists or repeating groups.
4. **Convert to 1NF:** Move multi-valued `Phones` out:
   - `StudentPhones(SID, Phone)` [PK: `(SID, Phone)`]
   - `StudentSub(SID, SName, Subject, DeptID, DeptName, Teacher)`
5. **Rules (FDs) in `StudentSub`:** `SID → SName`, `Subject → DeptID, DeptName`, `DeptID → DeptName`, `{SID, Subject} → Teacher`, `Teacher → Subject`. *(Rule: 1 teacher teaches only 1 subject.)*
6. **Candidate Keys:** **`{SID, Subject}`** and **`{SID, Teacher}`** (`SID, Subject, Teacher` are all **prime**).
7. **2NF Rule:** 1NF + **no partial dependency** (nothing depends on only *part* of a CK).
8. **2NF Split:** `SID → SName` and `Subject → DeptID, DeptName` are partial, so split:
   - `Student(SID, SName)` [PK: `SID`]
   - `SubjectInfo(Subject, DeptID, DeptName)` [PK: `Subject`]
   - `Enrollment(SID, Subject, Teacher)`
9. **3NF Rule:** 2NF + **no transitive dependency** (for `X → Y`, `X` is super key **OR** `Y` is prime).
10. **3NF Check:** `SubjectInfo` breaks 3NF (`Subject → DeptID → DeptName`). `Enrollment` **is already 3NF** (`Subject` in `Teacher → Subject` is prime).
11. **3NF Split:** Split `SubjectInfo`:
    - `Student(SID, SName)`, `SubjectDept(Subject, DeptID)`, `Department(DeptID, DeptName)`, `Enrollment(SID, Subject, Teacher)`.
12. **BCNF Rule:** Stricter than 3NF — for every non-trivial **`X → Y`**, **`X` MUST be a super key**.
13. **BCNF Split:** In `Enrollment`, `Teacher` is **not** a super key in `Teacher → Subject`. Split it:
    - `TeacherSub(Teacher, Subject)` [PK: `Teacher`]
    - `StudentTeacher(SID, Teacher)` [PK: `(SID, Teacher)`]
    *(Note: lossless, though `{SID, Subject} → Teacher` is not in one table.)*

---

## Q5. Explain functional dependencies and attribute closure. Find the candidate key of R(A, B, C, D) with FDs A → B, B → C, C → D. Also explain insertion, deletion and update anomalies.

1. **Functional Dependency (`X → Y`):** `X` uniquely determines `Y` (same `X` = same `Y`). Example: `roll_no → name`.
2. **Types of FDs:** **Trivial** (`AB → A`), **Non-trivial** (`A → B`), **Partial**, and **Transitive**.
3. **Attribute Closure (`X+`):** Set of **all columns** you can reach starting from `X` using the FDs.
4. **How to Find `X+`:** Start with `X`. Keep adding RHS whenever LHS is already in your set. Stop when nothing new is added.
5. **Why Closure Helps:** Finds **candidate keys** (when `X+` = all columns of `R`).
6. **Given:** `R(A, B, C, D)` with FDs: `A → B`, `B → C`, `C → D`.
7. **Step 1 (Missing on RHS):** RHS has `{B, C, D}`. **`A` is never on RHS**, so `A` must be in the key.
8. **Step 2 (Find `A+`):** `{A}` → add `B` → `{A, B}` → add `C` → `{A, B, C}` → add `D` → **`{A, B, C, D}`**.
9. **Step 3 (Answer):** `A+` covers all columns, so **`{A}` is the ONLY Candidate Key**.
10. **Anomalies:** Data problems in big unnormalized tables like `EmpDept(emp_id, name, dept_id, dept_name)`.
11. **Insertion Anomaly:** Cannot add a new `Dept` until at least one `Employee` joins it.
12. **Deletion Anomaly:** Deleting the **last employee** also deletes that department's details.
13. **Update Anomaly:** Changing `dept_name` in 9 rows and forgetting the 10th creates **wrong mixed data**.
14. **Fix:** **Normalization** removes all three anomalies.

---

## Q6. Explain the ACID properties in detail with a bank money-transfer example.

1. **Example:** Transfer **₹1,000** from **A (₹5,000)** to **B (₹3,000)**.
2. **Steps:** `Read(A) → A = A - 1000 → Write(A)` → `Read(B) → B = B + 1000 → Write(B)` → `COMMIT`.
3. **Why ACID?:** Stops money loss, fake money, or crash errors.
4. **A — Atomicity:** **"All or nothing"** — every step runs, or none run.
5. **Atomicity Example:** Crash right after debiting A → **rollback** restores A back to **₹5,000**.
6. **How Done?:** Uses **undo logs (WAL)**.
7. **C — Consistency:** Database stays **valid** before and after the transaction.
8. **Consistency Example:** Before: `5000 + 3000 = ₹8,000`. After: `4000 + 4000 = ₹8,000`. Total stays **same**!
9. **I — Isolation:** Half-done changes are **hidden** from other users running at the same time.
10. **Isolation Example:** Another user checking `A + B` mid-transfer sees **₹8,000**, **never ₹7,000**.
11. **How Done?:** Uses **locks (2PL)**, **MVCC**, and **isolation levels**.
12. **D — Durability:** After `COMMIT`, data stays **saved forever**, even after power loss.
13. **Durability Example:** After *"Transfer Successful"*, even a sudden crash keeps A = **₹4,000** and B = **₹4,000**.
14. **How Done?:** Saves commit logs to **disk (redo/WAL logs)** before confirming success.

---

## Q7. Explain the states of a transaction with a state diagram. Describe the concurrency problems: lost update, dirty read, non-repeatable read and phantom read.

1. **Overview:** Every transaction passes through **6 states** from start to finish.
2. **State Diagram:**

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PartiallyCommitted : Last statement done
    Active --> Failed : Error or Crash
    PartiallyCommitted --> Committed : Saved to disk
    PartiallyCommitted --> Failed : Write error
    Failed --> Aborted : Rollback done
    Committed --> Terminated
    Aborted --> Terminated
    Terminated --> [*]
```

3. **Active:** SQL steps are currently **running**.
4. **Partially Committed:** Last step finished; data still in **RAM** (not yet on disk).
5. **Failed:** Stopped due to **crash, error, or rule violation**.
6. **Aborted:** All changes **undone (rolled back)** to safe old state.
7. **Committed:** Changes **saved permanently** on disk.
8. **Terminated:** Transaction completely **ended**; locks freed.
9. **Concurrency Problems:** Errors when two users run transactions **at the same time**:
10. **Lost Update:** Both read `1000`. `T1` writes `1200`; `T2` overwrites with `1300`. **`T1`'s update is lost!**
11. **Dirty Read:** `T1` edits `1000 → 1500`. `T2` reads `1500`. `T1` **rolls back**! **`T2` read fake data.**
12. **Non-Repeatable Read:** `T1` reads `1000`. `T2` updates to `1500` & commits. `T1` re-reads and gets **`1500`** (different value!).
13. **Phantom Read:** `T1` sees **5 rows**. `T2` **inserts** 1 matching row & commits. `T1` re-runs and sees **6 rows** (new "phantom" row!).

---

## Q8. Explain partitioning (horizontal and vertical; range, list and hash) with a PostgreSQL declarative partitioning example.

1. **Partitioning:** Splitting a huge table into smaller parts on **one server** (still acts like one table).
2. **Benefits:** **Faster queries** (skips unused parts), easy old-data deletion, smaller indexes.
3. **Horizontal Partitioning:** Splits **by rows** (same columns, different row sets — e.g., by year).
4. **Vertical Partitioning:** Splits **by columns** (frequent columns in Table 1; heavy blobs in Table 2).
5. **Three Horizontal Types:** **Range**, **List**, and **Hash**.
6. **Range:** Splits by **continuous range** (dates/numbers), e.g., `2025`, `2026`.
7. **When Range?:** Best for logs, orders, and time-based data.
8. **List:** Splits by **fixed list** of values, e.g., `('North', 'South')`.
9. **Hash:** Splits **evenly** using `hash(key) % N` (no natural group needed).
10. **PostgreSQL Range Example:**
    ```sql
    CREATE TABLE orders (
        order_id   INT NOT NULL,
        order_date DATE NOT NULL,
        amount     NUMERIC(10, 2)
    ) PARTITION BY RANGE (order_date);

    CREATE TABLE orders_2025 PARTITION OF orders
        FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

    CREATE TABLE orders_2026 PARTITION OF orders
        FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
    ```
11. **Bound Rule:** `FROM` is **included (`>=`)**, `TO` is **excluded (`<`)**.
12. **List & Hash One-Liners:**
    - `PARTITION BY LIST (region);` → `FOR VALUES IN ('North', 'South');`
    - `PARTITION BY HASH (user_id);` → `FOR VALUES WITH (MODULUS 4, REMAINDER 0);`
13. **Partition Pruning:** Query for `2026-03-10` scans **only `orders_2026`**!

| Horizontal Partitioning | Vertical Partitioning |
| :--- | :--- |
| **1. Splits By:** **Rows**. | **1. Splits By:** **Columns**. |
| **2. Example:** `orders_2025` vs `orders_2026`. | **2. Example:** Profile vs `photo_blob`. |
| **3. Join Needed?:** Usually **No**. | **3. Join Needed?:** **Yes** (by PK). |
| **4. Best For:** Millions of rows. | **4. Best For:** Wide/heavy columns. |

---

## Q9. Explain advanced PostgreSQL features: JSONB, arrays, CTEs, window functions and extensions, with a SQL example for each.

1. **Why PostgreSQL?:** Powerful **ORDBMS** with NoSQL, analytics, and plug-in support built in.
2. **1. `JSONB`:** Stores JSON in fast **binary format**; supports **GIN indexes** and `@>` search.
3. **JSONB SQL:**
   ```sql
   CREATE TABLE products (id INT, details JSONB);
   INSERT INTO products VALUES (1, '{"brand":"HP","ram":"16GB"}');
   SELECT details->>'brand' FROM products WHERE details @> '{"ram":"16GB"}';
   ```
4. **2. Arrays:** Stores a **list of values** in one column (`TEXT[]`, `INT[]`).
5. **Array SQL:**
   ```sql
   CREATE TABLE users (id INT, name TEXT, skills TEXT[]);
   INSERT INTO users VALUES (1, 'Aman', ARRAY['SQL', 'Python']);
   SELECT name FROM users WHERE 'SQL' = ANY(skills);
   ```
6. **3. CTEs (`WITH`):** Creates a **temporary named query** so complex SQL is easy to read.
7. **CTE SQL:**
   ```sql
   WITH high_paid AS (
       SELECT name, dept_id FROM Employee WHERE salary > 50000
   )
   SELECT dept_id, COUNT(*) FROM high_paid GROUP BY dept_id;
   ```
8. **4. Window Functions:** Runs totals/ranks **across rows without merging rows** (uses `OVER (...)`).
9. **Window Function SQL:**
   ```sql
   SELECT name, dept_id, salary,
          RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
   FROM Employee;
   ```
10. **Popular Window Functions:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`.
11. **5. Extensions:** Adds **new features/types** as plug-ins without changing PostgreSQL core.
12. **Extension SQL:**
    ```sql
    CREATE EXTENSION IF NOT EXISTS pgcrypto;   -- UUIDs & hashing
    CREATE EXTENSION IF NOT EXISTS postgis;    -- Maps & GPS
    SELECT gen_random_uuid();
    ```
13. **Result:** One PostgreSQL database replaces multiple extra tools.

---

## Q10. Explain microservices architecture with its components (services, API gateway, service registry, message broker). Compare it with a monolithic architecture.

1. **Microservices:** App built from **many small, independent services** (one job each).
2. **Services:** Each service owns its code and its **own database** (*Database-per-Service*).
3. **API Gateway:** **Single entry point** for users; handles **routing, login (JWT), rate limit, load balancing**.
4. **Service Registry:** Live **phonebook** (e.g., Eureka, Consul) storing IP/ports so services find each other.
5. **Message Broker:** Sends **async events/messages** (e.g., **Kafka, RabbitMQ**) so services don't wait on each other.
6. **Flow:** `Client → API Gateway → [Registry] → Order Service → Kafka → Email / Stock Service`
7. **Monolith:** Whole app built, deployed, and run as **one single unit** with **one shared DB**.
8. **Deploy:** Monolith = **redeploy all**; Microservices = **deploy 1 service**.
9. **Scale:** Monolith = **scale all**; Microservices = **scale busy service only**.
10. **Database:** Monolith = **1 shared DB** (easy joins); Microservices = **separate DBs** (harder sync).
11. **Faults:** Monolith = 1 bug crashes **all**; Microservices = bug stays in **1 service**.
12. **Tech Stack:** Monolith = **1 language**; Microservices = **any language per service**.
13. **Comparison Table:**

| Monolithic Architecture | Microservices Architecture |
| :--- | :--- |
| **1. Structure:** **One single** app. | **1. Structure:** **Many small** services. |
| **2. Deploy:** Redeploy **whole app**. | **2. Deploy:** Deploy **only changed service**. |
| **3. Scale:** Scale **entire app**. | **3. Scale:** Scale **only busy service**. |
| **4. Database:** **One shared** DB. | **4. Database:** **Separate DB** per service. |
| **5. Failure:** Can crash **whole app**. | **5. Failure:** **Isolated** to 1 service. |
| **6. Tech Stack:** **One** language. | **6. Tech Stack:** **Different** stacks allowed. |
| **7. Best For:** Small apps / startups. | **7. Best For:** Big teams / huge traffic. |

---

## Q11. Explain super key, candidate key, primary key, alternate key, composite key and foreign key using a Student–Course example.

1. **Tables:** `Student(student_id, email, aadhaar_no, name)`, `Course(course_id, course_name)`, `Enrollment(student_id, course_id, grade)`.
2. **Why Keys?:** Stop duplicates and link tables safely.
3. **Super Key:** **Any** column set that uniquely identifies a row (extras allowed).
4. **Super Key Example:** `{student_id}`, `{student_id, name}`, `{email, name}`.
5. **Candidate Key:** **Smallest (minimal)** super key — zero extra columns.
6. **Candidate Key Example:** `{student_id}`, `{email}`, `{aadhaar_no}`.
7. **Primary Key (PK):** The **one** candidate key picked as main ID (**UNIQUE + NOT NULL**).
8. **PK Example:** `student_id` in `Student`; `course_id` in `Course`.
9. **Alternate Key:** Candidate keys **not chosen** as PK.
10. **Alternate Key Example:** `{email}` and `{aadhaar_no}` (set `UNIQUE`).
11. **Composite Key:** Key made of **2+ columns together**.
12. **Composite Key Example:** `(student_id, course_id)` in `Enrollment` (neither alone is unique!).
13. **Foreign Key (FK):** Column pointing to **another table's PK** (`student_id` & `course_id` in `Enrollment`).

---

## Q12. Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables.

1. **Strong Entities:** `PUBLISHER`, `AUTHOR`, `BOOK`, `MEMBER`.
2. **Weak Entity:** `BOOK_COPY` (physical copies on shelf). Partial key = **`copy_no`**; owner = **`BOOK`**.
3. **Identifying Relationship:** `has_copy` (`BOOK` `1:N` `BOOK_COPY`, **total participation**).
4. **M:N Relationship:** `writes` (`AUTHOR` `M:N` `BOOK`).
5. **Other Links:** `publishes` (`1:N`) and `borrows` (`M:N` with `issue_date, due_date, return_date`).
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

| Entity | Attributes *(**Bold** = PK, *Italic* = Partial Key)* |
| :--- | :--- |
| **PUBLISHER** | **`pub_id`**, `pub_name`, `address` |
| **AUTHOR** | **`author_id`**, `author_name` |
| **BOOK** | **`isbn`**, `title`, `pub_year` |
| **BOOK_COPY** *(Weak)* | *`copy_no`*, `shelf_loc`, `status` |
| **MEMBER** | **`member_id`**, `name`, `phone` |
| **borrows** *(Relation)* | `issue_date`, `due_date`, `return_date` |

> **Paper Tip:** `BOOK_COPY` = **double rectangle**, `has_copy` = **double diamond**, `copy_no` = **dashed underline**, double line for total participation.

7. **Strong Tables:** `Publisher(pub_id PK, pub_name, address)`, `Author(author_id PK, author_name)`, `Member(member_id PK, name, phone)`.
8. **1:N Rule (`publishes`):** Put `1`-side PK inside `N`-side: `Book(isbn PK, title, pub_year, pub_id FK)`.
9. **Weak Entity Rule (`BookCopy`):** Owner PK + Partial key = composite PK: `BookCopy(isbn FK, copy_no, shelf_loc, status, PK(isbn, copy_no))`.
10. **M:N Rule (`writes`):** Make a new bridge table: `BookAuthor(isbn FK, author_id FK, PK(isbn, author_id))`.
11. **M:N Rule (`borrows`):** Bridge table with dates: `Borrow(member_id FK, isbn FK, copy_no FK, issue_date, due_date, return_date, PK(member_id, isbn, copy_no, issue_date))`.
12. **FK Safety:** `(isbn, copy_no)` in `Borrow` references `BookCopy(isbn, copy_no)`.
13. **Total Tables:** **7 clean tables** (`Publisher`, `Author`, `Member`, `Book`, `BookCopy`, `BookAuthor`, `Borrow`).

---

## Q13. For R(A, B, C, D, E) with FDs A → B, B → C and CD → E, find the candidate key using attribute closure, identify the highest normal form and decompose the relation up to 3NF.

1. **Given:** `R(A, B, C, D, E)` with FDs: `A → B`, `B → C`, `CD → E`.
2. **Essential Attributes:** RHS has `{B, C, E}`. **`A` and `D` are missing on RHS**, so every key must have **`{A, D}`**.
3. **Closure `{AD}+`:** `{A, D}` → add `B` (`A→B`) → `{A, B, D}` → add `C` (`B→C`) → `{A, B, C, D}` → add `E` (`CD→E`) → **`{A, B, C, D, E}`**.
4. **Candidate Key:** **`{AD}`** (since `A+ = {A,B,C}` and `D+ = {D}` are incomplete).
5. **Prime vs Non-Prime:** Prime = **`{A, D}`**; Non-prime = **`{B, C, E}`**.
6. **1NF Check:** Atomic values → **Yes, in 1NF**.
7. **2NF Check:** In `A → B`, `A` is only **part** of CK `{AD}` and `B` is non-prime (**partial dependency!**). Also `A → C` is partial. So **NOT in 2NF**.
8. **Highest Normal Form:** **`1NF`**.
9. **Minimal Cover Check:** `{A → B, B → C, CD → E}` is already minimal (single RHS, no extra LHS, no redundant FD).
10. **3NF Synthesis (Make 1 Table per FD):**
    - **`R1(A, B)`** [PK: `A`]
    - **`R2(B, C)`** [PK: `B`]
    - **`R3(C, D, E)`** [PK: `(C, D)`]
11. **Candidate Key Check (Don't Forget!):** None of `R1, R2, R3` has `{A, D}` together! So **add `R4(A, D)`** [PK: `(A, D)`] for **lossless join**.
12. **Final Check:** **All 3 FDs preserved** (`R1, R2, R3`), **Lossless** (because of `R4`), and **every table is in 3NF (even BCNF)**!

---

## Q14. Explain lossless-join and dependency-preserving decomposition with suitable examples.

1. **Decomposition:** Splitting one big table `R` into smaller tables (`R1, R2, ...`).
2. **Lossless-Join:** Joining back gives the **exact original table** (`R1 ⋈ R2 = R`) — no fake/missing rows.
3. **Why Must Have?:** Lossy split creates **spurious (fake)** rows and wrong query results.
4. **Lossless Rule:** Common column **`(R1 ∩ R2)`** must be a **super key** of `R1` or `R2`.
5. **Lossless Example:** `Emp(emp_id, name, dept_id, dept_name)` → `R1(emp_id, name, dept_id)` + `R2(dept_id, dept_name)` (`dept_id` is key of `R2` ✅).
6. **Lossy Example:** Splitting `Emp(emp_id, name, city)` on non-unique `city` makes fake pairs when two employees share `Delhi` ❌.
7. **Dependency Preservation:** Every FD rule stays **inside one split table** (no join needed to check).
8. **Rule:** **`(F1 ∪ F2 ∪ ... ∪ Fn)+ = F+`**.
9. **Why Useful?:** Fast `INSERT`/`UPDATE` checks — avoids slow joins.
10. **Preserving Example:** `R(A,B,C)` with `A→B, B→C` → `R1(A,B)` + `R2(B,C)` (**both FDs kept** ✅).
11. **Non-Preserving Example:** `R(A,B,C)` → `R1(A,B)` + `R2(A,C)` (**loses `B→C`** ❌).
12. **Comparison Table:**

| Lossless-Join Decomposition | Dependency-Preserving Decomposition |
| :--- | :--- |
| **1. Goal:** `R1 ⋈ R2 = R` (exact table). | **1. Goal:** Check FDs **without joins**. |
| **2. Rule:** `R1 ∩ R2` is key of `R1` or `R2`. | **2. Rule:** `(F1 ∪ F2 ...)+ = F+`. |
| **3. Stops:** **Fake (spurious) rows**. | **3. Stops:** Slow join checks on writes. |
| **4. 3NF / BCNF:** Both **always Yes**. | **4. 3NF / BCNF:** **3NF Yes**; BCNF maybe No. |

---

## Q15. Explain the steps of query processing (parsing, translation, optimization and execution) with a neat diagram.

1. **Meaning:** How DBMS turns SQL text into final result rows.
2. **Diagram:**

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

3. **1. Parsing:** Checks SQL **spelling/grammar** (`SELECT`, `FROM`).
4. **Catalog Check:** Checks **data dictionary** that tables, columns, and permissions exist.
5. **2. Translation:** Converts SQL into **relational algebra** (`σ`, `π`, `⋈`).
6. **3. Optimization:** Explores **many ways** to run the same query.
7. **Logical Optimization:** Rewrites query smarter (e.g., apply `WHERE` **before** `JOIN`).
8. **Cost-Based Optimization:** Uses table **stats & indexes** to estimate CPU/disk I/O cost.
9. **Best Plan:** Picks the **fastest, lowest-cost** plan (view with `EXPLAIN ANALYZE`).
10. **4. Plan Generation:** Creates final step-by-step tree (e.g., Index Scan → Hash Join → Sort).
11. **5. Execution Engine:** Runs the plan on **RAM (buffer pool)** or **disk**.
12. **Output:** Sends final rows back to the user.

---

## Q16. For `Student(student_id, name, marks, course_id)` and `Course(course_id, course_name)`, write SQL queries.

1. **Link:** `Student.course_id` (FK) → `Course.course_id` (PK).
2. **Query 1 (Student + Course Name):**
   ```sql
   SELECT s.student_id, s.name, s.marks, c.course_name
   FROM Student s
   INNER JOIN Course c ON s.course_id = c.course_id;
   ```
3. **Query 2 (Marks > Average):**
   ```sql
   SELECT student_id, name, marks FROM Student
   WHERE marks > (SELECT AVG(marks) FROM Student);
   ```
4. **Query 3 Idea (Course Topper — Correlated):** Compare each student's marks with `MAX(marks)` of **their own course**.
5. **Query 3 — SQL:**
   ```sql
   SELECT s.student_id, s.name, s.course_id, s.marks
   FROM Student s
   WHERE s.marks = (
       SELECT MAX(s2.marks) FROM Student s2
       WHERE s2.course_id = s.course_id
   );
   ```
6. **Bonus:** Automatically prints **both students** if there is a tie!
7. **Query 4 Idea (Count per Course):** Use `LEFT JOIN` + **`COUNT(s.student_id)`** (shows `0` for empty courses!).
8. **Query 4 — SQL:**
   ```sql
   SELECT c.course_id, c.course_name, COUNT(s.student_id) AS student_count
   FROM Course c
   LEFT JOIN Student s ON c.course_id = s.course_id
   GROUP BY c.course_id, c.course_name;
   ```
9. **Query 5 Idea (Courses With No Students):** `LEFT JOIN` + `WHERE s.student_id IS NULL`.
10. **Query 5 — SQL:**
    ```sql
    SELECT c.course_id, c.course_name
    FROM Course c
    LEFT JOIN Student s ON c.course_id = s.course_id
    WHERE s.student_id IS NULL;
    ```
11. **Alternative (Query 5 with `NOT EXISTS`):**
    ```sql
    SELECT c.course_id, c.course_name FROM Course c
    WHERE NOT EXISTS (SELECT 1 FROM Student s WHERE s.course_id = c.course_id);
    ```
12. **Exam Trap:** Never use `COUNT(*)` with `LEFT JOIN` — empty courses wrongly show `1`!

---

## Q17. Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used.

1. **Index:** Shortcut structure (like book index) that **avoids scanning whole table**.
2. **Speed Gain:** Changes slow `O(n)` scan into **`O(log n)`** (B-tree) or **`O(1)`** (Hash).
3. **Types:** **Clustered** (sorts rows; max 1) and **Non-clustered** (pointers; many).
4. **B-tree:** **Sorted balanced tree** (default in PostgreSQL/MySQL).
5. **Hash:** Uses **hash function → bucket** (unsorted).
6. **Query Support:** B-tree does **`=`, `<`, `>`, `BETWEEN`, `ORDER BY`**. Hash does **`=` only**.
7. **When NOT to Use #1 — Small Table:** Full scan in RAM is already faster.
8. **When NOT to Use #2 — Write-Heavy Table:** Too many `INSERT/UPDATE/DELETE` slow down.
9. **When NOT to Use #3 — Low Unique Values:** Columns like `gender` or `is_active` (boolean).
10. **When NOT to Use #4 — Rarely Queried Columns:** Columns not used in `WHERE`/`JOIN`.
11. **When NOT to Use #5 — Huge `TEXT`/`BLOB`:** Wastes lots of disk & RAM.
12. **Rule:** Index smartly — only hot search columns!
13. **Comparison Table:**

| B-Tree Index | Hash Index |
| :--- | :--- |
| **1. Structure:** **Sorted** balanced tree. | **1. Structure:** **Unsorted** hash buckets. |
| **2. Operators:** `=`, `<`, `>`, `BETWEEN`, `LIKE 'a%'`. | **2. Operators:** **Only `=`**. |
| **3. Speed:** **`O(log n)`**. | **3. Speed:** **`O(1)`** exact match. |
| **4. ORDER BY:** **Supported**. | **4. ORDER BY:** **Not supported**. |
| **5. Multi-Column:** **Supported**. | **5. Multi-Column:** Full key only. |
| **6. Default?:** **Yes**. | **6. Default?:** No. |

---

## Q18. Explain lock-based concurrency control, Two-Phase Locking (2PL) and Strict 2PL. How are deadlocks detected and prevented?

1. **Locking:** Take a **lock** before reading/writing data so users don't clash.
2. **Lock Types:** **S-lock** = Read (many ok); **X-lock** = Write (only 1 ok).
3. **Rule:** `S + S` = OK; anything with `X` = **Wait**.
4. **2PL (Two-Phase Locking):** Splits every transaction into **2 phases** (guarantees serializability):
5. **Phase 1 — Growing:** Only **take locks**; cannot release.
6. **Phase 2 — Shrinking:** Only **release locks**; cannot take new ones.
7. **2PL Weakness:** Can cause **cascading rollbacks** if `X-lock` is freed before `COMMIT`.
8. **Strict 2PL:** Hold **ALL `X-locks` until `COMMIT` or `ABORT`**.
9. **Strict 2PL Benefit:** Stops **dirty reads & cascading rollbacks** (used in real DBs!).
10. **Deadlock:** `T1` holds `A` wants `B`; `T2` holds `B` wants `A` → stuck **forever**.
11. **Detection:** Build **Wait-For Graph** → find **cycle** → abort 1 **victim** transaction (or use **lock timeout**).
12. **Prevention — Fixed Order:** Always lock items in same order (e.g., `A` before `B`).
13. **Prevention — Timestamps:**
    - **Wait-Die:** Older waits; younger **dies (rolls back)**.
    - **Wound-Wait:** Older **aborts younger**; younger waits.

---

## Q19. Explain database clustering. Compare active-active and active-passive clusters, and describe failover.

1. **Clustering:** Connecting **multiple DB servers (nodes)** to act as **one reliable DB**.
2. **Main Goals:** **24×7 uptime**, no single point of failure, higher traffic handling.
3. **Parts:** **Replication** (data sync), **Load Balancing**, **Heartbeat**, and **Failover**.
4. **Active-Passive:** **1 Primary** works; **Standby** waits silently as backup.
5. **Active-Passive Pros/Cons:** Simple & safe — **but** standby sits idle.
6. **Active-Active:** **All nodes work** together handling live traffic.
7. **Active-Active Pros/Cons:** Max speed & uptime — **but** harder to sync & avoid conflicts.
8. **Failover:** Auto-switching from a **dead Primary** to a **healthy Standby**.
9. **Heartbeat:** Nodes ping each other regularly; missed pings = node is dead.
10. **Promotion:** Cluster promotes Standby → **new Primary** and redirects traffic.
11. **Split-Brain Fix:** Use **odd number of nodes** (3 or 5) + voting (**quorum**) so only 1 Primary exists.
12. **Used By:** Banks, UPI, Amazon, Netflix.
13. **Comparison Table:**

| Active-Passive Cluster | Active-Active Cluster |
| :--- | :--- |
| **1. Nodes:** **1 works**, backup waits. | **1. Nodes:** **All nodes** work together. |
| **2. Hardware Use:** ~50% (standby idle). | **2. Hardware Use:** **~100% used**. |
| **3. Write Speed:** Limited by 1 Primary. | **3. Write Speed:** **Higher** (parallel). |
| **4. Failover Delay:** Few seconds. | **4. Failover Delay:** **Near zero**. |
| **5. Setup Cost:** **Cheaper & simpler**. | **5. Setup Cost:** **Costlier & complex**. |
| **6. Best For:** Banking / strict ACID. | **6. Best For:** Global e-commerce / social apps. |

---

## Q20. Explain sharding strategies (range, hash and directory-based) with their advantages and challenges.

1. **Sharding:** Splits a huge DB across **multiple separate servers (shards)**.
2. **Shard Key:** Column deciding **which server** holds each row (e.g., `user_id`).
3. **1. Range Sharding:** Splits by range (`1–1M → Shard 1`, `1M–2M → Shard 2`).
4. **Range Pros/Cons:** Fast range queries (`BETWEEN`), **but** can create **hotspots** (newest shard overloaded).
5. **2. Hash Sharding:** Uses `hash(key) % N` to pick a server.
6. **Hash Pros/Cons:** **Very even load**, **but** slow range queries & painful when adding servers (**consistent hashing** helps).
7. **3. Directory Sharding:** A **lookup table** maps each key directly to its server.
8. **Directory Pros/Cons:** **Most flexible** (easy to move heavy users), **but** lookup server can be a bottleneck.
9. **Advantage 1 — Huge Scale:** Easily handles **terabytes** & millions of users.
10. **Advantage 2 — Fault Isolation:** 1 shard down ≠ whole app down.
11. **Challenge 1 — Cross-Shard Joins:** Joining across servers is **slow and hard**.
12. **Challenge 2 — Rebalancing:** Bad shard key causes skew; moving data live is hard.
13. **Challenge 3 — Unique IDs:** Needs **UUID / Snowflake IDs** across servers.

---

## Q21. Consider `Employees(employee_id, employee_name, department_id, salary)`. Write queries and explain query optimization.

1. **Columns:** `employee_id`, `employee_name`, `department_id`, `salary`.
2. **Part 1 (Salary > 30,000):**
   ```sql
   SELECT employee_id, employee_name, department_id, salary
   FROM Employees WHERE salary > 30000;
   ```
3. **Part 2 (Dept-wise, Salary High → Low):**
   ```sql
   SELECT employee_id, employee_name, department_id, salary
   FROM Employees ORDER BY department_id ASC, salary DESC;
   ```
4. **Optimization Meaning:** Picking the **fastest, lowest-cost** way to run a query.
5. **Tip 1 — Index on `salary`:** Turns full scan into fast **Index Range Scan** (helps Part 1).
   `CREATE INDEX idx_sal ON Employees(salary);`
6. **Tip 2 — Composite Index:** Matches `ORDER BY` directly, so DB **skips sorting** (helps Part 2)!
   `CREATE INDEX idx_dept_sal ON Employees(department_id ASC, salary DESC);`
7. **Tip 3 — Covering Index:** `INCLUDE (employee_id, employee_name)` gives **Index-Only Scan** (never opens main table!).
8. **Tip 4 — Avoid `SELECT *`:** Pick only needed columns → less RAM & network use.
9. **Tip 5 — Update Stats:** Run `ANALYZE Employees;` so optimizer estimates rows accurately.
10. **Tip 6 — Check Plan:** Use **`EXPLAIN ANALYZE`** to spot slow `Seq Scan` or `Sort`.
11. **Result:** Cuts query speed from seconds down to **milliseconds**.
12. **Memory Trick:** **Index + Avoid `SELECT *` + `ANALYZE` + `EXPLAIN ANALYZE`**.

---

## Q22. Explain the different types of constraints supported by PostgreSQL (PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL and CHECK) with suitable SQL examples. Also explain why constraints are important for maintaining data integrity.

1. **Constraints:** Rules enforced **by PostgreSQL** to block bad data automatically.
2. **1. `NOT NULL`:** Column **cannot be empty (`NULL`)**.
3. **2. `UNIQUE`:** **No duplicate values** allowed (e.g., `email`).
4. **3. `PRIMARY KEY`:** **`UNIQUE` + `NOT NULL`**; main row ID (max 1 per table).
5. **4. `FOREIGN KEY`:** Must match a **PK in another table** (stops orphan links).
6. **5. `CHECK`:** Custom rule like **`CHECK (age >= 18)`** or **`CHECK (salary > 0)`**.
7. **PostgreSQL Example:**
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
8. **Blocking Bad Data:** Inserting `age = 15` or fake `dept_id = 999` is **rejected immediately**.
9. **Entity Integrity:** `PRIMARY KEY` ensures every row is unique & non-null.
10. **Referential Integrity:** `FOREIGN KEY` keeps table links valid.
11. **Domain Integrity:** `CHECK` & `NOT NULL` keep values realistic.
12. **Always Safe:** Protects data even if an app has a **bug** or someone edits via SQL directly.

---

## Q23. Explain the SQL isolation levels and state which concurrency problems each level prevents.

1. **Meaning:** Controls **how hidden** one transaction's changes are from other users.
2. **Tradeoff:** Higher isolation = **safer data**, slightly **slower concurrency**.
3. **3 Problems:** **Dirty Read**, **Non-Repeatable Read**, **Phantom Read**.
4. **1. `READ UNCOMMITTED`:** Reads even **unsaved changes**. Prevents **nothing**.
5. **2. `READ COMMITTED` (PostgreSQL default):** Reads only **committed** data. Prevents **Dirty Read**.
6. **3. `REPEATABLE READ` (MySQL default):** Same row stays same on re-read. Prevents **Dirty + Non-Repeatable**.
7. **4. `SERIALIZABLE` (Strictest):** Runs as if **one by one**. Prevents **ALL three**.
8. **PostgreSQL Note:** `REPEATABLE READ` in PostgreSQL **also prevents Phantom Read**!
9. **SQL Command:** `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;`
10. **When to Use Low?:** Fast rough analytics / dashboards.
11. **When to Use High?:** Banking, payments, ticket booking.
12. **Easy Summary Table (Must Memorize!):**

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| :--- | :---: | :---: | :---: |
| **READ UNCOMMITTED** | Possible | Possible | Possible |
| **READ COMMITTED** | **Prevented** | Possible | Possible |
| **REPEATABLE READ** | **Prevented** | **Prevented** | Possible* |
| **SERIALIZABLE** | **Prevented** | **Prevented** | **Prevented** |

*\*Prevented in PostgreSQL.*

---

## Q24. Explain database clustering and its working with a suitable real-world example. Also describe the role of replication, load balancing and failover in database clustering.

1. **Clustering:** Multiple DB servers (nodes) working as **one single DB system**.
2. **How It Works:** Users connect to 1 address → Load Balancer sends queries to healthy nodes → data stays synced.
3. **Real Example:** **UPI / Amazon** — if 1 server dies during a sale, users stay online with zero interruption!
4. **Replication Role:** Copies every write from **Primary → Replicas** so data stays synced.
5. **Sync vs Async:** **Sync** = zero data loss (slower); **Async** = faster (tiny crash-lag risk).
6. **Replication Benefit:** Safe backups + lets **read queries** run on replicas.
7. **Load Balancing Role:** Spreads user traffic evenly using tools like **HAProxy / PgBouncer**.
8. **Read/Write Split:** Writes go to **Primary**; reads (`SELECT`) spread across **Replicas**.
9. **Load Balancing Benefit:** Stops any 1 server from overloading.
10. **Failover Role:** Detects dead Primary via **missed heartbeats** → promotes Replica to **new Primary**.
11. **Minimal Downtime:** Traffic switches immediately to the healthy Primary.
12. **Failback:** Repaired old server rejoins as a replica and catches up.
13. **One-Line Trick:** **Replication = Safe Data**, **Load Balancing = Speed**, **Failover = Uptime**.

---

## Q25. Consider `Employees(employee_id, employee_name, department_id, salary)`. Write queries and explain how a correlated subquery works.

1. **Columns:** `employee_id`, `employee_name`, `department_id`, `salary`.
2. **Part 1 (Avg Salary per Dept):**
   ```sql
   SELECT department_id, AVG(salary) AS avg_salary
   FROM Employees GROUP BY department_id;
   ```
3. **Part 2 (Salary > Own Dept Avg):**
   ```sql
   SELECT e.employee_id, e.employee_name, e.department_id, e.salary
   FROM Employees e
   WHERE e.salary > (
       SELECT AVG(e2.salary) FROM Employees e2
       WHERE e2.department_id = e.department_id
   );
   ```
4. **What Makes It Correlated?:** Inner query uses outer column **`e.department_id`**.
5. **Step 1:** Outer query picks **1 employee row `e`** (e.g., `Aman`, `dept = 10`, `sal = 60,000`).
6. **Step 2:** Passes `10` into inner query (`WHERE e2.department_id = 10`).
7. **Step 3:** Inner query finds **avg salary of Dept 10** (say, `50,000`).
8. **Step 4:** Checks `60,000 > 50,000` → **`TRUE`** → **`Aman` printed!**
9. **Step 5:** Repeats step 1–4 for **every single row** in `Employees`.
10. **Alone?:** Inner query **cannot run alone** (needs `e`).
11. **Speed Tip:** Add index on **`(department_id, salary)`** so it stays fast.
12. **Memory Line:** **Normal subquery = runs once. Correlated = runs once per row.**

---

## Q26. What is Concurrency control in DBMS? Explain shared locks and exclusive locks with suitable examples. Also describe how locking helps maintain data consistency.

1. **Concurrency Control:** Manages **many users at once** so data stays **correct**.
2. **Why Needed?:** Stops **lost updates, dirty reads, non-repeatable & phantom reads**.
3. **Lock:** Temporary tag giving permission to **read** or **write** a row.
4. **Shared Lock (`S-Lock`):** For **reading only**; cannot edit.
5. **S-Lock Example:** 100 students viewing exam result together = all hold `S-locks` safely.
6. **S-Lock SQL:** `SELECT balance FROM Accounts WHERE acc_id = 101 FOR SHARE;`
7. **Exclusive Lock (`X-Lock`):** For **writing/editing** (`UPDATE`, `DELETE`, `INSERT`).
8. **X-Lock Example:** Debiting ₹500 from Account `101` = holds `X-lock`, blocks all others.
9. **X-Lock SQL:** `SELECT balance FROM Accounts WHERE acc_id = 101 FOR UPDATE;`
10. **Compatibility Matrix:**

| Requested \ Held | None | Shared (S) | Exclusive (X) |
| :--- | :---: | :---: | :---: |
| **Shared (S)** | Allow | **Allow** | Wait |
| **Exclusive (X)** | Allow | Wait | Wait |

11. **Stops Lost Updates:** Last movie seat — `T1` locks & books first; `T2` waits & sees it booked!
12. **Stops Dirty Reads:** Holding `X-lock` until `COMMIT` (**Strict 2PL**) hides half-done changes.
13. **Comparison Table:**

| Shared Lock (S-Lock) | Exclusive Lock (X-Lock) |
| :--- | :--- |
| **1. Use:** **Read** only. | **1. Use:** **Read + Write**. |
| **2. Users:** **Many** together. | **2. Users:** **Only 1** at a time. |
| **3. Rule:** `S + S` **OK**. | **3. Rule:** Blocks **both `S` & `X`**. |
| **4. SQL:** `FOR SHARE` | **4. SQL:** `UPDATE` / `FOR UPDATE` |
| **5. Goal:** Fast **parallel reads**. | **5. Goal:** Safe **data updates**. |
