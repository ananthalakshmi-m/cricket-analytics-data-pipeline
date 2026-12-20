# Cricket Analytics: End-to-End Data Engineering and Analytics Pipeline

An end-to-end cricket data engineering and analytics project built using **Databricks, PySpark, and Power BI**. The project processes historical and incremental cricket data through a Bronze–Silver–Gold architecture and makes the resulting datasets available for interactive analysis.

## 1. Project Overview

This project builds a data pipeline to ingest, transform, and analyse cricket data sourced from [TigZig](https://www.tigzig.com/apis/database).

It supports both an initial historical data load and incremental ingestion of newly available match data through a REST API.

**Key highlights:**
- Processed over 5 million ball-by-ball records across the historical dataset.
- Implemented a Bronze–Silver–Gold medallion architecture using Delta Lake.
- Built analytical datasets for batting, bowling, fielding, and match statistics.
- Integrated Gold-layer data with Power BI for interactive cricket analysis.
- Configured scheduled incremental pipeline execution and Power BI data refresh.

## 2. Architecture

The pipeline follows a medallion architecture, with historical and incremental ingestion paths converging into a common Bronze layer.

![Cricket Analytics Data Architecture](architecture/architecture.jpg)

**Data flow:**

- **Data Sources:** Historical cricket datasets and the TigZig REST SQL API.
- **Ingestion:** Historical CSV ingestion and incremental API-based ingestion using Python, with pagination and retry handling.
- **Databricks:** Data is processed across Bronze, Silver, and Gold Delta tables.
- **Reporting:** Gold-layer data is queried through a Databricks SQL Warehouse and imported into Power BI.

## 3. Data Pipeline

The project uses two Databricks notebooks:

| Notebook | Purpose |
|---|---|
| `01_history_notebook` | Initial historical data ingestion and transformation across the medallion layers. |
| `02_incremental_notebook` | Fetches newly available match data through the REST API and processes incremental updates. |

**Medallion architecture:**

| Layer | Processing |
|---|---|
| **Bronze** | Stores ingested source data in Delta tables, along with ingestion timestamps. |
| **Silver** | Cleans and standardises data, handles nulls, converts data types, and derives additional fields. |
| **Gold** | Builds analytical datasets, including batting, bowling, fielding, and match statistics. |

The incremental pipeline uses API pagination and retry handling to manage response limits and rate limiting. It is scheduled to run daily at **6:00 AM IST**.

## 4. Power BI Dashboard

The Gold-layer datasets are connected to Power BI through a Databricks SQL Warehouse using Import mode. The dashboard provides interactive views of cricket performance and statistics.

**Dashboard previews:**

**International Cricket**

![International Cricket Dashboard](dashboard/screenshots/international-matches.png)

**Player Analysis**

![Player Analysis Dashboard](dashboard/screenshots/player-performance.png)

The Power BI semantic model is configured for a scheduled daily refresh at **7:00 AM IST**, following the incremental pipeline schedule.

**Power BI file:** [Cricket Analytics Dashboard](dashboard/cricket-analytics.pbix)

*The screenshots above provide static previews. The PBIX file contains the Power BI report; refreshing its data requires access to the configured data source and valid credentials.*

## Technology Stack

| Component | Technologies |
|---|---|
| Data Source | TigZig / Cricsheet |
| Data Ingestion | Python, REST API, Requests |
| Data Processing | Apache Spark, PySpark |
| Data Storage | Delta Lake |
| Data Management | Databricks Unity Catalog |
| Data Querying | Databricks SQL Warehouse |
| Visualisation | Power BI |
| Version Control | Git, GitHub |