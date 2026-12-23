# SQL Querying Cheatsheet (PostgreSQL)

## Contents
1. [Query Order](#1-query-order)
2. [Selecting and Counting](#2-selecting-and-counting)
3. [Filtering with WHERE](#3-filtering-with-where)
4. [Text and NULL Filters](#4-text-and-null-filters)
5. [Aggregates and ROUND](#5-aggregates-and-round)
6. [Arithmetic and Aliases](#6-arithmetic-and-aliases)
7. [Sorting](#7-sorting)
8. [GROUP BY and HAVING](#8-group-by-and-having)
9. [Debugging](#9-debugging)
10. [Worked Example](#10-worked-example)

## 1. Query Order

**Written order**

```sql
SELECT certification, COUNT(*) AS film_count
FROM films
WHERE release_year >= 2000
GROUP BY certification
HAVING COUNT(*) > 100
ORDER BY film_count DESC
LIMIT 3;
```

**Logical execution order**

`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

Aliases created in `SELECT` work in `ORDER BY`, but not in `WHERE` or `HAVING`.

## 2. Selecting and Counting

| Query part | Result |
|---|---|
| `SELECT DISTINCT language` | Unique values |
| `COUNT(*)` | All rows |
| `COUNT(birthdate)` | Non-NULL values |
| `COUNT(DISTINCT birthdate)` | Unique non-NULL values |
| `LIMIT 10` | At most 10 rows |

## 3. Filtering with WHERE

| Operator | Meaning |
|---|---|
| `=` / `<>` | Equal / not equal |
| `>` / `<` | Greater / less than |
| `>=` / `<=` | At least / at most |
| `BETWEEN a AND b` | Range, including both ends |
| `IN (a, b, c)` | Matches any listed value |
| `AND` / `OR` | All / at least one condition is true |

Use single quotes for text (`'Japan'`) and none for numbers (`1960`).

```sql
-- Use parentheses when mixing AND and OR
SELECT title
FROM films
WHERE (release_year = 1994 OR release_year = 1995)
  AND certification IN ('PG', 'R');
```

## 4. Text and NULL Filters

`%` matches zero or more characters. `_` matches exactly one.

| Pattern | Matches |
|---|---|
| `LIKE 'Ad%'` | Starts with `Ad` |
| `LIKE '%r'` | Ends with `r` |
| `LIKE '%an%'` | Contains `an` |
| `LIKE '___'` | Exactly 3 characters |
| `LIKE '__t%'` | Third character is `t` |
| `NOT LIKE 'A%'` | Does not start with `A` |

`LIKE` is case-sensitive in PostgreSQL.

**NULL** means missing or unknown. It is not `0`, `FALSE`, or `''`.

```sql
SELECT name FROM people WHERE birthdate IS NULL;
SELECT name FROM people WHERE birthdate IS NOT NULL;
```

Do not use `= NULL` or `<> NULL`.

## 5. Aggregates and ROUND

| Function | Returns | Works on |
|---|---|---|
| `COUNT()` | Number of values | Any type |
| `SUM()` | Total | Numbers |
| `AVG()` | Average | Numbers |
| `MIN()` | Smallest, first, or earliest | Numbers, text, dates |
| `MAX()` | Largest, last, or latest | Numbers, text, dates |

`WHERE` filters rows before they are aggregated.

```sql
SELECT ROUND(AVG(budget), 2) AS average_budget
FROM films
WHERE release_year >= 2010;
```

| `ROUND` | Rounds to |
|---|---|
| `ROUND(x, 2)` | 2 decimal places |
| `ROUND(x)` | Whole number |
| `ROUND(x, -3)` | Nearest 1,000 |

> The films data mixes currencies, so convert before comparing or totaling money.

## 6. Arithmetic and Aliases

Operators: `+`, `-`, `*`, `/`

```sql
SELECT 5 / 3;      -- 1 (integer division)
SELECT 5.0 / 3.0;  -- 1.666...

SELECT title, gross - budget AS profit
FROM films;
```

- Arithmetic works **within each row**.
- Aggregates work **across rows**.
- To filter on a calculation, repeat it: `WHERE gross - budget > 1000000`

## 7. Sorting

`ASC` (the default) goes low to high. `DESC` goes high to low.

```sql
SELECT title, oscar_wins, imdb_score
FROM films
WHERE oscar_wins IS NOT NULL
ORDER BY oscar_wins DESC, imdb_score DESC;
```

The second field breaks ties. In PostgreSQL, NULLs come last with `ASC` and first with `DESC`.

## 8. GROUP BY and HAVING

`GROUP BY` makes one result row per group. Every selected field that is not aggregated should be in `GROUP BY`.

| Clause | Filters | Example |
|---|---|---|
| `WHERE` | Rows, before grouping | `WHERE release_year >= 2000` |
| `HAVING` | Groups, after grouping | `HAVING AVG(duration) > 120` |

```sql
SELECT release_year, AVG(duration) AS average_duration
FROM films
GROUP BY release_year
HAVING AVG(duration) > 120;
```

## 9. Debugging

1. Read the error message.
2. Check the spelling of keywords, fields, and tables.
3. Check commas and quotes near the `^` marker. The mistake may be just before it.
4. Test a smaller query, then add clauses back.

A missing comma may not raise an error. `SELECT title, country duration FROM films;` runs and labels the `country` column as `duration`.

## 10. Worked Example

**Sample `films` table** (budgets in one currency)

| title | release_year | country | budget |
|---|---:|---|---:|
| A | 2001 | France | 20000000 |
| B | 2005 | France | 30000000 |
| C | 2010 | Japan | 10000000 |
| D | 2012 | Japan | 15000000 |
| E | 1995 | Japan | 5000000 |
| F | 2008 | Germany | NULL |

**Task:** find the average budget by country for films from 2000 onward, keeping countries with at least 2 budgeted films.

```sql
SELECT country,
       COUNT(*) AS film_count,
       ROUND(AVG(budget)) AS average_budget
FROM films
WHERE release_year >= 2000
  AND budget IS NOT NULL
GROUP BY country
HAVING COUNT(*) >= 2
ORDER BY average_budget DESC;
```

**Result**

| country | film_count | average_budget |
|---|---:|---:|
| France | 2 | 25000000 |
| Japan | 2 | 12500000 |
