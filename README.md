# What is SQL?

SQL (Structured Query Language) is a standard language used to interact with relational databases.

You use SQL to:

- Create databases & tables

- Insert/update/delete data

- Query data

- Control access & permissions

- Manage transactions

### [introduction of SQL](./docs/01_SQL_Introduction.pdf)

Types of SQl commands

![alt text](image.png)

## Select

this pdf includes

- select
- from
- where
- group by
- having
- order by
- top

- its execution orders

### [Select Notes](./docs/02_Query_Data_SELECT.pdf)

---

### Extras

### Static Values in SELECT Statement

A static value in SELECT means:
You include a constant fixed value that does not come from any table column.

Example you gave:

```sql
SELECT column1,
       'static-value' AS alias
FROM table_name;
```

```sql
SELECT name, "BCA" AS course
FROM student;
```

Here "BCA" is a static value → will appear for every row.

---

## Data Definition languages (DDL)

### 1. CREATE Command

Used to create a database, table, index, or other objects.

```sql
--this creates a database

CREATE DATABASE database_name;

--this creates a table in database with constraints
CREATE TABLE table_name (
    column_name datatype constraints,
    column_name datatype constraints,
    ...
    CONSTRAINT personID PRIMARY KEY (id)
);

```

### 2. ALTER Command

Used to modify structure of an existing table.

```sql

-- Add new column to the table
ALTER TABLE table_name
ADD column_name datatype;



-- Modify the existing column in table
ALTER TABLE table_name
MODIFY column_name new_datatype;



-- Rename a column in table
ALTER TABLE table_name
CHANGE old_column new_column datatype;



-- Drop the column from the table
ALTER TABLE table_name
DROP COLUMN column_name;



-- Rename the table
ALTER TABLE old_table_name
RENAME TO new_table_name;

```

### 3. DROP Command

Used to delete an entire object permanently.

```sql

--drops the database
DROP DATABASE database_name;


--drop the table
DROP TABLE table_name;

```

### [DDL notes](./docs/03_Data_Definition_DDL.pdf)

## Data Manipulation languages

### [DML notes](./docs/04_Data_Manipulation_DML.pdf)

### 1. INSERT

INSERT is a Data Manipulation Language (DML) command used to add new records into a table.

Works only if:

- all columns are provided

- in the correct order

#### insert single record

```sql

INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);
```

#### insert multiple records

```sql
INSERT INTO students (id, name, age)
VALUES
(3, 'Priya', 22),
(4, 'Sita', 23),
(5, 'Rahul', 21);
```

#### insert using other table

```sql
INSERT INTO alumni (name, age)
SELECT name, age
FROM students
WHERE age > 21;
```

#### with static values

```sql
INSERT INTO courses (student_name, course)
SELECT name, 'BCA'
FROM students;
```

### 2. UPDATE

Used to modify existing rows in a table.

```sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;


--update multiple columns
UPDATE students
SET name = 'Rohit Sharma',
    city = 'Delhi'
WHERE id = 5;
```

### 3. DELETE

Used to remove rows from a table.

```sql
DELETE FROM table_name
WHERE condition;

--multiple rows
DELETE FROM orders
WHERE order_date < '2024-01-01';


--delete all rows
DELETE FROM students;


--but instead of delete use truncate if you just wat to delete all rows its much faster

TRUNCATE TABLE persons
```

## Filtering Data with operators

### [Operators notes](./docs/05_Filtering_Data.pdf)

#### 1. AND Operator

Used when all conditions must be true.

Example

```sql
SELECT *
FROM students
WHERE age > 18
  AND city = 'Mumbai';
```

#### 2. OR Operator

Used when any one condition is true.

Example

```sql
SELECT *
FROM students
WHERE city = 'Delhi'
   OR city = 'Pune';
```

#### 3. NOT Operator

Used to exclude a condition.

Example

```sql

SELECT *
FROM students
WHERE NOT city = 'Mumbai';


--or

SELECT *
FROM students
WHERE NOT (age < 18);
```

#### 4. BETWEEN Operator

Used to check if a value is in a range (inclusive).

Example

