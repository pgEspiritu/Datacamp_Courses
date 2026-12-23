
# OLTP and OLAP: Database Design Fundamentals

## 1. Introduction to Database Design

Database design is about determining **how data should be organized, stored, managed, and accessed**.

When designing a database, we need to consider different schemas, management approaches, and database objects. These decisions affect several important factors:

- **Query performance** – How quickly data can be retrieved or updated.
- **Storage efficiency** – How much memory or disk space the database requires.
- **Data organization** – How information is structured and related.
- **Cost** – The resources needed to store, maintain, and process data.
- **Accessibility** – How different users and applications interact with the data.

There is no single database design that works best for every situation. The appropriate design depends on **how the data will be used and what the business needs to accomplish**.

One of the first decisions in database design is understanding the difference between OLTP and OLAP.

## 2. Approaches to Processing Data

OLTP and OLAP are two common approaches to processing and managing data. They influence how data flows through an organization and how databases are structured.

| Approach | Full Name | Main Purpose |
|---|---|---|
| OLTP | Online Transaction Processing | Supports daily business transactions and operations. |
| OLAP | Online Analytical Processing | Supports data analysis and business decision-making. |

The main distinction is:

- **OLTP focuses on recording and processing transactions.**
- **OLAP focuses on analyzing data to discover patterns, trends, and insights.**

## 3. OLTP: Online Transaction Processing

OLTP systems are designed to support an organization's routine, day-to-day operations.

They handle transactions such as inserting, updating, and retrieving individual records. These operations need to be processed quickly and reliably.

### Examples of OLTP

Imagine that you are managing the database of a bookstore.

| Business Activity | OLTP Application |
|---|---|
| Book pricing | Recording and updating the current price of each book. |
| Customer purchases | Recording each sale after a customer completes payment. |
| Inventory management | Updating the available stock after a purchase. |
| Employee attendance | Recording employee working hours and attendance. |
| Customer information | Adding or updating customer records. |

### Characteristics of OLTP

- **Application-oriented:** Supports specific business applications and operational processes.
- **Current data:** Primarily works with up-to-date operational records.
- **Frequent transactions:** Handles many insert, update, and delete operations.
- **Simple and fast queries:** Commonly retrieves or modifies a small number of records.
- **High concurrency:** Supports many users or applications accessing the database simultaneously.
- **Operational users:** Used by employees, customers, and other people involved in daily business activities.

**Example SQL operations:**

```sql
-- Record a new customer purchase
INSERT INTO sales (customer_id, book_id, quantity)
VALUES (101, 205, 2);

-- Update the available inventory
UPDATE books
SET stock_quantity = stock_quantity - 2
WHERE book_id = 205;

-- Retrieve a customer's transaction
SELECT *
FROM sales
WHERE customer_id = 101;
```

These examples demonstrate typical OLTP activities because they record or retrieve individual business transactions.

## 4. OLAP: Online Analytical Processing

OLAP systems are designed to analyze large amounts of data and support business decisions.

Instead of focusing on individual transactions, OLAP examines historical and consolidated data to identify trends, patterns, and relationships.

### Examples of OLAP

Using the same bookstore example:

| Business Activity | OLAP Application |
|---|---|
| Book profitability | Identifying the most profitable books. |
| Sales analysis | Analyzing sales performance over several months or years. |
| Customer loyalty | Identifying customers who purchase most frequently. |
| Employee performance | Analyzing attendance and performance to support employee recognition. |
| Business planning | Forecasting future sales and identifying business opportunities. |

### Characteristics of OLAP

- **Subject-oriented:** Organizes information around subjects being analyzed, such as sales, customers, or inventory.
- **Historical data:** Often contains data collected over extended periods.
- **Consolidated data:** Combines information from multiple operational sources.
- **Complex queries:** Uses aggregations, calculations, joins, and grouping operations.
- **Analytical users:** Primarily used by analysts, data scientists, managers, and decision-makers.
- **Decision support:** Helps organizations evaluate performance and plan future activities.

**Example SQL operations:**

```sql
-- Calculate total sales per book
SELECT
    book_id,
    SUM(quantity) AS total_books_sold
FROM sales
GROUP BY book_id
ORDER BY total_books_sold DESC;
```

```sql
-- Calculate monthly sales
SELECT
    DATE_TRUNC('month', sale_date) AS sales_month,
    SUM(total_amount) AS monthly_revenue
FROM sales
GROUP BY sales_month
ORDER BY sales_month;
```

These examples demonstrate OLAP-style analysis because they summarize multiple transactions to generate useful business information.

## 5. OLAP vs. OLTP: Key Differences

The following table summarizes the main differences between the two approaches.

