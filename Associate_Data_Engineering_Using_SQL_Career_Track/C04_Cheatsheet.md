# SQL Joins, Set Operations, and Subqueries (PostgreSQL)

## Contents
1. [Table Relationships](#1-table-relationships)
2. [Join Types](#2-join-types)
3. [Join Syntax](#3-join-syntax)
4. [Cross Join and Self Join](#4-cross-join-and-self-join)
5. [Set Operations](#5-set-operations)
6. [Semi Join and Anti Join](#6-semi-join-and-anti-join)
7. [Subqueries](#7-subqueries)
8. [Worked Example](#8-worked-example)

## 1. Table Relationships

| Type | Meaning | Example |
|---|---|---|
| One-to-one | One record matches one record | Person and fingerprint record |
| One-to-many | One record matches many | Author and books |
| Many-to-many | Many match many | Countries and languages |

A **key** is one or more columns that uniquely identify each record.

## 2. Join Types

| Join | Rows kept |
|---|---|
| `INNER JOIN` | Matches only |
| `LEFT JOIN` | All left rows, plus matches |
| `RIGHT JOIN` | All right rows, plus matches |
| `FULL JOIN` | All rows from both tables |
| `CROSS JOIN` | Every left row paired with every right row |

Where there is no match, outer joins fill the missing side with `NULL`. `OUTER` is optional, as in `LEFT OUTER JOIN`.

`A RIGHT JOIN B` can be rewritten as `B LEFT JOIN A`.

## 3. Join Syntax

```sql
-- ON: general matching condition
SELECT p.country, p.president, pm.prime_minister
FROM presidents AS p
INNER JOIN prime_ministers AS pm
  ON p.country = pm.country;

-- USING: when the column has the same name in both tables
SELECT country, president, prime_minister
FROM presidents
INNER JOIN prime_ministers USING (country);
```

```sql
-- Chaining joins
SELECT p.country, pm.prime_minister, t.pm_start
FROM presidents AS p
INNER JOIN prime_ministers AS pm
  ON p.country = pm.country
INNER JOIN prime_minister_terms AS t
  ON pm.prime_minister = t.prime_minister;

-- Matching on more than one column
SELECT *
FROM left_table AS l
INNER JOIN right_table AS r
  ON l.id = r.id
 AND l.date = r.date;
```

## 4. Cross Join and Self Join

```sql
-- Cross join: no ON clause
SELECT p.president, pm.prime_minister
FROM presidents AS p
CROSS JOIN prime_ministers AS pm;
```

A **self join** joins a table to itself. It has no special keyword and needs aliases.

```sql
SELECT p1.country AS country_1, p2.country AS country_2, p1.continent
FROM prime_ministers AS p1
INNER JOIN prime_ministers AS p2
  ON p1.continent = p2.continent
 AND p1.country < p2.country;
```

`<>` removes self-pairs but keeps both A–B and B–A. `<` keeps each pair once.

## 5. Set Operations

Set operations combine the results of two `SELECT` statements. They use no `ON` or `USING`.

| Operator | Returns | Duplicates |
|---|---|---|
| `UNION` | Rows from either result | Removed |
| `UNION ALL` | Rows from both results | Kept |
| `INTERSECT` | Rows in both | Removed |
| `EXCEPT` | Rows in the first but not the second | Removed |

**Rules:** same number of columns, compatible data types in the same positions, and column names taken from the first `SELECT`. Whole selected rows are compared.

```sql
SELECT country, monarch AS leader FROM monarchs
UNION
SELECT country, prime_minister FROM prime_ministers;
```

## 6. Semi Join and Anti Join

Both return columns from the first table only.

```sql
-- Semi join: keep rows that have a match
SELECT country, president
FROM presidents
WHERE country IN (
    SELECT country FROM states WHERE indep_year < 1800
);

-- Anti join: keep rows that have no match
SELECT country, president
FROM presidents
WHERE country NOT IN (
    SELECT country
    FROM states
    WHERE indep_year < 1800
      AND country IS NOT NULL
);
```

> If a `NOT IN` subquery returns any `NULL`, the query returns no rows. Filter out NULLs or use `NOT EXISTS`.

## 7. Subqueries

| Location | Use |
|---|---|
| `WHERE` | Filter using another query's result |
| `SELECT` | Return one value for each outer row |
| `FROM` | Act as a temporary table |

```sql
-- In SELECT: count monarchs per continent
SELECT DISTINCT continent,
       (SELECT COUNT(*)
        FROM monarchs
        WHERE monarchs.continent = states.continent) AS monarch_count
FROM states;

-- In FROM: latest independence year per continent with monarchs
SELECT DISTINCT m.continent, sub.most_recent
FROM monarchs AS m
INNER JOIN (
    SELECT continent, MAX(indep_year) AS most_recent
    FROM states
    GROUP BY continent
) AS sub
  ON m.continent = sub.continent
ORDER BY m.continent;
```

## 8. Worked Example

**`presidents`**

| country | president |
|---|---|
| B | President B |
| C | President C |
| D | President D |

**`prime_ministers`**

| country | prime_minister |
|---|---|
| A | PM A |
| B | PM B |
| C | PM C |

**Task 1:** list every country and its leaders.

```sql
SELECT country, prime_minister, president
FROM prime_ministers
FULL JOIN presidents USING (country)
ORDER BY country;
```

| country | prime_minister | president |
|---|---|---|
| A | PM A | NULL |
| B | PM B | President B |
| C | PM C | President C |
| D | NULL | President D |

**Task 2:** find countries with a prime minister but no president.

```sql
SELECT country FROM prime_ministers
EXCEPT
SELECT country FROM presidents;
```

| country |
|---|
| A |
