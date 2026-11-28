
# ROLLUP and CUBE

## 1. Introduction to ROLLUP and CUBE 📊

You've used the `SUM()` aggregate function with window functions to calculate running totals. But what if you want to calculate **group-level totals** and **grand totals**?

SQL provides two useful `GROUP BY` subclauses for this:

- `ROLLUP` – Generates hierarchical group-level aggregations and grand totals.
- `CUBE` – Generates all possible group-level aggregations and grand totals.

## 2. Group-level totals 🧮

Suppose you want to generate a table containing:

- Country- and Medal-level totals.
- Country-level totals.

Country- and Medal-level totals are straightforward using `GROUP BY Country, Medal`. However, calculating the Country-level totals separately can be more challenging.

The goal is to produce subtotals for each country alongside the detailed medal counts.

## 3. The old way 🛠️

One approach is to use separate queries:

1. Generate Country- and Medal-level totals using one query.
2. Generate Country-level totals using another query.

However, this approach is inelegant and becomes increasingly difficult to maintain as the number of columns grows.

You would need to write an additional query for every group-level total you want to calculate.

There is a better way: `ROLLUP`.

## 4. Enter ROLLUP ⬆️

`ROLLUP` is a `GROUP BY` subclause that automatically generates additional rows for group-level aggregations.

For example:

```sql
SELECT
    Country,
    Medal,
    COUNT(*) AS Awards
FROM Summer_Medals
GROUP BY ROLLUP (Country, Medal);
```

This generates:

- Country- and Medal-level totals.
- Country-level totals.

For Country-level total rows, the `Medal` column contains `NULL`, indicating that the total includes all medal types for that country.

**Key concept:** `ROLLUP` progressively removes grouping columns to calculate subtotals.

## 5. ROLLUP – Generating grand totals 🌍

You can also use `ROLLUP` to generate a **grand total**.

When all columns in the `GROUP BY` clause are included in `ROLLUP`, SQL generates an additional row containing the grand total.

For example:

```sql
SELECT
    Country,
    Medal,
    COUNT(*) AS Awards
FROM Summer_Medals
GROUP BY ROLLUP (Country, Medal);
```

The output includes:

1. Country- and Medal-level totals.
2. Country-level totals.
3. Grand total.

### ROLLUP is hierarchical

The order of columns in the `ROLLUP` clause affects which subtotals are generated.

- `ROLLUP (Country, Medal)` generates Country-level subtotals.
- `ROLLUP (Medal, Country)` generates Medal-level subtotals.

Both include the grand total, but their intermediate subtotals differ.

## 6. ROLLUP – Understanding the results 🔍

When interpreting the output, pay attention to rows containing `NULL`.

| Country | Medal | Meaning |
|---------|-------|---------|
| CHN | Gold | Gold medals awarded to China |
| CHN | Silver | Silver medals awarded to China |
| CHN | NULL | All medals awarded to China |
| NULL | NULL | Grand total |

For example, if the Country column contains `China` and the Medal column contains `NULL`, the row represents the total number of medals awarded to China across all medal types.

A row with `NULL` in both Country and Medal represents the grand total.

**Important:** `ROLLUP (Country, Medal)` does not generate Medal-level subtotals because Country is the first grouping column.

What if you also want Medal-level totals? Use `CUBE`.

## 7. Enter CUBE 🎲

`CUBE` is similar to `ROLLUP`, but it is not hierarchical.

Instead, it generates **all possible combinations of group-level aggregations**, including the grand total.

Example:

```sql
SELECT
    Country,
    Medal,
    COUNT(*) AS Awards
FROM Summer_Medals
GROUP BY CUBE (Country, Medal);
```

This generates:

- Country- and Medal-level totals.
- Country-level totals.
- Medal-level totals.
- Grand total.

Unlike `ROLLUP`, `CUBE` includes both Country-level and Medal-level subtotals.

## 8. CUBE – Understanding the results 🔍

The `NULL` values help identify the different aggregation levels.

| Country | Medal | Meaning |
|---------|-------|---------|
| CHN | Gold | Gold medals awarded to China |
| CHN | Silver | Silver medals awarded to China |
| CHN | NULL | All medals awarded to China |
| NULL | Gold | Gold medals awarded across all countries |
| NULL | Silver | Silver medals awarded across all countries |
| NULL | NULL | Grand total |

For example:

- `Country = NULL` and `Medal = Gold` represents the total gold medals awarded across all countries.
- `Country = NULL` and `Medal = NULL` represents the grand total.

**Key concept:** `CUBE` generates every possible grouping combination.

## 9. ROLLUP vs. CUBE ⚖️

When should you use `ROLLUP` or `CUBE`?

Consider a company's quarterly sales data for the first two quarters of 2008 and 2009.

### Using ROLLUP

```sql
GROUP BY ROLLUP (Year, Quarter)
```

This generates:

- Year- and Quarter-level sales.
- Year-level totals (first-half sales for each year).
- Grand total across both years.

This makes sense because Quarter is part of a Year hierarchy.

### Using CUBE

```sql
GROUP BY CUBE (Year, Quarter)
```

This generates all the above, plus:

- Quarter-level sales regardless of year.

For example, it calculates total sales for Q1 across both 2008 and 2009.

This additional aggregation may not be meaningful when comparing quarterly sales across different years.

### Comparison table

| Feature | ROLLUP | CUBE |
|---------|--------|------|
| Group-level totals | Yes | Yes |
| Grand total | Yes | Yes |
| Hierarchical aggregations | Yes | No |
| All possible combinations | No | Yes |
| Best used for | Hierarchical data | Multiple grouping combinations |

### When to use each

- **Use ROLLUP** when working with hierarchical data, such as Year → Quarter → Month → Day.
- **Use CUBE** when you need all possible group-level aggregations across multiple dimensions.

## 10. Let's practice! 🚀

`ROLLUP` and `CUBE` allow you to generate multiple group-level aggregations in a concise SQL query.

Both are generalized by another `GROUP BY` subclause called `GROUPING SETS`.

For now, focus on practicing `ROLLUP` and `CUBE` through the exercises.

---

## 📌 Key Takeaways

| Concept | Description |
|---------|-------------|
| `ROLLUP` | Generates hierarchical subtotals and a grand total. |
| `CUBE` | Generates all possible grouping combinations and a grand total. |
| `GROUP BY` | Groups records based on specified columns. |
| `NULL` in subtotal rows | Indicates that a grouping column has been aggregated away. |
| Grand total | The aggregation across all records. |
| `GROUPING SETS` | A more flexible way to specify multiple grouping combinations. |

### Quick memory aid

- `ROLLUP` = Hierarchical totals ⬆️
- `CUBE` = All possible totals 🎲
