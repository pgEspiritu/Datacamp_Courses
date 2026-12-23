# SQL Cheatsheet

## Contents
1. [Databases](#1-databases)
2. [Tables](#2-tables)
3. [Basic Queries](#3-basic-queries)
4. [Aliases, DISTINCT, and Views](#4-aliases-distinct-and-views)
5. [SQL Flavors](#5-sql-flavors)
6. [Practice Example](#6-practice-example)

## 1. Databases

**SQL (Structured Query Language)** is used to communicate with data in databases. A **query** is an instruction that accesses and works with that data.

| Term | Meaning |
|---|---|
| Database | Stores and organizes data |
| Table | Holds related data in rows and columns |
| Row / Record | One individual observation |
| Column / Field | One attribute of each record |
| Relational database | Tables connected through shared fields |

**Databases vs. spreadsheets:** databases handle more data, offer stronger security, and support many users at once.

**Library example:**

```text
patrons ← card_num → checkouts ← book_id → books
```

A `SELECT` query reads data without changing what is stored.

## 2. Tables

| Item | Naming rules | Good | Avoid |
|---|---|---|---|
| Table | Clear, lowercase, underscores | `library_books` | `library books` |
| Field | Clear, lowercase, singular, underscores | `year_joined` | `names` |

- A field name must be unique within its table and differ from the table name.
- A **unique identifier (key)** identifies exactly one record, such as `card_num`.
- Names make poor keys because two people can share one.
- Several related tables reduce duplicate data compared with one large table.

## 3. Basic Queries

`SELECT` chooses the fields, and `FROM` chooses the table. The output is called the **result set**.

```sql
-- One field
SELECT name FROM patrons;

-- Multiple fields, returned in the order listed
SELECT name, card_num, total_fines FROM patrons;

-- All fields
SELECT * FROM patrons;
```

| Symbol | Meaning |
|---|---|
| `,` | Separates fields |
| `*` | All fields |
| `;` | Ends the query |

By convention, write keywords in UPPERCASE and table and field names in lowercase.

## 4. Aliases, DISTINCT, and Views

### Alias (`AS`)
Renames a column in the result only. The table is not changed.

```sql
SELECT name AS first_name FROM employees;
```

### DISTINCT
Removes duplicates from the result. It does not delete any data.

```sql
-- Unique years
SELECT DISTINCT year_hired FROM employees;

-- Unique combinations of both fields
SELECT DISTINCT dept_id, year_hired FROM employees;
```

### Views
A view is a saved query that acts like a **virtual table**. It stores the query, not a copy of the results, so it reflects the latest data.

```sql
-- Save the query (returns no result set)
CREATE VIEW employee_hire_years AS
SELECT DISTINCT year_hired FROM employees;

-- Use it like a table
SELECT * FROM employee_hire_years;
```

## 5. SQL Flavors

SQL flavors are versions of SQL used by different database systems. They share a core based on **ANSI** and **ISO** standards and add their own features.

| | PostgreSQL | SQL Server |
|---|---|---|
| Maker / origin | UC Berkeley | Microsoft |
| Cost | Free, open source | Free and enterprise versions |
| SQL flavor | PostgreSQL | T-SQL |
| Limit rows | `LIMIT` | `TOP` |

```sql
-- PostgreSQL
SELECT name, employee_id FROM employees LIMIT 2;

-- SQL Server
SELECT TOP 2 name, employee_id FROM employees;
```

Limiting rows is useful when testing queries on large tables.

## 6. Practice Example

**Sample `employees` table**

| employee_id | name | dept_id | year_hired |
|---:|---|---:|---:|
| 1 | Ana | 3 | 2021 |
| 2 | Ben | 3 | 2021 |
| 3 | Carla | 3 | 2022 |
| 4 | Dino | 4 | 2022 |

**Task:** list each unique department and hiring year, with clearer column names.

```sql
SELECT DISTINCT dept_id AS department, year_hired AS hired_in
FROM employees;
```

**Result** (row order may differ)

| department | hired_in |
|---:|---:|
| 3 | 2021 |
| 3 | 2022 |
| 4 | 2022 |
