
Until now, we've learned how to retrieve, filter, group, combine and manipulate data using SQL.

But real-world applications often need to do more than simply retrieve stored values.

For example:

- Convert a name to uppercase.
    
- Calculate the length of a string.
    
- Round a decimal value.
    
- Extract the year from a date.
    
- Replace NULL values with defaults.
    
- Convert text into a numeric value.

SQL provides built-in functions for these operations.

Let's understand them using PostgreSQL.



## **1. What are SQL Functions?**

**Definition:** SQL functions are predefined operations that accept input values, perform specific tasks, and return a result.

For example:

```
SELECT UPPER('faizan');
```

Output:

```
FAIZAN
```

Here:

- `UPPER()` is the function.
    
- `'faizan'` is the input.
    
- `FAIZAN` is the returned result.

General syntax:

```
FUNCTION_NAME(argument1, argument2, ...);
```

SQL functions can operate on:

- Individual values.
    
- Column values.
    
- Expressions.
    
- Multiple rows (aggregate functions).

### **Types of SQL functions**

For our learning purposes, we'll organize them into these categories:

1. **String Functions**
    
2. **Numeric Functions**
    
3. **Date and Time Functions**
    
4. **NULL-handling Functions**
    
5. **Type Conversion Functions**
    
6. **Conditional Functions**
    
7. **PostgreSQL-specific Functions**


# **2. String Functions**

String functions are used to manipulate and process text values.

These are particularly useful when handling usernames, names, emails, addresses, search queries and other text-based data.

Let's use this sample data:

| student_id | name         | email            |
| ---------- | ------------ | ---------------- |
| 101        | Faizan Khan  | FAIZAN@GMAIL.COM |
| 102        | Aman Kumar   | aman@gmail.com   |
| 103        | Rahul Sharma | rahul@gmail.com  |

### **2.1 UPPER()**

Converts all characters in a string to uppercase.

```
SELECT UPPER('faizan');
```

Output:

```
FAIZAN
```

Using a column:

```
SELECT UPPER(name)
FROM Student;
```

### **2.2 LOWER()**

Converts all characters in a string to lowercase.

```
SELECT LOWER('FAIZAN');
```

Output:

```
faizan
```

Practical example: Normalize email addresses for consistent display or comparison.

```
SELECT LOWER(email)
FROM Student;
```

Note: Lowercasing an email is a common application convention, but email address local-part case sensitivity is technically defined by email standards. Don't assume every email system treats it as case-insensitive.

### **2.3 LENGTH()**

Returns the number of characters in a string.

```
SELECT LENGTH('Faizan');
```

Output:

```
6
```

Using a column:

```
SELECT
    name,
    LENGTH(name) AS name_length
FROM Student;
```

**PostgreSQL note:** LENGTH() counts characters, not bytes. For byte length, PostgreSQL provides `OCTET_LENGTH()`.

### **2.4 CONCAT()**

Combines two or more strings into one string.

```
SELECT CONCAT('Faizan', ' ', 'Khan');
```

Output:

```
Faizan Khan
```

Using columns:

```
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM Student;
```

PostgreSQL also supports the concatenation operator:

```
SELECT first_name || ' ' || last_name AS full_name
FROM Student;
```

**Difference:** In PostgreSQL, `CONCAT()` ignores NULL arguments, whereas the `||` operator generally produces NULL if either operand is NULL.

### **2.5 TRIM()**

Removes leading and trailing spaces from a string by default.

```
SELECT TRIM('   Faizan   ');
```

Output:

```
Faizan
```

Other variations:

|Function|Purpose|
|---|---|
|TRIM()|Removes leading and trailing characters|
|LTRIM()|Removes characters from the left|
|RTRIM()|Removes characters from the right|

Example:

```
SELECT LTRIM('   Faizan');
SELECT RTRIM('Faizan   ');
```

These functions are useful for cleaning user input.

### **2.6 SUBSTRING()**

Extracts a portion of a string.

Syntax:

```
SUBSTRING(string FROM start FOR length)
```

Example:

```
SELECT SUBSTRING('Faizan Khan' FROM 1 FOR 6);
```

Output:

```
Faizan
```

PostgreSQL also accepts:

```
SELECT SUBSTRING('Faizan Khan', 1, 6);
```

### **2.7 REPLACE()**

Replaces occurrences of a specified substring with another string.

Syntax:

```
REPLACE(original_string, old_string, new_string)
```

Example:

```
SELECT REPLACE('Hello World', 'World', 'Faizan');
```

Output:

```
Hello Faizan
```

