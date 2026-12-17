# Ecommerce Databricks Lakehouse

A medallion-architecture (bronze → silver → gold) data pipeline built on Databricks with PySpark, Delta Lake, and Unity Catalog. It ingests raw e-commerce CSV data from a Unity Catalog volume and produces analytics-ready dimensions and a fact table.

## Project structure

| Folder | Purpose |
| --- | --- |
| `1_setup/` | Creates the `ecommerce` catalog and its `bronze`, `silver`, and `gold` schemas |
| `2_medallion _processing_dim/` | Dimension pipeline: bronze → silver → gold for brands, categories, products, customers, and calendar |
| `3_medallion_processing_fact/` | Fact pipeline: bronze → silver → gold for order items |

## Data flow

**Source** — CSV files in the Unity Catalog volume `/Volumes/ecommerce/source_data/raw/` (brands, category, products, customers, date, order_items).

**Bronze — raw ingestion.** Each source CSV is read with an explicit schema, enriched with audit columns (`_source_file`, `ingested_at`), and written as Delta tables:

`brz_brands`, `brz_category`, `brz_products`, `brz_customers`, `brz_calendar`, `brz_order_items`

**Silver — cleansing and standardization.** Text fields are trimmed and normalized, and raw string values (prices, quantities, percentages, weights) are cast to proper data types:

`slv_brands`, `slv_category`, `slv_products`, `slv_customers`, `slv_calendar`, `slv_order_items`

**Gold — analytics-ready model.** Conformed dimensions with descriptive attributes and a fact table:

`gld_dim_products` (products joined with brands and categories), `gld_dim_customers` (with country/state → region mapping), `gld_dim_date`, `gld_fact_order_items`

## Run order

1. `1_setup` — create the catalog and schemas
2. `2_medallion _processing_dim` — `1_dim_bronze` → `2_dim_silver` → `3_dim_gold`
3. `3_medallion_processing_fact` — `1_fact_bronze` → `2_fact_silver` → `3_fact_gold`

## Prerequisites

* A Databricks workspace with Unity Catalog enabled
* Source CSV files present in the `ecommerce.source_data` volume

The notebooks run on any cluster or serverless compute with PySpark; run them in the order above.