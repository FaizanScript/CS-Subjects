
So far, you've learned the fundamental SQL operations: creating tables, inserting and updating records, retrieving data, filtering, grouping, joining, subqueries, set operations and built-in functions.

Now we'll cover concepts that help you write more powerful, maintainable and efficient SQL—and that you'll encounter when building real-world backend applications.

We'll primarily use **PostgreSQL** for examples.



### **5.13.1 — Common Table Expressions (CTEs)**

**What is a CTE?**

A Common Table Expression (CTE) is a temporary, named result set that you define using the `WITH` keyword and use within a single SQL statement.

Think of it as giving a name to a query so that you can reference its result later in the same statement.

**Basic syntax**

```
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
    WHERE condition
)
SELECT *
FROM cte_name;
```

Let's understand it with an example.

Suppose we have a `Student` table:

| student_id | name   | department | age |
| ---------- | ------ | ---------- | --- |
| 101        | Faizan | CSE        | 20  |
| 102        | Aman   | IT         | 21  |
| 103        | Rahul  | CSE        | 19  |
| 104        | Priya  | ECE        | 22  |
| 105        | Rohit  | IT         | 20  |
| 106        | Neha   | CSE        | 19  |

**Without a CTE:**

```
SELECT *
FROM (
    SELECT name, department, age
    FROM Student
    WHERE age >= 20
) AS eligible_students;
```

Here, we have a subquery inside the `FROM` clause.

**With a CTE:**

```
WITH eligible_students AS (
    SELECT name, department, age
    FROM Student
    WHERE age >= 20
)
SELECT *
FROM eligible_students;
```

Both queries produce the same result.

The difference is readability: the CTE gives the intermediate result a meaningful name.

**Why are CTEs useful?**

1. Readability: Break complicated queries into understandable parts.
    
2. Reusability within a statement: Reference the named result multiple times.
    
3. Organization: Separate complex query logic into logical steps.
    
4. Recursive queries: Work with hierarchical data such as employee-manager relationships.

**Multiple CTEs**

You can define more than one CTE in the same `WITH` clause.

```
WITH cse_students AS (
    SELECT *
    FROM Student
    WHERE department = 'CSE'
),
senior_students AS (
    SELECT *
    FROM cse_students
    WHERE age >= 20
)
SELECT *
FROM senior_students;
```

Notice that the second CTE uses the first CTE.

**Important:** A CTE is not automatically a permanently stored table. Its scope is limited to the SQL statement in which it is defined.

Also, don't assume a CTE always creates a physical temporary table in memory. PostgreSQL may optimize or inline a CTE depending on the query. It also supports `MATERIALIZED` and `NOT MATERIALIZED` options.


### **5.13.2 — Recursive CTEs**

A normal CTE is useful when you know which query results you need.

But what if data has a hierarchical structure?

For example:

- An employee manages multiple employees.
    
- A category has multiple subcategories.
    
- A folder contains other folders.
    
- An organization has multiple management levels.

This is where **Recursive CTEs** become useful.

**Definition:** A recursive CTE is a CTE that references itself to repeatedly retrieve related data until a termination condition is reached.

A recursive CTE has two main parts:

1. **Anchor query:** The starting point of recursion.
    
2. **Recursive query:** Retrieves the next level using results from the previous iteration.

**Example: Employee hierarchy**

Suppose we have this table:

`Employee`

|employee_id|name|manager_id|
|---|---|---|
|1|CEO|NULL|
|2|Manager A|1|
|3|Manager B|1|
|4|Developer A|2|
|5|Developer B|2|
|6|Developer C|3|

Here, `manager_id` is a self-referencing foreign key.

The CEO has no manager. Manager A and Manager B report to the CEO, while the developers report to their respective managers.

**Goal:** Retrieve the entire employee hierarchy starting from the CEO.

