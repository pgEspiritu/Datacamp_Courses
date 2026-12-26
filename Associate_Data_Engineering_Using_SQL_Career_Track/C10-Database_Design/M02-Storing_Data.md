
# Data Storage: Structured Data, Data Warehouses, and Data Lakes

## 1. Introduction to Data Storage

Data can be stored in different ways depending on its structure, size, complexity, and intended use.

When designing a database or data storage solution, we need to consider:

- How the data is organized.
- Whether the data follows a predefined schema.
- How much data needs to be stored.
- How the data will be accessed and analyzed.
- How data will be transferred and processed.

Understanding the different types of data and storage solutions helps us choose the appropriate architecture for an organization's requirements.

## 2. Three Levels of Data Structure

Data can generally be classified into three categories:

1. Structured data
2. Unstructured data
3. Semi-structured data

### 2.1 Structured Data

Structured data is organized according to a predefined schema. It follows a clearly defined format, making it easier to store, query, and analyze.

A schema defines how data is organized, including:

- Tables and columns.
- Data types.
- Relationships between tables.
- Constraints and rules.
- Primary keys and foreign keys.

**Example: Relational database table**

| Customer ID | First Name | Last Name | Age |
|---|---|---|---|
| 101 | John | Smith | 28 |
| 102 | Maria | Santos | 32 |
| 103 | David | Cruz | 25 |

Each column has a defined purpose and data type. For example:

- `Customer ID` – Integer
- `First Name` – Text
- `Last Name` – Text
- `Age` – Integer

A relational database can also establish relationships between tables using primary and foreign keys.

