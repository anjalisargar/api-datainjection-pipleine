# Azure Databricks Dynamic Medallion Pipeline

##  Overview

This project implements a dynamic Bronze–Silver–Gold Medallion Architecture using Azure Databricks and Delta Lake.

The pipeline ingests data from multiple external APIs, applies validation and transformation logic, and produces aggregated business-ready datasets.

It is designed to be:

- Scalable (supports multiple APIs dynamically)
- Fault-tolerant (retry + metadata state tracking)
- Idempotent
- Production-ready
- Azure-native (ADLS Gen2 + Databricks)

---

## Architecture

### Bronze Layer
- Raw API ingestion
- Append-only Delta table
- Partitioned by event_date
- Stores full JSON payload
- Tracks ingestion timestamp

### Silver Layer
- Schema enforcement
- Data validation rules
- Null filtering
- Deduplication
- Type casting

### Gold Layer
- Aggregations
- Business metrics
- Partitioned output tables
- Ready for BI tools

---

# Execution Flow

1. Orchestrator notebook starts
2. Bronze ingestion executes:
   - Reads API config table
   - Calls APIs with retry logic (3 retries, 10 min interval)
   - Writes raw data to Bronze
   - Updates metadata table
3. Silver transformation runs:
   - Parses JSON
   - Applies validation
   - Writes cleaned Delta table
4. Gold aggregation runs:
   - Computes KPIs
   - Writes partitioned Gold table

---


