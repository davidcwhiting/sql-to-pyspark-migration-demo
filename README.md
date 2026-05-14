# SQL → PySpark Migration with Equivalence Testing

A small notebook demonstrating a disciplined pattern for migrating legacy SQL
transformations into PySpark: rewrite, then **prove** the rewrite is equivalent with an inline assertion before trusting it.

## What's here

- `notebook.ipynb` — the migration demo
- Walks through: legacy SQL → PySpark DataFrame → equivalence test →
    shared intermediate reuse → Spark SQL window function

## Dataset

`samples.nyctaxi.trips` — pre-loaded on every Databricks workspace, no
download or auth required.

## Runtime

Built on Databricks Free Edition (serverless compute). Runs on any
Databricks runtime that supports the `samples` catalog.

## The point

Migrations without verified equivalence are wishful thinking. The
assertion in Step 3 is the engineering.
