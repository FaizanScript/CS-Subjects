
We've already learned how to retrieve data using SELECT, filter records using WHERE, group records using GROUP BY, and combine tables using JOINs.

Now let's learn another powerful SQL concept: **Subqueries**.

Imagine you're working with a college database.

You want to find students whose age is greater than the average age of all students.

You could:

1. Calculate the average age first.
    
2. Use that average age to find students older than it.

But SQL allows you to perform both operations inside a single query.

That's where subqueries come in.



## **1. What is a Subquery?**

**Definition:** A subquery is a SQL query written inside another SQL query. It is also called an inner query or nested query.

The query containing the subquery is called the **outer query**.

Example:

```
SELECT name, age
FROM Student
WHERE age > (
    SELECT AVG(age)
    FROM Student
);
```

Let's understand the structure:

**Outer query**

```
SELECT name, age
FROM Student
WHERE age > (...);
```

**Inner query**
**Subquery**

```
SELECT AVG(age)
FROM Student;
```

Calculates the average age.

**Outer query uses the result**

Returns students whose age is greater than the calculated average.

A subquery is enclosed inside parentheses.

**Important:** Although we often explain subqueries as executing first and the outer query using their result, the database optimizer can transform and execute the query differently. The logical explanation helps us understand the result, not necessarily the physical execution plan.


## **2. Understanding subqueries with an example**

Let's use our familiar Student table.

**Student**

|student_id|name|age|department|
|---|---|---|---|
|101|Faizan|20|CSE|
|102|Aman|21|IT|
|103|Rahul|19|CSE|
|104|Priya|22|ECE|
|105|Rohit|20|IT|
|106|Neha|19|CSE|

Suppose we want to find students older than the average age.

```
SELECT name, age
FROM Student
WHERE age > (
    SELECT AVG(age)
    FROM Student
);
```

**Step 1 — Understand the subquery**

```
SELECT AVG(age)
FROM Student;
```

Calculation:

	20 + 21 + 19 + 22 + 20 + 19 / 6 = 20.1227

**Step 2 — Understand the outer query**

Conceptually, the condition becomes:

```
WHERE age > 20.1667
```

**Final output:**

|name|age|
|---|---|
|Aman|21|
|Priya|22|

This is the basic working principle of a subquery.


## **3. Types of Subqueries based on their results**

One important way to classify subqueries is by the number of values or rows they return.

There are three important categories:

1. Single-row subquery
    
2. Multiple-row subquery
    
3. Multiple-column subquery

### **3.1 Single-row Subquery**

A single-row subquery returns one row.

It can return one column or multiple columns, but it must produce at most one row when used in a scalar comparison context.

Example:

Find students older than the average age.

```
SELECT name, age
FROM Student
WHERE age > (
    SELECT AVG(age)
    FROM Student
);
```

The subquery returns one row containing one value.

Other common examples include:

- `MAX()`
    
- `MIN()`
    
- `AVG()`
    
- `COUNT()`
    
- A query that selects a uniquely identified record.

**Important distinction:** A scalar subquery must return exactly one column and at most one row. If it returns more than one row, PostgreSQL raises an error. If it returns zero rows, its scalar result is NULL.

### **3.2 Multiple-row Subquery**

A multiple-row subquery returns multiple rows.

For example, suppose we want to find students who belong to departments where at least one student is older than 20.

We can first retrieve the relevant department names:

```
SELECT department
FROM Student
WHERE age > 20;
```

Result:

|department|
|---|
|IT|
|ECE|

Now we can use this result in the outer query.

```
SELECT name, department
FROM Student
WHERE department IN (
    SELECT department
    FROM Student
    WHERE age > 20
);
```

Output:

|name|department|
|---|---|
|Aman|IT|
|Priya|ECE|
|Rohit|IT|

Why do we use `IN` here?

Because the subquery can return multiple values, and `IN` checks whether the outer value matches any value in that returned set.