```sql
SELECT *
FROM students
WHERE age BETWEEN 18 AND 25;


--Same as:

age >= 18 AND age <= 25
```

#### 5. IN Operator

Checks if a value exists in a list.

Example

```sql
SELECT *
FROM students
WHERE city IN ('Mumbai', 'Delhi', 'Pune');


--Equivalent to:

--city = 'Mumbai' OR city = 'Delhi' OR city = 'Pune'

NOT IN example
SELECT *
FROM students
WHERE city NOT IN ('Chennai', 'Kolkata');
```

#### 6. LIKE Operator

Used for pattern matching.

Wildcards:

- **% = any number of characters**

- **\_ = single character**

```sql
--Example 1: Starts with A
SELECT *
FROM students
WHERE name LIKE 'A%';

--Example 2: Ends with n
SELECT *
FROM employees
WHERE name LIKE '%n';

--Example 3: Contains “an”
SELECT *
FROM employees
WHERE name LIKE '%an%';

--Example 4: Second letter is “a”
SELECT *
FROM students
WHERE name LIKE '_a%';

--⭐ Combined Example (AND + LIKE + BETWEEN)
SELECT *
FROM students
WHERE name LIKE 'A%'
  AND age BETWEEN 18 AND 25
  AND city IN ('Mumbai', 'Delhi');
```

## JOIN

[**joins & sets notes**](./docs/06_JOINS_and_SET.pdf)

| student_id | student_name | course_id |
| ---------- | ------------ | --------- |
| 1          | Ram          | 101       |
| 2          | Shyam        | 102       |
| 3          | Geeta        | NULL      |
| 4          | Mohan        | 103       |

| course_id | course_name |
| --------- | ----------- |
| 101       | Java        |
| 102       | Python      |
| 103       | SQL         |
| 104       | DevOps      |

### INNER JOIN

Returns rows where the join condition matches in both tables.
If no match → row disappears.

Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.col = table2.col;

-- Example

SELECT s.student_name, c.course_name
FROM Students s
INNER JOIN Courses c
ON s.course_id = c.course_id;
```

output

| student_name | course_name |
| ------------ | ----------- |
| Ram | Java |
| Shyam | Python |
| Mohan | SQL |

---

### LEFT JOIN

Returns all rows from the left table + matched rows from right table.
Unmatched rows from right become NULL.

Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.col = table2.col;

-- Example
SELECT s.student_name, c.course_name
FROM Students s
LEFT JOIN Courses c
ON s.course_id = c.course_id;
```

| student_name | course_name |
| ------------ | ----------- |
| Ram          | Java        |
| Shyam        | Python      |
| Geeta        | NULL        |
| Mohan        | SQL         |

---

### RIGHT JOIN

Returns all rows from right table + matched rows from left table.
Unmatched rows from left become NULL.

Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.col = table2.col;

-- Example
SELECT s.student_name, c.course_name
FROM Students s
RIGHT JOIN Courses c
ON s.course_id = c.course_id;
```

| student_name | course_name |
| ------------ | ----------- |
| Ram          | Java        |
| Shyam        | Python      |
| Mohan        | SQL         |
| NULL         | DevOps      |

---
### FULL JOIN (FULL OUTER JOIN)
A FULL OUTER JOIN returns all rows from both tables.

It combines the behavior of:

    LEFT JOIN → all rows from the left table
    RIGHT JOIN → all rows from the right table

If a row has a matching record in the other table, the columns are combined.

If there is no match, the missing side contains NULL.

    SELECT
    columns
    FROM table_a a
    FULL OUTER JOIN table_b b
    ON a.id = b.id;

#### Note: MySQL does not directly support FULL OUTER JOIN. You normally emulate it using LEFT JOIN + RIGHT JOIN (or UNION of the two).

#### For Mysql

    SELECT
    e.employee_id,
    e.name,
    s.salary
    FROM employees e
    LEFT JOIN salaries s
    ON e.employee_id = s.employee_id
    
    UNION
    
    SELECT
    s.employee_id,
    e.name,
    s.salary
    FROM employees e
    RIGHT JOIN salaries s
    ON e.employee_id = s.employee_id;

---
### LEFT ANTI JOIN

Rows from left table that don’t have matches in right table.

```sql
SELECT student_id, student_name
FROM students s
LEFT JOIN courses c
on s.course_id=c.course_id
where s.course_id is NULL
```

### RIGHT ANTI JOIN

Rows from RIGHT table that don’t have matches in left table.

```sql
SELECT student_id, student_name
FROM students s
RIGHT JOIN courses c
on s.course_id=c.course_id
where s.course_id is NULL
```

### CROSS JOIN

Returns Cartesian product → each row of table1 combined with each row of table2.
No condition needed.

Syntax

```sql
SELECT columns
FROM table1
CROSS JOIN table2;

