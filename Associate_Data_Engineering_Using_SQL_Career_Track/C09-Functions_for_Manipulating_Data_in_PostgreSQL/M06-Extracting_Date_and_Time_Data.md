
# Extracting and Transforming Date / Time Data

## 📖 Overview

PostgreSQL provides built-in functions that allow us to extract, manipulate, and transform timestamp and interval values.

These functions are useful when preparing date and time data for analysis, reporting, and data aggregation.

For example, instead of analyzing transactions using their complete timestamps, we may want to group them by year, month, or quarter.

This chapter introduces three important functions:

- `EXTRACT()` – Retrieves a specific sub-field from a date, timestamp, time, or interval.
- `DATE_PART()` – Performs a similar operation to `EXTRACT()` by retrieving a specific date or time component.
- `DATE_TRUNC()` – Truncates a timestamp or interval to a specified level of precision.

## 📚 Topics Covered

1. Extracting and transforming date and time data.
2. Extracting sub-fields using `EXTRACT()` and `DATE_PART()`.
3. Aggregating data using extracted date components.
4. Truncating timestamps using `DATE_TRUNC()`.

## 🔍 Extracting and Transforming Date / Time Data

Sometimes, the complete precision of a timestamp is unnecessary for analysis.

For example, a transaction timestamp might contain:

```text
2026-11-28 14:35:42
```

However, for reporting or trend analysis, we may only need:
- Year: `2026`
- Month: `11`
- Quarter: `4`
- Day: `28`

PostgreSQL provides `EXTRACT()` and `DATE_PART()` to retrieve these individual components.

## 📅 Extracting Sub-fields Using `EXTRACT()` and `DATE_PART()`

Both functions retrieve specific components from a date, time, timestamp, or interval value.

### 1. Using `EXTRACT()`

**Syntax:**

```sql
EXTRACT(field FROM source)
```

- `field` – Specifies the date or time component to retrieve.
- `source` – The date, timestamp, time, or interval value.

**Example:**

```sql
SELECT
    EXTRACT(YEAR FROM TIMESTAMP '2026-11-28 14:35:42') AS year,
    EXTRACT(MONTH FROM TIMESTAMP '2026-11-28 14:35:42') AS month,
    EXTRACT(QUARTER FROM TIMESTAMP '2026-11-28 14:35:42') AS quarter;
```

**Result:**

| year | month | quarter |
|---:|---:|---:|
| 2026 | 11 | 4 |

### 2. Using `DATE_PART()`

**Syntax:**

```sql
DATE_PART('field', source)
```

- `field` – A string specifying the date or time component.
- `source` – The date, timestamp, time, or interval value.

**Example:**

```sql
SELECT
    DATE_PART('year', TIMESTAMP '2026-11-28 14:35:42') AS year,
    DATE_PART('month', TIMESTAMP '2026-11-28 14:35:42') AS month,
    DATE_PART('quarter', TIMESTAMP '2026-11-28 14:35:42') AS quarter;
```

Both `EXTRACT()` and `DATE_PART()` produce equivalent results for these fields.

### 📊 Common Date and Time Fields

| Field | Description |
|---|---|
| `YEAR` | Year component |
| `MONTH` | Month component |
| `QUARTER` | Quarter of the year (1–4) |
| `DAY` | Day of the month |
| `WEEK` | ISO week number |
| `DOW` | Day of the week (Sunday = 0, Saturday = 6) |
| `ISODOW` | ISO day of the week (Monday = 1, Sunday = 7) |
| `HOUR` | Hour component |
| `MINUTE` | Minute component |
| `SECOND` | Second component |

> 💡 **Remember:** `EXTRACT()` uses the `field FROM source` syntax, while `DATE_PART()` uses two arguments separated by a comma, with the field specified as a string.

## 💰 Extracting Sub-fields from Timestamp Data

In the DVD Rental database, each customer payment has a corresponding record in the `payment` table.

The `payment_date` column stores the timestamp of each transaction, while the `amount` column stores the payment amount.

For reporting and trend analysis, we may want to aggregate payment amounts by year and quarter instead of examining every individual transaction.

### Example: Calculate Revenue by Quarter and Year

```sql
SELECT
    EXTRACT(QUARTER FROM payment_date) AS quarter,
    EXTRACT(YEAR FROM payment_date) AS year,
    SUM(amount) AS total_revenue
FROM payment
GROUP BY 1, 2
ORDER BY 2, 1;
```

