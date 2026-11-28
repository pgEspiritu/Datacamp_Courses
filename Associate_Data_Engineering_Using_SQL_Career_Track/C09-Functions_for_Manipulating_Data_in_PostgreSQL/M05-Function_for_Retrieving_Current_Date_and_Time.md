
# Functions for Retrieving Current Date and Time

## 📖 Overview

PostgreSQL provides several built-in functions for retrieving the current date and time. These functions allow us to work with current timestamp values at different levels of precision.

They are useful for:
- Recording transaction dates and times.
- Monitoring when records are created or updated.
- Calculating deadlines and expiration dates.
- Performing date and time arithmetic using the current timestamp.

## 📚 Topics Covered

1. Retrieving the current timestamp using `NOW()`.
2. Casting timestamps into different data types.
3. Using `CURRENT_TIMESTAMP`.
4. Specifying timestamp precision.
5. Retrieving the current date using `CURRENT_DATE`.
6. Retrieving the current time using `CURRENT_TIME`.

## 🕒 Retrieving the Current Timestamp

### 1. Using `NOW()`

The `NOW()` function retrieves the current date and time as a timestamp with time zone (`TIMESTAMPTZ`).

It provides microsecond precision.

**Syntax:**

```sql
NOW()
```

**Example:**

```sql
SELECT NOW();
```

The result includes the current date, time, and time zone information.

### 2. Casting the Current Timestamp

Sometimes, we need the current timestamp without time zone information.

PostgreSQL allows us to convert one data type into another through **casting**.

There are two common ways to perform casting:

#### A. Using the Double Colon Operator (`::`)

This is PostgreSQL's shorthand casting syntax.

```sql
SELECT NOW()::TIMESTAMP;
```

- `NOW()` – Retrieves the current timestamp with time zone.
- `::TIMESTAMP` – Converts the result into a timestamp without time zone.

#### B. Using the `CAST()` Function

The standard SQL alternative is the `CAST()` function.

```sql
SELECT CAST(NOW() AS TIMESTAMP);
```

Both approaches convert the timestamp returned by `NOW()` into a `TIMESTAMP` without time zone.

**Comparison:**

| Method | Syntax | Description |
|---|---|---|
| Double colon | `NOW()::TIMESTAMP` | PostgreSQL-specific shorthand |
| CAST function | `CAST(NOW() AS TIMESTAMP)` | Standard SQL casting syntax |

> 💡 Casting allows us to retrieve or represent a database value using a different data type.

## 🕰️ Retrieving the Current Timestamp Using `CURRENT_TIMESTAMP`

PostgreSQL also provides the `CURRENT_TIMESTAMP` function.

It returns the same type of value as `NOW()`, which is a timestamp with time zone.

**Syntax:**

```sql
CURRENT_TIMESTAMP
```

**Example:**

```sql
SELECT CURRENT_TIMESTAMP;
```

For most practical purposes, `NOW()` and `CURRENT_TIMESTAMP` can be used interchangeably.

### Specifying Timestamp Precision

One difference is that `CURRENT_TIMESTAMP` allows us to specify the precision of fractional seconds.

**Syntax:**

```sql
CURRENT_TIMESTAMP(precision)
```

Example:

```sql
SELECT CURRENT_TIMESTAMP(2);
```

The precision parameter controls the number of fractional-second digits in the result.

| Precision | Example |
|---:|---|
| 0 | `2026-11-28 10:30:15+08` |
| 1 | `2026-11-28 10:30:15.3+08` |
| 2 | `2026-11-28 10:30:15.34+08` |
| 3 | `2026-11-28 10:30:15.345+08` |

The fractional seconds are rounded to the specified precision.

## 📅 Current Date and Time

Sometimes, we do not need the complete timestamp. PostgreSQL provides separate functions for retrieving only the current date or time.

### 1. Using `CURRENT_DATE`

The `CURRENT_DATE` function retrieves the current date without the time component.

**Syntax:**

```sql
CURRENT_DATE
```

**Example:**

```sql
SELECT CURRENT_DATE;
```

**Example result:** `2026-11-28`

### 2. Using `CURRENT_TIME`

The `CURRENT_TIME` function retrieves the current time with time zone information, without the date component.

**Syntax:**

```sql
CURRENT_TIME
```

**Example:**

```sql
SELECT CURRENT_TIME;
```

**Example result:** `10:30:15.123456+08`

## 📊 Comparison of Date and Time Functions

| Function | Returned Value | Description |
|---|---|---|
| `NOW()` | `TIMESTAMPTZ` | Current date and time with time zone |
| `CURRENT_TIMESTAMP` | `TIMESTAMPTZ` | Current date and time with time zone |
| `CURRENT_TIMESTAMP(n)` | `TIMESTAMPTZ` | Current timestamp with specified fractional-second precision |
| `CURRENT_DATE` | `DATE` | Current date only |
| `CURRENT_TIME` | `TIMETZ` | Current time with time zone |
| `NOW()::TIMESTAMP` | `TIMESTAMP` | Current timestamp without time zone |
| `CAST(NOW() AS TIMESTAMP)` | `TIMESTAMP` | Current timestamp without time zone |

## 💡 Key Takeaways

- Use `NOW()` to retrieve the current date and time with time zone information.
- Use `CURRENT_TIMESTAMP` as an alternative to `NOW()`.
- Use `CURRENT_TIMESTAMP(precision)` to specify the number of fractional-second digits.
- Use `::` or `CAST()` to convert a value into another data type.
- Use `CURRENT_DATE` when you only need the current date.
- Use `CURRENT_TIME` when you only need the current time with time zone information.
- Choose the appropriate function depending on the date, time, and precision requirements of your query.

> ⚠️ **Important PostgreSQL Behavior:** `NOW()` and `CURRENT_TIMESTAMP` return the transaction start time, not a continuously changing clock value. Multiple calls within the same transaction return the same timestamp.

## 🧪 Practice

The next exercises will provide hands-on experience retrieving the current timestamp and performing arithmetic operations using current date and time values.