### **2.8 POSITION()**

Finds the position of a substring inside another string.

```
SELECT POSITION('Khan' IN 'Faizan Khan');
```

Output:

```
8
```

PostgreSQL also provides `STRPOS()`:

```
SELECT STRPOS('Faizan Khan', 'Khan');
```

Both return the starting position, using 1-based indexing.

### **2.9 LEFT() and RIGHT()**

Extract a specified number of characters from the beginning or end of a string.

```
SELECT LEFT('Faizan Khan', 6);
```

Output:

```
Faizan
```

```
SELECT RIGHT('Faizan Khan', 4);
```

Output:

```
Khan
```

### **String functions revision**

|Function|Purpose|
|---|---|
|UPPER()|Converts to uppercase|
|LOWER()|Converts to lowercase|
|LENGTH()|Counts characters|
|CONCAT()|Combines strings|
|TRIM()|Removes surrounding spaces|
|LTRIM()|Removes leading characters|
|RTRIM()|Removes trailing characters|
|SUBSTRING()|Extracts part of a string|
|REPLACE()|Replaces text|
|POSITION()|Finds substring position|
|LEFT()|Extracts from beginning|
|RIGHT()|Extracts from end|


# **3. Numeric Functions**

Numeric functions perform calculations and mathematical operations on numeric values.

These are useful for:

- Calculating prices.
    
- Processing payments.
    
- Calculating percentages.
    
- Handling financial reports.
    
- Rounding results.

### **3.1 ROUND()**

Rounds a numeric value to a specified number of decimal places.

Syntax:

```
ROUND(number, decimal_places)
```

Example:

```
SELECT ROUND(123.4567, 2);
```

Output:

```
123.46
```

Another example:

```
SELECT ROUND(123.4567, 0);
```

Output:

```
123
```

Practical example:

```
SELECT ROUND(AVG(age), 2)
FROM Student;
```

### **3.2 CEIL() / CEILING()**

Returns the smallest integer greater than or equal to a number.

```
SELECT CEIL(12.3);
```

Output:

```
13
```

```
SELECT CEIL(12.9);
```

Output:

```
13
```

### **3.3 FLOOR()**

Returns the largest integer less than or equal to a number.

```
SELECT FLOOR(12.9);
```

Output:

```
12
```

### **3.4 ABS()**

Returns the absolute value of a number.

```
SELECT ABS(-25);
```

Output:

```
25
```

It removes the negative sign.

### **3.5 MOD()**

Returns the remainder after division.

```
SELECT MOD(10, 3);
```

Output:

```
1
```

Because:

	 10 = 3 x 3 + 1 

PostgreSQL also supports the `%` operator:

```
SELECT 10 % 3;
```

### **3.6 POWER()**

Raises a number to a specified power.

```
SELECT POWER(2, 3);
```

Output:

```
8
```

Because:

	2^3 = 2 x 2 x 2 = 8

### **3.7 SQRT()**

Returns the square root of a number.

```
SELECT SQRT(64);
```

Output:

```
8
```

### **Numeric functions revision**

|Function|Purpose|
|---|---|
|ROUND()|Rounds a number|
|CEIL() / CEILING()|Rounds upward|
|FLOOR()|Rounds downward|
|ABS()|Absolute value|
|MOD()|Remainder|
|POWER()|Raises to a power|
|SQRT()|Square root|

PostgreSQL note: ROUND() behavior can depend on the input type. For exact financial calculations, prefer NUMERIC over floating-point types.


# **4. Date and Time Functions**

Date and time functions are extremely important in backend development.

Think about applications like:

- E-commerce order tracking.
    
- User registration timestamps.
    
- Subscription expiration.
    
- Attendance management.
    
- Appointment booking.
    
- Login history.

Let's understand the important PostgreSQL functions.

### **4.1 CURRENT_DATE**

Returns the current date.

```
SELECT CURRENT_DATE;
```

Example output:

```
2026-11-30
```

The result depends on the date when the query executes and the database session's date context.

### **4.2 CURRENT_TIME**

Returns the current time with time zone information.

```
SELECT CURRENT_TIME;
```

Example output:

```
01:04:00.123456+05:30
```

The exact output depends on the current time and session time zone.

### **4.3 NOW()**

Returns the current transaction's start timestamp, including time zone.

```
SELECT NOW();
```

Example output:

```
2026-11-30 01:04:00+05:30
```

**Important PostgreSQL distinction:**

- `NOW()` returns the start time of the current transaction.
    
- `CURRENT_TIMESTAMP` also returns the current transaction's start time.
    
