# EV Charging Analytics — Azure Databricks End-to-End Project

Hi, I am **Jogeshwari Wadile**, a Data Engineer working with Azure, Databricks, PySpark and Microsoft Fabric.

This is my end-to-end Azure data engineering project for an EV charging platform. It ingests batch and streaming data, builds a medallion lakehouse on ADLS Gen2, and serves Gold analytics to Power BI.

## Architecture

```
Sources
  REST API entities (stations, chargers, customers, sessions, payments, ...)
  Blob files (CSV / JSON / XML / PDF invoices and reports)
  Event Hub streaming (vehicle battery / charger telemetry)
        |
Azure Data Factory + Databricks notebooks + Structured Streaming
        |
ADLS Gen2 medallion layers
  Bronze: raw, append-only Delta, audit columns
  Silver: cleaned, validated, deduplicated, MERGE upsert Delta
  Gold: star schema dimensions, facts and marts
        |
Power BI dashboards
```

## Tools
Azure Data Factory | Azure Databricks | ADLS Gen2 | Delta Lake | Unity Catalog | Azure Key Vault | Event Hubs | PySpark | SQL | Power BI

## Key patterns
- Metadata-driven ADF ingestion: one generic pipeline driven by entity config
- Incremental load with watermark on `updated_at`, audit table and safe re-runs
- Bronze append-only with ingestion time, source file and pipeline run ID
- Silver data-quality checks, quarantine for bad rows, PII/PCI masking
- Delta MERGE upserts on natural keys for idempotent processing
- Gold star schema: DimStation, DimCharger, DimCustomer, DimVehicle, DimDate, FactChargingSession, FactPayments
- Structured Streaming with checkpoints and watermarks, live Gold mart with 5-minute windows
- Secrets in Key Vault, no credentials in code

## Build checklist
-  Azure setup: resource group, ADLS Gen2 bronze/silver/gold, Key Vault, Databricks, ADF, budget alert
   -  Bronze API ingestion with metadata config and watermark
   -   Bronze blob ingestion for CSV/JSON/XML/PDF
   -    Silver transformation with DQ checks and MERGE
   -   Gold dimensions, facts and marts
   -   Event Hub streaming to Bronze, Silver and live Gold mart
   -   Power BI report and screenshots
   -  Architecture diagram and interview notes

## Power BI report
Revenue by state/city/station, charging sessions, energy kWh, charger uptime, payment status and live charging progress.

---
Built by Jogeshwari Vadile as part of my remote Data Engineer job preparation, using sample/course data and production architecture patterns.
