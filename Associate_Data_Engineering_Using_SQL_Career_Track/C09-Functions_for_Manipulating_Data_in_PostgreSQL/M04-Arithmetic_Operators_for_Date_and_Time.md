
# Overview of Basic Arithmetic Operators for Date and Time

## 📖 Overview

PostgreSQL allows us to perform arithmetic operations on date and time data types. These operations are useful for data cleansing, transformation, and calculating time periods.

This chapter introduces built-in date and time functions and operators that help manipulate date and time values.

## 📚 Topics Covered

1. **Adding and subtracting date and time values**
   - Understand how PostgreSQL handles arithmetic operations involving different date and time data types.
   - Learn how the returned data type varies depending on the operation.

2. **Retrieving the current date and time**
   - Use built-in functions to retrieve the current date and time.

3. **Calculating time periods with `AGE()`**
   - Calculate the difference between two timestamps.
   - Returns an `INTERVAL` value.

4. **Extracting and manipulating timestamp values**
   - Use `EXTRACT()`, `DATE_PART()`, and `DATE_TRUNC()` to retrieve or manipulate specific parts of date and time values.

## ➕ Adding and Subtracting Date / Time Data

PostgreSQL supports basic arithmetic operations on date and time values. However, the returned value depends on the data types involved.

### 1. Subtracting Dates

Subtracting one `DATE` value from another returns an integer representing the number of days between the two dates.

```sql
SELECT DATE '2026-11-28' - DATE '2026-11-25';
```

**Result:** `3`

### 2. Adding Integers to Dates

You can add an integer to a `DATE` value. PostgreSQL interprets the integer as a number of days.

```sql
SELECT DATE '2026-11-25' + 3;
```

**Result:** `2026-11-28`

### 3. Adding and Subtracting Timestamps

When performing arithmetic operations on `TIMESTAMP` values, PostgreSQL can return an `INTERVAL` rather than an integer.

An `INTERVAL` represents a period of time.

## ⏳ Calculating Time Periods with `AGE()`

The `AGE()` function calculates the difference between two timestamp values.

**Syntax:**

```sql
AGE(timestamp1, timestamp2)
```

- Accepts two timestamp arguments.
- Subtracts the second timestamp from the first timestamp.
- Returns the result as an `INTERVAL`.

Example:

```sql
SELECT AGE(
    TIMESTAMP '2026-11-28',
    TIMESTAMP '2026-11-25'
);
```

**Result:** `3 days`

> 💡 The `AGE()` function is useful for calculating elapsed time between dates, such as determining how long a customer has been registered.

## 🎬 Why Use the DVD Rental Database?

The course uses the Sakila database, a sample database representing a fictional DVD rental store.

Although the dataset is based on an older example, it remains useful for learning relational database concepts and practicing date and time functions.

The `AGE()` function can demonstrate how to calculate the time elapsed since historical dates in the database.

## ⏱️ Date / Time Arithmetic Using `INTERVAL`

An `INTERVAL` represents a duration or period of time. It is particularly useful for relative date and time calculations.

For example, you can calculate an expected return date by adding three days to a rental date.

```sql
SELECT
    rental_date,
    rental_date + INTERVAL '3 days' AS expected_return
FROM rental;
```

### Multiplication and Division with Intervals

PostgreSQL also supports multiplication and division of `INTERVAL` values.

This is useful when working with relative time periods, especially when performing calculations involving timestamps.

For example, adding 21 days to a timestamp:

```sql
SELECT
    TIMESTAMP '2026-11-25 10:00:00'
    + INTERVAL '7 days' * 3;
```

**Result:** `2026-12-16 10:00:00`

Unlike adding an integer directly to a `DATE`, working with timestamps requires an `INTERVAL` to represent a duration such as days, hours, or minutes.

## 💡 Key Takeaways

- Subtracting two `DATE` values returns an integer representing the number of days between them.
- Adding an integer to a `DATE` adds that number of days.
- Arithmetic involving timestamps can return an `INTERVAL`.
- `AGE()` calculates the difference between two timestamps and returns an `INTERVAL`.
- `INTERVAL` is useful for relative date and time calculations.
- PostgreSQL supports multiplication and division of intervals.
- The next topics cover retrieving the current date and time and using `EXTRACT()`, `DATE_PART()`, and `DATE_TRUNC()` to work with timestamp values.

## 🧪 Practice

The next exercises will focus on performing basic arithmetic operations on date and time values.