- `CLOCK_TIMESTAMP()` returns the actual wall-clock time when called, even within a long-running transaction.

This distinction matters in transaction-heavy applications.

### **4.4 EXTRACT()**

Extracts a specific component from a date or timestamp.

Syntax:

```
EXTRACT(field FROM source)
```

Example:

```
SELECT EXTRACT(YEAR FROM DATE '2026-11-30');
```

Output:

```
2026
```

Other examples:

```
SELECT EXTRACT(MONTH FROM DATE '2026-11-30');
SELECT EXTRACT(DAY FROM DATE '2026-11-30');
SELECT EXTRACT(HOUR FROM TIMESTAMP '2026-11-30 14:30:00');
```

Common fields:

|Field|Meaning|
|---|---|
|YEAR|Year|
|MONTH|Month|
|DAY|Day of month|
|HOUR|Hour|
|MINUTE|Minute|
|SECOND|Second|
|DOW|Day of week (PostgreSQL convention: Sunday = 0)|

### **4.5 DATE_PART()**

Another PostgreSQL function for extracting date/time components.

```
SELECT DATE_PART('year', DATE '2026-11-30');
```

Output:

```
2026
```

For most ordinary use cases, EXTRACT and DATE_PART offer similar functionality.

### **4.6 AGE()**

Calculates the interval between two timestamps.

```
SELECT AGE(
    DATE '2026-11-30',
    DATE '2006-06-27'
);
```

Returns an interval representing the difference in years, months and days.

You can also use:

```
SELECT AGE(DATE '2006-06-27');
```

This calculates the difference between the current date and the specified date.

### **4.7 DATE_TRUNC()**

Truncates a date or timestamp to a specified precision.

Example:

```
SELECT DATE_TRUNC(
    'month',
    TIMESTAMP '2026-11-30 14:35:42'
);
```

Output:

```
2026-11-01 00:00:00
```

Other examples:

```
SELECT DATE_TRUNC('year', NOW());
SELECT DATE_TRUNC('day', NOW());
SELECT DATE_TRUNC('hour', NOW());
```

**Practical use case:** Grouping sales by month or analyzing daily activity.

### **4.8 Date arithmetic**

PostgreSQL allows you to perform arithmetic with dates and intervals.

Add days:

```
SELECT DATE '2026-11-30' + 7;
```

Output:

```
2026-12-07
```

Subtract days:

```
SELECT DATE '2026-11-30' - 7;
```

Output:

```
2026-11-23
```

Add an interval:

```
SELECT NOW() + INTERVAL '7 days';
```

Other examples:

```
SELECT NOW() + INTERVAL '2 months';
SELECT NOW() - INTERVAL '1 year';
SELECT NOW() + INTERVAL '3 hours';
```

### **Date and time revision**

|Function|Purpose|
|---|---|
|CURRENT_DATE|Current date|
|CURRENT_TIME|Current time|
|NOW()|Transaction start timestamp|
|CURRENT_TIMESTAMP|Transaction start timestamp|
|CLOCK_TIMESTAMP()|Actual current wall-clock timestamp|
|EXTRACT()|Extracts date/time component|
|DATE_PART()|Extracts date/time component|
|AGE()|Calculates interval between dates|
|DATE_TRUNC()|Truncates date/time precision|

# **5. NULL-handling Functions**

Remember our earlier topic about NULL values?

NULL represents missing, unknown or inapplicable information. SQL provides functions to handle these situations.

Two particularly important functions are COALESCE() and NULLIF().

### **5.1 COALESCE()**

**Definition:** COALESCE() returns the first non-NULL value from the list of supplied expressions.

Syntax:

```
COALESCE(value1, value2, value3, ...);
```

Example:

```
SELECT COALESCE(NULL, NULL, 'Faizan', 'Aman');
```

Output:

```
Faizan
```

Why?

- First value is NULL.
    
- Second value is NULL.
    
- Third value is Faizan, which is not NULL.
    
- SQL returns Faizan and doesn't need to check the remaining values.

**Practical example:**

Suppose your Student table contains:

|student_id|name|phone|
|---|---|---|
|101|Faizan|9876543210|
|102|Aman|NULL|
|103|Rahul|9123456780|

You want to display "Not Provided" when the phone number is NULL.

```
SELECT
    name,
    COALESCE(phone, 'Not Provided') AS phone
FROM Student;
```

Output:

|name|phone|
|---|---|
|Faizan|9876543210|
|Aman|Not Provided|
|Rahul|9123456780|

**Important:** COALESCE does not modify the original stored value. It only changes the value returned by the query.

