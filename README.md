# Big Data-Based Marketing Campaign Analytics & Client Performance Insights

## Project Overview

This project implements a Hadoop-based Big Data analytics solution to analyze marketing campaign performance, client budget allocation, platform effectiveness, and conversion metrics.

The solution processes 50,000 synthetic marketing campaign records using the Hadoop ecosystem, integrating HDFS, Apache Pig, MapReduce, Apache Hive, and Apache HBase within a Docker-based environment.

The objective is to replace manual spreadsheet-based analysis with a centralized, scalable, and efficient data processing pipeline that generates meaningful business insights.

## Business Objectives

- Identify digital platforms generating the highest engagement and conversions.
- Analyze client-wise marketing budget allocation and conversion performance.
- Identify high-budget and high-performing marketing campaigns.
- Evaluate service-type performance using campaign metrics.
- Analyze campaign manager workload distribution.
- Generate consolidated campaign statistics for reporting and decision-making.
- Enable fast retrieval of individual campaign records.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Synthetic marketing dataset generation |
| Hadoop HDFS | Distributed storage of campaign data |
| Apache Pig | Data cleaning, filtering, grouping, and aggregation |
| MapReduce | Distributed data processing |
| Apache Hive | SQL-based analytical queries and reporting |
| Apache HBase | NoSQL storage and fast campaign record retrieval |
| Docker | Containerized Hadoop ecosystem deployment |

## Dataset Description

**Dataset:** `marketing_campaign_dataset.csv`

**Records:** 50,000 synthetic marketing campaign records.

The dataset contains the following attributes:

- campaign_id
- client_name
- service_type
- platform
- campaign_manager
- campaign_date
- budget
- impressions
- clicks
- conversions

The dataset supports platform-wise, service-wise, client-wise, and campaign-level performance analysis.

## Solution Architecture

The project follows a structured Big Data processing pipeline:

1. **Data Ingestion:** Generate the synthetic marketing campaign dataset using Python.
2. **Distributed Storage:** Upload and store the dataset in Hadoop Distributed File System (HDFS).
3. **Data Processing:** Use Apache Pig to clean, filter, group, and aggregate campaign records through MapReduce.
4. **Data Analysis:** Load campaign data into Apache Hive and execute HiveQL queries to generate business insights.
5. **Data Retrieval:** Store campaign records in Apache HBase using `campaign_id` as the row key for efficient retrieval.

## Implementation & Analysis

The implementation demonstrates the following operations:

### HDFS
- Created project directories in HDFS.
- Uploaded the marketing campaign dataset.
- Verified input data and processed output directories.

### Apache Pig & MapReduce
- Loaded and processed campaign records.
- Performed filtering, grouping, and aggregation.
- Generated analytical outputs, including:
  - Total campaign count.
  - Platform-wise campaign count.
  - Total budget by platform.
  - Average budget and conversions.
  - Platform-wise clicks.
  - Service-wise conversions.
  - Top 10 campaigns by budget.

### Apache Hive
- Created the `bds_situated_learning` database.
- Created and populated the `marketing_campaign` table.
- Executed HiveQL queries for:
  - Total marketing budget by platform.
  - Client-wise budget and conversions.
  - Platform-wise campaign, click, and conversion statistics.
  - Average clicks by service type.
  - Campaign performance analysis.

### Apache HBase
- Created the HBase namespace and marketing campaign table.
- Used `campaign_id` as the row key.
- Demonstrated `put`, `get`, `scan`, and `count` operations.

## Project Outputs

The following implementation screenshots demonstrate dataset generation, HDFS ingestion, Pig processing, Hive analytics, and HBase operations.

### 1. Dataset Generation & HDFS Ingestion

![Dataset Generation](outputs/dataset_generation.png)

![HDFS Ingestion](outputs/hdfs_ingestion.png)

### 2. HDFS Verification

![HDFS Input Dataset](outputs/hdfs_namenode_input.png)

![HDFS Pig Output Directories](outputs/hdfs_pig_output_directories.png)

### 3. Apache Pig & MapReduce Processing

![Pig Execution](outputs/pig_execution.png)

![Pig Outputs](outputs/pig_outputs.png)

### 4. Apache Hive Analytics

![Hive Database](outputs/hive_database.png)

![Hive Analytics](outputs/hive_analytics.png)

![Platform Analysis](outputs/platform_analysis.png)

![Client Analysis](outputs/client_analysis.png)

### 5. Apache HBase Operations

![HBase Operations](outputs/hbase_operations.png)

## Key Outcomes

- Successfully processed 50,000 synthetic marketing campaign records.
- Demonstrated integration of five Hadoop ecosystem technologies: HDFS, Pig, MapReduce, Hive, and HBase.
- Generated eight Pig output datasets.
- Performed platform-wise, client-wise, and service-wise campaign analysis.
- Enabled SQL-based analytical reporting through Hive.
- Demonstrated individual campaign record retrieval using HBase.
- Implemented the Hadoop ecosystem using Docker containers.

## Business Impact

The implemented solution provides centralized visibility into marketing campaign performance, budget utilization, and conversion metrics.

It supports more informed marketing budget allocation, platform selection, campaign evaluation, and client performance monitoring.

## Future Scope

- Integrate real-time campaign data ingestion using Apache Kafka.
- Extend data processing to semi-structured JSON and log files.
- Integrate Hive and HBase with BI tools for interactive dashboards.
- Introduce predictive analytics for conversion forecasting and budget optimization.

## Repository Structure

```text
Big-Data-Marketing-Campaign-Analytics/
│
├── README.md
├── data/
│   └── marketing_campaign_dataset.csv
├── architecture/
│   └── solution_architecture.png
└── outputs/
    ├── dataset_generation.png
    ├── hdfs_ingestion.png
    ├── hdfs_namenode_input.png
    ├── hdfs_pig_output_directories.png
    ├── pig_execution.png
    ├── pig_outputs.png
    ├── hive_database.png
    ├── hive_analytics.png
    ├── platform_analysis.png
    ├── client_analysis.png
    └── hbase_operations.png
```