-- Example
SELECT s.student_name, c.course_name
FROM Students s
CROSS JOIN Courses c;
```

## SQL SET Operators

### UNION

Returns all distinct rows from both result sets.
Removes duplicates.

Syntax

```sql
SELECT column_list FROM tableA
UNION
SELECT column_list FROM tableB;

-- Example
SELECT student_id, student_name FROM Students_A
UNION
SELECT student_id, student_name FROM Students_B;
```

### UNION ALL

Returns all rows from both sets.
Keeps duplicates.

Syntax

```sql
SELECT column_list FROM tableA
UNION ALL
SELECT column_list FROM tableB;

-- Example
SELECT student_id, student_name FROM Students_A
UNION ALL
SELECT student_id, student_name FROM Students_B;
```

### INTERSECT

Returns only rows that exist in both result sets (common rows).

Syntax

```sql
SELECT column_list FROM tableA
INTERSECT
SELECT column_list FROM tableB;

-- Example
SELECT student_id, student_name FROM Students_A
INTERSECT
SELECT student_id, student_name FROM Students_B;


-- Mysql doesnot support directly
SELECT a.*
FROM Students_A a
INNER JOIN Students_B b
ON a.student_id = b.student_id
AND a.student_name = b.student_name;

```

### EXCEPT

Returns rows from the first result set that do not exist in the second.

Syntax

```sql
SELECT column_list FROM tableA
EXCEPT
SELECT column_list FROM tableB;

-- Example
SELECT student_id, student_name FROM Students_A
EXCEPT
SELECT student_id, student_name FROM Students_B;

-- Mysql doesn't support alternate
SELECT a.student_id, a.student_name
FROM Students_A a
LEFT JOIN Students_B b
ON a.student_id = b.student_id
AND a.student_name = b.student_name
WHERE b.student_id IS NULL;

```

## String Functions

### 1. UPPER()

Description: Converts text to uppercase.

    SELECT UPPER('hello');

Output: HELLO

### 2. LOWER()

Description: Converts text to lowercase.

    SELECT LOWER('HELLO');

Output: hello

### 3. LENGTH() / LEN()

Description: Returns length of a string.

    SELECT LENGTH('SQL');

Output: 3

### 4. CONCAT()

Description: Concatenates two or more strings.

    SELECT CONCAT('Hello', ' ', 'SQL');

Output: Hello SQL

### 5. SUBSTRING() / SUBSTR()

Description: Extracts part of a string.

    SELECT SUBSTRING('Database', 1, 4);

Output: Data

### 6. REPLACE()

Description: Replaces part of a string.

    SELECT REPLACE('SQL Tutorial', 'SQL', 'MySQL');

Output: MySQL Tutorial

### 7. TRIM()

Description: Removes leading and trailing spaces.

    SELECT TRIM('   SQL   ');

Output: SQL

### 8. LTRIM()

Description: Removes leading spaces.

    SELECT LTRIM('   SQL');

Output: SQL

### 9. RTRIM()

Description: Removes trailing spaces.

    SELECT RTRIM('SQL   ');

Output: SQL

### 10. LEFT()

Description: Returns leftmost characters.

    SELECT LEFT('Database', 4);

Output: Data

### 11. RIGHT()

Description: Returns rightmost characters.

    SELECT RIGHT('Database', 4);

Output: base

### 12. POSITION() / CHARINDEX()

Description: Find position of substring.

    SELECT POSITION('a' IN 'Database');

Output: 2

### 13. REVERSE()

Description: Reverses a string.

    SELECT REVERSE('SQL');

Output: LQS

### 14. LPAD()

Description: Pads left side.

    SELECT LPAD('SQL', 5, '*');

Output: \*\*SQL

### 15. RPAD()

Description: Pads right side.

    SELECT RPAD('SQL', 5, '*');

Output: SQL\*\*

## Date Functions

```sql
SELECT
    -- Current date
    'Returns today''s date' AS description,
    'CURRENT_DATE' AS function_used,
    CURRENT_DATE AS result

