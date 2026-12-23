# Data Engineering Cheatsheet

## Contents
1. [Foundations](#1-foundations)
2. [Engineer vs. Scientist](#2-engineer-vs-scientist)
3. [Data Pipelines and ETL](#3-data-pipelines-and-etl)
4. [Data Structures](#4-data-structures)
5. [SQL Databases](#5-sql-databases)
6. [Data Processing](#6-data-processing)
7. [Scheduling](#7-scheduling)
8. [Parallel Computing](#8-parallel-computing)
9. [Cloud Computing](#9-cloud-computing)
10. [Worked Example](#10-worked-example)

## 1. Foundations

**Goal of data engineering:** deliver the correct data, in the right form, to the right people, as efficiently as possible.

**Data workflow:** Collect & Ingest → Prepare → Exploit → Experiment / Predict

Data engineers mainly own the first step: ingesting and storing data.

**Big data** is too large to handle easily with traditional methods. Main sources, by volume: sensors and devices, social media, enterprise data, VoIP.

| The 5 Vs | Question it answers |
|---|---|
| Volume | How much? |
| Variety | What types? |
| Velocity | How fast? |
| Veracity | How trustworthy? |
| Value | How useful? |

## 2. Engineer vs. Scientist

| | Data Engineer | Data Scientist |
|---|---|---|
| Focus | Infrastructure | Analysis and prediction |
| Workflow | Ingest and store | Prepare, explore, experiment |
| Pipelines | Builds them | Uses their output |
| SQL | Creates, updates, transforms | Queries |
| Languages | Python, Java, SQL | Python, R, SQL |
| Strength | Software | Analytics |

## 3. Data Pipelines and ETL

A **data pipeline** automates moving data between systems. It can extract, transform, combine, validate, and load, which reduces manual work and errors.

**ETL** = Extract → Transform → Load. Data is transformed *before* it is stored.

> Every ETL process is a pipeline, but not every pipeline is ETL.

A **data lake** stores large amounts of data, often in raw form.

```mermaid
flowchart LR
    A[Apps and websites] --> B[Ingestion]
    B --> C[(Data lake)]
    C --> D[Validate and transform]
    D --> E[(Databases)]
    E --> F[Data scientists and apps]
```

## 4. Data Structures

| | Structured | Semi-structured | Unstructured |
|---|---|---|---|
| Schema | Fixed | Flexible | None |
| Examples | Employee table | JSON, XML, YAML | Text, audio, images, video |
| Typical storage | Relational database | NoSQL database | Data lake |
| Ease of search | Easy | Relatively easy | Difficult |

- About 20% of data is structured.
- Metadata (genre, tags) and machine learning can add structure to unstructured data.

## 5. SQL Databases

An **RDBMS** stores data in related tables. A **schema** defines the tables and their relationships.

| Type | Stores | Example |
|---|---|---|
| `INTEGER` | Whole numbers | `1001` |
| `VARCHAR(255)` | Text up to 255 characters | `'Engineering'` |
| `BOOLEAN` | True or false | `TRUE` |

| Keyword | Purpose |
|---|---|
| `CREATE TABLE` | Make a new table |
| `SELECT` | Choose columns |
| `FROM` | Choose the table |
| `WHERE` | Filter rows |
| `LIKE` | Match a text pattern (`%` = any text) |

**Implementations:** PostgreSQL, MySQL, SQL Server, Oracle Database, SQLite

## 6. Data Processing

**Data processing** converts raw data into meaningful information.

- **Why:** lower storage, processing, and network costs, and faster analysis.
- **Tasks:** clean, tidy, transform, validate, compress, and extract metadata.
- **Missing values:** reject the record, leave it blank, or use a default.
- **View:** the output of a stored query, useful for combining tables.
- **Index:** speeds up data retrieval.
- **Tool:** Apache Spark.

**Spotflix:** `.wav` / `.flac` → `.ogg` (smaller files, slightly lower quality).

## 7. Scheduling

Scheduling is the glue of a data system. It controls when tasks run, their order, and their dependencies.

| Method | Trigger | Example |
|---|---|---|
| Manual | A person | Update an office transfer by hand |
| Time | The clock | Update employees at 6:00 AM |
| Sensor | A condition | Run when an employee is added |

| | Batch | Stream |
|---|---|---|
| Handles | Groups of records | Records as they arrive |
| Delay | Until the next run | Near-immediate |
| Example | Overnight revenue update | New user signup |

**Tools:** Apache Airflow, Luigi

## 8. Parallel Computing

**Split → Distribute → Process → Combine**

- **Benefits:** more processing power and less memory needed per computer.
- **Costs:** data movement, communication, splitting, and merging.
- Use it when the time saved is greater than the overhead.

**T-shirt example:** split (10 min) + fold (75 min) + collect (5 min) = **90 min**, compared with 150 min for one senior worker.

## 9. Cloud Computing

| Model | Meaning |
|---|---|
| On-premises | You own and maintain the servers |
| Cloud | You rent resources and scale as needed |
| Multicloud | You use more than one provider |

| Service | AWS | Azure | Google Cloud |
|---|---|---|---|
| Object storage | S3 | Blob Storage | Cloud Storage |
| Compute | EC2 | Virtual Machines | Compute Engine |
| Relational database | RDS | Azure SQL Database | Cloud SQL |

- **Benefits:** scalability, less hardware to maintain, lower latency, geographic replication.
- **Risks:** security, privacy, compliance, vendor lock-in.
- **Multicloud trade-off:** less vendor dependence and more resilience, but more complex security and governance.

## 10. Worked Example

**Task:** create an employee table, then find people in data roles.

```sql
CREATE TABLE employees (
  employee_id INTEGER,
  first_name  VARCHAR(255),
  last_name   VARCHAR(255),
  role        VARCHAR(255),
  full_time   BOOLEAN
);

INSERT INTO employees VALUES
  (1, 'Vivian', 'Cruz', 'Data Engineer', TRUE),
  (2, 'Julian', 'Reyes', 'Data Scientist', TRUE),
  (3, 'Mara', 'Santos', 'Designer', FALSE);

SELECT first_name, last_name
FROM employees
WHERE role LIKE '%Data%';
```

**Result** (row order may differ)

| first_name | last_name |
|---|---|
| Vivian | Cruz |
| Julian | Reyes |