### 🔍 Explanation

- `EXTRACT(QUARTER FROM payment_date)` – Retrieves the quarter of each payment.
- `EXTRACT(YEAR FROM payment_date)` – Retrieves the year of each payment.
- `SUM(amount)` – Calculates the total revenue.
- `GROUP BY 1, 2` – Groups the results using the first and second expressions in the `SELECT` clause.
- `ORDER BY 2, 1` – Sorts the results by year and then quarter.

### Understanding Numeric References in GROUP BY

PostgreSQL allows us to use the position of a column or expression in the `SELECT` clause instead of repeating the entire expression.

For example:

```sql
GROUP BY 1, 2
```

This is equivalent to:

```sql
GROUP BY
    EXTRACT(QUARTER FROM payment_date),
    EXTRACT(YEAR FROM payment_date)
```

This technique is useful when working with calculated columns and functions.

## ✂️ Truncating Timestamps Using `DATE_TRUNC()`

The `DATE_TRUNC()` function truncates a timestamp or interval to a specified level of precision.

Unlike `EXTRACT()` and `DATE_PART()`, which return numeric values, `DATE_TRUNC()` returns a timestamp or interval.

**Syntax:**

```sql
DATE_TRUNC('field', source)
```

- `field` – Specifies the level of precision to retain.
- `source` – The timestamp or interval value to truncate.

### 1. Truncating by Year

```sql
SELECT DATE_TRUNC('year', TIMESTAMP '2026-11-28 14:35:42');
```

**Result:**

```text
2026-01-01 00:00:00
```

The timestamp is truncated to the beginning of the year.

### 2. Truncating by Month

```sql
SELECT DATE_TRUNC('month', TIMESTAMP '2026-11-28 14:35:42');
```

**Result:**

```text
2026-11-01 00:00:00
```

The timestamp is truncated to the beginning of the month.

### 📊 Common DATE_TRUNC() Precision Values

| Precision | Resulting Timestamp |
|---|---|
| `year` | Beginning of the year |
| `quarter` | Beginning of the quarter |
| `month` | Beginning of the month |
| `week` | Beginning of the week (Monday) |
| `day` | Beginning of the day |
| `hour` | Beginning of the hour |
| `minute` | Beginning of the minute |
| `second` | Beginning of the second |

### Example: Group Payments by Month

```sql
SELECT
    DATE_TRUNC('month', payment_date) AS month,
    SUM(amount) AS total_revenue
FROM payment
GROUP BY 1
ORDER BY 1;
```

This query groups payment transactions by month and calculates the total revenue for each month.

## ⚖️ Comparison of the Three Functions

| Function | Purpose | Return Type |
|---|---|---|
| `EXTRACT()` | Retrieves a specific date or time component | Numeric |
| `DATE_PART()` | Retrieves a specific date or time component | Numeric |
| `DATE_TRUNC()` | Truncates a date or time value to a specified precision | Timestamp or interval |

### Example Comparison

Given the timestamp:

```text
2026-11-28 14:35:42
```

| Function | Expression | Result |
|---|---|---|
| `EXTRACT()` | `EXTRACT(YEAR FROM timestamp)` | `2026` |
| `DATE_PART()` | `DATE_PART('month', timestamp)` | `11` |
| `DATE_TRUNC()` | `DATE_TRUNC('month', timestamp)` | `2026-11-01 00:00:00` |

## 💡 Key Takeaways

- Use `EXTRACT()` to retrieve individual date and time components.
- Use `DATE_PART()` as an alternative to `EXTRACT()`.
- Both `EXTRACT()` and `DATE_PART()` return numeric values.
- Use `DATE_TRUNC()` to remove smaller date and time components while retaining a specified level of precision.
- `DATE_TRUNC()` returns a timestamp or interval rather than a numeric value.
- Use numeric references such as `GROUP BY 1, 2` to refer to expressions in the `SELECT` clause.
- These functions are useful for grouping, aggregating, and analyzing data by year, month, quarter, and other time periods.

## 🧪 Practice

The next exercises will provide hands-on experience using `EXTRACT()`, `DATE_PART()`, and `DATE_TRUNC()` to manipulate date and time values in PostgreSQL.
