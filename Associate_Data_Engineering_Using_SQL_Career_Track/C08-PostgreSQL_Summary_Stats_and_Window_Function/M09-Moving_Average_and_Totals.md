
# 📊 Moving Averages and Totals

## 1. 📈 Moving Averages and Totals

- One of the most common applications of **aggregate window functions with frames** is calculating:
  - 📊 Moving averages
  - ➕ Moving totals
- These calculations help analyze trends and performance over a specific number of periods.

## 2. 📖 Overview

- **Moving Average**
  - The average of the last `n` periods of a column's values.
  - Used across various industries to identify momentum, trends, and patterns.
  - **Example: Sales**
    - A 10-day moving average calculates the average number of units sold per day over the last 10 days.
    - If a day's sales exceed the moving average, it may indicate an upward trend in sales for the following days.
  - **Purpose:**
    - 📈 Identify trends and momentum.
    - 📉 Reduce the effects of seasonality and normal fluctuations in daily sales.

- **Moving Total**
  - The sum of the last `n` periods of a column's values.
  - Used to evaluate performance over recent periods.
  - **Example: Olympic Medals**
    - Calculate the total gold medals earned across the last three Olympic Games.
    - A decreasing moving total may indicate declining performance, while an increasing total may indicate improving performance.
  - **Purpose:**
    - ➕ Monitor cumulative performance over recent periods.
    - 📊 Identify increases or decreases in performance.

## 3. 🗂️ Source Table

- The example uses a source table containing the **number of gold medals awarded to the United States after 1980**.
- The data will be used to demonstrate how to calculate moving averages and moving totals using SQL window functions.

## 4. 📈 Moving Average

- **Objective:** Calculate the 3-year moving average of gold medals earned.
- The calculation considers:
  - The current row.
  - The previous two rows.
- **Window Frame:**
  - Starts two rows before the current row.
  - Ends at the current row.
  - Uses three rows as input for the `AVG()` function.

- **How it works:**
  - **First row:** The moving average is equal to the first row's value because there are no previous values.
  - **Second row:** The average of the first and second rows.
  - **Third row:** The average of the first three rows.
  - **Subsequent rows:** The average of the current row and the previous two rows.

- **SQL Concept:**
  - Use `AVG()` as an aggregate window function.
  - Define the window frame using `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`.

```sql
AVG(gold_medals) OVER (
    ORDER BY year
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

## 5. ➕ Moving Total

- A moving total follows the same concept as a moving average, but instead of using `AVG()`, it uses the `SUM()` function.
- **Window Frame:**
  - Starts two rows before the current row.
  - Ends at the current row.
  - Considers the current row and the previous two rows.

- **How it works:**
  - **First row:** The moving total is equal to the first row's value.
  - **Second row:** The sum of the first and second rows.
  - **Third row:** The sum of the first three rows.
  - **Subsequent rows:** The sum of the current row and the previous two rows.

- **SQL Concept:**
  - Use `SUM()` as an aggregate window function.
  - Apply the same window frame used for the moving average.

```sql
SUM(gold_medals) OVER (
    ORDER BY year
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

## 6. ⚖️ ROWS vs. RANGE

- The `LAST_VALUE()` function uses a frame subclause that starts with `RANGE BETWEEN`, while previous examples commonly use `ROWS BETWEEN`.
- Both define window frames, but they handle duplicate values in the `ORDER BY` column differently.

- **ROWS BETWEEN**
  - Treats each row as an individual entity.
  - Calculates results based on the physical position of rows within the window.
  - Duplicate values in the `ORDER BY` column are still treated as separate rows.

- **RANGE BETWEEN**
  - Treats rows with duplicate values in the `ORDER BY` column as a single group or peer group.
  - Rows with the same ordering value are considered together when calculating the window result.
  - Their aggregate calculation can produce the same result for each duplicate row.

- **Example: Running Totals**
  - Consider a table containing the number of medals earned per year.
  - Two columns calculate running totals:
    - `Rows_RT`: Uses `ROWS` to define its window frame.
    - `Range_RT`: Uses `RANGE` to define its window frame.

  - **Rows_RT**
    - Calculates the running total row by row.
    - Each row is processed individually, even when duplicate values exist in the `ORDER BY` column.

  - **Range_RT**
    - Groups rows with duplicate `ORDER BY` values.
    - Calculates the aggregate for the peer group before displaying the result for each duplicate row.

- **Key Difference:**

| Feature | ROWS BETWEEN | RANGE BETWEEN |
|---|---|---|
| Basis | Physical row positions | Logical value ranges |
| Duplicate ORDER BY values | Treated individually | Treated as a peer group |
| Calculation | Row-by-row | Considers matching ORDER BY values together |
| Practical usage | Most commonly used | Less commonly used |

- 💡 **Important Takeaway:**
  - Both approaches can arrive at the same final cumulative sum, but the intermediate calculations may differ.
  - In practice, `ROWS BETWEEN` is almost always preferred over `RANGE BETWEEN` for typical moving calculations and running totals.

## 7. 🧪 Let's Practice!

- Practice writing SQL queries to calculate:
  - 📈 Moving averages using `AVG()`.
  - ➕ Moving totals using `SUM()`.
  - 🪟 Window frames using `ROWS BETWEEN`.
  - ⚖️ The differences between `ROWS BETWEEN` and `RANGE BETWEEN`.

---

## 🔑 Key Takeaways

- **Moving Average:** Uses `AVG()` to calculate the average of the current and previous `n` periods.
- **Moving Total:** Uses `SUM()` to calculate the sum of the current and previous `n` periods.
- **ROWS BETWEEN:** Defines a window frame based on physical row positions.
- **RANGE BETWEEN:** Defines a window frame based on logical ordering values and groups duplicate ordering values.
- **Common SQL Pattern:**

```sql
-- Moving Average
AVG(column_name) OVER (
    ORDER BY date_column
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)

-- Moving Total
SUM(column_name) OVER (
    ORDER BY date_column
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

- 💡 **Remember:** Changing `2 PRECEDING` changes the number of previous rows included in the moving calculation. The current row is also included.
