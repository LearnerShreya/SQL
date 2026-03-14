# **SECTION 1 — SQL BASICS**

## **1. What is a Database**

A **database** is an organized collection of structured data stored electronically and accessed efficiently.

### Why databases?

| Without DB                        | With DB                           |
| --------------------------------- | --------------------------------- |
| Files become large & unmanageable | Data stored in tables & relations |
| Hard to search / update           | Powerful query language           |
| Risk of data loss                 | Backup & Recovery                 |
| No security                       | Authentication + Authorization    |

### Real-life examples

* Banking transactions
* Hospital patient records
* E-commerce products & orders
* College student records

---

## **2. RDBMS Concepts**

**RDBMS = Relational Database Management System**
It stores data in **tables** with **rows** and **columns**, and maintains relationships between them.

Examples: MySQL, PostgreSQL, Oracle, SQL Server, MariaDB.

### Features of RDBMS

| Feature     | Meaning                               |
| ----------- | ------------------------------------- |
| Tables      | Organize data into rows & columns     |
| Keys        | Ensure unique & linked data           |
| SQL         | Standard language to interact with DB |
| Constraints | Maintain data accuracy                |
| ACID        | Reliable transaction management       |

---

## **3. Table, Row, Column & Schema**

| Term           | Meaning                                                |
| -------------- | ------------------------------------------------------ |
| Table          | A structure holding related data                       |
| Row / Record   | Each entry in the table                                |
| Column / Field | Attribute of data                                      |
| Schema         | Blueprint of database (tables, relations, constraints) |

Example structure:

| student_id | name | age | course |
| ---------- | ---- | --- | ------ |
| 1          | Riya | 20  | CSE    |
| 2          | Aman | 21  | AI     |

Schema = all tables and their relationships in the database.

---

## **4. Keys in SQL**

### Why keys?

* Uniqueness
* Data integrity
* Relationship between tables

| Key           | Purpose                                       | Example                    |
| ------------- | --------------------------------------------- | -------------------------- |
| Primary Key   | Unique + Not Null                             | student_id                 |
| Foreign Key   | Links tables                                  | course_id in student table |
| Candidate Key | Possible primary keys                         | email, phone               |
| Composite Key | Multiple columns together act as PK           | (student_id, course_code)  |
| Unique Key    | Unique but allows NULL                        | email column               |
| Super Key     | Set of attributes that uniquely identify rows | {student_id, name}         |

### Visualization

```
STUDENTS TABLE
┌───────────┬────────┬─────┬──────────┐
│ student_id│ name   │ age │ course_id│
└───────────┴────────┴─────┴──────────┘
 PRIMARY KEY      FOREIGN KEY → References course.course_id
```

---

## **5. NULL Handling**

* NULL means **unknown / missing / not applicable**
* NULL ≠ 0
* NULL ≠ empty string
* Any comparison with NULL returns **UNKNOWN**

### Correct NULL checks

```sql
WHERE column_name IS NULL;
WHERE column_name IS NOT NULL;
```

### Wrong (never use)

```sql
WHERE column_name = NULL;        -- Wrong
WHERE column_name != NULL;       -- Wrong
```

### Functions that handle NULL

| Function      | Use                        |
| ------------- | -------------------------- |
| COALESCE(a,b) | Returns first non-null     |
| NVL(a,b)      | Oracle version of COALESCE |
| IFNULL(a,b)   | MySQL version              |
| NULLIF(a,b)   | Returns NULL if a=b        |

Example:

```sql
SELECT COALESCE(middle_name, 'N/A') AS middle_name FROM student;
```

---

## **CRITICAL INTERVIEW POINTS from SQL BASICS**

| Question                                     | Expected Answer                                                             |
| -------------------------------------------- | --------------------------------------------------------------------------- |
| What is RDBMS?                               | Software that manages data in relational (table) form using SQL.            |
| What is difference between DB and RDBMS?     | RDBMS supports tables, keys, relationships & ACID.                          |
| Can a table have multiple primary keys?      | No. Only one PK per table, but PK can contain multiple columns (composite). |
| Can a column be both Unique and Primary Key? | PK implies uniqueness, so it is redundant.                                  |
| Can NULL be compared using = operator?       | No. Use IS NULL.                                                            |

---

## **MCQs for Practice**

**1. Which is true about NULL?**
a) NULL = 0
b) NULL = ''
c) NULL means missing / unknown
d) NULL behaves like number
✔ Answer: **c**

**2. Which key allows NULL values?**
a) Primary Key
b) Composite Key
c) Foreign Key
d) Unique Key
✔ Answer: **d** (Unique allows one or more NULLs based on DB)

**3. RDBMS stores data in**
a) Key-value pairs
b) Graphs
c) Tables
d) Blockchain
✔ Answer: **c**

---

## **Mini Blind Interview Test**

Try answering:

1. Can a Foreign Key contain values not present in the parent table?
2. Which is faster: COALESCE vs NVL vs IFNULL?
3. Why do we normalize a database?

(We will revisit answers later in revision stage.)

---