```
WITH RECURSIVE employee_hierarchy AS (

    -- 1. Anchor query
    SELECT
        employee_id,
        name,
        manager_id,
        1 AS level
    FROM Employee
    WHERE manager_id IS NULL

    UNION ALL

    -- 2. Recursive query
    SELECT
        e.employee_id,
        e.name,
        e.manager_id,
        eh.level + 1
    FROM Employee e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)

SELECT *
FROM employee_hierarchy
ORDER BY level, employee_id;
```

**How does this work?**

|Iteration|Retrieved employees|Level|
|---|---|---|
|Anchor|CEO|1|
|First recursion|Manager A, Manager B|2|
|Second recursion|Developer A, Developer B, Developer C|3|
|Third recursion|No matching employees|—|

The recursion stops when the recursive query produces no additional rows.

The result:

|name|level|
|---|---|
|CEO|1|
|Manager A|2|
|Manager B|2|
|Developer A|3|
|Developer B|3|
|Developer C|3|

**Important concepts:**

- `WITH RECURSIVE` declares a recursive CTE.
    
- The anchor query establishes the starting records.
    
- `UNION ALL` combines the anchor and recursive results while preserving duplicates.
    
- The recursive query references the CTE itself.
    
- The recursion stops when no further rows are produced.

**Practical warning:** Hierarchical data can contain cycles due to bad data—for example, an employee indirectly becoming their own manager. Production recursive queries should account for cycle detection and recursion limits. PostgreSQL also supports a `CYCLE` clause.

### **5.13.3 — Window Functions**

This is one of the most important advanced SQL concepts.

**Definition:** A window function performs a calculation across a set of related rows while preserving the individual rows in the result.

Let's understand the difference between a window function and `GROUP BY`.

Suppose we have a `Student` table:

|student_id|name|department|marks|
|---|---|---|---|
|101|Faizan|CSE|85|
|102|Aman|CSE|90|
|103|Rahul|CSE|75|
|104|Priya|IT|95|
|105|Rohit|IT|80|

**First, using GROUP BY:**

```
SELECT
    department,
    AVG(marks) AS average_marks
FROM Student
GROUP BY department;
```

Result:

|department|average_marks|
|---|---|
|CSE|83.33|
|IT|87.50|

Notice that individual student records disappear. We get one row per department.

**Now, using a window function:**

```
SELECT
    name,
    department,
    marks,
    AVG(marks) OVER (
        PARTITION BY department
    ) AS department_average
FROM Student;
```

Result:

|name|department|marks|department_average|
|---|---|---|---|
|Faizan|CSE|85|83.33|
|Aman|CSE|90|83.33|
|Rahul|CSE|75|83.33|
|Priya|IT|95|87.50|
|Rohit|IT|80|87.50|

Every student's record remains visible, but each row also displays its department's average.

**That's the key difference:**

- `GROUP BY` combines rows into groups and produces summary rows.
    
- Window functions calculate across related rows without collapsing individual rows.
    

#### **Understanding OVER()**

The `OVER()` clause tells SQL that a function should operate as a window function.

```
AVG(marks) OVER (
    PARTITION BY department
)
```

Let's understand its components.

**1. OVER()**

Defines the window of rows over which the function operates.

**2. PARTITION BY**

Divides the result into separate groups, called partitions.

```
PARTITION BY department
```

This creates separate windows for CSE and IT.

Unlike `GROUP BY`, the rows are not collapsed.

**3. ORDER BY**

Defines the order of rows within each window.

```
AVG(marks) OVER (
    PARTITION BY department
    ORDER BY marks DESC
)
```

This is especially useful for ranking and running calculations.

#### **Important Window Functions**

**A. ROW****_****NUMBER()**

Assigns a unique sequential number to each row within a window.

```
SELECT
    name,
    department,
    marks,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY marks DESC
    ) AS row_num
FROM Student;
```

Result:

|name|department|marks|row_num|
|---|---|---|---|
|Aman|CSE|90|1|
|Faizan|CSE|85|2|
|Rahul|CSE|75|3|
|Priya|IT|95|1|
|Rohit|IT|80|2|