Other operators commonly used with multiple-row subqueries include:

- IN
    
- NOT IN
    
- ANY / SOME
    
- ALL
    
- EXISTS

We'll understand them individually.

### **3.3 Multiple-column Subquery**

A multiple-column subquery returns more than one column.

For example:

```
SELECT student_id, name
FROM Student
WHERE (department, age) IN (
    SELECT department, MAX(age)
    FROM Student
    GROUP BY department
);
```

The inner query returns department and maximum age for each department.

The outer query checks whether the student's `(department, age)` pair matches one of those returned pairs.

Output:

|student_id|name|
|---|---|
|101|Faizan|
|102|Aman|
|104|Priya|

**PostgreSQL supports row-value comparisons like this.** Other DBMSs may have different syntax or support.


## **4. Types of Subqueries based on their relationship with the outer query**

This is another important classification.

### **4.1 Non-Correlated Subquery**

**Definition:** A non-correlated subquery is a subquery that does not depend on the outer query. It can be evaluated independently.

Example:

```
SELECT name, age
FROM Student
WHERE age > (
    SELECT AVG(age)
    FROM Student
);
```

The inner query doesn't reference any column from the outer query.

It calculates the average age independently.

### **4.2 Correlated Subquery**

**Definition:** A correlated subquery is a subquery that references one or more columns from the outer query and therefore depends on the current outer row.

Let's understand this carefully.

**Requirement:** Find students whose age is greater than the average age of their own department.

We cannot simply calculate one average for the entire college. We need a separate average for each department.

Query:

```
SELECT name, age, department
FROM Student AS S
WHERE age > (
    SELECT AVG(age)
    FROM Student
    WHERE department = S.department
);
```

Let's break it down.

**Outer query:**

```
SELECT name, age, department
FROM Student AS S
```

Here, `S` is an alias for the outer Student table.

**Inner query:**

```
SELECT AVG(age)
FROM Student
WHERE department = S.department
```

Notice this condition:

```
department = S.department
```

`S.department` comes from the outer query.

That means the inner query depends on the current student being examined.

Conceptually, SQL evaluates the comparison for each outer student:

|Student|Department|Department average|Condition|
|---|---|---|---|
|Faizan|CSE|19.33|True|
|Aman|IT|20.50|True|
|Rahul|CSE|19.33|False|
|Priya|ECE|22.00|False|
|Rohit|IT|20.50|False|
|Neha|CSE|19.33|False|

Final output:

|name|age|department|
|---|---|---|
|Faizan|20|CSE|
|Aman|21|IT|

**Non-correlated vs Correlated**

|Non-correlated|Correlated|
|---|---|
|Independent of outer query|Depends on outer query|
|Doesn't reference outer columns|References outer columns|
|Can be evaluated independently|Conceptually evaluated for outer rows|
|Often easier to optimize|May require more complex execution|

Actual execution is optimizer-dependent. Correlated subqueries are not necessarily slow; databases can optimize them.


## **5. Important operators used with Subqueries**

Now let's understand the operators that make subqueries particularly useful.

### **5.1 IN Operator**

`IN` checks whether a value matches any value returned by a subquery.

Example:

Find students belonging to departments where students older than 20 exist.

```
SELECT name, department
FROM Student
WHERE department IN (
    SELECT department
    FROM Student
    WHERE age > 20
);
```

The subquery returns IT and ECE.

The outer query retrieves students belonging to either department.

**Remember:**

```
WHERE department IN ('CSE', 'IT', 'ECE')
```

This is equivalent to checking whether the value matches any item in the provided list.

### **5.2 NOT IN Operator**

`NOT IN` checks whether a value does not match any value returned by the subquery.

Example:

```
SELECT name, department
FROM Student
WHERE department NOT IN (
    SELECT department
    FROM Student
    WHERE age > 20
);
```

The subquery returns IT and ECE.

The outer query returns students whose department isn't IT or ECE.

Output:

