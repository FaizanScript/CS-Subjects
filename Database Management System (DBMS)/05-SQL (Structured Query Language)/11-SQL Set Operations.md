
So far, we've learned how to retrieve data from individual tables, combine tables using JOINs, and write nested queries using subqueries.

Now let's understand **Set Operations**.

Imagine you're building a college management system.

You have two tables:

- `CurrentStudents` — students currently enrolled.
    
- `FormerStudents` — students who previously studied at the college.

Suppose you want to:

- Get a combined list of students from both tables.
    
- Find students who appear in both tables.
    
- Find students who are current students but not former students.

Instead of using JOINs, SQL provides special operators called **Set Operations**.


## **1. What are Set Operations?**

**Definition:** Set Operations are SQL operators used to combine or compare the results of two or more SELECT queries.

The four important SQL set operations are:

1. UNION
    
2. UNION ALL
    
3. INTERSECT
    
4. EXCEPT

Before learning them, we need to understand some important rules.


## **2. Rules of Set Operations**

For two SELECT queries to be combined using set operations, they must generally satisfy these conditions:

**Rule 1: Same number of columns**

Both queries must return the same number of columns.

Incorrect:

```
SELECT name, age
FROM Student

UNION

SELECT name
FROM FormerStudent;
```

The first query returns two columns, while the second returns one. SQL will raise an error.

**Rule 2: Corresponding columns must have compatible data types**

For example:

```
SELECT name, age
FROM Student

UNION

SELECT name, age
FROM FormerStudent;
```

Both queries return text and numeric values in corresponding positions.

**Rule 3: Column names in the final result**

The result generally uses column names from the first SELECT query.

**Rule 4: ORDER BY placement**

When sorting the combined result, ORDER BY is generally placed at the end of the entire set operation.

```
SELECT name FROM CurrentStudents
UNION
SELECT name FROM FormerStudents
ORDER BY name;
```


## **3. UNION**

**Definition:** UNION combines the results of two or more SELECT queries and removes duplicate rows from the final result.

Let's understand with an example.

**CurrentStudents**

|student_id|name|
|---|---|
|101|Faizan|
|102|Aman|
|103|Rahul|

**FormerStudents**

|student_id|name|
|---|---|
|103|Rahul|
|104|Priya|
|105|Rohit|

Notice that Rahul appears in both tables.

Query:

```
SELECT student_id, name
FROM CurrentStudents

UNION

SELECT student_id, name
FROM FormerStudents;
```

**Output:**

|student_id|name|
|---|---|
|101|Faizan|
|102|Aman|
|103|Rahul|
|104|Priya|
|105|Rohit|

Rahul appears only once.

Why?

Because UNION removes duplicate result rows.

**UNION visual explanation**

**CurrentStudents**                             **FormerStudents**
#    **3**                                        **3**
   Records                                                  Records

                UNION
#                         **5**
            Unique result rows

**Important:** UNION removes duplicates based on the entire selected row, not just one particular column.

For example:

|student_id|name|
|---|---|
|103|Rahul|
|103|Rahul|

These are duplicates.

But:

|student_id|name|
|---|---|
|103|Rahul|
|106|Rahul|

These are not duplicates because the complete rows differ.


## **4. UNION ALL**

Now suppose you want to combine both query results but preserve duplicate rows.

That's where UNION ALL comes in.

**Definition:** UNION ALL combines the results of two or more SELECT queries without removing duplicate rows.

Example:

```
SELECT student_id, name
FROM CurrentStudents

UNION ALL

SELECT student_id, name
FROM FormerStudents;
```

**Output:**

|student_id|name|
|---|---|
|101|Faizan|
|102|Aman|
|103|Rahul|
|103|Rahul|
|104|Priya|
|105|Rohit|

Rahul appears twice because UNION ALL preserves duplicates.

**UNION vs UNION ALL**

|UNION|UNION ALL|
|---|---|
|Removes duplicate rows|Keeps duplicate rows|
|Performs duplicate elimination|Does not perform duplicate elimination|
|Often requires more processing|Often faster when duplicates need to be preserved|
|Returns distinct result rows|Returns all result rows|

Practical tip:

Use UNION ALL when you don't need duplicate removal. Don't pay for unnecessary duplicate elimination.


## **5. INTERSECT**

Now let's consider another requirement.

You want to find students who appear in both CurrentStudents and FormerStudents.

We need INTERSECT.

**Definition:** INTERSECT returns only the distinct rows that are common to the results of both SELECT queries.