Each department starts numbering from 1.

**B. RANK()**

Assigns ranks based on ordering. Tied values receive the same rank, and the next rank is skipped.

Suppose marks are:

|Name|Marks|
|---|---|
|Aman|95|
|Faizan|90|
|Rahul|90|
|Priya|80|

Using:

```
RANK() OVER (ORDER BY marks DESC)
```

Result:

|Name|Marks|Rank|
|---|---|---|
|Aman|95|1|
|Faizan|90|2|
|Rahul|90|2|
|Priya|80|4|

Notice that rank 3 is skipped.

**C. DENSE****_****RANK()**

Works like `RANK()`, but doesn't skip ranks after ties.

|Name|Marks|Dense Rank|
|---|---|---|
|Aman|95|1|
|Faizan|90|2|
|Rahul|90|2|
|Priya|80|3|

**Comparison:**

|Function|Behaviour with ties|
|---|---|
|ROW_NUMBER()|Always assigns unique sequential numbers|
|RANK()|Same rank for ties; skips subsequent ranks|
|DENSE_RANK()|Same rank for ties; does not skip ranks|

If you need deterministic ordering with `ROW_NUMBER()`, include a unique tie-breaker such as `student_id` in the `ORDER BY`.

**D. LAG()**

Retrieves a value from a previous row within the window.

```
SELECT
    name,
    marks,
    LAG(marks) OVER (
        ORDER BY marks DESC
    ) AS previous_marks
FROM Student;
```

It allows you to compare the current row with the previous row.

**E. LEAD()**

Retrieves a value from a following row within the window.

```
SELECT
    name,
    marks,
    LEAD(marks) OVER (
        ORDER BY marks DESC
    ) AS next_marks
FROM Student;
```

**F. Aggregate Window Functions**

You can use aggregate functions with `OVER()`:

```
SELECT
    name,
    marks,
    SUM(marks) OVER () AS total_marks,
    AVG(marks) OVER () AS average_marks,
    MAX(marks) OVER () AS highest_marks
FROM Student;
```

You can also calculate running totals:

```
SELECT
    name,
    marks,
    SUM(marks) OVER (
        ORDER BY student_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_total
FROM Student;
```

Here:

- `UNBOUNDED PRECEDING` means starting from the first row in the window.
    
- `CURRENT ROW` means ending at the current row.
    
- `ROWS BETWEEN` defines the window frame.
    

**Where are window functions used in real applications?**

- Ranking students by marks.
    
- Finding the top 3 products in each category.
    
- Comparing current-month sales with previous-month sales.
    
- Calculating running revenue.
    
- Building leaderboards.
    
- Finding salary differences between employees.
    

Window functions are particularly useful for analytics and reporting.

### **5.13.4 — Views**

**Definition:** A View is a virtual table based on the result of a SQL query.

It allows you to save a query under a name and use it like a table.

Suppose we frequently need to retrieve CSE students.

Instead of repeatedly writing:

```
SELECT student_id, name, marks
FROM Student
WHERE department = 'CSE';
```

We can create a view:

```
CREATE VIEW cse_students AS
SELECT student_id, name, marks
FROM Student
WHERE department = 'CSE';
```

Now we can retrieve the data using:

```
SELECT *
FROM cse_students;
```

**How does a View work?**

A normal view stores the query definition, not a separate copy of the result.

When you query the view, the database uses its underlying query to retrieve the relevant data.

