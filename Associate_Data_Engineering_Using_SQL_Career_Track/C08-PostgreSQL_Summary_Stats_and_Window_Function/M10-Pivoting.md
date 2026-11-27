
# 🔄 Pivoting in SQL

## 1. 🔄 Pivoting

- Window functions provide information that cannot be obtained using `GROUP BY`, but they do not fundamentally change the structure of the query results.
- Pivoting allows you to transform ranking data from a **vertical structure into a horizontal structure**, making information easier to scan and compare.
- **Purpose:**
  - Reshape tables for easier data interpretation.
  - Improve readability of reports.
  - Organize data for visualization and analysis.

## 2. 📊 Transforming Tables

- **Pivoting** transforms a table by converting the unique values of one column into separate columns.
- **Example:**
  - The original table contains gold medals awarded to three countries during the 2008 and 2012 Olympic Games.
  - When the table is pivoted by `Year`:
    - The unique values `2008` and `2012` become separate columns.
    - The corresponding values are automatically placed in the reshaped table.

- **Before Pivoting:**
  - Data is organized vertically.
  - Each row represents a country and its corresponding year and awards.

- **After Pivoting:**
  - Data is organized horizontally.
  - Each year becomes a separate column.
  - Countries remain as rows.

- **Advantages of Pivoting:**
  - Easier comparison across years.
  - Improved readability.
  - More organized reporting.
  - Particularly useful when pivoting chronologically ordered columns.

## 3. 🛠️ Introducing CROSSTAB

- SQL provides the `CROSSTAB` function to transform rows into columns.
- `CROSSTAB` allows you to pivot a table based on a specific column.

### Step 1: Create the Extension

- Before using `CROSSTAB`, execute the `CREATE EXTENSION` statement.
- The `tablefunc` extension contains the `CROSSTAB` function.
- SQL statement:

```sql
CREATE EXTENSION IF NOT EXISTS tablefunc;
```

### Step 2: Define the Source Query

- Place the source query inside two pairs of dollar signs (`$$`).
- The source query provides the data that will be transformed.

### Step 3: Define the New Table Structure

- Inside the parentheses following `AS ct`, specify the column names and their data types.
- The new table structure consists of:
  - The unpivoted column, which remains as the row identifier.
  - The unique values of the pivoted column, which become new columns.

- **General Syntax:**

```sql
CREATE EXTENSION IF NOT EXISTS tablefunc;

SELECT *
FROM CROSSTAB(
    $$
    SELECT
        row_identifier,
        category,
        value
    FROM source_table
    ORDER BY 1, 2
    $$
) AS ct (
    row_identifier data_type,
    category_1 data_type,
    category_2 data_type
);
```

## 4. 💻 CROSSTAB Query Example

- The original query generates a table containing gold medal awards for three countries in the 2008 and 2012 Olympic Games.

- **Process:**
  1. Execute the `CREATE EXTENSION` statement.
  2. Place the original source query between the two dollar sign pairs (`$$`).
  3. Use `CROSSTAB` to pivot the table by `Year`.
  4. Define the output columns and their corresponding data types.

- **Pivot Configuration:**
  - Pivoted column: `Year`
  - Values column: `Awards`
  - Unpivoted column: `Country`
  - New columns: `2008` and `2012`

- The resulting table contains:
  - `Country` as the row identifier.
  - `2008` as the first pivoted column.
  - `2012` as the second pivoted column.

- **Important:** The output column definitions must match the expected structure and data types of the pivoted result.

## 5. 🏅 Source Query: Ranking Countries' Medals

- Pivoting can also be combined with window functions.
- The example uses a query that calculates the gold medal rankings of three countries during the 2004, 2008, and 2012 Olympic Games.

- **Query Process:**
  1. A CTE counts the gold medals awarded to three countries.
  2. The data is filtered for the 2004, 2008, and 2012 Olympic Games.
  3. Each country's ranking is calculated based on the number of gold medals earned during each Olympic Games.
  4. The `RANK()` window function determines the rankings.
  5. The `RANK()` result is cast to an integer to establish the data type of the pivoted columns.

- **Key SQL Functions:**
  - `COUNT()` – Counts the gold medals earned.
  - `RANK()` – Determines each country's ranking.
  - `CAST()` – Converts the ranking result into an integer.
  - `PARTITION BY` – Separates rankings for each Olympic Games.

### 💡 Important Observation

- Rankings reset after each Olympic Games.
- Each year's ranking is calculated independently.
- The results can be made easier to interpret by pivoting the table by year.

## 6. 📋 Source Result

- The source query produces rankings for each country across the 2004, 2008, and 2012 Olympic Games.
- The rankings are calculated independently for each Olympic Games.
- However, the results are still arranged vertically, making comparisons across years less convenient.

- **Objective:** Transform the ranking results into a horizontal table using `CROSSTAB`.

## 7. 🔄 Pivot Query: Combining CROSSTAB and Window Functions

- To pivot the ranking results:
  1. Replace the ellipsis (`...`) inside the `CROSSTAB` function with the source query.
  2. Place the source query between the two dollar sign pairs (`$$`).
  3. Define the pivoted table's column names and data types.
  4. Specify the columns according to the pivot configuration.

- **Pivot Configuration:**
  - Pivoted column: `Year`
  - Values column: `Awards` (containing the rankings)
  - Unpivoted column: `Country`
  - New columns:
    - `2004`
    - `2008`
    - `2012`

- **Important:**
  - List the unique year values in the correct chronological order.
  - Ensure the output column names and data types match the pivoted results.

## 8. 📊 Pivot Result

- The final result displays each country's rankings in a horizontal structure.
- Each country occupies one row.
- Each Olympic Games occupies a separate column:
  - `2004`
  - `2008`
  - `2012`

- **Benefits:**
  - Rankings are easier to scan.
  - Comparisons between countries are more convenient.
  - Changes in rankings across Olympic Games are easier to identify.
  - The resulting table is more suitable for reporting and visualization.

## 9. 🧪 Let's Practice!

- Practice reshaping SQL tables using `CROSSTAB`.
- Apply pivoting to different datasets.
- Combine pivoting with window functions such as:
  - `RANK()`
  - `ROW_NUMBER()`
  - `DENSE_RANK()`

- **Practical Applications:**
  - 📊 Preparing data for visualization.
  - 📑 Creating summary reports.
  - 📈 Comparing performance across years.
  - 🏅 Presenting rankings across different Olympic Games.

---

## 🔑 Key Takeaways

- **Pivoting** transforms vertical data into horizontal data by converting unique column values into separate columns.
- **`CROSSTAB()`** is a PostgreSQL function provided by the `tablefunc` extension.
- **`CREATE EXTENSION`** makes additional SQL functions available.
- **`$$ ... $$`** encloses the source query passed to `CROSSTAB()`.
- **`AS ct (...)`** defines the resulting pivoted table's column names and data types.
- **Unpivoted column** remains the row identifier.
- **Pivoted column** provides the unique values that become new columns.
- **Window functions** such as `RANK()` can be combined with pivoting to create more readable reports.

### 🧠 Remember

| SQL Component | Purpose |
|---|---|
| `CREATE EXTENSION tablefunc` | Enables the `CROSSTAB()` function |
| `CROSSTAB()` | Converts rows into columns |
| `$$ ... $$` | Contains the source query |
| `AS ct (...)` | Defines the output table structure |
| `RANK()` | Calculates rankings |
| `CAST()` | Converts a value into a specified data type |

💡 **Core Concept:** Use window functions to calculate rankings and other analytical metrics, then use `CROSSTAB()` to reshape the results into a horizontal structure for easier reporting and visualization.
