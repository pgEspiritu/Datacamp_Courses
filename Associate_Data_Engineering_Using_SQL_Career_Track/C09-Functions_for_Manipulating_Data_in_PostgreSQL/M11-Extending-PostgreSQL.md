
# Extending PostgreSQL

PostgreSQL provides many built-in functions and data types that allow us to manipulate and manage data using SQL. However, PostgreSQL also allows developers to **extend database functionality** by creating their own custom data types, functions, and operators.

These features make PostgreSQL flexible because users can define database objects that meet the specific requirements of their applications.

In this chapter, we will explore:

- User-defined data types.
- Enumerated (ENUM) data types.
- System tables for inspecting data types.
- The `INFORMATION_SCHEMA` database.
- User-defined functions.
- Built-in custom functions in the Sakila DVD Rental database.

---

## 1. Extending PostgreSQL

PostgreSQL supports the creation of custom database objects using SQL commands.

Aside from its built-in functionality, you can extend PostgreSQL by creating:

| Database Object | Description |
|---|---|
| User-defined data types | Custom data types created to represent specific kinds of information. |
| User-defined functions | Reusable functions that perform operations or return calculated results. |
| User-defined operators | Custom operators that define how specific data types interact. |

For example, instead of storing a day of the week as an ordinary text value, you can create a custom data type that only accepts valid days.

This helps establish consistency and enforce rules within your database.

## 2. User-Defined Data Types

A **user-defined data type** is a custom data type created by a database user to represent a specific set of values or a particular structure.

PostgreSQL uses the `CREATE TYPE` command to define new data types.

One example is an **ENUM (enumerated) data type**.

An ENUM allows you to define a fixed list of permitted values. It is useful when a column should only accept values from a predefined list.

### Example: Creating an ENUM data type

```sql
CREATE TYPE dayofweek AS ENUM (
    'Monday',
    'Tuesday',
    'Wednesday',
    'Thursday',
    'Friday',
    'Saturday',
    'Sunday'
);
```

**Explanation:**

- `CREATE TYPE` creates a new data type.
- `dayofweek` is the name of the custom data type.
- `AS ENUM` specifies that the data type is an enumerated type.
- The values inside the parentheses define the permitted values.

After creating the type, you can use `dayofweek` as a column data type.

### Example: Using the custom data type

```sql
CREATE TABLE weekly_schedule (
    schedule_id SERIAL PRIMARY KEY,
    day dayofweek
);
```

The `day` column can only accept one of the seven values defined in the `dayofweek` ENUM.

**Example of valid data:**

```sql
INSERT INTO weekly_schedule (day)
VALUES ('Monday');
```

**Example of invalid data:**

```sql
INSERT INTO weekly_schedule (day)
VALUES ('Holiday');
```

The second statement produces an error because `Holiday` is not part of the defined ENUM values.

**Important:** ENUM values are not necessarily impossible to change. PostgreSQL supports operations such as `ALTER TYPE ... ADD VALUE`, but ENUMs are best suited to relatively stable sets of values.

## 3. Getting Information About User-Defined Data Types

After creating a custom data type, you can inspect it using PostgreSQL's system catalog tables.

One useful system catalog is:

`pg_type`

This catalog contains information about data types available in the database, including built-in and user-defined types.

### Example: Querying pg_type

```sql
SELECT typname, typcategory
FROM pg_type;
```

**Explanation:**

| Column | Description |
|---|---|
| `typname` | Name of the data type. |
| `typcategory` | Category code identifying the general type of data type. |

For example, if you created the `dayofweek` ENUM, you may find a result similar to:

| typname | typcategory |
|---|---|
| dayofweek | E |

The category `E` represents an enumerated data type.

Other category codes identify different kinds of PostgreSQL data types.

**Practical application:** System catalogs are useful when examining an unfamiliar database and identifying the data types used by its tables and columns.

## 4. Getting Information About User-Defined Data Types Using INFORMATION_SCHEMA

Another way to inspect data types is through the `INFORMATION_SCHEMA` system views.

Earlier in this course, we used `INFORMATION_SCHEMA.COLUMNS` to examine the structure of database tables.

This view also provides information about user-defined data types.

### Example: Inspecting the film table columns

```sql
SELECT
    column_name,
    data_type,
    udt_name
FROM INFORMATION_SCHEMA.COLUMNS
WHERE table_name = 'film';
```

**Explanation:**

| Column | Description |
|---|---|
| `column_name` | Name of the column in the table. |
| `data_type` | General data type classification. |
| `udt_name` | Underlying user-defined or built-in data type name. |

In the Sakila DVD Rental database, the `rating` column of the `film` table uses a user-defined data type.

Its information may appear as:

| column_name | data_type | udt_name |
|---|---|---|
| rating | USER-DEFINED | mpaa_rating |