[When Should You Use Database Views? | Aristek Systems](https://images.openai.com/static-rsc-4/vUc4OTPi8kcJ02nbNEx97kH9uWjWylCXlXdWMbs8xnmzQH5CCAuD4iHhHW9Lkfg1FEQ3C8w6Gbu_3fou0-rt8w3Y65CfArBBJO9gBBju5KLaBw2H9wrennodgVv3ISPNW8KaNKNnkVOv4sVruHus7BnK-dbXjCE0Wlh2hK8Gwbg?purpose=inline)

[aristeksystems.com](https://aristeksystems.com/blog/database-views-what-you-need-to-know/?utm_source=chatgpt.com)

**Advantages of Views**

1. Simplicity: Hide complicated SQL queries behind a simple name.
    
2. Security: Expose selected columns or rows instead of the entire table.
    
3. Abstraction: Applications can use a stable interface while underlying query details change.
    
4. Reusability: Avoid repeating commonly used query logic.
    

**Modifying or deleting a View**

```
CREATE OR REPLACE VIEW cse_students AS
SELECT student_id, name, marks, age
FROM Student
WHERE department = 'CSE';
```

To delete it:

```
DROP VIEW cse_students;
```

#### **Materialized Views**

A Materialized View is different from a normal view.

**Definition:** A Materialized View stores the result of a query physically, rather than simply storing its query definition.

Example:

```
CREATE MATERIALIZED VIEW department_statistics AS
SELECT
    department,
    COUNT(*) AS total_students,
    AVG(marks) AS average_marks
FROM Student
GROUP BY department;
```

Retrieve it:

```
SELECT *
FROM department_statistics;
```

If the underlying `Student` table changes, the materialized view does not automatically update.

You need to refresh it:

```
REFRESH MATERIALIZED VIEW department_statistics;
```

**View vs Materialized View**

|Feature|View|Materialized View|
|---|---|---|
|Stores query definition|Yes|Yes|
|Stores query result|Normally no|Yes|
|Automatically reflects base-table changes|Yes, when queried|No|
|Refresh required|No|Yes|
|Storage required for result|Normally no|Yes|
|Useful for|Abstraction, security, reusable queries|Expensive reports and precomputed results|

**Backend connection:** Views can simplify access to complex data, while materialized views can help with expensive dashboards and reports.

### **5.13.5 — Indexes**

Indexes are among the most important database performance concepts.

**Definition:** An Index is a database data structure that helps the DBMS locate records more efficiently without scanning every row of a table.

Think about searching for a word in a book.

Without an index, you might have to examine every page.

With an index, you can locate the relevant page much faster.

A database index serves a similar purpose.

[Indexes and the B+ Tree](https://images.openai.com/static-rsc-4/W_2ajfNOvLYmmtaWnTaEYFmMWiHjpC6x6FlrspAaqKum-Ur2dQbbC3gJN7QTGxwtjsubnqK5Ryrsnbt3wnq_j0u81wKTmi8oDQSvXhqwdgbdhF8HC48WVBwcW_oKJGV4qVLC8VE27IstCNpHtnhlbQFkO_WZSpYSNyxvjvevdJU?purpose=inline)

[awb.fyi](https://www.awb.fyi/courses/cs334/s21/notes/07-indexes.html?utm_source=chatgpt.com)

#### **Without an Index**

Suppose we have a `Student` table containing one million records.

```
SELECT *
FROM Student
WHERE student_id = 500001;
```

Without a suitable index, PostgreSQL may perform a sequential scan, examining table rows to find the matching record.

This is commonly called a **Full Table Scan** in general database terminology, although PostgreSQL calls the operation a Sequential Scan.

#### **With an Index**

Create an index:

```
CREATE INDEX idx_student_id
ON Student(student_id);
```

Now PostgreSQL can potentially use the index to locate the required record without examining every table row.

**Important:** Creating an index does not guarantee that PostgreSQL will use it. The query planner chooses an execution plan based on estimated costs and available statistics.

#### **Types of Indexes**

Some important index types:

|Index Type|Purpose|
|---|---|
|B-tree|General-purpose index for equality, range queries and sorting|
|Hash|Equality comparisons|
|GIN|Useful for arrays, JSONB and full-text search|
|GiST|Flexible indexing for geometric, range and other complex data|
|BRIN|Efficient for very large tables where values correlate with physical row order|

PostgreSQL uses **B-tree indexes by default** when you create an ordinary index without specifying a type.

#### **Unique Index**

A unique index prevents duplicate values in the indexed column or combination of columns.

```
CREATE UNIQUE INDEX idx_student_email
ON Student(email);
```

This ensures that non-NULL email values cannot be duplicated. PostgreSQL's default unique-index behaviour permits multiple NULLs.

#### **Composite Index**

An index can involve multiple columns.

```
CREATE INDEX idx_student_department_age
ON Student(department, age);
```

This can help queries such as:

```
SELECT *
FROM Student
WHERE department = 'CSE'
AND age > 18;
```

Column order matters in a composite B-tree index. This index is generally most useful for queries that constrain the leading column (`department`), optionally followed by `age`.

#### **Advantages of Indexes**

- Faster data retrieval for suitable queries.
    
- Can improve joins.
    
- Can help with sorting and filtering.
    
- Unique indexes enforce uniqueness.
    

#### **Disadvantages of Indexes**

- Consume additional storage.
    
- Add overhead to INSERT, UPDATE and DELETE operations.
    
- Require maintenance as data changes.
    
- Too many unnecessary indexes can hurt overall performance.
    

**A crucial lesson:** Don't create indexes on every column blindly. Create them based on actual query patterns and inspect execution plans using PostgreSQL's `EXPLAIN` and `EXPLAIN ANALYZE`.

### **5.13.6 — Stored Functions and Procedures**

Both functions and procedures allow you to store reusable database-side logic.

They are particularly useful when you need to execute certain operations repeatedly.

#### **A. Stored Functions**

**Definition:** A Stored Function is a named database routine that performs an operation and returns a value or a result set.

PostgreSQL supports functions written in SQL and procedural languages such as PL/pgSQL.

Example:

```
CREATE FUNCTION get_student_count()
RETURNS INTEGER
LANGUAGE SQL
AS $$
    SELECT COUNT(*)::INTEGER
    FROM Student;
$$;
```

Call the function:

```
SELECT get_student_count();
```

The function returns the number of students.

A function can also accept parameters:

```
CREATE FUNCTION get_students_by_department(
    dept_name TEXT
)
RETURNS TABLE (
    student_id INTEGER,
    student_name TEXT
)
LANGUAGE SQL
AS $$
    SELECT student_id, name
    FROM Student
    WHERE department = dept_name;
$$;
```

Call it:

```
SELECT *
FROM get_students_by_department('CSE');
```

#### **B. Stored Procedures**

**Definition:** A Stored Procedure is a named database routine designed to perform an operation or sequence of operations.

In PostgreSQL, procedures are created using `CREATE PROCEDURE` and invoked using `CALL`.

Example:

```
CREATE PROCEDURE delete_student(
    student_id_input INTEGER
)
LANGUAGE SQL
AS $$
    DELETE FROM Student
    WHERE student_id = student_id_input;
$$;
```

Call it:

```
CALL delete_student(101);
```

#### **Function vs Procedure**

|Feature|Function|Procedure|
|---|---|---|
|Creation|CREATE FUNCTION|CREATE PROCEDURE|
|Invocation|SELECT or expression|CALL|
|Return value|Must have a return type|No function-style return value|
|Typical purpose|Calculate and return data|Perform an operation|
|Transaction control|Restricted|Can perform transaction control in permitted contexts|

**PostgreSQL-specific note:** Procedures can perform transaction control in certain calling contexts. This is not allowed in every context—for example, procedures called inside an explicit transaction block cannot freely commit or roll back.

Don't confuse a database function with a backend API function. A backend function executes in your application; a stored function executes inside the database.

### **5.13.7 — Triggers**

**Definition:** A Trigger is a database mechanism that automatically executes a specified function when a particular event occurs on a table or view.

In simple terms:

**Something happens in the database → a trigger automatically executes associated logic.**

Common trigger events:

- INSERT — new record inserted.
    
- UPDATE — existing record modified.
    
- DELETE — record deleted.
    

Triggers can execute before or after these events, among other supported options.

#### **Example: Maintaining an Audit Log**

Suppose an organization wants to maintain a record of when a student record is updated.

We can create an audit table:

```
CREATE TABLE Student_Audit (
    audit_id SERIAL PRIMARY KEY,
    student_id INTEGER,
    old_name TEXT,
    new_name TEXT,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Now create a trigger function:

```
CREATE FUNCTION log_student_update()
RETURNS TRIGGER
LANGUAGE PLPGSQL
AS $$
BEGIN
    INSERT INTO Student_Audit (
        student_id,
        old_name,
        new_name
    )
    VALUES (
        OLD.student_id,
        OLD.name,
        NEW.name
    );

    RETURN NEW;
END;
$$;
```

Create the trigger:

```
CREATE TRIGGER student_update_trigger
AFTER UPDATE ON Student
FOR EACH ROW
EXECUTE FUNCTION log_student_update();
```

Now suppose we execute:

```
UPDATE Student
SET name = 'Faizan Khan'
WHERE student_id = 101;
```

The trigger automatically executes after the update.

It records:

|student_id|old_name|new_name|
|---|---|---|
|101|Faizan|Faizan Khan|

**Important trigger concepts**

|Concept|Meaning|
|---|---|
|BEFORE Trigger|Executes before the triggering operation|
|AFTER Trigger|Executes after the triggering operation|
|INSTEAD OF Trigger|Executes instead of the triggering operation, commonly on views|
|Row-level Trigger|Executes once for each affected row|
|Statement-level Trigger|Executes once for the entire SQL statement|

In PostgreSQL trigger functions:

- `OLD` represents the previous row values.
    
- `NEW` represents the new row values.
    

For INSERT, `NEW` is available; for DELETE, `OLD` is available; for UPDATE, both are available.

**Should you use triggers everywhere?**

No.

Triggers can be useful for auditing, enforcing certain database-side rules and maintaining derived data. But excessive use can make application behaviour difficult to understand because operations happen automatically behind the scenes.

## **5.13.8 — Quick Comparison and Practical Use Cases**

Let's connect everything we've learned to real backend development.

|Concept|Common practical use|
|---|---|
|CTE|Organizing complex SQL queries|
|Recursive CTE|Employee hierarchy, folder structure|
|Window Functions|Rankings, leaderboards, analytics|
|Views|Simplifying queries and controlling data exposure|
|Materialized Views|Precomputed reports and dashboards|
|Indexes|Improving query performance|
|Stored Functions|Reusable database calculations|
|Stored Procedures|Database-side operations|
|Triggers|Audit logs and automatic database actions|

### **What you should remember**

1. CTEs make complicated queries easier to organize.
    
2. Recursive CTEs retrieve hierarchical data.
    
3. Window functions perform calculations without collapsing individual rows.
    
4. Views store query definitions; materialized views store query results.
    
5. Indexes improve suitable queries but introduce storage and write overhead.
    
6. Functions return values; procedures are invoked using `CALL`.
    
7. Triggers execute automatically when specified database events occur.
    

## **5.13.9 — What matters most for your backend career?**

Don't treat every advanced SQL feature as equally important.

I'd prioritize them like this:

|Priority|Concepts|
|---|---|
|High|Indexes, CTEs, Window Functions|
|High|Views, query optimization and execution plans|
|Medium|Recursive CTEs, stored functions|
|Medium|Transactions and trigger behaviour|
|Lower initially|Advanced trigger patterns and complex procedural SQL|

For a backend engineer working with Node.js and PostgreSQL, knowing how to write efficient queries, understand indexes, avoid unnecessary database calls and analyze query plans is more valuable initially than memorizing every stored procedure feature.

**One important distinction:** Advanced SQL knowledge doesn't replace database design, normalization, transactions or concurrency control. Those are equally important parts of becoming a strong backend engineer.