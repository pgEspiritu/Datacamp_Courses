
# Database Design and Data Modeling

## 1. Introduction to Database Design

Database design determines how data is logically organized, stored, and accessed.

It is an important part of database development because the way data is structured affects:

- **Query performance:** How efficiently information can be retrieved.
- **Data modification:** How easily records can be inserted, updated, and deleted.
- **Data integrity:** How accurately and consistently information is maintained.
- **Data relationships:** How different pieces of information are connected.
- **Scalability:** How well the database can accommodate growing data requirements.

A good database design should support the organization's business requirements while making data easy to maintain and use.

Two important concepts in database design are:

1. Database models
2. Database schemas

## 2. Database Models vs. Database Schemas

Although these concepts are related, they serve different purposes.

### 2.1 Database Models

A database model is a high-level specification that describes how data should be organized and how different pieces of information relate to one another.

It provides the general rules and structure for designing a database.

The **relational model** is one of the most widely used database models.

It organizes data into tables consisting of:

- **Rows:** Individual records.
- **Columns:** Attributes or properties of those records.
- **Keys:** Identifiers used to uniquely identify records and establish relationships.

For example:

| Student ID | First Name | Last Name | Age |
|---|---|---|---|
| 1001 | John | Smith | 20 |
| 1002 | Maria | Santos | 22 |
| 1003 | David | Cruz | 21 |

In the relational model:

- Each row represents a student record.
- Each column represents a student attribute.
- `Student ID` can serve as the primary key to uniquely identify each student.

Other database models also exist, including:

- Hierarchical model.
- Network model.
- Document model.
- Graph model.
- Key-value model.

These models organize and represent data differently.

### 2.2 Database Schemas

A database schema is the blueprint or implementation structure of a database.

It defines the specific objects and rules that make up the database.

A schema can specify:

- Tables.
- Columns and data types.
- Primary keys and foreign keys.
- Relationships between tables.
- Indexes.
- Views.
- Constraints.

**Example:**

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    age INT
);
```

This SQL statement implements part of a relational database schema.

It defines:

| Schema Element | Definition |
|---|---|
| Table | `students` |
| Column | `student_id` |
| Data Type | `INT` |
| Primary Key | `student_id` |
| Other Attributes | `first_name`, `last_name`, `age` |

When inserting structured data into a relational database, the records must comply with the defined schema and its constraints.

### 2.3 Database Model vs. Database Schema

| Feature | Database Model | Database Schema |
|---|---|---|
| Purpose | Defines the general approach to organizing data | Defines the specific database structure |
| Level | High-level specification | More detailed implementation |
| Focus | How data is represented and related | Tables, fields, keys, constraints, and other objects |
| Example | Relational model | A schema containing `students`, `courses`, and `enrollments` tables |

**Remember:**

- A database model describes the overall way data should be organized.
- A database schema translates that model into a specific database structure.

## 3. Data Modeling

Data modeling is the first major step in database design.

It is the process of creating an abstract representation of the information that needs to be stored and how the information is related.

A data model helps ensure that the database is designed consistently and provides a plan for implementation.

There are three levels of data modeling:

1. Conceptual data model.
2. Logical data model.
3. Physical data model.

### 3.1 Conceptual Data Model

The conceptual data model describes **what information the database needs to contain**.

It focuses on the overall business requirements rather than technical implementation details.

It identifies:

- Entities.
- Relationships.
- High-level attributes.

**Example: Music Database**

Suppose we want to create a database for storing music information.

The main entities are:

- Songs.
- Albums.
- Artists.

Their relationships might include:

- An artist creates albums.
- An album contains songs.
- An artist performs songs.

At this stage, we are only identifying the important information and relationships.

We are not yet deciding the exact SQL table definitions or data types.

### 3.2 Logical Data Model

The logical data model determines how the entities, attributes, and relationships will be organized into a logical database structure.

For a relational database, this commonly involves:

- Defining tables.
- Identifying columns.
- Establishing primary keys.
- Establishing foreign keys.
- Defining relationships between tables.

**Example:**

The music database could be represented using three tables:

**Artists**

| artist_id | artist_name |
|---|---|
| 1 | Artist A |
| 2 | Artist B |

**Albums**

| album_id | album_title | artist_id |
|---|---|---|
| 101 | Album One | 1 |
| 102 | Album Two | 2 |

**Songs**

| song_id | song_title | album_id |
|---|---|---|
| 1001 | Song One | 101 |
| 1002 | Song Two | 101 |
| 1003 | Song Three | 102 |

Here:

- `artist_id` identifies an artist.
- `album_id` identifies an album.
- `artist_id` in the Albums table references the Artists table.
- `album_id` in the Songs table references the Albums table.

This describes how the information is logically organized without yet specifying every physical storage detail.

### 3.3 Physical Data Model

The physical data model describes **how the database will actually be implemented and stored**.

It translates the logical design into technical specifications for a particular database management system (DBMS).

It can include:

- Actual SQL data types.
- Table definitions.
- Primary and foreign key constraints.
- Indexes.
- Storage organization.
- Partitioning.
- Database-specific implementation settings.

**Example:**

```sql
CREATE TABLE artists (
    artist_id INT PRIMARY KEY,
    artist_name VARCHAR(100) NOT NULL
);

