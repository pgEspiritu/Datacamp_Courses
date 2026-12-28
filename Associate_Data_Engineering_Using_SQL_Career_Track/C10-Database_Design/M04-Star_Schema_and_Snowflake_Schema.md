
# Star Schema and Snowflake Schema

## 1. Introduction to Star and Snowflake Schemas

In dimensional modeling, two common database schema designs are:

1. **Star schema**
2. **Snowflake schema**

Both are used in data warehouses and are designed to support analytical queries (OLAP).

They organize data around a central fact table and related dimension tables. However, they differ in how the dimension tables are structured.

## 2. Star Schema

A star schema is the simplest and most common form of dimensional modeling.

It consists of two main types of tables:

- **Fact tables:** Store measurable business activities, metrics, and foreign keys.
- **Dimension tables:** Store descriptive information that provides context for the facts.

The fact table is positioned at the center and connects directly to the dimension tables.

It is called a star schema because its structure resembles a star, with the fact table in the middle and dimension tables extending outward.

### 2.1 Bookstore Example

Imagine that you work for a company that sells books in bulk to bookstores across the United States and Canada.

The company needs a database to analyze its book sales.

The database contains information about:

- Books being sold.
- Dates when sales occur.
- Stores purchasing the books.
- Sales amounts and quantities.

A simplified star schema could look like this:

```text
                  +------------------+
                  |   DIM_BOOK       |
                  +------------------+
                  | book_id (PK)     |
                  | title            |
                  | author           |
                  | publisher        |
                  | genre            |
                  +------------------+
                           |
                           |
                           v
+------------------+  +------------------+  +------------------+
|   DIM_STORE      |  |   FACT_SALES     |  |   DIM_TIME       |
+------------------+  +------------------+  +------------------+
| store_id (PK)    |->| store_id (FK)    |<-| time_id (PK)     |
| store_name       |  | book_id (FK)     |  | day              |
| city             |  | time_id (FK)     |  | month            |
| state            |  | sales_amount     |  | quarter          |
| country          |  | quantity         |  | year             |
+------------------+  +------------------+  +------------------+
```

### 2.2 Fact Table: FACT_SALES

The fact table contains measurable information about book sales.

For this example, it stores:

| Column | Description |
|---|---|
| `store_id` | Foreign key identifying the store |
| `book_id` | Foreign key identifying the book |
| `time_id` | Foreign key identifying the sale date |
| `sales_amount` | Total monetary amount of the sale |
| `quantity` | Number of books sold |

The fact table answers questions such as:

- How much revenue did the company generate?
- How many books were sold?
- Which stores purchased the most books?
- How much did a particular book sell during a specific period?

### 2.3 Dimension Tables

The dimension tables provide descriptive information about the sales transactions.

| Dimension Table | Information Stored |
|---|---|
| `DIM_BOOK` | Book title, author, publisher, and genre |
| `DIM_STORE` | Store name, city, state, and country |
| `DIM_TIME` | Day, month, quarter, and year |

For example, the `DIM_BOOK` table provides information about the book associated with a sales record.

The `DIM_STORE` table identifies which bookstore made the purchase, while `DIM_TIME` identifies when the sale occurred.

### 2.4 One-to-Many Relationships

The relationships between the fact table and dimension tables are generally one-to-many.

For example:

- One book can appear in many sales records.
- One store can be associated with many sales records.
- One date can be associated with many sales records.

However, each individual sales record references one corresponding book, store, and time dimension record.

**Important:** The foreign keys are stored in the fact table, while the corresponding primary keys are stored in the dimension tables.

## 3. Snowflake Schema

A snowflake schema is an extension of the star schema.

It contains the same central fact table, but its dimension tables are further divided into smaller related tables.

The main difference is that the dimension tables in a snowflake schema are normalized.

Instead of storing all descriptive attributes in one dimension table, repeating information is separated into additional tables.

### 3.1 Star Schema vs. Snowflake Schema

Consider the book dimension in our bookstore example.

In the star schema, the `DIM_BOOK` table contains:

| book_id | title | author | publisher | genre |
|---|---|---|---|---|
| 1 | Book A | Author X | Publisher P | Fiction |
| 2 | Book B | Author X | Publisher Q | Fiction |
| 3 | Book C | Author Y | Publisher P | Science |

Notice that some information is repeated:

- Author X appears more than once.
- Publisher P appears more than once.
- Fiction appears more than once.

These repeating values can be separated into their own tables.

### 3.2 Normalized Book Dimension

The snowflake schema separates the book information into multiple related tables.

**BOOK**

| book_id | title | author_id | publisher_id | genre_id |
|---|---|---|---|---|
| 1 | Book A | 101 | 201 | 301 |
| 2 | Book B | 101 | 202 | 301 |
| 3 | Book C | 102 | 201 | 302 |

**AUTHOR**

| author_id | author_name |
|---|---|
| 101 | Author X |
| 102 | Author Y |

**PUBLISHER**

| publisher_id | publisher_name |
|---|---|
| 201 | Publisher P |
| 202 | Publisher Q |

**GENRE**