This tells us that:

- `rating` is the column name.
- `USER-DEFINED` indicates that the column uses a custom data type.
- `mpaa_rating` is the name of the underlying data type.

### Why is this useful?

When working with an unfamiliar database, it is important to understand the structure and characteristics of its columns.

Using `INFORMATION_SCHEMA.COLUMNS`, you can identify:
- Column names.
- Data types.
- Maximum character lengths.
- Numeric precision and scale.
- User-defined data types.

This is especially useful during database exploration, data migration, and data analysis.

## 5. User-Defined Functions

PostgreSQL also allows users to create their own functions using the `CREATE FUNCTION` command.

A **user-defined function** is a reusable database routine that can accept input parameters, perform operations, and return a result.

Functions help organize SQL logic so that the same calculation or operation does not need to be written repeatedly.

### Example: Creating a function to calculate a square

```sql
CREATE FUNCTION squared(i INT)
RETURNS INT
AS $$
    SELECT i * i;
$$ LANGUAGE SQL;
```

**Explanation:**

| Syntax | Description |
|---|---|
| `CREATE FUNCTION squared` | Creates a function named `squared`. |
| `(i INT)` | Defines an integer input parameter named `i`. |
| `RETURNS INT` | Specifies that the function returns an integer. |
| `AS $$ ... $$` | Defines the function body using dollar-quoted text. |
| `SELECT i * i` | Multiplies the input value by itself. |
| `LANGUAGE SQL` | Specifies SQL as the function language. |

The `$$` symbols are dollar-quoting delimiters. They allow PostgreSQL to identify the beginning and end of the function body without requiring ordinary single quotes.

### Example: Calling the function

```sql
SELECT squared(5);
```

**Expected result:**

| squared |
|---:|
| 25 |

The function receives `5`, multiplies it by itself, and returns `25`.

### Important distinction

A user-defined function is similar to a stored routine, but it is not exactly the same as a stored procedure.

- A **function** is invoked as part of an SQL expression or query and returns a value or a set of values.
- A **procedure** is invoked using the `CALL` statement and can perform database operations without having to return a function result.

## 6. User-Defined Functions in the Sakila Database

The Sakila DVD Rental database includes several pre-installed user-defined functions.

These functions demonstrate how custom database logic can be used to support rental management and customer account operations.

### A. `get_customer_balance()`

This function calculates the balance of a customer as of a specified timestamp.

It accepts two input parameters:

- `customer_id` – identifies the customer.
- `timestamp` – specifies the date and time used for the balance calculation.

**Purpose:** Determine the customer's balance based on rental and payment information up to the specified timestamp.

### B. `inventory_held_by_customer()`

This function checks whether a particular inventory item is currently held by a customer.

It accepts:

- `inventory_id` – identifies the inventory item.

The function determines whether the inventory item has a rental record with a `return_date` equal to `NULL`.

In the rental database:

- `return_date IS NULL` means the item has not yet been returned.
- A non-NULL `return_date` indicates that the rental has been returned.

**Purpose:** Identify whether a customer still has a particular rental item.

### C. `inventory_in_stock()`

This function determines whether a specific inventory item is currently available in stock.

It accepts:

- `inventory_id` – identifies the inventory item.

**Purpose:** Check the availability of a particular DVD inventory item before it is rented.

### Summary of Sakila Functions

| Function | Input Parameter | Purpose |
|---|---|---|
| `get_customer_balance()` | Customer ID, timestamp | Calculates a customer's balance. |
| `inventory_held_by_customer()` | Inventory ID | Checks whether an inventory item is currently held by a customer. |
| `inventory_in_stock()` | Inventory ID | Checks whether an inventory item is available in stock. |

These functions demonstrate how PostgreSQL can encapsulate business rules and calculations into reusable database operations.

## 7. Let's Practice!

The next exercises will provide an opportunity to explore PostgreSQL extensibility in practice.

You will work with concepts such as:

- Creating and inspecting user-defined data types.
- Understanding ENUM values.
- Examining database metadata.
- Working with user-defined functions.
- Exploring existing functions in the Sakila database.

---

## Key Takeaways

1. **PostgreSQL is extensible.** You can create custom data types, functions, and operators.
2. **`CREATE TYPE`** creates user-defined data types.
3. **ENUM** defines a data type with a predefined set of permitted values.
4. **`pg_type`** is a PostgreSQL system catalog that provides information about data types.
5. **`INFORMATION_SCHEMA.COLUMNS`** helps identify column data types, including user-defined types.
6. **`CREATE FUNCTION`** creates reusable database functions.
7. **Sakila functions** demonstrate how custom functions can implement practical business logic.

**Practical application:** User-defined data types and functions are useful when developing database applications that require consistent data values, reusable calculations, and centralized business rules.