**Example SQL:**

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    age INT
);
```

**Characteristics:**
- Follows a predefined schema.
- Organized into tables, rows, and columns.
- Uses defined data types and relationships.
- Easier to query and analyze.
- Less flexible when the structure needs to change.

**Examples:**
- Relational databases such as PostgreSQL and MySQL.
- Employee records.
- Financial transactions.
- Inventory databases.
- Customer information systems.

### 2.2 Unstructured Data

Unstructured data does not follow a predefined tabular schema. It is stored in its raw form and may contain different formats and types of information.

It is generally more flexible because the data does not need to conform to a fixed table structure.

**Examples:**
- Images and photographs.
- Audio recordings.
- Videos.
- PDF documents.
- Emails and free-form text.
- Social media posts.

**Characteristics:**
- Does not follow a fixed relational schema.
- Can contain different file formats and content types.
- Often requires specialized tools to process and analyze.
- Flexible when collecting data from different sources.
- Can be stored at very large scales.

For example, an organization may collect thousands of customer feedback documents, recorded interviews, photographs, and videos. These files do not naturally fit into a traditional relational table.

However, metadata about these files, such as filename, upload date, file type, and owner, can still be stored in structured tables.

### 2.3 Semi-structured Data

Semi-structured data does not follow a fixed relational schema, but it contains identifiable organizational elements.

It is often described as **self-describing data** because information about its structure is included within the data itself.

Common examples include:

- JSON
- XML
- NoSQL document data

**Example JSON:**

```json
{
    "customer_id": 101,
    "name": "John Smith",
    "contact": {
        "email": "john@example.com",
        "phone": "09171234567"
    },
    "purchases": [
        {
            "product": "Laptop",
            "quantity": 1
        },
        {
            "product": "Mouse",
            "quantity": 2
        }
    ]
}
```

Notice that JSON uses key-value pairs and can contain nested objects and arrays.

Unlike a traditional relational table, different JSON records do not necessarily need to contain exactly the same fields.

**Characteristics:**
- Has identifiable structure but does not require one fixed relational schema.
- Uses tags, keys, or other metadata to organize information.
- Supports nested objects and arrays.
- More flexible than strictly structured data.
- Can be easier to process than completely unstructured data.

**Examples:**
- JSON files.
- XML documents.
- Document-oriented databases such as MongoDB.

### 2.4 Comparison of Data Structures

| Feature | Structured | Semi-structured | Unstructured |
|---|---|---|---|
| Schema | Predefined | Flexible or self-describing | No predefined data schema |
| Organization | Tables, rows, columns | Keys, tags, nested objects | Raw content or files |
| Flexibility | Lower | Moderate to high | High |
| Analysis | Generally easier | Requires parsing or specialized tools | Often requires specialized processing |
| Examples | SQL tables | JSON, XML | Images, videos, audio, raw text |

**Important:** The distinction between these categories is not always absolute. Data can have different levels of structure depending on how it is stored and processed.

### 2.5 Trade-offs Between Data Structures

Structured data is generally easier to analyze because it is organized and follows predefined rules.

However, it is less flexible because incoming data must conform to its schema.

Semi-structured and unstructured data provide more flexibility, especially when dealing with different formats and large amounts of information.

The appropriate choice depends on the intended use of the data.

## 3. Data Storage Beyond Traditional Databases

As organizations began collecting and analyzing more data, traditional relational databases were no longer sufficient for every storage and analytical requirement.

Different storage solutions became popular to address these needs.

Three important storage approaches are:

1. Traditional databases
2. Data warehouses
3. Data lakes

### 3.1 Traditional Databases

Traditional databases commonly use relational schemas to organize data into tables with defined relationships.

They are frequently used for OLTP (Online Transaction Processing), where the system needs to process daily business transactions.

**Examples:**
- Customer management systems.
- Banking transaction systems.
- Inventory management.
- Employee information systems.
- Online shopping applications.

Their primary purpose is to support reliable operational data storage and transaction processing.

### 3.2 Data Warehouses

As organizations needed to analyze larger amounts of historical information, data warehouses became popular for OLAP (Online Analytical Processing).

A data warehouse combines information from multiple sources and organizes it for reporting and analytical queries.

### 3.3 Data Lakes

With the growth of big data, organizations needed storage solutions capable of handling massive amounts of information in different formats.

Data lakes address this need by storing structured, semi-structured, and unstructured data, often in its original form.

### 3.4 Overview of Storage Solutions

| Feature | Traditional Database | Data Warehouse | Data Lake |
|---|---|---|---|
| Main Purpose | Daily operations | Business analytics | Large-scale data storage and processing |
| Common Approach | OLTP | OLAP | Big data analytics and data storage |
| Data Types | Primarily structured | Primarily structured and prepared data | Structured, semi-structured, unstructured |
| Data Organization | Predefined schema | Organized analytical models | Flexible organization |
| Schema Approach | Schema-on-write | Schema-on-write | Schema-on-read is common |
| Main Users | Operational staff and applications | Analysts and decision-makers | Data engineers, analysts, and data scientists |

## 4. Data Warehouses

A data warehouse is a centralized storage solution designed to support analytical queries and reporting.

It combines data from multiple sources and prepares it for analysis.

### 4.1 Characteristics of Data Warehouses

**1. Optimized for Analytical Queries**

Data warehouses are designed primarily for reading and analyzing data rather than processing frequent individual transactions.

**2. Combines Multiple Data Sources**

Information can be collected from different operational databases, applications, and external sources.

**3. Massively Parallel Processing (MPP)**

Many modern data warehouses use massively parallel processing to divide analytical workloads across multiple computing resources.

This allows large queries to be processed more efficiently.

**4. Dimensional Modeling**

Data warehouses commonly use dimensional modeling to organize information around business activities.

For example, a sales data warehouse may contain:

- A sales fact table.
- A customer dimension.
- A product dimension.
- A date dimension.
- A location dimension.

**5. Denormalized Schemas**

Data warehouses often use denormalized structures, such as star schemas, to simplify analytical queries and reduce the number of joins needed.

These concepts will be discussed further in database design.

### 4.2 Examples of Data Warehouse Solutions

| Provider | Data Warehouse Solution |
|---|---|
| Amazon Web Services (AWS) | Amazon Redshift |
| Google Cloud | BigQuery |
| Microsoft Azure | Azure Synapse Analytics |

**Note:** Azure SQL Data Warehouse is the former name of Azure Synapse Analytics dedicated SQL pools.

### 4.3 Data Marts

A data mart is a smaller, subject-specific portion of a data warehouse.

It provides a department or business unit with easier access to the information relevant to its activities.

**Example:**

A company may have a centralized data warehouse containing information about sales, customers, inventory, and employees.

It can create separate data marts for:

- **Sales Department:** Sales performance, revenue, and customer purchases.
- **Finance Department:** Expenses, budgets, and financial performance.
- **Human Resources:** Employee records, attendance, and workforce statistics.
- **Marketing Department:** Campaign performance and customer behavior.

**Key takeaway:** A data warehouse supports organization-wide analysis, while a data mart focuses on a particular business subject or department.

## 5. Data Lakes

A data lake is a large-scale storage solution that can hold different types of data, including structured, semi-structured, and unstructured information.

Unlike traditional databases and data warehouses, data lakes commonly store data in its native or raw form before it is transformed for specific purposes.

### 5.1 Why Use Data Lakes?

Traditional databases and data warehouses can store unstructured information, but they may not always be the most cost-effective or flexible solutions for storing massive quantities of raw data.

Data lakes commonly use **object storage**, which is designed to store large amounts of data as objects.

Examples of cloud object storage include:

- Amazon S3.
- Google Cloud Storage.
- Azure Blob Storage.

Object storage makes it practical to store large volumes of different file types without requiring every file to follow a relational table structure.

### 5.2 Characteristics of Data Lakes

**1. Supports Different Data Types**

Data lakes can store:

- Structured data from relational databases.
- Semi-structured data such as JSON and XML.
- Unstructured data such as images, videos, and audio.
- Streaming data and application logs.

**2. Large Storage Capacity**

Data lakes can scale to store extremely large datasets.

They may reach petabyte scale.

| Unit | Equivalent |
|---|---:|
| 1 Terabyte (TB) | 1,000 Gigabytes (GB) |
| 1 Petabyte (PB) | 1,000 Terabytes (TB) |

*These are decimal storage units commonly used by storage providers.*

**3. Schema-on-Read**

Data lakes commonly follow the schema-on-read approach.

This means that data can be stored before applying a specific analytical schema. The structure is interpreted or applied when the data is read for a particular purpose.

For example, an organization may store raw JSON files in a data lake and later extract selected fields when building an analytical dataset.

**4. Supports Advanced Analytics**

Data lakes can support different analytical workloads, including:

- Machine learning.
- Deep learning.
- Data discovery.
- Large-scale data processing.
- Exploratory data analysis.

These activities can benefit from access to large amounts of raw or less-processed data.

### 5.3 Schema-on-Write vs. Schema-on-Read

These are two important concepts in data storage.

| Feature | Schema-on-Write | Schema-on-Read |
|---|---|---|
| Schema Definition | Defined before or during data loading | Applied when data is read |
| Data Preparation | Data is structured before storage | Data can be stored in its original form |
| Flexibility | Less flexible | More flexible |
| Common Use | Traditional databases and data warehouses | Data lakes |

**Schema-on-Write Example**

A relational database requires a table definition before records can be inserted.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(50)
);
```