### **5.2 NULLIF()**

**Definition:** NULLIF() compares two expressions and returns NULL if they are equal; otherwise, it returns the first expression.

Syntax:

```
NULLIF(value1, value2);
```

Example:

```
SELECT NULLIF(10, 10);
```

Output:

```
NULL
```

Because both values are equal.

Another example:

```
SELECT NULLIF(10, 20);
```

Output:

```
10
```

Because the values are different.

**Practical use case: Avoid division by zero.**

Suppose you want to calculate:

	Average = total marks / number of subjects

But sometimes the number of subjects could be zero.

We can use NULLIF():

```
SELECT 500 / NULLIF(0, 0);
```

Conceptually, this becomes:

```
SELECT 500 / NULL;
```

The result is NULL instead of a division-by-zero error.

Another example:

```
SELECT total_marks / NULLIF(subject_count, 0)
FROM StudentResults;
```

When subject_count is zero, the result becomes NULL.

### **COALESCE vs NULLIF**

|COALESCE|NULLIF|
|---|---|
|Returns first non-NULL expression|Returns NULL if two expressions are equal|
|Accepts multiple arguments|Accepts two arguments|
|Used to provide fallback values|Used to handle special matching values|


# **6. Type Conversion Functions**

Sometimes data is stored in one data type but needs to be used as another.

For example:

- Converting text into a number.
    
- Converting a number into text.
    
- Converting text into a date.

This is called **type conversion** or **type casting**.

There are two common approaches:

1. CAST()
    
2. PostgreSQL `::` operator

### **6.1 CAST()**

**Definition:** CAST() converts an expression from one data type to another compatible data type.

Syntax:

```
CAST(expression AS target_data_type)
```

Example: Text to integer.

```
SELECT CAST('100' AS INTEGER);
```

Output:

```
100
```

Integer to text:

```
SELECT CAST(100 AS TEXT);
```

Output:

```
100
```

Text to date:

```
SELECT CAST('2026-11-30' AS DATE);
```

Output:

```
2026-11-30
```

### **6.2 PostgreSQL :: operator**

PostgreSQL also provides a shorter casting syntax.

```
SELECT '100'::INTEGER;
```

Equivalent to:

```
SELECT CAST('100' AS INTEGER);
```

Another example:

```
SELECT '2026-11-30'::DATE;
```

**Important:** Not every conversion is valid. For example:

```
SELECT CAST('Faizan' AS INTEGER);
```

This causes an error because Faizan cannot be converted into an integer.


# **7. Conditional Functions**

SQL also provides ways to return different results depending on conditions.

The most important one is CASE.

### **7.1 CASE Expression**

**Definition:** CASE is a conditional SQL expression that returns a value based on which condition is satisfied.

Think of it as SQL's if-else logic.

Syntax:

```
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END
```

Example:

Suppose you have student marks and want to assign grades.

|name|marks|
|---|---|
|Faizan|90|
|Aman|75|
|Rahul|55|
|Priya|35|

Query:

```
SELECT
    name,
    marks,
    CASE
        WHEN marks >= 90 THEN 'A'
        WHEN marks >= 75 THEN 'B'
        WHEN marks >= 50 THEN 'C'
        ELSE 'Fail'
    END AS grade
FROM StudentResults;
```

Output:

|name|marks|grade|
|---|---|---|
|Faizan|90|A|
|Aman|75|B|
|Rahul|55|C|
|Priya|35|Fail|

**How does CASE work?**

SQL checks conditions from top to bottom.

- If the first condition is TRUE, it returns its result.
    
- Otherwise, it checks the next condition.
    
- If no condition matches, ELSE is used.
    
- If ELSE is omitted and no condition matches, CASE returns NULL.

**Important:** CASE is an expression, not a procedural if-else statement. It returns a value and can be used inside SELECT, WHERE, ORDER BY, and other SQL expressions.

### **Practical example: Order status**

```
SELECT
    order_id,
    CASE
        WHEN status = 'completed' THEN 'Order Delivered'
        WHEN status = 'pending' THEN 'Waiting for Processing'
        WHEN status = 'cancelled' THEN 'Order Cancelled'
        ELSE 'Unknown Status'
    END AS display_status
FROM Orders;
```

This is useful for transforming database values into user-friendly output.


# **8. PostgreSQL-specific Functions**

PostgreSQL provides many additional functions beyond standard SQL functions.

We'll cover a few useful ones.

### **8.1 GREATEST()**

Returns the largest value among the supplied expressions.

```
SELECT GREATEST(10, 25, 15, 30);
```

