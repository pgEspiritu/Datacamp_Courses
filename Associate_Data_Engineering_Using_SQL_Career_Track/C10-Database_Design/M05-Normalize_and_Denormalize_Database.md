
# 📚 Normalized and Denormalized Databases

## 1. Introduction

Now that we understand database normalization, let's explore **why we would want to normalize a database** and when denormalization might be more appropriate.

Database normalization and denormalization affect:
- Data redundancy and storage requirements.
- Data consistency and integrity.
- Database maintenance.
- Query complexity and performance.
- How efficiently data can be inserted, updated, and retrieved.

## 2. Back to the Bookstore Example

Consider a fictional bookstore company that records bulk book sales to stores across the United States and Canada.

We previously examined two database designs:

### ⭐ Star Schema – Denormalized Dimensions

- Dimension tables contain more descriptive information in a single table.
- Related attributes are stored together.
- Some information may be repeated across multiple records.
- Queries generally require fewer joins.

### ❄️ Snowflake Schema – Normalized Dimensions

- Dimension tables are separated into smaller related tables.
- Repeated information is stored in separate tables.
- Primary and foreign keys establish relationships.
- Queries may require more joins to retrieve the same information.

### Example Scenario

Suppose we want to determine:

**The total quantity of books written by Octavia E. Butler sold in Vancouver during the fourth quarter of 2018.**

Both schemas can answer this question, but the SQL queries will differ because their table structures are different.

## 3. Denormalized Query

In the star schema, the query requires only three joins because the fact table connects directly to three dimension tables.

Conceptually, the query follows this structure:

```sql
SELECT SUM(fs.sales_quantity)
FROM fact_booksales AS fs
INNER JOIN dim_book_star AS b
    ON fs.book_id = b.book_id
INNER JOIN dim_time_star AS t
    ON fs.time_id = t.time_id
INNER JOIN dim_store_star AS s
    ON fs.store_id = s.store_id
WHERE b.author = 'Octavia E. Butler'
    AND s.city = 'Vancouver'
    AND t.quarter = 4
    AND t.year = 2018;
```

**Note:** This is an illustrative query based on the lesson's scenario. Actual column names may differ depending on the exercise schema.

### Why Only Three Joins?

The fact table directly references the three dimension tables:

- `dim_book_star` contains book and author information.
- `dim_time_star` contains time-related information.
- `dim_store_star` contains store and location information.

Since the required information is already available in these dimension tables, there is no need to join additional tables.

## 4. Normalized Query

In the snowflake schema, the same information is distributed across more tables.

For example:

- Book information is separated from author information.
- Store information is separated from city, state, and country information.
- Time information may be separated into related calendar tables.

Consequently, retrieving the same sales information requires additional joins.

The lesson demonstrates a query with **eight INNER JOIN operations**.

### Why More Joins?

Consider the information we need:

| Required information | Possible normalized table |
|---|---|
| Sales quantity | `fact_booksales` |
| Book details | `dim_book_sf` |
| Author details | `dim_author` |
| Store details | `dim_store_sf` |
| City | `dim_city` |
| State or province | `dim_state` |
| Country | `dim_country` |
| Time details | Related time dimension tables |

Instead of retrieving everything from three dimension tables, the database must navigate several related tables.

**Important:** More joins do not automatically mean a query will be slower in every situation. Performance also depends on indexes, table sizes, database optimization, and query design. However, additional joins can increase query complexity and processing requirements.

## 5. Normalization Saves Storage Space

At first, normalization may seem like it requires more storage because it creates additional tables.

However, normalization can actually reduce storage requirements by eliminating repeated information.

### Example: Denormalized Store Table

Imagine a store dimension containing the following information:

| Store ID | City | State | Country |
|---|---|---|---|
| 1 | Brooklyn | New York | USA |
| 2 | Los Angeles | California | USA |
| 3 | San Diego | California | USA |
| 4 | Brooklyn | New York | USA |
| 5 | Toronto | Ontario | Canada |

Notice that several values are repeated:

- USA appears multiple times.
- California appears multiple times.
- New York appears multiple times.
- Brooklyn appears multiple times.

This is called **data redundancy**.

When the same information is stored repeatedly, additional storage is consumed, and maintaining consistency becomes more difficult.

### Example: Normalized Store Tables

The same information can be separated into related tables.

**CITY**

| City ID | City | State ID |
|---|---|---|
| 1 | Brooklyn | 1 |
| 2 | Los Angeles | 2 |
| 3 | San Diego | 2 |
| 4 | Toronto | 3 |

**STATE**

| State ID | State | Country ID |
|---|---|---|
| 1 | New York | 1 |
| 2 | California | 1 |
| 3 | Ontario | 2 |

**COUNTRY**

| Country ID | Country |
|---|---|
| 1 | USA |
| 2 | Canada |

Now:
- Brooklyn is stored once.
- California is stored once.
- New York is stored once.
- USA is stored once.

Instead of repeating descriptive information, tables reference one another through keys.

### Why This Saves Space

Normalization reduces the need to store duplicate strings and other repeated attributes.

Although additional tables and keys introduce some storage overhead, the reduction in repeated data can outweigh that overhead, particularly when many records share the same information.

## 6. Normalization Ensures Better Data Integrity

Another important advantage of normalization is improved **data integrity**.

Data integrity means maintaining accurate, consistent, and reliable information throughout a database.

Normalization helps achieve this in several ways.

### A. Enforces Data Consistency

Consider a situation where users enter the name of a state differently:

| Store ID | State |
|---|---|
| 1 | California |
| 2 | CA |
| 3 | Calif. |
| 4 | California |

Although these entries refer to the same state, the database treats them as different text values.

