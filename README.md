Medallion Architecture Data Pipeline on Databricks (AWS S3)
📌 Overview

This project implements a Medallion Architecture (Bronze → Silver → Gold) data pipeline using Databricks, Apache Spark (PySpark), and Delta Lake on Amazon S3.

It simulates a transportation system where data is ingested, cleaned, transformed, and made analytics-ready through scalable lakehouse design.

🏗️ Architecture
Source: Relational database (simulated ingestion)
Ingestion Layer: Data fetched and stored in S3
Processing Layers:
Bronze → Raw data ingestion
Silver → Cleaned and transformed data
Gold → Aggregated, analytics-ready data
Consumption: Dashboards / analytics tools
⚙️ Tech Stack
PySpark
Delta Lake
Databricks
AWS S3
🔄 Key Features
Implemented 3-layer Medallion Architecture
Built CDC (Change Data Capture) pipelines for incremental updates
Ensured data quality, consistency, and scalability
Designed for analytical and dashboard-ready outputs
🚀 Workflow
Extract data from source system
Load raw data into S3 (Bronze)
Clean & transform data (Silver)
Aggregate & optimize for analytics (Gold)
📊 Use Case

Transportation dataset processing for downstream analytics and reporting.

📎 Future Improvements
Add real-time streaming ingestion
Integrate orchestration (e.g., Airflow)
Enhance monitoring & alerting