Example:

```
SELECT student_id, name
FROM CurrentStudents

INTERSECT

SELECT student_id, name
FROM FormerStudents;
```

**Output:**

|student_id|name|
|---|---|
|103|Rahul|

Why?

Because Rahul is the only complete row that appears in both query results.

**INTERSECT visual explanation**

**CurrentStudents**                              **FormerStudents**

                INTERSECT
#                        **Rahul**
                Common row

**Important:** INTERSECT removes duplicate rows by default.

PostgreSQL also supports `INTERSECT ALL`, which preserves duplicate occurrences up to the minimum number of times they appear in each result.


## **6. EXCEPT**

Now let's reverse the requirement.

You want to find students who are in CurrentStudents but are not in FormerStudents.

We use EXCEPT.

**Definition:** EXCEPT returns distinct rows from the first SELECT query that do not appear in the second SELECT query.

Example:

```
SELECT student_id, name
FROM CurrentStudents

EXCEPT

SELECT student_id, name
FROM FormerStudents;
```

**Output:**

|student_id|name|
|---|---|
|101|Faizan|
|102|Aman|

Why?

- Faizan exists only in CurrentStudents.
    
- Aman exists only in CurrentStudents.
    
- Rahul exists in both, so he is excluded.

**EXCEPT visual explanation**

**CurrentStudents**                               **FormerStudents**
                   EXCEPT
#                **Faizan, Aman**
       First result minus second result

**Important:** EXCEPT is directional.

```
A EXCEPT B
```

is not the same as:

```
B EXCEPT A
```

For our example, reversing the queries would return Priya and Rohit instead.

PostgreSQL also supports `EXCEPT ALL`, which preserves duplicate occurrences after subtracting matching occurrences from the second result.


## **7. Complete comparison of Set Operations**

Let's summarize everything.

| Operation | Result                                     |
| --------- | ------------------------------------------ |
| UNION     | All unique rows from both results          |
| UNION ALL | All rows, including duplicates             |
| INTERSECT | Common unique rows                         |
| EXCEPT    | Unique rows in first result but not second |


## **8. Set Operations vs JOINs**

This distinction is important because beginners often confuse them.

**JOIN:**

Combines columns from multiple tables based on a relationship or join condition.

Example:

```
SELECT Customers.name, Orders.order_id
FROM Customers
INNER JOIN Orders
ON Customers.customer_id = Orders.customer_id;
```

Result: Customer names alongside their order IDs.

**UNION:**

Combines rows from multiple SELECT results, stacking one result below another.

Example:

```
SELECT name FROM CurrentStudents
UNION
SELECT name FROM FormerStudents;
```

Result: A combined list of student names.

**JOIN vs UNION**

**JOIN — combines horizontally**

		Customer    +     Order
			Combined columns
		  Customer name + Order ID

**UNION — combines vertically**

			Current students
				   +
			  Former students

			   Combined rows
			One list of students


## **9. Practical applications in backend development**

Set operations are useful when you need to combine or compare datasets.

|Requirement|Operation|
|---|---|
|Combine current and former student lists|UNION|
|Combine records while preserving duplicates|UNION ALL|
|Find users present in two different lists|INTERSECT|
|Find customers who haven't purchased a particular product|EXCEPT or NOT EXISTS, depending on the query|
|Combine historical and current transaction records|UNION ALL|

One practical point: UNION ALL is particularly useful when combining historical records from multiple tables, provided their columns have compatible structures.


## **10. Important PostgreSQL notes**

A few details worth knowing:

- PostgreSQL supports UNION, UNION ALL, INTERSECT, INTERSECT ALL, EXCEPT and EXCEPT ALL.
    
- Set operations compare complete rows, not just individual columns.
    
- NULL values are treated as equal to other NULL values for duplicate elimination and set-operation matching.
    
- Results are not guaranteed to be sorted. Use ORDER BY explicitly.
    
- Use parentheses when you need to control how multiple set operations are evaluated.
    
- In PostgreSQL, INTERSECT has higher precedence than UNION and EXCEPT; use parentheses when the intended grouping needs to be explicit.

## **Quick revision**

**Four operations to remember**

- UNION → Combine and remove duplicates.
    
- UNION ALL → Combine and preserve duplicates.
    
- INTERSECT → Find common rows.
    
- EXCEPT → Find rows in the first result but not the second.

**Golden rule:** Set operations combine rows; JOINs combine columns.