|name|department|
|---|---|
|Rahul|CSE|
|Neha|CSE|

Important NULL warning

`NOT IN` can produce surprising results when the subquery returns NULL.

For example:

```
WHERE department NOT IN ('IT', NULL)
```

SQL cannot establish that a department differs from NULL. The comparison can become UNKNOWN, so rows may be filtered out.

In real applications, when checking for the absence of matching records, `NOT EXISTS` is often safer.

### **5.3 ANY Operator**

`ANY` compares a value against the values returned by a subquery.

The condition is TRUE if the comparison is TRUE for **at least one** returned value.

Example:

Find students whose age is greater than the age of ANY student in IT.

```
SELECT name, age
FROM Student
WHERE age > ANY (
    SELECT age
    FROM Student
    WHERE department = 'IT'
);
```

IT ages:

	20, 21

The condition becomes:

```
age > 20 OR age > 21
```

So students aged 21 or 22 satisfy the condition.

Output:

|name|age|
|---|---|
|Aman|21|
|Priya|22|

**ANY = at least one comparison must be TRUE.**

`SOME` is a synonym for `ANY` in PostgreSQL.

### **5.4 ALL Operator**

`ALL` requires the comparison to be TRUE for every value returned by the subquery.

Example:

Find students whose age is greater than ALL students in IT.

```
SELECT name, age
FROM Student
WHERE age > ALL (
    SELECT age
    FROM Student
    WHERE department = 'IT'
);
```

IT ages:

	20, 21

The condition becomes:

```
age > 20 AND age > 21
```

Only students older than 21 qualify.

Output:

|name|age|
|---|---|
|Priya|22|

**ALL = every comparison must be TRUE.**

**ANY vs ALL**

|ANY|ALL|
|---|---|
|At least one comparison is TRUE|Every comparison is TRUE|
|Similar to OR logic|Similar to AND logic|

These explanations assume ordinary non-NULL values and a non-empty result set. SQL's three-valued logic and empty subqueries have additional behavior.

## **6. EXISTS Operator**

This is one of the most useful SQL operators.

**Definition:** EXISTS checks whether a subquery returns at least one row.

- If the subquery returns one or more rows, EXISTS is TRUE.
    
- If the subquery returns zero rows, EXISTS is FALSE.

Example:

Find customers who have placed at least one order.

Let's use these tables:

**Customers**

|customer_id|name|
|---|---|
|1|Faizan|
|2|Aman|
|3|Rahul|

**Orders**

|order_id|customer_id|amount|
|---|---|---|
|101|1|5000|
|102|2|3000|
|103|1|2000|

Query:

```
SELECT name
FROM Customers AS C
WHERE EXISTS (
    SELECT 1
    FROM Orders AS O
    WHERE O.customer_id = C.customer_id
);
```

Output:

|name|
|---|
|Faizan|
|Aman|

Why isn't Rahul included?

Because the subquery finds no order associated with Rahul.

**But why SELECT 1?**

Because EXISTS only checks whether at least one row exists. It doesn't care about the actual values returned by the subquery.

You could technically write `SELECT *` or `SELECT O.order_id` too. `SELECT 1` is simply a common convention.

### **NOT EXISTS**

Now suppose you want customers who have never placed an order.

```
SELECT name
FROM Customers AS C
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders AS O
    WHERE O.customer_id = C.customer_id
);
```

Output:

| name  |
| ----- |
| Rahul |

This is extremely useful in real backend applications.

Examples:

- Users who have never purchased anything.
    
- Students who haven't enrolled in any course.
    
- Products that have never been ordered.
    
- Customers who have no pending payments.


## **7. Subquery vs JOIN**

Both JOINs and subqueries can retrieve related information, but they serve different query structures.

Let's compare them.

**Requirement:** Find customers who have placed at least one order.

Using JOIN:

```
SELECT DISTINCT C.name
FROM Customers AS C
INNER JOIN Orders AS O
    ON C.customer_id = O.customer_id;
```

