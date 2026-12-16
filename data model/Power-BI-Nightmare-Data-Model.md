
# Power BI – Nightmare Data Model

##  Project Overview

This project focuses on solving real-world data modeling challenges in Microsoft Power BI.
The objective is to transform a complex and messy dataset containing 23 tables, duplicate records, and problematic relationships into a clean, optimized, and reliable Star Schema data model.
Rather than jumping directly into dashboard development, this project emphasizes the importance of building a strong data foundation for accurate reporting and business intelligence.

##  Project Objectives

- Understand and explore multiple source tables.
- Identify duplicate records and data quality issues.
- Clean and transform data using Power Query.
- Identify Fact and Dimension tables.
- Establish the correct grain of each fact table.
- Design an optimized Star Schema.
- Create meaningful relationships between tables.
- Understand relationship cardinality and cross-filter direction.
- Implement Row-Level Security (RLS).
- Build a reliable foundation for Power BI reporting.

##  Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Star Schema
- Row-Level Security (RLS)

##  Project Workflow

### 1. Data Exploration
- Explore all source tables.
- Understand the business entities and available columns.
- Identify data quality issues and duplicate records.
- Understand relationships between datasets.

### 2. Data Cleaning & Transformation
- Handle duplicate records.
- Clean inconsistent data.
- Standardize column names and data types.
- Prepare tables for dimensional modeling.

### 3. Data Modeling
- Identify Fact and Dimension tables.
- Define the grain of fact tables.
- Consolidate related dimension tables where appropriate.
- Design a Star Schema.
- Establish relationships using appropriate keys.
- Validate cardinality and filter direction.

### 4. Security Implementation
- Configure Row-Level Security.
- Apply user-based security using USERPRINCIPALNAME().
- Restrict regional data access based on user permissions.

### 5. Model Validation
- Validate relationships and filter propagation.
- Check for ambiguous relationship paths.
- Verify data consistency.
- Test security roles.

##  Key Concepts Learned

- Star Schema vs Snowflake Schema
- Fact Tables vs Dimension Tables
- Data Grain
- Primary Keys and Foreign Keys
- One-to-Many and Many-to-Many Relationships
- Active vs Inactive Relationships
- Single vs Both Cross-Filter Directions
- Ambiguous Relationship Paths
- Bridge Tables
- Row-Level Security (RLS)
- USERPRINCIPALNAME()
- Power Query Transformations
- DAX Fundamentals


##  Project Screenshots


### Data Model
<img width="3072" height="1340" alt="image" src="https://github.com/user-attachments/assets/4e19a61c-3c88-4518-bf74-98d7d7d90142" />

### Relationships
<img width="1708" height="1410" alt="image" src="https://github.com/user-attachments/assets/79353308-87d1-4db7-9d45-3402668d5399" />
<img width="1678" height="1334" alt="image" src="https://github.com/user-attachments/assets/1e28b9e0-d193-48b0-bd0f-82700b9a27e9" />

### Row-Level Security
<img width="2204" height="1292" alt="image" src="https://github.com/user-attachments/assets/59a06473-da1a-4283-889a-3898b2b4ceae" />
<img width="2676" height="1424" alt="image" src="https://github.com/user-attachments/assets/4ba37b5b-4db1-4ff9-bb52-0b9009d22f4f" />


##  Learning Outcome

This project helped me understand that successful Power BI development starts with proper data modeling, not just creating attractive dashboards.

A well-designed data model improves data consistency, simplifies DAX calculations, supports reliable reporting, and makes Power BI solutions easier to maintain.

## Reference

**Original Learning Resource:**

[Power BI Nightmare Data Model – Baraa Khatib Salkini](https://www.youtube.com/watch?v=0A2k62YEbfI)

This project is created for educational and portfolio purposes, based on the concepts explored in the reference tutorial.

##  Author

Suraj Yadav

Data Analyst | Power BI | SQL | Tableau | Python