| genre_id | genre_name |
|---|---|
| 301 | Fiction |
| 302 | Science |

Now, instead of repeating author, publisher, and genre information for every book, the `BOOK` table stores foreign keys referencing the corresponding tables.

This reduces unnecessary duplication and helps maintain data consistency.

**Note:** This simplified example assumes each book has one author, one publisher, and one genre. Real-world many-to-many relationships, such as books with multiple authors or genres, would require additional junction tables.

## 4. What Is Normalization?

Normalization is a database design technique that organizes data into smaller, related tables to reduce redundancy and improve data integrity.

Its main objectives are:

- Reduce unnecessary duplication.
- Maintain consistent information.
- Make updates easier.
- Prevent insertion, update, and deletion anomalies.
- Establish clear relationships between tables.

### 4.1 Identifying Repeating Groups

Consider this example:

| book_id | title | author | publisher | genre |
|---|---|---|---|---|
| 1 | Book A | Author X | Publisher P | Fiction |
| 2 | Book B | Author X | Publisher Q | Fiction |
| 3 | Book C | Author Y | Publisher P | Science |

The author, publisher, and genre values are repeated.

If the name of Publisher P changes, multiple records may need to be updated.

This creates opportunities for inconsistent information.

By separating these repeating groups into their own tables, we can maintain the information in one place.

### 4.2 Benefits of Normalization

| Benefit | Explanation |
|---|---|
| Reduced Redundancy | Avoids storing the same descriptive information repeatedly. |
| Improved Data Integrity | Helps maintain consistent information across records. |
| Easier Updates | Shared information can be updated in one location. |
| Fewer Update Anomalies | Reduces the risk of inconsistent changes. |
| Better Organization | Separates different entities into appropriate tables. |

Normalization is particularly useful in operational databases where data is frequently inserted, updated, and deleted.

## 5. Normalizing the Store Dimension

The same normalization approach can be applied to the store dimension.

In the star schema, the `DIM_STORE` table contains:

| store_id | store_name | city | state | country |
|---|---|---|---|---|
| 1 | Store A | New York | New York | USA |
| 2 | Store B | Los Angeles | California | USA |
| 3 | Store C | Toronto | Ontario | Canada |

Notice that multiple stores can belong to the same city, state, or country.

We can separate these repeating geographical attributes into related tables.

### 5.1 Snowflake Store Dimension

**STORE**

| store_id | store_name | city_id |
|---|---|---|
| 1 | Store A | 101 |
| 2 | Store B | 102 |
| 3 | Store C | 103 |

**CITY**

| city_id | city_name | state_id |
|---|---|---|
| 101 | New York | 201 |
| 102 | Los Angeles | 202 |
| 103 | Toronto | 203 |

**STATE / PROVINCE**

| state_id | state_name | country_id |
|---|---|---|
| 201 | New York | 301 |
| 202 | California | 301 |
| 203 | Ontario | 302 |

**COUNTRY**

| country_id | country_name |
|---|---|
| 301 | USA |
| 302 | Canada |

The relationships follow a hierarchy:

```text
STORE
  |
  v
CITY
  |
  v
STATE / PROVINCE
  |
  v
COUNTRY
```

A store belongs to a city, a city belongs to a state or province, and a state or province belongs to a country.

This structure avoids repeatedly storing the same geographical information for every store.

### 5.2 Why Is the Store Dimension Different from the Book Dimension?

The book and store dimensions are normalized differently because their attributes have different relationships.

**Book Dimension:**

- Authors can publish multiple books.
- Publishers can publish multiple books.
- Genres can be shared by multiple books.
- These attributes are separated into their own descriptive tables.

**Store Dimension:**

- A city belongs to a particular state or province.
- A state or province belongs to a particular country.
- The tables follow a geographical hierarchy.

The important distinction is that the store dimension has a hierarchical relationship, while the book attributes are separate descriptive entities.

## 6. Normalizing the Time Dimension

The time dimension can also be organized using a hierarchy.

A day belongs to a month, a month belongs to a quarter, and a quarter belongs to a year.

For example:

```text
YEAR
  |
  v
QUARTER
  |
  v
MONTH
  |
  v
DAY
```

A simplified normalized time structure could contain:

**YEAR**

| year_id | year |
|---|---|
| 1 | 2025 |
| 2 | 2026 |

**QUARTER**

| quarter_id | quarter_name | year_id |
|---|---|---|
| 101 | Q1 | 2 |
| 102 | Q2 | 2 |

**MONTH**

| month_id | month_name | quarter_id |
|---|---|---|
| 201 | January | 101 |
| 202 | February | 101 |
| 203 | April | 102 |

**DAY**

| day_id | day_number | month_id |
|---|---|---|
| 1001 | 1 | 201 |
| 1002 | 2 | 201 |
| 1003 | 1 | 202 |

This arrangement represents the hierarchical relationship between dates and their corresponding time periods.

In practical data warehouses, time dimensions are often kept as a single denormalized table in a star schema because analysts frequently need to filter and group by year, quarter, month, and day.

## 7. Putting Everything Together: Snowflake Schema

