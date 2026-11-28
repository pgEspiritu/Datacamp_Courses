
# Determining data types

## 📖 Overview

The `INFORMATION_SCHEMA.COLUMNS` view allows us to retrieve information about the columns of a database table, including their names and data types.

It can also provide additional information, such as:
- Character or string length for `CHAR` and `VARCHAR` columns.
- Precision and scale for `DECIMAL` and `NUMERIC` columns.

In this exercise, we explore the `customer` table of the DVD Rental database.

## 📝 Exercise

**100 XP**

### Instructions

1. Select the column name and data type from the `INFORMATION_SCHEMA.COLUMNS` system database.
2. Limit the results to only include the `customer` table.

## 💻 Solution

```sql
-- Get the column name and data type
SELECT
    column_name,
    data_type
-- From the system database information schema
FROM INFORMATION_SCHEMA.COLUMNS
-- For the customer table
WHERE table_name = 'customer';
```

## 🔍 Explanation

- `INFORMATION_SCHEMA.COLUMNS` – Provides metadata about the columns in database tables.
- `column_name` – Returns the name of each column.
- `data_type` – Returns the data type assigned to each column.
- `WHERE table_name = 'customer'` – Filters the results to show only columns belonging to the `customer` table.

## 💡 Key Takeaways

- Use `INFORMATION_SCHEMA.COLUMNS` to inspect a table's structure without querying its actual records.
- Use `column_name` and `data_type` to identify each column and its data type.
- Apply a `WHERE` condition to focus on a specific table.
