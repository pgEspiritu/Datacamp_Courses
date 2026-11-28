
# Date and time data types

## 📖 Overview

Date and time data types are essential when preparing, analyzing, and extracting data for machine learning and data science.

PostgreSQL provides several data types for storing date and time information, including:

- `TIMESTAMP`
- `DATE`
- `TIME`
- `INTERVAL`

Each data type serves a different purpose depending on whether you need to store a complete date and time, only a date, only a time, or a period of time.

## 1. 🕒 TIMESTAMP data types

The `TIMESTAMP` data type stores both a date and a time value.

### Key characteristics

- Stores both date and time information.
- Supports microsecond precision.
- Useful for recording an exact point in time, such as when a payment was made or when a database record was last updated.
- PostgreSQL uses the ISO 8601 date format.

### ISO 8601 format

The date portion follows this format:

```text
YYYY-MM-DD
```

Where:
- `YYYY` – Four-digit year.
- `MM` – Two-digit month.
- `DD` – Two-digit day.

A timestamp also includes the time component:

```text
YYYY-MM-DD HH:MI:SS
```

Example:

```text
2026-11-28 13:49:25
```

The `payment` table in the Sakila database contains examples of timestamp values that record when payments were made.

**Remember:** Although `TIMESTAMP` supports microsecond precision, displayed values may show only seconds depending on the stored value and query output.

## 2. 📅 DATE and TIME data types

When you only need to store a specific part of a timestamp, PostgreSQL provides the `DATE` and `TIME` data types.

| Data Type | Description | Example |
|---|---|---|
| `DATE` | Stores a date without a time of day. | `2026-11-28` |
| `TIME` | Stores a time of day without a date. | `13:49:25` |

### DATE

- Stores the year, month, and day.
- Does not include the time of day.
- Example: `2026-11-28`

The `create_date` column in the Sakila database's `customer` table is an example of a `DATE` type.

### TIME

- Stores the time of day.
- Does not include a date.
- Example: `13:49:25`

**Remember:** Use `DATE` when only the calendar date matters and `TIME` when only the time of day matters.

## 3. ⏳ INTERVAL data types

The `INTERVAL` data type stores a period or duration of time.

It can represent:
- Years
- Months
- Days
- Hours
- Minutes
- Seconds

Example:

```sql
INTERVAL '4 days'
```

### Using INTERVAL for date and time arithmetic

`INTERVAL` is useful when performing calculations involving date and time columns.

For example, to calculate an expected return date based on a three-day rental duration:

```sql
SELECT
    rental_date,
    rental_date + INTERVAL '3 days' AS expected_return_date
FROM rental;
```

### Explanation

- `rental_date` – The date and time when the rental began.
- `INTERVAL '3 days'` – Represents a duration of three days.
- `rental_date + INTERVAL '3 days'` – Adds three days to the original rental date and time.

This allows PostgreSQL to calculate an expected return date automatically.

## 4. 🔍 Looking at date and time types

We can use the `INFORMATION_SCHEMA.COLUMNS` view to inspect the data types of date and time columns.

For example, to examine the `rental_date` column in the `rental` table:

```sql
SELECT
    column_name,
    data_type
FROM INFORMATION_SCHEMA.COLUMNS
WHERE
    table_name = 'rental'
    AND column_name = 'rental_date';
```

The result identifies `rental_date` as a `timestamp without time zone`.

### TIMESTAMP with and without time zone

PostgreSQL supports timestamp and time values both with and without time zone information.

| Data Type | Description |
|---|---|
| `TIMESTAMP WITHOUT TIME ZONE` | Stores date and time values without time zone information. |
| `TIMESTAMP WITH TIME ZONE` (`TIMESTAMPTZ`) | Stores a timestamp with time zone awareness; PostgreSQL normalizes the value internally and displays it according to the session time zone. |

**Important notes:**

- `TIMESTAMP WITHOUT TIME ZONE` is the default when using `TIMESTAMP` without specifying a time zone.
- PostgreSQL also supports `TIME WITH TIME ZONE` and `TIME WITHOUT TIME ZONE`.
- Most of the time, you will encounter timestamps without time zone information in database tables.

## 5. 💡 Key Takeaways

| Data Type | What It Stores | Common Use |
|---|---|---|
| `TIMESTAMP` | Date and time | Recording payments and updates |
| `DATE` | Date only | Customer creation dates |
| `TIME` | Time only | Recording a time of day |
| `INTERVAL` | Period or duration | Calculating rental return dates |

### Quick reminders

- Use `TIMESTAMP` when both date and time are needed.
- Use `DATE` when only the date is relevant.
- Use `TIME` when only the time of day is needed.
- Use `INTERVAL` when representing durations or performing date and time arithmetic.
- Use `INFORMATION_SCHEMA.COLUMNS` to inspect the data types of table columns.

## 6. 🚀 Let's Practice!

Now it's time to apply what you've learned about PostgreSQL date and time data types through the exercises.