Using EXISTS:

```
SELECT C.name
FROM Customers AS C
WHERE EXISTS (
    SELECT 1
    FROM Orders AS O
    WHERE O.customer_id = C.customer_id
);
```

Both return the customers who have orders.

But notice the difference:

- JOIN combines rows from the two tables.
    
- EXISTS checks whether a matching row exists.

JOIN may produce duplicate customer rows when a customer has multiple orders, which is why we used DISTINCT.

EXISTS doesn't multiply customer rows based on the number of matching orders.

|JOIN|Subquery|
|---|---|
|Combines related rows|Uses a query inside another query|
|Useful when retrieving columns from multiple tables|Useful for comparisons, filtering and existence checks|
|Can produce repeated outer-side records in one-to-many relationships|EXISTS preserves the outer row without multiplying it|
|Often useful for detailed reports|Often useful for existence and conditional logic|

**Important:** Neither is universally faster. PostgreSQL's optimizer may transform both into similar execution plans. Choose based on clarity and the result you need.


## **8. Subquery inside SELECT and FROM**

Subqueries aren't restricted to WHERE. You can also use them in SELECT and FROM.

### **Subquery inside SELECT**

Example: Display each student's name and the total number of students.

```
SELECT
    name,
    (SELECT COUNT(*) FROM Student) AS total_students
FROM Student;
```

Output:

|name|total_students|
|---|---|
|Faizan|6|
|Aman|6|
|Rahul|6|
|Priya|6|
|Rohit|6|
|Neha|6|

The subquery returns one value, which is displayed alongside every student.

### **Subquery inside FROM**

A subquery used in the FROM clause acts as a derived table.

Example: Calculate the average age of each department, then retrieve departments whose average age is greater than 20.

```
SELECT department, average_age
FROM (
    SELECT
        department,
        AVG(age) AS average_age
    FROM Student
    GROUP BY department
) AS DepartmentStats
WHERE average_age > 20;
```

Output:

|department|average_age|
|---|---|
|IT|20.50|
|ECE|22.00|

Notice the alias:

```
AS DepartmentStats
```

In PostgreSQL, a derived table in FROM must have an alias.


## **9. Important rules and mistakes**

|Rule|Explanation|
|---|---|
|Parentheses|Subqueries are enclosed in parentheses|
|Scalar subquery|Must return one column and at most one row|
|Multiple-row subquery|Use suitable operators such as IN, ANY, ALL or EXISTS|
|Correlated subquery|References an outer query column|
|FROM subquery|Acts as a derived table and needs an alias in PostgreSQL|
|NOT IN and NULL|Can produce unexpected UNKNOWN results|
|EXISTS|Checks row existence, not the selected value|
|Performance|Depends on query structure, indexes, data size and optimizer|


## **10. Practical backend applications**

Subqueries are useful in many real-world scenarios.

|Requirement|Useful SQL concept|
|---|---|
|Students above college average|Scalar subquery|
|Products belonging to selected categories|IN|
|Customers without orders|NOT EXISTS|
|Employees earning more than their department average|Correlated subquery|
|Customers with at least one completed payment|EXISTS|
|Departments with average salary above a threshold|Derived table / GROUP BY|

You'll encounter these patterns in analytics, reporting, admin dashboards, and application business logic.


## **Quick revision**

**Subquery classifications**

- Single-row subquery — returns at most one row.
    
- Multiple-row subquery — returns multiple rows.
    
- Multiple-column subquery — returns multiple columns.
    
- Non-correlated — independent of outer query.
    
- Correlated — references outer query columns.

**Important operators**

- `IN` — matches any value in a set.
    
- `NOT IN` — matches none of the values, with NULL caveats.
    
- `ANY` — at least one comparison is TRUE.
    
- `ALL` — every comparison is TRUE.
    
- `EXISTS` — at least one row exists.
    
- `NOT EXISTS` — no matching row exists.