Incoming records must follow the defined table structure and data types.

**Schema-on-Read Example**

A data lake stores a JSON file without requiring it to be converted into a relational table first.

```json
{
    "employee_id": 101,
    "employee_name": "John Smith",
    "department": "IT"
}
```

When an analyst reads the file, a processing tool can interpret its fields and apply the required schema.

### 5.4 Data Lake vs. Data Swamp

Data lakes can store enormous amounts of information, but this flexibility creates a management challenge.

If data is not properly organized, documented, and cataloged, the data lake can become a **data swamp**.

A data swamp is a poorly managed data lake where information becomes difficult to find, understand, trust, or use.

To prevent this, organizations should implement:

- Data catalogs.
- Metadata management.
- Data classification.
- Access controls and security.
- Data quality checks.
- Clear naming and folder conventions.
- Data governance policies.

**Remember:** A data lake is not simply a large storage folder. It needs proper management and governance to remain useful.

### 5.5 Examples of Data Lake Solutions

| Provider | Storage Solution |
|---|---|
| Amazon Web Services (AWS) | Amazon S3 |
| Google Cloud | Google Cloud Storage |
| Microsoft Azure | Azure Data Lake Storage |

These services provide scalable object storage commonly used as the foundation for data lake architectures.

## 6. ETL vs. ELT: Moving and Processing Data

When designing a data storage solution, we also need to consider how data moves from its source to its destination.

Two common approaches are:

- ETL – Extract, Transform, Load.
- ELT – Extract, Load, Transform.

Both describe data pipeline processes, but the main difference is **when transformation happens**.

### 6.1 ETL: Extract, Transform, Load

ETL is a traditional data integration approach commonly used in data warehousing.

The data is transformed before it is loaded into the destination storage system.

**Process:**

1. **Extract:** Collect data from one or more sources.
2. **Transform:** Clean, standardize, validate, and restructure the data.
3. **Load:** Store the transformed data in the destination, such as a data warehouse.

**Example:**

An organization collects employee information from multiple systems.

The data may contain inconsistent date formats, duplicate records, and different department names.

During the transformation stage, the data is cleaned and standardized before being loaded into the data warehouse.

