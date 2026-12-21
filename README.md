# SQL Data Warehouse & Business Intelligence Project

![SQL](https://img.shields.io/badge/SQL-Data%20Warehouse-blue)
![Architecture](https://img.shields.io/badge/Architecture-Medallion-orange)
![Status](https://img.shields.io/badge/Project-In%20Progress-yellow)
![BI](https://img.shields.io/badge/Business%20Intelligence-Analytics-green)

## 📌 Project Overview

This project demonstrates the end-to-end development of a modern **SQL Data Warehouse** using the Medallion Architecture (Bronze, Silver, and Gold layers).

The objective is to transform raw business data into clean, structured, and business-ready datasets that can be used for advanced analytics, business intelligence, and reporting.

The project covers the complete data journey, starting from raw data ingestion and transformation to data modeling, SQL-based analysis, and interactive BI dashboards.

### 🎯 Project Objectives

- Design and implement a modern data warehouse using SQL.
- Implement Medallion Architecture with Bronze, Silver, and Gold layers.
- Develop ETL processes for data extraction, transformation, and loading.
- Perform data cleaning, validation, and standardization.
- Integrate data from multiple source files or systems.
- Build analytical data models using fact and dimension tables.
- Perform SQL-based exploratory and business analysis.
- Develop interactive BI dashboards and reports.
- Generate actionable insights to support business decision-making.

---

## 🏗️ Data Architecture

This project follows the **Medallion Architecture**, consisting of three layers:

<img width="739" height="447" alt="Data Warehouse Project Architecture-Page-1 drawio" src="https://github.com/user-attachments/assets/a5a90ee8-2234-49b4-9d1e-faaed1b86885" />


### 1. Bronze Layer – Raw Data

- Stores raw data directly from source systems.
- Loads data from CSV files or other source systems into SQL Server.
- Preserves the original structure and values of source data.
- Performs minimal transformations during ingestion.
- Maintains a raw-data foundation for downstream processing.

### 2. Silver Layer – Cleaned & Transformed Data

- Performs data cleaning and standardization.
- Handles missing values, duplicates, and inconsistent records.
- Applies data type conversions and formatting.
- Resolves data quality issues.
- Integrates data from different source systems.
- Creates consistent and reliable datasets for analysis.

### 3. Gold Layer – Business-Ready Data

- Contains business-ready datasets.
- Implements dimensional data modeling.
- Creates fact and dimension tables.
- Follows a Star Schema wherever appropriate.
- Organizes data for analytical queries and reporting.
- Serves as the primary data source for BI dashboards.

### Medallion Architecture Workflow

```mermaid
flowchart TD
    A[Source Systems / CSV Files] --> B[Bronze Layer]
    B --> C[Silver Layer]
    C --> D[Gold Layer]
    D --> E[SQL Analytics]
    D --> F[BI & Reporting]
    E --> G[Business Insights]
    F --> G
```

---

## 🔄 Project Workflow

The project is divided into the following phases:

| Phase | Description |
|---|---|
| 01 | Project Planning & Requirement Analysis |
| 02 | Data Exploration & Understanding |
| 03 | Data Warehouse Architecture Design |
| 04 | Bronze Layer – Data Ingestion |
| 05 | Silver Layer – Data Cleaning & Transformation |
| 06 | Gold Layer – Data Modeling |
| 07 | SQL-Based Exploratory Data Analysis |
| 08 | Business Intelligence & Dashboard Development |
| 09 | Reporting, Insights & Documentation |

---

## 📂 Repository Structure

```text
sql-data-warehouse-project/
│
├── datasets/
│   ├── source_1/
│   ├── source_2/
│   └── additional_sources/
│
├── docs/
│   ├── project_requirements.md
│   ├── data_architecture.png
│   ├── data_flow.png
│   ├── data_model.png
│   └── data_dictionary.md
│
├── scripts/
│   ├── init_database.sql
│   │
│   ├── bronze/
│   │   ├── ddl_bronze.sql
│   │   └── load_bronze.sql
│   │
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── load_silver.sql
│   │
│   ├── gold/
│   │   └── ddl_gold.sql
│   │
│   └── analysis/
│       ├── exploratory_data_analysis.sql
│       └── business_analysis.sql
│
├── tests/
│   ├── bronze_quality_checks.sql
│   ├── silver_quality_checks.sql
│   └── gold_quality_checks.sql
│
├── bi_reports/
│   ├── dashboard.pbix
│   └── dashboard_screenshots/
│
└── README.md
```

*Note: The folder structure will evolve as the project progresses.*

---

## 🛠️ Technologies & Tools

| Tool | Purpose |
|---|---|
| SQL Server | Database and Data Warehouse |
| SQL / T-SQL | Data extraction, transformation, and analysis |
| SSMS | SQL development and database management |
| Git & GitHub | Version control and project documentation |
| Power BI | Interactive dashboards and reporting |
| Draw.io | Data architecture and data model diagrams |
| Excel | Data exploration and validation |

---

## 📋 Project Requirements

### 1. Data Engineering – Building the Data Warehouse

**Objective:**

Develop a centralized data warehouse that integrates data from multiple sources and makes it suitable for analytical processing.

**Specifications:**

- Data Sources: Import data from available source files and systems.
- Data Ingestion: Load raw source data into the Bronze layer.
- Data Quality: Identify and resolve data quality issues in the Silver layer.
- Data Transformation: Standardize, clean, and integrate datasets.
- Data Modeling: Develop fact and dimension tables in the Gold layer.
- Documentation: Document the data architecture, data flow, and data model.
- Validation: Perform data quality checks across all three layers.

### 2. SQL Analytics – Data Analysis

**Objective:**

Use SQL queries to explore business data and identify meaningful trends, patterns, and insights.

**Areas of Analysis:**

- Exploratory Data Analysis (EDA)
- Customer Analysis
- Product Analysis
- Sales and Revenue Analysis
- Business Performance Analysis
- Trend and Comparative Analysis
- Key Performance Indicators (KPIs)

### 3. Business Intelligence – Reporting & Visualization

**Objective:**

Develop interactive dashboards and reports using business-ready data from the Gold layer.

**Specifications:**

- Connect Power BI to the Gold layer of the data warehouse.
- Develop an analytical data model.
- Create meaningful KPIs and business metrics.
- Design interactive dashboards and visualizations.
- Implement filters, slicers, and drill-down capabilities.
- Present key business findings through visual reports.

**Expected BI Deliverables:**

- Executive Summary Dashboard
- Sales Performance Dashboard
- Customer Insights Dashboard
- Product Performance Dashboard
- Business KPI Reports

*The final dashboards and reporting scope will depend on the business requirements and available datasets.*

---

## 📊 Expected Project Deliverables

| Deliverable | Description |
|---|---|
| Data Architecture | Medallion Architecture diagram |
| SQL Scripts | Database creation, ingestion, transformation, and analysis |
| Bronze Layer | Raw source data |
| Silver Layer | Cleaned and standardized data |
| Gold Layer | Business-ready analytical data |
| Data Model | Fact and dimension tables |
| Data Quality Tests | Validation and consistency checks |
| SQL Analysis | Business queries and analytical insights |
| BI Dashboards | Interactive Power BI reports |
| Documentation | Project requirements, data dictionary, and findings |

---

## 🚀 Project Execution

The project will be developed in the following sequence:

1. Understand the business requirements and available datasets.
2. Explore the raw data and identify data quality issues.
3. Design the data warehouse architecture.
4. Create the database and required schemas.
5. Develop the Bronze layer and ingest raw data.
6. Develop the Silver layer and perform data cleaning.
7. Develop the Gold layer and implement dimensional modeling.
8. Perform SQL-based exploratory and business analysis.
9. Connect the Gold layer to Power BI.
10. Build interactive dashboards and reports.
11. Document the results, insights, and project learnings.

---

## 📈 Business Value

This project demonstrates how raw data can be transformed into meaningful business intelligence through a structured data warehouse.

The final solution aims to:

- Improve data quality and consistency.
- Centralize information from multiple sources.
- Enable efficient analytical queries.
- Provide visibility into business performance.
- Identify trends and opportunities.
- Support data-driven business decisions.

---

## 📌 Project Status

🚧 **Currently in Progress**

The project is being developed phase by phase, starting with data exploration and warehouse architecture, followed by SQL transformations, analytical modeling, and BI dashboard development.

---

## 👩‍💻 Author

**Jaya Lahoti**

Aspiring Data Analyst | SQL | Data Warehousing | Power BI | Business Intelligence

This repository is part of my Data Analytics portfolio, showcasing practical skills in SQL, data engineering concepts, data modeling, and business intelligence.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

