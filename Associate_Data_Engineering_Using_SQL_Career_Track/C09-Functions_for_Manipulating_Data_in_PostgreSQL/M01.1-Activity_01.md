
# Getting information about your database

## 📌 Problem

As discussed in the video, PostgreSQL has a system database called `INFORMATION_SCHEMA` that allows us to extract information about database objects, including tables.

In this exercise, we will query the `TABLES` and `COLUMNS` views of `INFORMATION_SCHEMA` to discover information about tables and views in the DVD Rentals database.

The information includes:
- Table and view names.
- Table types.
- Database schemas.
- Catalog information.
- Column information.

## 📝 Instructions 1/2

**50 XP**

1. Select all columns from the `INFORMATION_SCHEMA.TABLES` system database. Limit results that have a public `table_schema`.
2. Select all columns from the `INFORMATION_SCHEMA.COLUMNS` system database. Limit by `table_name` to `actor`.

## 💻 Solution 1 – INFORMATION_SCHEMA.TABLES

```sql
-- Select all columns from the TABLES system database
SELECT *
FROM INFORMATION_SCHEMA.TABLES
-- Filter by schema
WHERE table_schema = 'public';
```

## 💻 Solution 2 – INFORMATION_SCHEMA.COLUMNS

```sql
-- Select all columns from the COLUMNS system database
SELECT *
FROM INFORMATION_SCHEMA.COLUMNS
WHERE table_name = 'actor';
```

## 🔍 Explanation

### Solution 1: INFORMATION_SCHEMA.TABLES

- `INFORMATION_SCHEMA.TABLES` – Retrieves metadata about tables and views.
- `SELECT *` – Returns all available columns.
- `WHERE table_schema = 'public'` – Filters the results to include only tables and views belonging to the `public` schema.

### Solution 2: INFORMATION_SCHEMA.COLUMNS

- `INFORMATION_SCHEMA.COLUMNS` – Retrieves metadata about columns in database tables.
- `SELECT *` – Returns all available column information.
- `WHERE table_name = 'actor'` – Filters the results to show columns belonging to the `actor` table.

## 💡 Key Takeaways

| Information Schema View | Purpose | Filter |
|-------------------------|---------|--------|
| `INFORMATION_SCHEMA.TABLES` | Retrieves information about tables and views. | `table_schema = 'public'` |
| `INFORMATION_SCHEMA.COLUMNS` | Retrieves information about table columns. | `table_name = 'actor'` |

**Remember:**
- Use `INFORMATION_SCHEMA.TABLES` to discover tables and views.
- Use `INFORMATION_SCHEMA.COLUMNS` to discover column names and data types.
- Use `WHERE` to filter database metadata based on specific schemas or table names.