UNION ALL
SELECT
    'Returns today''s date and time',
    'NOW()',
    NOW()

UNION ALL
SELECT
    'Extracts only date part from datetime',
    'DATE(''2025-12-08 14:30:00'')',
    DATE('2025-12-08 14:30:00')

UNION ALL
SELECT
    'Extracts only time part from datetime',
    'TIME(''2025-12-08 14:30:00'')',
    TIME('2025-12-08 14:30:00')

UNION ALL
SELECT
    'Extracts year part',
    'YEAR(''2025-12-08'')',
    YEAR('2025-12-08')

UNION ALL
SELECT
    'Extracts month part',
    'MONTH(''2025-12-08'')',
    MONTH('2025-12-08')

UNION ALL
SELECT
    'Extracts day part',
    'DAY(''2025-12-08'')',
    DAY('2025-12-08')

UNION ALL
SELECT
    'Returns weekday name',
    'DAYNAME(''2025-12-08'')',
    DAYNAME('2025-12-08')

UNION ALL
SELECT
    'Returns month name',
    'MONTHNAME(''2025-12-08'')',
    MONTHNAME('2025-12-08')

UNION ALL
SELECT
    'Adds interval (5 days)',
    'DATE_ADD(''2025-12-08'', INTERVAL 5 DAY)',
    DATE_ADD('2025-12-08', INTERVAL 5 DAY)

UNION ALL
SELECT
    'Subtracts interval (2 months)',
    'DATE_SUB(''2025-12-08'', INTERVAL 2 MONTH)',
    DATE_SUB('2025-12-08', INTERVAL 2 MONTH)

UNION ALL
SELECT
    'Adds days using ADDDATE',
    'ADDDATE(''2025-12-08'', 10)',
    ADDDATE('2025-12-08', 10)

UNION ALL
SELECT
    'Subtracts days using SUBDATE',
    'SUBDATE(''2025-12-08'', 7)',
    SUBDATE('2025-12-08', 7)

UNION ALL
SELECT
    'Finds difference between two dates (in days)',
    'DATEDIFF(''2025-12-10'', ''2025-12-08'')',
    DATEDIFF('2025-12-10', '2025-12-08')

UNION ALL
SELECT
    'Extract year using EXTRACT',
    'EXTRACT(YEAR FROM ''2025-12-08'')',
    EXTRACT(YEAR FROM '2025-12-08')

UNION ALL
SELECT
    'Extract month using EXTRACT',
    'EXTRACT(MONTH FROM ''2025-12-08'')',
    EXTRACT(MONTH FROM '2025-12-08')

UNION ALL
SELECT
    'Extract day using EXTRACT',
    'EXTRACT(DAY FROM ''2025-12-08'')',
    EXTRACT(DAY FROM '2025-12-08')

UNION ALL
SELECT
    'Returns last day of month',
    'LAST_DAY(''2025-12-08'')',
    LAST_DAY('2025-12-08')

UNION ALL
SELECT
    'Creates date from year + day number',
    'MAKEDATE(2025, 60)',
    MAKEDATE(2025, 60)

UNION ALL
SELECT
    'Formats date in custom format',
    'DATE_FORMAT(''2025-12-08'', ''%d-%b-%Y'')',
    DATE_FORMAT('2025-12-08', '%d-%b-%Y')

UNION ALL
SELECT
    'Returns current timestamp',
    'CURRENT_TIMESTAMP',
    CURRENT_TIMESTAMP;

```
 