Output:

```
30
```

### **8.2 LEAST()**

Returns the smallest value among the supplied expressions.

```
SELECT LEAST(10, 25, 15, 30);
```

Output:

```
10
```

**PostgreSQL NULL behavior:** GREATEST() and LEAST() ignore NULL arguments. They return NULL only if all arguments are NULL.

### **8.3 GENERATE_SERIES()**

Generates a sequence of values.

Example:

```
SELECT GENERATE_SERIES(1, 5);
```

Output:

|generate_series|
|---|
|1|
|2|
|3|
|4|
|5|

You can also generate date sequences:

```
SELECT GENERATE_SERIES(
    DATE '2026-11-01',
    DATE '2026-11-05',
    INTERVAL '1 day'
);
```

This generates five consecutive dates.

Useful for:

- Generating test data.
    
- Creating date ranges.
    
- Building reports with missing dates.
    
- Generating sequences.

### **8.4 TO_CHAR()**

Formats date, time or numeric values into text.

Example:

```
SELECT TO_CHAR(
    DATE '2026-11-30',
    'DD-MM-YYYY'
);
```

Output:

```
30-11-2026
```

Another example:

```
SELECT TO_CHAR(
    12345.67,
    'FM999,999.00'
);
```

Output:

```
12,345.67
```

Useful when formatting data for reports.

### **8.5 TO_DATE()**

Converts text into a date using a specified format.

```
SELECT TO_DATE('30-11-2026', 'DD-MM-YYYY');
```

Output:

```
2026-11-30
```

### **8.6 TO_TIMESTAMP()**

Converts text into a timestamp using a specified format.

```
SELECT TO_TIMESTAMP(
    '30-11-2026 14:30:00',
    'DD-MM-YYYY HH24:MI:SS'
);
```

Output represents:

```
2026-11-30 14:30:00
```


# **9. Aggregate Functions vs Scalar Functions**

We previously studied aggregate functions in Topic 5.7.

Let's connect that knowledge with today's topic.

SQL functions can be broadly understood through two useful categories:

### **Scalar Functions**

Scalar functions operate on individual input values and return a result for each row or expression.

Examples:

- UPPER()
    
- LOWER()
    
- LENGTH()
    
- ROUND()
    
- ABS()
    
- COALESCE()
    
- EXTRACT()

Example:

```
SELECT
    name,
    UPPER(name)
FROM Student;
```

Each student row produces its own uppercase name.

### **Aggregate Functions**

Aggregate functions operate across a set of rows and return a summarized result.

Examples:

- COUNT()
    
- SUM()
    
- AVG()
    
- MIN()
    
- MAX()

Example:

```
SELECT AVG(age)
FROM Student;
```

Returns one average age for the selected set of records.

|Scalar Functions|Aggregate Functions|
|---|---|
|Operate on individual values|Operate on a set of rows|
|Usually return a result per input row|Usually return one result per group|
|UPPER(), LOWER(), ROUND()|COUNT(), SUM(), AVG()|

**Note:** Aggregate functions can also return one result per group when used with GROUP BY.


# **10. Combining SQL Functions in Real Queries**

Now let's combine what we've learned.

Imagine you're building a student management dashboard.

You want:

- Student names in uppercase.
    
- Average age rounded to two decimal places.
    
- Only students aged 18 or above.
    
- Departments grouped separately.

Query:

```
SELECT
    department,
    COUNT(*) AS total_students,
    ROUND(AVG(age), 2) AS average_age,
    MAX(age) AS oldest_student
FROM Student
WHERE age >= 18
GROUP BY department
ORDER BY average_age DESC;
```

Another example involving string and NULL functions:

```
SELECT
    UPPER(name) AS student_name,
    COALESCE(email, 'Email Not Provided') AS email,
    LENGTH(name) AS name_length
FROM Student;
```

These are realistic query patterns you'll encounter while developing backend applications.


## **Quick revision**

|Category|Important functions|
|---|---|
|String|UPPER, LOWER, LENGTH, CONCAT, TRIM, SUBSTRING, REPLACE|
|Numeric|ROUND, CEIL, FLOOR, ABS, MOD, POWER, SQRT|
|Date & Time|CURRENT_DATE, NOW, EXTRACT, AGE, DATE_TRUNC|
|NULL Handling|COALESCE, NULLIF|
|Type Conversion|CAST, `::`|
|Conditional|CASE|
|PostgreSQL-specific|GREATEST, LEAST, GENERATE_SERIES, TO_CHAR, TO_DATE, TO_TIMESTAMP|