# Lakehouse

## 2026-12-10

### Feature

Apache Iceberg V3 tables managed by the Lakehouse runtime catalog support the
built-in `GEOGRAPHY` data type
([Preview](https://cloud.google.com/products#product-launch-stages)).

You can create, insert, query, update, delete, and evolve schemas for Iceberg V3
tables with `GEOGRAPHY` columns with full read and write interoperability across
BigQuery and open source engines like Apache Spark. For more
information, see
[Use the geography data type in Iceberg V3 tables](https://docs.cloud.google.com/lakehouse/docs/use-iceberg-v3-geography-datatype).

---
## 2026-12-02

### Feature

You can view the data products that a Delta Sharing connection catalog has
published to SAP Business Data Cloud (BDC), and unpublish them, in the Google
Cloud console or with the `gcloud biglake data-product-sharing unpublish`
command. Unpublishing deletes the share in SAP BDC and revokes SAP BDC's access
to the shared Apache Iceberg tables. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

For more information, see [View and unpublish data
products](https://docs.cloud.google.com/lakehouse/docs/publish-data-to-sap-bdc#unpublish).

---
## 2026-11-18

### Feature

Lakehouse supports BigQuery [row-level security and column-level security with
dynamic data masking](https://docs.cloud.google.com/lakehouse/docs/fine-grained-access-control) on Apache
Iceberg tables in the Lakehouse runtime catalog
([GA](https://cloud.google.com/products#product-launch-stages)). You can
restrict which rows principals can see and mask sensitive column values by
managing these policies with GoogleSQL DDL statements in BigQuery. On catalogs that use
credential vending mode, the Apache Iceberg REST catalog endpoint vends storage
credentials only to principals that have unmasked access to every protected
column and, if the table has row-level access policies, unfiltered row access.

---
## 2026-11-16

### Feature

You can create, manage, and query
[Apache Iceberg views](https://docs.cloud.google.com/lakehouse/docs/manage-views) in the Lakehouse runtime
catalog from Iceberg-compatible open source engines such as Apache Spark and
Trino through the Apache Iceberg REST catalog endpoint
([Preview](https://cloud.google.com/products#product-launch-stages)). Iceberg
views are open, non-materialized logical tables defined by SQL that you can use
to build modular SQL pipelines and expose curated projections over Apache
Iceberg tables.

---