```text
+------------------+
|   DATA SOURCES   |
|                  |
| HR System        |
| Payroll System   |
| Attendance       |
+------------------+
         |
         | Extract
         v
+------------------+
|   TRANSFORM      |
|                  |
| Clean Data       |
| Remove Duplicates|
| Standardize      |
| Validate         |
+------------------+
         |
         | Load
         v
+------------------+
|  DATA WAREHOUSE  |
|                  |
| Prepared Data    |
+------------------+
```

**Advantages:**
- Data is cleaned before reaching the destination.
- Ensures data follows the destination schema.
- Helps maintain consistent analytical datasets.

**Common use:** Traditional data warehousing and structured reporting.

### 6.2 ELT: Extract, Load, Transform

ELT is another data integration approach commonly used in modern big data architectures.

Instead of transforming the data before storage, the original data is loaded first and transformed later.

**Process:**

1. **Extract:** Collect data from different sources.
2. **Load:** Store the data in its original or native form.
3. **Transform:** Process the data later according to the intended use.

**Example:**

An organization collects information from websites, applications, operational databases, and social media.

The raw data is stored in a data lake first.

Later, different datasets can be extracted and transformed for reporting, machine learning, or other analytical activities.

```text
+------------------+
|   DATA SOURCES   |
|                  |
| Applications     |
| Databases        |
| Logs             |
| JSON Files       |
+------------------+
         |
         | Extract
         v
+------------------+
|    DATA LAKE     |
|                  |
| Raw Data Storage |
+------------------+
         |
         | Transform
         v
+------------------+
| PROCESSED DATA   |
|                  |
| Cleaned Data     |
| Analytical Data  |
| ML Datasets      |
+------------------+
         |
         v
+------------------+
| ANALYTICS        |
| REPORTING        |
| MACHINE LEARNING |
+------------------+
```

**Advantages:**
- Raw data is preserved.
- Data can be transformed for different purposes.
- Supports flexible analytical workloads.
- Takes advantage of scalable storage and processing platforms.

**Common use:** Big data projects, data lakes, and modern cloud data platforms.

### 6.3 ETL vs. ELT Comparison

| Feature | ETL | ELT |
|---|---|---|
| Full Name | Extract, Transform, Load | Extract, Load, Transform |
| Transformation | Before loading | After loading |
| Stored Data | Usually transformed data | Often raw data initially |
| Flexibility | More predefined | More flexible |
| Common Destination | Data warehouse | Data lake or modern analytical platform |
| Common Use | Traditional data warehousing | Big data and cloud analytics |

**Important:** ETL is not limited to traditional data warehouses, and ELT is not limited to data lakes. Modern platforms can support both approaches. The choice depends on data requirements, processing capabilities, governance, and architecture.

## 7. Key Takeaways

- Data can be classified as structured, semi-structured, or unstructured.
- Structured data follows a predefined schema and is generally easier to analyze.
- Semi-structured data uses flexible, self-describing formats such as JSON and XML.
- Unstructured data includes images, videos, audio, and raw text.
- Traditional databases commonly support OLTP and daily business operations.
- Data warehouses are optimized for analytical queries and commonly support OLAP.
- Data marts are smaller, subject-specific portions of a data warehouse.
- Data lakes can store massive amounts of structured, semi-structured, and unstructured data.
- Schema-on-write defines the structure before or during loading, while schema-on-read applies structure when data is accessed.
- Poorly managed data lakes can become data swamps.
- ETL transforms data before loading it into the destination.
- ELT loads data first and transforms it afterward.

## 8. Quick Review

| Question | Answer |
|---|---|
| What are the three types of data structures? | Structured, semi-structured, and unstructured |
| Which type follows a predefined schema? | Structured data |
| What are examples of semi-structured data? | JSON and XML |
| What are examples of unstructured data? | Images, videos, audio, and raw text |
| What storage solution is optimized for analytics? | Data warehouse |
| What is a data mart? | A subject-specific subset of a data warehouse |
| What storage solution handles massive amounts of different data types? | Data lake |
| What is schema-on-write? | Defining the schema before or during data loading |
| What is schema-on-read? | Applying a schema when data is read |
| What is a data swamp? | A poorly organized and managed data lake |
| What does ETL stand for? | Extract, Transform, Load |
| What does ELT stand for? | Extract, Load, Transform |
| When does transformation happen in ETL? | Before loading |
| When does transformation happen in ELT? | After loading |

**Remember:** Choosing a storage solution is not just about where data will be stored. It also involves understanding the data structure, how much information needs to be handled, how it will be processed, and how it will eventually be used.