| Feature | OLTP | OLAP |
|---|---|---|
| Full Name | Online Transaction Processing | Online Analytical Processing |
| Main Purpose | Daily operations | Data analysis |
| Orientation | Application-oriented | Subject-oriented |
| Data | Primarily current operational data | Historical and consolidated data |
| Operations | INSERT, UPDATE, DELETE, SELECT | Primarily complex SELECT queries |
| Query Complexity | Generally simple | Generally complex |
| Query Speed | Fast individual transactions | Optimized for analytical queries |
| Data Volume | Usually focused on operational records | Often contains large historical datasets |
| Users | Employees, customers, operational staff | Analysts, data scientists, managers |
| Main Goal | Process transactions accurately | Support business decisions |

### Understanding the differences

**1. Application-oriented vs. Subject-oriented**

- OLTP databases are designed around specific applications, such as sales processing, inventory management, and employee attendance.
- OLAP databases organize information around subjects being analyzed, such as customer behavior, revenue, and business performance.

**2. Current vs. Historical Data**

- OLTP primarily maintains current operational information, although it may also retain transaction history.
- OLAP commonly stores historical information collected from different sources over a longer period.

**3. Simple vs. Complex Queries**

- OLTP queries generally retrieve or modify individual records quickly.
- OLAP queries often involve large datasets, aggregations, multiple joins, and calculations.

**4. Number and Type of Users**

- OLTP systems are accessed by many people throughout an organization, including customers interacting with business applications.
- OLAP systems are typically accessed by analysts and decision-makers who need to examine business performance.

## 6. How OLTP and OLAP Work Together

OLTP and OLAP are not competing approaches. They complement each other and work together to support an organization's operations and decision-making.

An organization commonly uses an operational database for OLTP and a data warehouse for OLAP.

### Typical data flow

1. **OLTP – Transaction Processing:** Daily business transactions are recorded in the operational database.
2. **Data Extraction:** Data is collected from the operational database and other sources.
3. **Data Cleaning and Transformation:** The collected data is cleaned, standardized, and prepared for analysis.
4. **OLAP – Data Warehousing:** The processed data is loaded into a data warehouse for historical analysis.
5. **Business Intelligence:** Analysts examine the data and generate reports, dashboards, and insights.
6. **Business Decisions:** Management uses analytical findings to improve business strategies and operational activities.

### Simplified workflow

```text
        DAILY BUSINESS ACTIVITIES
                  |
                  v
        +-------------------+
        |   OLTP SYSTEM     |
        | Operational DB   |
        +-------------------+
                  |
                  | Extract Data
                  v
        +-------------------+
        | ETL / ELT PROCESS |
        | Clean & Transform |
        +-------------------+
                  |
                  | Load Data
                  v
        +-------------------+
        |   OLAP SYSTEM     |
        |   Data Warehouse  |
        +-------------------+
                  |
                  | Analyze Data
                  v
        +-------------------+
        | REPORTS &         |
        | BUSINESS INSIGHTS |
        +-------------------+
                  |
                  | Inform Decisions
                  v
        +-------------------+
        | BUSINESS ACTIONS  |
        | & IMPROVEMENTS    |
        +-------------------+
                  |
                  +-------> Influences future
                            OLTP transactions
```

### Why do they need each other?

- Without OLTP, organizations would have no reliable operational transactions to serve as a source for analysis.
- Without OLAP, organizations would have fewer opportunities to examine historical performance and identify patterns.
- OLAP findings can influence business policies, pricing, inventory decisions, and other day-to-day activities handled by OLTP systems.

**Example: Bookstore**

1. A customer purchases a book. OLTP records the transaction.
2. The transaction data is transferred to the data warehouse.
3. OLAP analyzes sales over the previous six months.
4. Management discovers that a particular book category consistently generates high revenue.
5. The bookstore increases its inventory of those books.
6. New purchases and inventory updates are recorded through the OLTP system.

This creates a continuous relationship between transaction processing and analytical decision-making.

## 7. Key Takeaways

- Database design determines how data is organized, stored, managed, and accessed.
- Database design decisions affect query performance, storage requirements, and costs.
- There is no universally correct database design; the best approach depends on business requirements.
- **OLTP** supports daily operations and transaction processing.
- **OLAP** supports historical data analysis and business decision-making.
- OLTP generally handles frequent, simple transactions, while OLAP handles complex analytical queries.
- OLTP systems commonly supply data to OLAP systems through ETL or ELT processes.
- OLTP and OLAP work together to help organizations operate efficiently and make informed decisions.

## 8. Quick Review

| Question | Answer |
|---|---|
| What does OLTP stand for? | Online Transaction Processing |
| What does OLAP stand for? | Online Analytical Processing |
| Which approach handles daily transactions? | OLTP |
| Which approach supports business analytics? | OLAP |
| Which approach commonly records customer purchases? | OLTP |
| Which approach identifies the most profitable products? | OLAP |
| Which approach commonly uses historical and consolidated data? | OLAP |
| Which approach typically handles frequent INSERT and UPDATE operations? | OLTP |
| Which approach commonly performs complex aggregations? | OLAP |
| Where is OLAP data commonly stored? | Data warehouse |

**Remember:** Start database design by understanding the business requirements. Determine whether the system needs to process transactions, analyze data, or support both. This decision helps guide the database architecture and other design choices.