CREATE TABLE albums (
    album_id INT PRIMARY KEY,
    album_title VARCHAR(150) NOT NULL,
    artist_id INT NOT NULL,
    FOREIGN KEY (artist_id)
        REFERENCES artists(artist_id)
);

CREATE TABLE songs (
    song_id INT PRIMARY KEY,
    song_title VARCHAR(150) NOT NULL,
    album_id INT NOT NULL,
    FOREIGN KEY (album_id)
        REFERENCES albums(album_id)
);
```

This SQL code implements the logical structure using actual database definitions and constraints.

### 3.4 Comparison of the Three Data Modeling Levels

| Feature | Conceptual | Logical | Physical |
|---|---|---|---|
| Main Question | What information do we need? | How should information be organized? | How will it be implemented? |
| Focus | Business requirements | Entities, attributes, relationships, and keys | Actual database implementation |
| Tables | Not necessarily defined | Defined conceptually | Implemented in the DBMS |
| Data Types | Not specified | Usually independent of a specific DBMS | Defined |
| Keys | Relationships identified | Primary and foreign keys identified | Constraints implemented |
| Output | High-level data model | Detailed logical structure | Implementable database schema |

**Easy way to remember:**

- **Conceptual:** What do we need to store?
- **Logical:** How should we organize it?
- **Physical:** How will we implement and store it?

These three levels provide a consistent path from business requirements to an actual working database.

## 4. Example: Designing a Music Database

Let's apply the three data modeling levels to a simplified music database.

The objective is to store information about songs, albums, and artists.

### 4.1 Conceptual Design

Identify the entities and their attributes.

**Entities:**

- Songs.
- Albums.
- Artists.

**Possible attributes:**

| Entity | Attributes |
|---|---|
| Songs | Song title, duration |
| Albums | Album title, release date |
| Artists | Artist name |

We also identify relationships between these entities.

For example:

- An artist can create multiple albums.
- An album can contain multiple songs.

These relationships can be represented using an Entity-Relationship Diagram (ERD).

### 4.2 Logical Design

Translate the conceptual entities into relational tables.

A simple approach is to create one table for each entity:

**Artists**

- `artist_id`
- `artist_name`

**Albums**

- `album_id`
- `album_title`
- `artist_id`

**Songs**

- `song_id`
- `song_title`
- `album_id`

The foreign keys establish the relationships between the tables.

### 4.3 Physical Design

Implement the tables in a database management system such as PostgreSQL.

```sql
CREATE TABLE artists (
    artist_id SERIAL PRIMARY KEY,
    artist_name VARCHAR(100) NOT NULL
);

CREATE TABLE albums (
    album_id SERIAL PRIMARY KEY,
    album_title VARCHAR(150) NOT NULL,
    release_date DATE,
    artist_id INT REFERENCES artists(artist_id)
);

CREATE TABLE songs (
    song_id SERIAL PRIMARY KEY,
    song_title VARCHAR(150) NOT NULL,
    duration_seconds INT,
    album_id INT REFERENCES albums(album_id)
);
```

The physical implementation specifies:

- Actual table names.
- Column names.
- Data types such as `VARCHAR`, `DATE`, and `INT`.
- Primary key constraints.
- Foreign key relationships.
- Automatic identifier generation through `SERIAL`.

**Important:** This is a simplified example. A production music database may need additional tables and relationships to support artists collaborating on albums, songs featuring multiple artists, genres, and record labels.

## 5. Other Database Design Options

There is more than one way to translate a conceptual data model into a database schema.

The appropriate design depends on the requirements of the application and how the data will be accessed.

Using the music database example, consider three possible designs.

### 5.1 Option 1: Separate Tables for Each Entity

Create individual tables for songs, albums, and artists.

```text
+----------------+
|    ARTISTS     |
+----------------+
| artist_id      |
| artist_name    |
+----------------+
        |
        | 1-to-many
        v
+----------------+
|     ALBUMS     |
+----------------+
| album_id       |
| album_title    |
| artist_id      |
+----------------+
        |
        | 1-to-many
        v
