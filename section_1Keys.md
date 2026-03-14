
# KEYS IN SQL

Keys are attributes (columns) in a table that help to uniquely identify records, maintain data integrity, and establish relationships between tables in a relational database.

There are six major types of keys:

1. Primary Key
2. Foreign Key
3. Candidate Key
4. Composite Key
5. Unique Key
6. Super Key

Each one has a specific purpose and set of rules.

---

## 1. PRIMARY KEY

### Definition

A Primary Key is a column or a group of columns that uniquely identifies every row in a table. It does not allow NULL values.

### Properties

| Property           | Value       |
| ------------------ | ----------- |
| Uniqueness         | Required    |
| NULL allowed       | Not allowed |
| Only one per table | Yes         |
| Can be composite   | Yes         |

### Example

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(50)
);
```

### Composite Primary Key Example

```sql
CREATE TABLE Enrollment (
    student_id INT,
    course_code VARCHAR(10),
    PRIMARY KEY (student_id, course_code)
);
```

### Key Points

* Each table can have only one primary key.
* A primary key can consist of multiple columns, forming a composite primary key.
* The DBMS automatically creates an index for a primary key.

---

## 2. FOREIGN KEY

### Definition

A Foreign Key is a field in one table that refers to the Primary Key of another table. Its purpose is to establish a link between two tables and maintain referential integrity.

### Properties

| Property               | Value                       |
| ---------------------- | --------------------------- |
| Uniqueness             | Not required                |
| NULL allowed           | Allowed (unless restricted) |
| Maintains relationship | Yes                         |

### Example

```sql
CREATE TABLE Course (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    course_id INT,
    FOREIGN KEY (course_id) REFERENCES Course(course_id)
);
```

### Optional Actions

| Option            | Result                                        |
| ----------------- | --------------------------------------------- |
| ON DELETE CASCADE | Deletes child rows when parent row is deleted |
| ON UPDATE CASCADE | Updates child rows when parent key is updated |

Example:

```sql
FOREIGN KEY (course_id) REFERENCES Course(course_id) ON DELETE CASCADE;
```

### Behaviour

* You cannot insert a value in the foreign key column that does not exist in the referenced primary key column.
* You cannot delete a row from the parent table if child rows exist, unless CASCADE is applied.

---

## 3. CANDIDATE KEY

### Definition

A Candidate Key is any attribute or set of attributes that can uniquely identify a record in a table. A table may have multiple candidate keys.

### Characteristics

* All candidate keys are unique.
* One of them is selected as the Primary Key; the rest remain candidate keys.

### Example

In the Student table:

* student_id
* email
* phone

All three are candidate keys because each can uniquely identify a student. Only one is chosen as the Primary Key.

---

## 4. COMPOSITE KEY

### Definition

A Composite Key is a key that consists of two or more columns that together uniquely identify a record.

### When used

When no single column alone can uniquely identify a row.

### Example

```sql
CREATE TABLE Attendance (
    student_id INT,
    date DATE,
    PRIMARY KEY (student_id, date)
);
```

Neither student_id nor date alone uniquely identifies a row, but the combination does.

---

## 5. UNIQUE KEY

### Definition

A Unique Key ensures that all values in a column are different. It allows NULL values (in most databases).

### Properties

| Property           | Value    |
| ------------------ | -------- |
| Uniqueness         | Required |
| NULL allowed       | Yes      |
| Multiple per table | Allowed  |

### Example

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    email VARCHAR(50) UNIQUE,
    phone VARCHAR(10) UNIQUE
);
```

### Important Point

A Unique Key can accept NULL values.
Example:

```
NULL  
NULL  
9876532100
```

This is allowed because NULL is treated as "unknown", therefore two NULL values are not considered duplicates.

---

## 6. SUPER KEY

### Definition

A Super Key is any combination of attributes that uniquely identifies a row. It may include extra attributes that are not required for uniqueness.

Example in Student table:

```
{ student_id }                            → Super Key
{ student_id, name }                      → Super Key
{ student_id, name, phone }               → Super Key
```

A Candidate Key is a minimal Super Key. That means it contains no unnecessary attributes.

---

## Hierarchy of Keys

```
                   SUPER KEYS
             ┌───────────┴───────────┐
        CANDIDATE KEYS        NON-MINIMAL SUPER KEYS
             │
        PRIMARY KEY (one selected)
             │
       may be COMPOSITE
```

---

## Frequently Asked Interview Comparisons

| Comparison                    | Answer                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------ |
| Primary Key vs Unique Key     | PK cannot be NULL; UK can be NULL. PK only one per table; UK multiple allowed.       |
| Primary Key vs Candidate Key  | PK is selected from candidate keys. Candidate keys include all possible choices.     |
| Foreign Key vs Primary Key    | PK uniquely identifies rows; FK links tables by referencing PK of another table.     |
| Composite Key vs Compound Key | Both contain multiple columns; composite key specifically serves as the primary key. |

---

## Common Interview Questions

1. Can a table have more than one Primary Key?
   No. Only one Primary Key per table.

2. Can a table have more than one Unique Key?
   Yes. Unlimited Unique Keys.

3. Can a Foreign Key contain a value not available in the parent table?
   No. It must match a value in the referenced Primary/Unique Key or be NULL.

4. Can a Foreign Key reference a Unique Key instead of a Primary Key?
   Yes. A Foreign Key can reference a column that has a Unique constraint.

5. Can Primary Key and Unique Key be applied on the same column?
   Technically yes, but unnecessary because a Primary Key already enforces uniqueness.

---