# DBMS Theory Exam Answer Bank (Sem-3)

Complete, exam-ready answers written in **easy, simple English** with **bold keywords**, **SQL queries**, **step-by-step FD/normalization derivations**, and **Mermaid diagrams**.

## Files

| File | Questions | Format |
| :--- | :---: | :--- |
| [DBMS_Section_B_3_Marks.md](DBMS_Section_B_3_Marks.md) | **40** (Q1–Q40) | **6–8 clear points** per question |
| [DBMS_Section_C_6_Marks.md](DBMS_Section_C_6_Marks.md) | **26** (Q1–Q26)* | **12–14 clear points** per question + SQL + diagrams |

*\*Your original Section C heading said `(25)`, but it contained **26 questions** (Q1 to Q26). Every question is answered.*

## Quick Exam Tips

- **3-Mark Questions:** Write **6–8 crisp bullet points**, underline key terms, and add a 1-line SQL/example wherever possible.
- **6-Mark Questions:** Start with a 1-line definition, draw a neat diagram (for ER, Transaction States, Query Processing) or table (for Isolation Levels / Lock Matrix), and write **12–14 clear points** with proper SQL syntax.
- **Common Traps to Double-Check in the Exam:**
  - `WHERE` filters rows **before** `GROUP BY`; `HAVING` filters groups **after** `GROUP BY`.
  - In `LEFT JOIN` counts, use `COUNT(child_id)`, **not** `COUNT(*)`.
  - `NOT IN` breaks if the subquery contains `NULL`; `NOT EXISTS` is safe.
  - **Q13 (Section C):** After 3NF synthesis (`R1(A,B)`, `R2(B,C)`, `R3(C,D,E)`), don't forget to add **`R4(A,D)`** because no table contains the candidate key `{AD}`!
