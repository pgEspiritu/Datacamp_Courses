
# Working with ARRAYs in PostgreSQL

## 📖 Overview

PostgreSQL supports `ARRAY` data types, which allow you to store multiple values in a single column.

Arrays work similarly to arrays in most programming languages. They can contain values of native PostgreSQL data types and can also be multidimensional, with varying lengths.

In this lesson, we will learn how to:
- Create tables with array columns.
- Insert records containing array values.
- Access individual array elements.
- Search array values.
- Use array functions and operators such as `ANY` and the contains operator.

## 1. 🧩 Before we get started

Before retrieving data using SQL queries, a database and its tables must first be created and populated with records.

Two important SQL commands are:

### CREATE TABLE

The `CREATE TABLE` command creates a new table and defines its columns and data types.

Example:

```sql
CREATE TABLE my_first_table (
    first_column TEXT,
    second_column INTEGER
);
```

**Explanation:**
- `CREATE TABLE my_first_table` – Creates a table named `my_first_table`.
- `first_column TEXT` – Defines a column that stores text values.
- `second_column INTEGER` – Defines a column that stores whole numbers.

### INSERT

The `INSERT INTO` command adds records to an existing table.

Example:

```sql
INSERT INTO my_first_table
VALUES ('text value', 12);
```

**Explanation:**
- `'text value'` – The value inserted into `first_column`.
- `12` – The value inserted into `second_column`.

The `INSERT` statement adds one record to the table.

## 2. 📦 ARRAY: A special data type

To create an array column in PostgreSQL, add square brackets (`[]`) after the data type.

For example:
- `TEXT[]` – An array of text values.
- `INTEGER[]` – An array of integer values.

### Example: Creating a table with ARRAY columns

```sql
CREATE TABLE student_scores (
    student_id INTEGER,
    email TEXT[][],
    test_scores INTEGER[]
);
```

**Explanation:**

| Column | Data Type | Purpose |
|---|---|---|
| `student_id` | `INTEGER` | Stores the student's ID. |
| `email` | `TEXT[][]` | Stores a multidimensional array of text values, such as email types and addresses. |
| `test_scores` | `INTEGER[]` | Stores multiple integer test scores. |

The `email` column uses a two-dimensional array to organize email information, while `test_scores` stores a list of numeric scores.

## 3. ➕ INSERT statements with ARRAYs

After creating a table, we can insert records containing array values.

PostgreSQL uses curly braces (`{}`) to represent array values.

Example:

```sql
INSERT INTO student_scores
VALUES
    (
        1,
        '{{"work","student1@company.com"},{"personal","student1@gmail.com"}}',
        '{85,90,95}'
    ),
    (
        2,
        '{{"work","student2@company.com"}}',
        '{88,92,96}'
    );
```

**Explanation:**
- Curly braces `{}` represent array values.
- Text values are enclosed in single quotes when used as SQL string literals.
- Commas separate elements within an array.
- Nested curly braces represent multidimensional arrays.

## 4. 🔎 Accessing ARRAYs

PostgreSQL allows us to access individual array elements using square-bracket notation.

Example:

```sql
SELECT
    email[1][1] AS email_type,
    email[1][2] AS email_address
FROM student_scores;
```

**Explanation:**
- `email[1][1]` – Retrieves the first element of the first nested array.
- `email[1][2]` – Retrieves the second element of the first nested array.

### ⚠️ Important: PostgreSQL array indexing starts at 1

Unlike many programming languages that start array indexing at zero, PostgreSQL arrays normally use **1 as the first index**.

| Index | Meaning |
|---|---|
| `email[1]` | First array element |
| `email[2]` | Second array element |
| `email[3]` | Third array element |

For multidimensional arrays, each pair of brackets identifies an index in a particular dimension.

## 5. 🔍 Searching ARRAYs

The same array notation used in a `SELECT` statement can also be used in a `WHERE` clause.

Example:

```sql
SELECT *
FROM student_scores
WHERE email[1][1] = 'work';
```

**Explanation:**
- `email[1][1]` – Accesses the first value of the first nested array.
- `= 'work'` – Checks whether that value is equal to `'work'`.
- `WHERE` – Filters the records based on the specified condition.

**Remember:** You cannot treat an entire array column like an ordinary text column. For example, `WHERE email = 'work'` is not the correct way to search for an individual value inside an array.

## 6. 🛠️ ARRAY functions and operators

PostgreSQL provides functions and operators that make searching and manipulating arrays easier.

### ANY function

The `ANY` construct allows you to compare a value against the elements of an array.

Example:

```sql
SELECT *
FROM student_scores
WHERE 'other' = ANY(email[1]);
```

This example illustrates the use of `ANY` to search an array for a matching value.

**Explanation:**
- `ANY(email[1])` – Compares `'other'` against the elements of the selected array.
- The condition returns records when a matching element is found.

For the nested email structure in this lesson, `email[1]` selects the first nested array. To search all email addresses across a multidimensional array, the array structure and the indexing or unnesting approach must be considered.

### Understanding NULL values

When you access an array element that does not exist, PostgreSQL returns `NULL`.

For example:

```sql
SELECT
    email[1][1] AS email_type,
    email[2][1] AS second_email_type
FROM student_scores;
```

If a record only contains one nested email array, `email[2][1]` returns `NULL` because the second nested array does not exist.

**Remember:** `NULL` indicates a missing or unavailable value, not an empty string.

## 7. 📌 ARRAY functions and operators: Contains operator

Another way to search arrays is by using the contains operator (`@>`).

Example:

```sql
SELECT *
FROM student_scores
WHERE email[1] @> ARRAY['other'];
```

**Explanation:**
- `@>` – Checks whether the array on the left contains all the elements of the array on the right.
- `ARRAY['other']` – Creates an array containing the value `'other'`.

The contains operator can provide an alternative to `ANY` when checking whether an array contains a particular value.

**Important:** `ANY` and `@>` are not interchangeable in every situation. They can produce equivalent results for suitable one-dimensional array comparisons, but their syntax and behavior differ.

## 8. 💡 Key Takeaways

| Concept | Description | Example |
|---|---|---|
| `CREATE TABLE` | Creates a table and defines its columns. | `CREATE TABLE my_table (...)` |
| `INSERT INTO` | Adds records to a table. | `INSERT INTO my_table VALUES (...)` |
| `TEXT[]` | Creates an array of text values. | `email TEXT[]` |
| `INTEGER[]` | Creates an array of integer values. | `scores INTEGER[]` |
| `{}` | Represents array values. | `'{85,90,95}'` |
| `[]` | Accesses an array element by index. | `scores[1]` |
| `ANY` | Compares a value against array elements. | `'work' = ANY(email)` |
| `@>` | Checks whether an array contains another array. | `email @> ARRAY['work']` |
| `NULL` | Represents a missing or unavailable value. | `email[2][1]` |

### Quick reminders

- PostgreSQL arrays can store multiple values in one column.
- Add `[]` to a data type to define an array column.
- Use curly braces `{}` to represent array values in SQL literals.
- PostgreSQL array indexing starts at **1**, not 0.
- Use square brackets to access individual array elements.
- Use `ANY` or the contains operator (`@>`) to search arrays.
- Accessing an array element that does not exist returns `NULL`.

## 9. 🚀 Let's Practice!

Now it's your turn to apply what you've learned about PostgreSQL arrays through the exercises.