This can create problems when searching, grouping, and analyzing data.

With normalization, state information is stored in a separate table.

For example:

**STATE**

| State ID | State |
|---|---|
| 1 | California |
| 2 | New York |

The store table references the state through `state_id`.

This helps ensure that users select an existing state record instead of entering different versions of its name.

### B. Makes Data Modification Safer and Simpler

Suppose the spelling of a state needs to be corrected.

In a denormalized database, the same state name might appear in hundreds or thousands of records.

You may need to update every occurrence.

In a normalized database, you only need to update the corresponding record in the state table.

For example:

```sql
UPDATE dim_state
SET state = 'California'
WHERE state_id = 2;
```

All related records referencing `state_id = 2` will now retrieve the corrected state name through their relationship.

This reduces the risk of inconsistent updates.

### C. Makes Database Structure Easier to Extend

Normalization separates information into smaller tables based on the entities or objects they represent.

This can make database maintenance and schema modifications easier.

For example, if you need to add more information about countries, you can extend the country table without adding those attributes to every store record.

This makes the database more organized and easier to maintain.

## 7. Advantages and Disadvantages of Normalization

Normalization offers several benefits, but it also introduces trade-offs.

| Advantages | Disadvantages |
|---|---|
| Reduces data redundancy | Requires more tables |
| Can save storage space | Queries may require more joins |
| Improves data consistency | SQL queries can become more complex |
| Reduces update anomalies | Some read operations may require additional processing |
| Makes maintenance easier | Query performance may be affected by additional joins |
| Supports referential integrity | Requires careful relationship management |

### What Are Data Anomalies?

Normalization also helps prevent three common database problems:

1. **Insertion anomaly:** Difficulty adding information because another unrelated piece of information is required.
2. **Update anomaly:** The same information must be updated in multiple records, creating a risk of inconsistency.
3. **Deletion anomaly:** Deleting one record unintentionally removes other information that should have been retained.

These problems commonly occur when unrelated information is stored together in poorly designed tables.

## 8. Choosing Between Normalization and Denormalization

The decision to normalize or denormalize a database depends largely on how the database will be used.

Two important considerations are:

- How frequently will data be inserted or updated?
- How frequently will data be retrieved and analyzed?

This brings us back to OLTP and OLAP.

## 9. Remember OLTP and OLAP?

### OLTP – Online Transaction Processing

<badge color="success">Write-intensive</badge>

OLTP systems support day-to-day business operations.

Examples:
- Recording customer purchases.
- Updating product inventory.
- Processing payments.
- Registering new customers.

These systems frequently perform INSERT, UPDATE, and DELETE operations.

**Normalization is generally preferred for OLTP systems** because:

- It reduces unnecessary data duplication.
- It helps maintain consistency.
- It reduces update anomalies.
- It supports reliable transaction processing.

### OLAP – Online Analytical Processing

<badge color="info">Read-intensive</badge>

OLAP systems support reporting, analytics, and business intelligence.

Examples:
- Identifying the most profitable books.
- Analyzing quarterly sales.
- Comparing store performance.
- Examining customer purchasing patterns.

These systems frequently execute complex SELECT queries involving large amounts of data.

**Denormalization is often preferred for analytical workloads** because:

- Fewer joins may be required.
- Related descriptive information is readily available.
- Queries can be simpler.
- Read performance can improve.

### OLTP vs. OLAP Comparison

| Feature | OLTP | OLAP |
|---|---|---|
| Primary purpose | Daily transactions | Data analysis |
| Workload | Write-intensive | Read-intensive |
| Common operations | INSERT, UPDATE, DELETE | SELECT |
| Typical database design | Normalized | Often denormalized |
| Data | Current operational records | Historical and consolidated data |
| Query complexity | Generally simpler transactions | Often complex analytical queries |
| Main priority | Accuracy and transaction efficiency | Analytical query performance |

**Important:** These are common design tendencies, not absolute rules. Some OLTP systems use selective denormalization, and some OLAP systems use normalized structures.

## 10. Practical Example: Choosing a Database Design

Imagine you are developing a database for a bookstore.

### Scenario A: Managing Daily Transactions

The system needs to:
- Register customers.
- Record purchases.
- Update inventory.
- Process payments.

A normalized design is generally appropriate because the system frequently modifies data and needs to maintain consistency.

### Scenario B: Analyzing Business Performance

The system needs to:
- Calculate monthly revenue.
- Identify bestselling books.
- Compare store performance.
- Analyze sales by author and location.

A denormalized analytical structure, such as a star schema, may be more appropriate because it simplifies reporting queries.

## 🧠 Key Takeaways

- **Normalization** organizes data into related tables to reduce redundancy and improve data integrity.
- **Denormalization** combines or duplicates information to simplify data retrieval and potentially improve read performance.
- Normalization can save storage space by avoiding repeated information.
- Foreign keys help enforce consistency between normalized tables.
- Normalized databases may require more joins, increasing query complexity.
- Denormalized databases generally offer simpler queries for analytical workloads.
- OLTP systems commonly favor normalization because they are write-intensive.
- OLAP systems commonly favor denormalization because they are read-intensive.

### ⭐ Quick Review

| Question | Answer |
|---|---|
| Which design reduces data redundancy? | Normalization |
| Which design generally requires fewer joins? | Denormalization |
| Which design improves consistency through centralized records? | Normalization |
| Which workload is generally write-intensive? | OLTP |
| Which workload is generally read-intensive? | OLAP |
| Which design is commonly used for OLTP? | Normalized |
| Which design is commonly used for OLAP? | Denormalized |

**Remember:** There is no universally best database design. The right choice depends on the application's workload, data requirements, maintenance needs, and query performance goals.