After normalizing the book, store, and time dimensions, we can combine them into a complete snowflake schema.

The central fact table remains the same as in the star schema. The difference is that the dimension tables now connect to additional related tables.

### 7.1 Simplified Snowflake Schema

```text
                         +----------------+
                         |     AUTHOR     |
                         +----------------+
                                |
                                v
+----------------+       +----------------+
|   PUBLISHER    |------>|      BOOK      |
+----------------+       +----------------+
                                |
                                |
                                v
                         +------------------+
                         |    FACT_SALES    |
                         +------------------+
                                ^
                                |
+----------------+              |
|     GENRE      |------> BOOK  |
+----------------+              |
                                |
         +----------------------+-------------------+
         |                      |                   |
         v                      v                   v
    +----------+          +------------+       +-----------+
    |  STORE   |          |    DAY     |       | DIMENSION |
    +----------+          +------------+       +-----------+
         |                      | 
         v                      v
       CITY                   MONTH
         |                      |
         v                      v
  STATE/PROVINCE             QUARTER
         |                      |
         v                      v
      COUNTRY                  YEAR
```

This is a conceptual illustration of the snowflake structure. In an actual database diagram, the fact table would connect directly to the main dimension tables, while those dimensions would connect to their normalized supporting tables.

### 7.2 Main Characteristics of a Snowflake Schema

- Uses a central fact table.
- Dimension tables are divided into smaller related tables.
- Reduces repeated descriptive information.
- Uses additional foreign key relationships.
- Has more tables and more complex relationships than a star schema.
- May require more JOIN operations when retrieving analytical information.

## 8. Star Schema vs. Snowflake Schema

| Feature | Star Schema | Snowflake Schema |
|---|---|---|
| Structure | Central fact table connected directly to dimensions | Central fact table with normalized dimensions |
| Dimension Tables | Generally denormalized | Normalized into related tables |
| Number of Tables | Usually fewer | Usually more |
| Data Redundancy | More repetition in dimensions | Less repetition in dimensions |
| Data Integrity | Requires careful management of repeated attributes | Easier to maintain shared attributes in one place |
| Query Complexity | Generally simpler | Generally more complex |
| JOIN Operations | Usually fewer | Usually more |
| Storage | May require more space for repeated attributes | Can reduce duplicated dimension data |
| Common Use | Simple and fast analytical queries | More normalized dimensional structures |

### 8.1 When to Use a Star Schema

A star schema is useful when:

- Simplicity is important.
- Analysts need easy-to-understand data structures.
- Queries should require fewer JOIN operations.
- Dimensions are relatively small.
- Analytical reporting is the main priority.

### 8.2 When to Use a Snowflake Schema

A snowflake schema is useful when:

- Dimension attributes contain substantial repetition.
- Reducing dimension data redundancy is important.
- Shared descriptive information needs centralized maintenance.
- Dimension hierarchies need to be represented explicitly.
- A more normalized dimension structure is appropriate.

**Important:** A snowflake schema is not automatically better than a star schema. The choice depends on the organization's analytical requirements, data structure, storage considerations, and query performance needs.

## 9. Key Takeaways

- A star schema is a simple form of dimensional modeling.
- A star schema contains a central fact table connected directly to dimension tables.
- Fact tables store measurable business activities, metrics, and foreign keys.
- Dimension tables provide descriptive information about the facts.
- A snowflake schema is an extension of a star schema.
- The main difference is that snowflake schemas normalize dimension tables into smaller related tables.
- Normalization reduces data redundancy and improves data integrity.
- Book attributes such as authors, publishers, and genres can be separated into their own tables.
- Store dimensions can be organized into geographical hierarchies such as city, state, and country.
- Time dimensions can follow a hierarchy of day, month, quarter, and year.
- Star schemas generally have simpler queries and fewer JOIN operations.
- Snowflake schemas generally have more tables and require additional JOIN operations.

## 10. Quick Review

| Question | Answer |
|---|---|
| What are the two common dimensional schema designs? | Star schema and snowflake schema |
| What are the two main table types in dimensional modeling? | Fact tables and dimension tables |
| Where is the fact table located in a star schema? | At the center |
| What connects the fact table to dimension tables? | Foreign keys |
| What type of relationship commonly exists between a dimension and fact table? | One-to-many |
| What is a snowflake schema? | A dimensional model with normalized dimension tables |
| What is normalization? | Dividing data into related tables to reduce redundancy and improve data integrity |
| What is the main difference between star and snowflake schemas? | Star dimensions are generally denormalized, while snowflake dimensions are normalized |
| Why separate authors, publishers, and genres? | To avoid repeatedly storing shared descriptive information |
| What is the store geographical hierarchy? | Store → City → State/Province → Country |
| What is the time hierarchy? | Day → Month → Quarter → Year |
| Which schema generally requires fewer JOIN operations? | Star schema |

**Remember:** A star schema prioritizes simplicity and easier analytical queries, while a snowflake schema organizes dimension data into more normalized tables to reduce redundancy. Both use a central fact table and support data warehouse analytics.
