
# PostgreSQL Functions for Manipulating Data

## 1. Welcome! 👋

Welcome to **PostgreSQL Functions for Manipulating Data!**

In this course, you'll expand your SQL knowledge by learning how to use PostgreSQL's built-in functions and operators to extend the capabilities of a PostgreSQL database.

Topics will build on previously learned SQL fundamentals and focus on manipulating and working with different types of data.

## 2. The Sakila Database 🎬

This course uses the **Sakila Database**, a well-known sample database that models a fictional DVD rental store.

### Key characteristics

- Highly normalized database structure.
- Provides opportunities to practice SQL queries.
- Demonstrates PostgreSQL data types.
- Includes examples of custom functions.

The database contains tables representing different aspects of a DVD rental business, such as films, customers, payments, and rentals.

## 3. Course Topics 📚

The course covers four major areas:

1. **Common data types**
   - Understand different PostgreSQL data types and their properties.

2. **Date and time manipulation**
   - Explore built-in functions and operators for manipulating date and time data.

3. **Text data manipulation**
   - Learn frequently used functions for parsing and manipulating text data types.

4. **Full-text search**
   - Get an introduction to full-text search using PostgreSQL extensions.

## 4. Common Data Types 🗂️

PostgreSQL provides a robust collection of native data types.

Some commonly used types include:

| Category | Data Types | Description |
|----------|------------|-------------|
| Text | `CHAR`, `VARCHAR`, `TEXT` | Store character and string data. |
| Numeric | `INT`, `DECIMAL` | Store integer and decimal values. |
| Date and Time | `DATE`, `TIME`, `TIMESTAMP`, `INTERVAL` | Store dates, times, timestamps, and time intervals. |
| Collection | `ARRAY` | Store multiple values in an array. |

Understanding the properties and characteristics of data types is important when working with relational databases.

## 5. Text Data Types 📝

Text data types such as `CHAR`, `VARCHAR`, and `TEXT` are used to store character and string data.

### Common text data types

| Data Type | Description |
|-----------|-------------|
| `CHAR` | Fixed-length character data. |
| `VARCHAR` | Variable-length character data, optionally with a maximum length. |
| `TEXT` | Variable-length character data without a declared length limit. |

### Examples from the Sakila Database

- `title` column in the `film` table – Stores film titles.
- `description` column in the `film` table – Stores film descriptions.

The course will later explore how to:
- Extract text.
- Create substrings.
- Manipulate text data types.

## 6. Numeric Data Types 🔢

Numeric data types such as `INT` and `DECIMAL` are used to store numerical values.

### Examples

| Data Type | Description | Example |
|-----------|-------------|---------|
| `INT` | Stores integer values. | `payment_id` |
| `DECIMAL` | Stores exact decimal values with specified precision and scale. | `amount` |

Examples from the Sakila Database:
- `payment_id` in the `payment` table – Represents an integer identifier.
- `amount` in the `payment` table – Represents a monetary amount.

The course will also explore PostgreSQL date, time, and array data types.

## 7. Determining Data Types from Existing Tables 🔍

When working with existing databases, you may need to identify the data types of columns before writing queries or manipulating data.

For example, when examining the `film` table using a simple `SELECT` query, the returned columns may appear to contain text.

However, the actual database column types may be different.

To determine the correct data types, PostgreSQL provides access to database metadata through `INFORMATION_SCHEMA`.

## 8. Determining Data Types Using INFORMATION_SCHEMA 🛠️

PostgreSQL stores information about database objects in system catalogs and provides standardized metadata views through `INFORMATION_SCHEMA`.

You can query these views to retrieve information about database tables and their columns, including their data types.

### Example query

```sql
SELECT
    column_name,
    data_type
FROM INFORMATION_SCHEMA.COLUMNS
WHERE
    table_name = 'film';
```

### Explanation

- `INFORMATION_SCHEMA.COLUMNS` – Provides metadata about columns in database tables.
- `column_name` – Returns the name of each column.
- `data_type` – Returns the data type assigned to each column.
- `WHERE table_name = 'film'` – Filters the results to show columns belonging to the `film` table.

### Example findings

| Column | Data Type |
|--------|-----------|
| title | character varying |
| description | text |
| special_features | ARRAY |

The results demonstrate that columns in the same table can have different data types.

For example:
- `title` uses `VARCHAR`.
- `description` uses `TEXT`.
- `special_features` uses an `ARRAY`.

**Important:** Do not assume that columns containing text-like values necessarily use the same data type. Always check the database metadata when working with an existing database.

## 9. Let's practice! 🚀

Now it's your turn!

The next exercise will take a closer look at the `customer` table in the Sakila DVD Rental Database.

---

## 📌 Key Takeaways

| Concept | Description |
|---------|-------------|
| Sakila Database | Sample database modeling a fictional DVD rental store. |
| `CHAR` | Fixed-length character data type. |
| `VARCHAR` | Variable-length character data type. |
| `TEXT` | Variable-length text without a declared length limit. |
| `INT` | Integer data type. |
| `DECIMAL` | Exact numeric data type. |
| `DATE` | Stores date values. |
| `TIME` | Stores time values. |
| `TIMESTAMP` | Stores date and time values. |
| `INTERVAL` | Stores a duration of time. |
| `ARRAY` | Stores a collection of values. |
| `INFORMATION_SCHEMA.COLUMNS` | Provides metadata about table columns and their data types. |

### 🧠 Quick Memory Aid

- Text data → `CHAR`, `VARCHAR`, `TEXT`
- Numeric data → `INT`, `DECIMAL`
- Date and time → `DATE`, `TIME`, `TIMESTAMP`, `INTERVAL`
- Collections → `ARRAY`
- Column metadata → `INFORMATION_SCHEMA.COLUMNS`