+----------------+
|     SONGS      |
+----------------+
| song_id        |
| song_title     |
| album_id       |
+----------------+
```

**Advantages:**

- Avoids unnecessary duplication of artist and album information.
- Makes updates easier because shared information is maintained in one place.
- Helps maintain data integrity.
- Supports a normalized database design.

**Disadvantages:**

- Retrieving complete song information may require multiple JOIN operations.
- Queries can become more complex as the number of related tables increases.

### 5.2 Option 2: One Combined Table

Another option is to store all the information in a single table.

| song_id | song_title | album_title | artist_name |
|---|---|---|---|
| 1 | Song One | Album One | Artist A |
| 2 | Song Two | Album One | Artist A |
| 3 | Song Three | Album Two | Artist B |

**Advantages:**

- Simple structure.
- Easier to retrieve related information without JOIN operations.
- Can be convenient for certain reporting and analytical workloads.

**Disadvantages:**

- Repeats artist and album information across multiple records.
- Updating shared information may require changing many rows.
- Can introduce data inconsistencies.
- May create insertion, update, and deletion anomalies.

### 5.3 Option 3: Add More Tables for Shared Attributes

We can also create additional tables for information that is shared by multiple records, such as genres and record labels.

Possible tables include:

- Artists.
- Albums.
- Songs.
- Genres.
- Record Labels.

For example:

```text
+----------------+
|     GENRES     |
+----------------+
| genre_id       |
| genre_name     |
+----------------+
        |
        | 1-to-many
        v
+----------------+
|     SONGS      |
+----------------+
| song_id        |
| song_title     |
| genre_id       |
| album_id       |
+----------------+

+----------------+
| RECORD_LABELS  |
+----------------+
| label_id       |
| label_name     |
+----------------+
        |
        | 1-to-many
        v
+----------------+
|     ALBUMS     |
+----------------+
| album_id       |
| album_title    |
| label_id       |
+----------------+
```

**Advantages:**

- Shared information is stored in one place.
- Reduces unnecessary data duplication.
- Improves consistency when updating genres and labels.
- Makes the database easier to maintain as it grows.

**Disadvantages:**

- Requires additional tables and relationships.
- Queries may need more JOIN operations.
- Database design becomes more complex.

**Important:** These examples demonstrate different schema design choices. The best option depends on the application's requirements. The next topic on normalization and denormalization explains these trade-offs in greater detail.

## 6. Beyond the Relational Model: Dimensional Modeling

The relational model is widely used for operational databases, but analytical systems often need a different approach.

**Dimensional modeling** is an approach based on the relational model that is commonly used in data warehouses.

It is designed to make analytical queries easier to understand and perform.

Unlike traditional operational database designs that often prioritize efficient updates and reduced duplication, dimensional modeling focuses on analyzing business activities and metrics.

A common dimensional modeling design is the **star schema**.

### 6.1 Star Schema

A star schema is a database structure that places a central fact table at the center, surrounded by related dimension tables.

It is called a star schema because its structure resembles a star.

The two main types of tables are:

1. Fact tables.
2. Dimension tables.

## 7. Elements of Dimensional Modeling

### 7.1 Fact Tables

A fact table contains records of measurable business activities or events.

It usually includes:

- Foreign keys that connect to dimension tables.
- Numeric measures or metrics.
- Records representing business events or transactions.

The fact table is determined by the business process or activity being analyzed.

**Examples of facts:**

- Number of songs played.
- Total sales.
- Number of products sold.
- Total revenue.
- Number of customer purchases.

For example, if we want to analyze music streaming activity, the fact table could contain:

**Fact_Song_Streams**

| stream_id | song_id | artist_id | date_id | stream_count |
|---|---|---|---|---|
| 1 | 1001 | 1 | 20260101 | 150 |
| 2 | 1002 | 1 | 20260101 | 200 |
| 3 | 1003 | 2 | 20260102 | 100 |

Here:

- `stream_id` identifies the streaming record.
- `song_id` identifies the song.
- `artist_id` identifies the artist.
- `date_id` identifies the date.
- `stream_count` is the measurable metric.

The fact table grows as new streaming records are collected.

### 7.2 Dimension Tables

Dimension tables contain descriptive information that provides context for the measurements in a fact table.

They help analysts understand and categorize the facts.

Examples include:

- Artist information.
- Album information.
- Song information.
- Genre information.
- Date information.
- Customer information.
- Location information.

For example:

**Dim_Artist**

| artist_id | artist_name | country |
|---|---|---|
| 1 | Artist A | Philippines |
| 2 | Artist B | Japan |

**Dim_Song**

| song_id | song_title | genre |
|---|---|---|
| 1001 | Song One | Pop |
| 1002 | Song Two | Rock |
| 1003 | Song Three | Jazz |

Dimension tables provide descriptive details that can be used to group, filter, and analyze the records in the fact table.

### 7.3 Fact Tables vs. Dimension Tables

| Feature | Fact Table | Dimension Table |
|---|---|---|
| Purpose | Stores measurable business events | Stores descriptive information |
| Contents | Metrics and foreign keys | Descriptive attributes |
| Data Type | Often numeric measures and identifiers | Names, categories, dates, and descriptions |
| Records | Often grow frequently as events occur | Often change less frequently |
| Main Use | Calculations and aggregations | Filtering, grouping, and describing facts |
| Example | Total song streams | Artist name, song title, genre |

**Easy way to remember:**

- Fact tables answer: **How much? How many? How often?**
- Dimension tables answer: **Who? What? When? Where?**

### 7.4 How Fact and Dimension Tables Work Together

Suppose a music streaming company wants to analyze the number of streams by artist and genre.

The fact table contains the streaming measurements, while dimension tables provide descriptive information.

A simplified star schema could look like this:

```text
                 +----------------+
                 |   DIM_ARTIST   |
                 +----------------+
                 | artist_id (PK) |
                 | artist_name    |
                 | country        |
                 +----------------+
                         |
                         |
                         v
+----------------+  +-------------------+  +----------------+
|    DIM_SONG    |  | FACT_SONG_STREAMS |  |    DIM_DATE    |
+----------------+  +-------------------+  +----------------+
| song_id (PK)   |->| song_id (FK)       |<-| date_id (PK)   |
| song_title     |  | artist_id (FK)     |  | full_date      |
| genre          |  | date_id (FK)       |  | month          |
+----------------+  | stream_count       |  | year           |
                    +-------------------+  +----------------+
```

The fact table connects to the dimension tables through foreign keys.

An analyst can use these relationships to answer questions such as:

- Which artist has the most streams?
- Which genre receives the most streams?
- How many streams were recorded each month?
- Which songs perform best in a particular country?

**Example SQL:**

```sql
SELECT
    a.artist_name,
    SUM(f.stream_count) AS total_streams
FROM fact_song_streams AS f
INNER JOIN dim_artist AS a
    ON f.artist_id = a.artist_id
GROUP BY a.artist_name
ORDER BY total_streams DESC;
```

This query combines the fact table and artist dimension to calculate the total number of streams for each artist.

### 7.5 Choosing the Fact Table

To determine which table should be the fact table, consider:

1. **What business activity are we analyzing?** Identify the process or event that produces measurable information.
2. **What metrics do we need?** Determine which values should be counted, summed, averaged, or otherwise analyzed.
3. **What descriptive information provides context?** Identify the dimensions needed to filter and group the measurements.
4. **How frequently does the data change?** Fact tables commonly receive new records as business events occur, while dimension records often change less frequently.

For example:

If the objective is to analyze sales performance, the sales transactions belong in the fact table, while customer, product, date, and location information belong in dimension tables.

**Remember:** The fact table represents the business activity being measured. Dimension tables provide the descriptive context needed to analyze that activity.

## 8. Key Takeaways

- Database design determines how data is logically organized and stored.
- A database model defines the general structure and rules for representing data.
- A database schema is the detailed blueprint containing tables, columns, relationships, indexes, and other database objects.
- Data modeling is the process of designing how information should be represented.
- The three levels of data modeling are conceptual, logical, and physical.
- Conceptual modeling identifies the information and relationships required.
- Logical modeling organizes entities and relationships into a detailed structure.
- Physical modeling defines how the database will actually be implemented.
- There are multiple ways to translate a conceptual model into a database schema.
- Dimensional modeling is commonly used in data warehouses to support analytical queries.
- A star schema consists of a central fact table surrounded by dimension tables.
- Fact tables contain measurable business events and foreign keys.
- Dimension tables contain descriptive information used to analyze the facts.

## 9. Quick Review

| Question | Answer |
|---|---|
| What is database design? | Determining how data is logically organized, stored, and accessed. |
| What is a database model? | A high-level specification for organizing data. |
| What is a database schema? | A detailed blueprint of a database's structure. |
| What are the three levels of data modeling? | Conceptual, logical, and physical. |
| Which model identifies entities and relationships? | Conceptual data model. |
| Which model organizes entities into tables and defines keys? | Logical data model. |
| Which model specifies actual implementation details? | Physical data model. |
| What is dimensional modeling? | A modeling approach commonly used in data warehouses for analytical queries. |
| What are the two main types of dimensional tables? | Fact tables and dimension tables. |
| What does a fact table contain? | Measurable business events, metrics, and foreign keys. |
| What does a dimension table contain? | Descriptive information about the facts. |
| What is a star schema? | A structure with a central fact table connected to dimension tables. |

**Remember:** Good database design starts with understanding what information the organization needs, how that information is related, and how it will be used. Conceptual, logical, and physical modeling provide a structured path from business requirements to implementation.
