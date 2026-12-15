# Managed Service for Apache Spark

## 2026-12-10

### Announcement

The following **Managed Service for Apache Spark**
(formerly Google Cloud Serverless for Apache Spark) subminor
[runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions#supported-dataproc-serverless-for-spark-runtime-versions)
are available:

* 1.2.93
* 2.2.93
* 2.3.46

### Breaking

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark): Upgraded OpenLineage from `1.10.3` to `1.49.2` and added
`transports-gcplineage` (`1.34.5`) in runtime versions `1.2.93` and `2.2.93`,
aligning them with runtime `2.3`.

* **Lineage transport changes:** Removed the `datacatalog` and `kinesis`
  lineage transport implementations and changed the default lineage transport
  from `datacatalog` to `gcplineage`. Workloads that explicitly set
  `spark.openlineage.transport.type=datacatalog` or `kinesis` must migrate to
  `gcplineage`.
* **Lineage format changes:** Data lineage process naming (`processId`
  normalization) and run attributes (moved from `environment-properties` to
  `gcp_dataproc`) now use the OpenLineage `1.23` and later format.

### Feature

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark) runtime version `2.3.46` preinstalls the
`google-cloud-managed-mlflow` (`0.1.1`) and `mlflow` (`3.18.0`) Python
packages, along with their required dependencies (including `fastapi`, `flask`,
`starlette`, and `uvicorn`).

Because `mlflow` is preinstalled, Hugging Face `Trainer` workloads in `2.3.46`
that don't set `report_to` automatically log to MLflow (`report_to` defaults to
all installed integrations). To opt out, set `report_to="none"` or
`DISABLE_MLFLOW_INTEGRATION=TRUE`.

### Change

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark) runtime versions `1.2.93`, `2.2.93`, and `2.3.46` include the
following component, dependency, and security updates:

* **Spark BigQuery connector (`2.3.46`):** Downgraded the Spark BigQuery
  connector from `0.46.2` to `0.42.5` to preserve `0.42.x` behavior while
  including dependency security fixes. This reverts the `0.46.2` behavior
  changes introduced in `2.3.45` (for example,
  `REPEATED RECORD<key NULLABLE, value>` columns are read as `MAP`, full
  query pushdown is restored, and `0.42.x` view materialization and indirect
  write semantics apply). To use a different connector version for a
  workload, set the `dataproc.sparkBqConnector.version` or
  `dataproc.sparkBqConnector.uri` property.
* **Spark BigQuery connector (`1.2.93` and `2.2.93`):** Upgraded the Spark
  BigQuery connector from `0.36.4` to `0.36.6` in runtimes `1.2.93` and
  `2.2.93` to address dependency security vulnerabilities.
* **OpenLineage transport and AlloyDB connector (`2.3.46`):** Upgraded
  `transports-gcplineage` from `1.34.2` to `1.34.5` and the AlloyDB connector
  from `1.0.5` to `1.0.6` in runtime `2.3.46`.
* **Metastore proxy, Delta Lake, and Iceberg updates (`1.2.93`, `2.2.93`, and
  `2.3.46`):** Upgraded `hms-proxy` (`dpms-proxy`) from `v0.0.81` to
  `v0.0.82` and rebuilt Delta Lake `3.2.1` JARs (`3.2.1-20261208`) across all
  three runtimes, and rebuilt Iceberg `1.6.1` JARs (`1.6.1-google-4`) in
  `1.2.93` with updated dependencies.

---
## 2026-12-03

### Announcement

The following **Managed Service for Apache Spark**
(formerly Google Cloud Serverless for Apache Spark) subminor
[runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions#supported-dataproc-serverless-for-spark-runtime-versions)
are available:

* 1.2.92
* 2.2.92
* 2.3.45

### Breaking

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark) runtime versions `1.2.92`, `2.2.92`, and `2.3.45` include the
following breaking changes and potential breaking changes:

* **Spark BigQuery connector (`0.42.3` to `0.46.2`) breaking changes in
  `2.3.45`:** Upgraded the Spark BigQuery connector to `0.46.2`. For all
  changes, see the
  [Spark BigQuery connector release notes](https://github.com/GoogleCloudDataproc/spark-bigquery-connector/blob/master/CHANGES.md).
  Breaking and behavior changes include:
  + `REPEATED RECORD<key NULLABLE, value>` columns are read as
    `ARRAY<STRUCT>` instead of `MAP`.
  + Full query pushdown is removed (`enablePushdownSession` has no
    effect).
  + View reads (`viewsEnabled`) materialize into temporary tables in the
    view's dataset (or in `materializationDataset`), and require the
    `bigquery.tables.create` permission on that dataset.
  + Indirect Structured Streaming writes in `append` output mode don't
    update table metadata, such as column descriptions or
    `bigQueryTableLabels`. For Structured Streaming, the connector updates
    table metadata only on `WRITE_TRUNCATE` writes (for example, `complete`
    output mode). Batch indirect `SaveMode.Append` writes continue to update
    table metadata.
  + Indirect `SaveMode.Overwrite` writes with
    `spark.sql.sources.partitionOverwriteMode=DYNAMIC` apply dynamic
    partition overwrite only to partitioned BigQuery tables. Writes to
    unpartitioned tables run a `WRITE_TRUNCATE` load job using the Spark
    DataFrame schema, replacing the existing table schema and column names
    when they differ.
* **Potential breaking changes across `1.2.92`, `2.2.92`, and `2.3.45`:**
  + **Custom container privilege restrictions:** Custom containers that
    rely on `setuid` binaries or Linux file capabilities to elevate
    privileges fail with `EPERM`. Configure custom container workloads to
    run as non-root without privilege elevation.
  + **Removed Python packages:** Removed `fastapi`, `fastapi-cli`,
    `starlette`, `uvicorn`, `uvloop`, `gradio`, and `gradio_client` across
    all three runtimes (plus `async-timeout` and `dask-expr` in `1.2.92`
    and `2.2.92`). Workloads that import these packages must install them
    through job dependencies or custom containers.
  + **Removed classpath JARs:** Removed `ini4j-0.5.4.jar`,
    `checker-qual-3.42.0.jar` (replaced by `jspecify-1.0.1.jar` for Guava
    `33.7.2-jre`), `netty-tcnative-boringssl-static`, and
    `netty-tcnative-classes` (`2.0.61.Final`) across all three runtimes,
    and removed `grpc-inprocess-1.62.2.jar` and
    `annotations-api-6.0.53.jar` in `1.2.92`. Custom workloads that import
    these JARs directly from the system classpath must shade or bundle
    them.
  + **Java library upgrades:** Upgraded `aircompressor` (`0.26`/`0.27` to
    `2.0.3`, which drops Java 8 and changes internal
    `io.airlift.compress.*` APIs), `grpc-*` (`1.62.2` to `1.73.0` in
    `1.2.92` and `2.2.92`), `jackson-*` (`2.17.3` to `2.18.11`), `guava`
    (`33.1.0-jre` to `33.7.2-jre`), and `jline`
    (`3.22.0` to `3.30.15` in `2.2.92` and `2.3.45`).
  + **Major Python ecosystem upgrades:** Upgraded `pyarrow` (`15.0` to
    `25.0.1`), `langchain` (`0.2.17`/`0.3.27` to `1.3.9`), `langchain-core`
    (`0.2.43`/`0.3.81` to `1.6.10`), `langchain-text-splitters`
    (`0.2.4`/`0.3.9` to `1.1.3`), `dask` and `distributed`
    (`2024.5.2`/`2025.5.1` to `2026.1.1`), `datasets` (`2.14.4`/`3.6.0` to
    `5.0.1`), `cryptography` (`50.0.2`), `pyopenssl` (`26.4.0`), `cffi`
    (`2.0.0`), `filelock` (`4.3.1`), `pillow` (`13.0.0`),
    `sentence-transformers` (`5.6.1`), `oauthlib` (`4.0.1`), `packaging`
    (`26.3`), `setuptools` (`81.0`), `pip` (`26.2.2`), and `virtualenv`
    (`21.14.13`), plus `narwhals` (`2.30.0`) in `2.3.45`, and `rich`
    (`15.0.0`), `xxhash` (`4.1.0`), and `jaraco.context` (`6.1.2`) in
    `1.2.92` and `2.2.92`. Also includes minor upgrades with potential
    compatibility changes: `transformers` (`4.57.6`), `huggingface_hub`
    (`0.36.0`), `nltk` (`3.10.4`), `urllib3` (`2.8.0`), and in `2.3.45`
    `google-cloud-aiplatform` (`1.148.1`), `google-genai` (`1.67.0`),
    `protobuf` (`5.29.6`, which switches to a self-contained PyPI `upb`
    wheel), and `opentelemetry-instrumentation` /
    `opentelemetry-semantic-conventions` (`0.66b1`).

For per-runtime package tables and compatibility remarks, see
[Serverless library upgrades](https://docs.cloud.google.com/managed-spark/docs/release-notes/serverless-library-upgrades).

### Feature

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark) runtime versions `1.2.92`, `2.2.92`, and `2.3.45` add the
following features:

* **AlloyDB connector (`2.3.45`):** Packaged the AlloyDB connector
  (`1.0.5`) in runtime `2.3.45`, activated on demand for workloads that
  configure an AlloyDB Agent Mode catalog.
* **Spark SQL AI functions (`2.2.92` and `2.3.45`):** Added the shaded
  `spark-ai-functions` (`0.1.0-google-1`) extension, opt-in with
  `spark.dataproc.ai.functions.enabled=true` (inactive by default).
* **Lightning Engine execution updates (`1.2.92`, `2.2.92`, and
  `2.3.45`):**
  + Enabled Iceberg Low Shuffle Merge by default for Lightning Engine
    (`spark.dataproc.sql.optimizer.lowShuffleMerge.enabled=true`).
  + Removed the forced disable setting for
    `spark.gluten.sql.columnar.backend.velox.flushablePartialAggregation`,
    making flushable partial aggregation configurable.

### Change

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark) runtime versions `1.2.92`, `2.2.92`, and `2.3.45` include the
following component, dependency, and security updates:

* **Apache Spark and Apache Gluten (`1.2.92`):** Upgraded Apache Spark and
  PySpark from `3.5.1` to `3.5.3`, and upgraded Apache Gluten from `1.2.0-2`
  to `1.6.0`, in line with Spark `3.5.3` in the `2.2` and `2.3` runtimes.
* **Cloud Storage connector and Apache Hadoop (`1.2.92`, `2.2.92`, and
  `2.3.45`):** Upgraded the Cloud Storage connector to `3.0.23` in runtimes
  `1.2.92` and `2.2.92` (from `3.0.20`) and to `3.1.22` in runtime `2.3.45`
  (from `3.1.20`). Upgraded Apache Hadoop client and cloud-storage libraries
  from `3.3.5` to `3.3.6` across all three runtimes.
* **Metastore, OpenLineage, and Iceberg updates:** Upgraded
  `bigquery-metastore-client` to `0.0.20261201` (from `0.0.20260825`) and
  `hms-proxy` (`dpms-proxy`) to `v0.0.81` (from `v0.0.80`) across all three
  runtimes. Upgraded OpenLineage to `1.49.2` (from `1.49.1`) in `2.3.45`,
  and rebuilt Iceberg runtime bundles (`1.6.1` and `1.10.0` in `2.2.92`;
  `1.9.0` and `1.10.0` in `2.3.45`).
* **Python and Java library upgrades:** Upgraded Python and Java dependencies
  to address bug fixes and security vulnerabilities. For package-by-package
  tables of major and minor upgrades in `1.2.92`, `2.2.92`, and `2.3.45`, see
  [Serverless library upgrades](https://docs.cloud.google.com/managed-spark/docs/release-notes/serverless-library-upgrades).

---
## 2026-12-01

### Feature

Managed Service for Apache Spark (formerly Google Cloud Serverless for Apache
Spark): In
[runtime version 4.0](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-4.0),
batch workloads and interactive sessions that don't specify a subnetwork
create and use a Google-managed VPC network with an internal
IPv6-only regional subnetwork. Workloads consume zero IPv4 addresses and don't
require a `default` VPC network. You can also specify an IPv4-only or internal
IPv6-only subnetwork. For more information, see
[Managed Service for Apache Spark network configuration](https://docs.cloud.google.com/managed-spark/docs/concepts/network-serverless).

### Change

Managed Service for Apache Spark (formerly Google Cloud Serverless for Apache
Spark): In
[runtime version 4.0](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-4.0#unsupported),
batch workloads and interactive sessions without `ttl` default to 1 hour.
Earlier runtimes default to 4 hours for batch workloads (runtimes `1.2` and
`2.1` through `3.0`) and 24 hours for interactive sessions. Because `ttl` is
measured from submission and includes queued provisioning wait time, set `ttl`
explicitly for workloads needing more than 1 hour.

---
## 2026-11-27

### Feature

**Private Preview: Managed Service for Apache Spark on GKE v2**

Run fully managed Apache Spark workloads natively on your Standard GKE clusters with the next-generation Managed Service for Apache Spark on GKE.

To enroll in the preview and get projects allowlisted, reach out to dataproc-previews@google.com.

---
## 2026-11-23

### Announcement

The following **Managed Service for Apache Spark**
(formerly Google Cloud Serverless for Apache Spark) subminor
[runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions#supported-dataproc-serverless-for-spark-runtime-versions)
are available:

* 1.2.91
* 2.2.91
* 2.3.44
* 3.0.19
* 4.0.1

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-image-versions):

* 2.2.90-debian12, 2.2.90-rocky9, 2.2.90-ubuntu22, 2.2.90-ubuntu22-arm
* 2.3.39-debian12, 2.3.39-ml-ubuntu22, 2.3.39-rocky9, 2.3.39-ubuntu22, 2.3.39-ubuntu22-arm
* 3.0.5-debian13, 3.0.5-ml-ubuntu24, 3.0.5-rocky9, 3.0.5-ubuntu24

### Security

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) image
versions `2.2.90`, `2.3.39`, and `3.0.5`, and **Serverless Spark** runtime
versions `1.2.91`, `2.2.91`, `2.3.44`, `3.0.19`, and `4.0.1` address the OpenJDK
vulnerability
[CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938)
(Java4Shell). For more information, see security bulletin
[GCP-2026-082](https://docs.cloud.google.com/support/bulletins#gcp-2026-082).

---
## 2026-11-19

### Announcement

Managed Service for Apache Spark (formerly Dataproc on Compute Engine): cluster
[image version 4.0](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-4.0)
is generally available
([GA](https://cloud.google.com/products#product-launch-stages)) with the
following image versions:

* `4.0.0-debian13`, `4.0.0-ml-ubuntu24`, `4.0.0-rocky9`, and `4.0.0-ubuntu24`

  + The `4.0.0-ml-ubuntu24` image extends the `4.0` base image with machine
    learning libraries and GPU support.

Image version `4.0` is a lightweight image that contains the following
pre-installed components, reducing exposure to Common Vulnerabilities and
Exposures (CVEs):

* Apache Gluten 1.6
* Apache Hadoop 3.5.0
* Apache Hive 4.2.0
* Apache Iceberg 1.12.0 (pre-installed optional component)
* Apache Spark 4.2.0
* Apache Tez 0.10.5
* Cloud Storage Connector 4.0.7
* Conscrypt 2.6
* Delta Lake 4.4.0 (pre-installed optional component)
* Java 25 for Spark workloads, with Java 21 for backward compatibility
* Python 3.13 with Pixi 0.76.0
* R 4.5
* Scala 2.13.17
* Spark-BigQuery Connector 0.46.0

You can activate the pre-installed Apache Iceberg and Delta Lake components, or
install additional
[optional components](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-4.0),
when you create a `4.0` cluster.

**Recommendation**: Use image version `2.3` and later when creating a Managed
Service for Apache Spark cluster to meet security compliance requirements.

---
## 2026-11-09

### Announcement

Managed Service for Apache Spark (formerly Google Cloud Serverless for Apache Spark):
[Runtime version 4.0](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-4.0)
is generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
This version includes the following components:

* Apache Spark 4.2.0
* BigQuery Connector 0.46.0
* Cloud Storage Connector 4.0.7
* Java 25
* Python 3.13
* Scala 2.13.17

Runtime 4.0 also introduces the following changes:

* Batch workloads run in the [premium tier](https://docs.cloud.google.com/managed-spark/docs/tiers) and use
  [Lightning Engine](https://docs.cloud.google.com/managed-spark/docs/guides/lightning-engine-serverless)
  by default.
* [Memory shapes](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-4.0#memory-shapes)
  determine the memory of drivers and executors. The default `highmem` memory
  shape provides 7.75 GiB of memory per vCPU.
* Premium tier workloads that use the default driver configuration are
  eligible to run the driver on a
  [fast-startup VM](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-4.0#fast-startup-driver),
  which reduces startup time.
* The [Lakehouse runtime catalog](https://docs.cloud.google.com/managed-spark/docs/guides/create-lakehouse#default-catalog)
  is the default Spark catalog for batch workloads and interactive sessions.
* Workloads that don't use GPUs consume the
  [Data Compute Units quota](https://docs.cloud.google.com/managed-spark/quotas-serverless#dataproc-serverless-dcu-quota)
  instead of Compute Engine CPU and disk quotas.

Runtime 4.0 doesn't support some features of earlier runtimes, such as SparkR
batches, Jupyter sessions, and the Persistent History Server. For more
information, see
[Unsupported functionality and behavior changes](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-4.0#unsupported).

---
## 2026-10-12

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.1.120-debian11, 2.1.120-rocky8, 2.1.120-ubuntu20, 2.1.120-ubuntu20-arm

### Fixed

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): A bug has been fixed to add-back py4j library in image version 2.1.120.

---
## 2026-10-05

### Change

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark): Users may now specify short template names when creating a serverless session.

---
## 2026-09-30

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.2.88-debian12, 2.2.88-rocky9, 2.2.88-ubuntu22, 2.2.88-ubuntu22-arm
* 2.3.37-debian12, 2.3.37-ml-ubuntu22, 2.3.37-rocky9, 2.3.37-ubuntu22, 2.3.37-ubuntu22-arm
* 3.0.3-debian13, 3.0.3-ml-ubuntu24, 3.0.3-rocky9, 3.0.3-ubuntu24
* **Security Notification (SPNEGO for YARN UI):** Please refer to the updated [June 22, 2026 release notes](https://docs.cloud.google.com/managed-spark/docs/release-notes#June_22_2026) for important information regarding SPNEGO configuration for YARN UI on versions 2.1 and above.

### Breaking

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):

* **End-to-End Encryption for Apache Ranger (HTTPS):** Ranger Admin, UserSync, and client plugins now enforce HTTPS on port 6182 for SSL-enabled clusters. Traffic routed through Apache Knox Component Gateway is encrypted end-to-end with multizone support, and direct access should target `https://<master-host>:6182` instead of legacy HTTP port 6080.
* **Affected Image versions:** 2.2.88+, 2.3.37+, 3.0.3+.

---
## 2026-09-23

### Breaking

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark):

* **Preconfigured Conda channels removed:** Preconfigured conda channels (such as `conda-forge`) have been removed from configurations. All runtime version aliases now point to the latest runtime version without conda channel configuration.
  + **Affected runtime versions:** `1.2.89+`, `2.2.89+`, and `2.3.42+`.

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):

* **Enforced SPNEGO Authentication on Web UIs:** Disabled anonymous access to YARN (ResourceManager, NodeManager) and HiveServer2 web interfaces on Kerberos-enabled clusters to align with Zero-Trust architecture. End users and administrators must hold an active Kerberos ticket (kinit) and configure their browser/client for SPNEGO negotiation to access cluster consoles.

  + **Affected runtime versions:** `2.2.88+`, `2.3.37+`, `3.0.3+`.
* **End-to-End Encryption for Apache Ranger (HTTPS):** Ranger Admin, UserSync, and client plugins now enforce HTTPS on port 6182 for SSL-enabled clusters. Traffic routed through Apache Knox Component Gateway is encrypted end-to-end with multizone support, and direct access should target `https://<master-host>:6182` instead of legacy HTTP port 6080.

  + **Affected runtime versions:** `2.2.88+`, `2.3.37+`, `3.0.3+`.

### Announcement

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): [Lightning Engine](https://docs.cloud.google.com/managed-spark/docs/guides/lightning-engine) is now supported in [`3.0` cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-3.0) starting with subminor image version [`3.0.2`](https://docs.cloud.google.com/managed-spark/docs/release-notes#September_04_2026) (`3.0.2-debian13` and `3.0.2-ubuntu24`).

### Announcement

New [**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark) subminor runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions#supported-dataproc-serverless-for-spark-runtime-versions):

* 1.2.89
* 2.2.89
* 2.3.42

Key updates in these runtime versions include:

* **Feature updates:**
  + **Apache Iceberg 1.10:** In the `2.3` runtime, Serverless `2.3` batches with Lightning Engine now use Apache Iceberg version `1.10` by default.
  + **Parquet footer caching:** Enabled Parquet footer caching by default for Lightning Engine (Velox) in the `2.3` runtime. If executor out-of-memory (OOM) or task failure spikes on tiny files are observed, these can be mitigated by setting `spark.gluten.sql.columnar.backend.velox.cacheParquetFooters=false`.
  + **Lakehouse catalog:** Enabled Lakehouse catalog auto-loading in the `2.3` runtime using the `spark.dataproc.lakehouse.project` property.

---
## 2026-09-04

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.1.119-debian11, 2.1.119-rocky8, 2.1.119-ubuntu20, 2.1.119-ubuntu20-arm
* 2.2.87-debian12, 2.2.87-rocky9, 2.2.87-ubuntu22, 2.2.87-ubuntu22-arm
* 2.3.36-debian12, 2.3.36-ml-ubuntu22, 2.3.36-rocky9, 2.3.36-ubuntu22, 2.3.36-ubuntu22-arm
* 3.0.2-debian13, 3.0.2-ml-ubuntu24, 3.0.2-rocky9, 3.0.2-ubuntu24

Key updates in these image versions include:

* **Feature updates:**
  + **Apache Hudi:** Added support for the Apache Hudi optional component in `3.0` images. Version `1.2.0` is available in `3.0` images.
  + **Parquet footer caching:** Enabled Parquet footer caching by default for Lightning Engine (Velox). If executor out-of-memory (OOM) or task failure spikes on tiny files are observed, these can be mitigated by setting `spark.gluten.sql.columnar.backend.velox.cacheParquetFooters=false`.
  + **Apache Iceberg 1.10:** Added support for Apache Iceberg `1.10` in `2.2` images. Users can opt-in by setting the cluster property, `dataproc:dataproc.iceberg.version=1.10`.
  + **Lakehouse catalog:** Lakehouse catalog auto-loading is supported for image versions `2.2` and later.
* **Library updates:**
  + **Cloud Storage connector:** Upgraded the Cloud Storage connector to `4.0.4` in `3.0` images.
  + **OpenLineage:** Upgraded OpenLineage to `1.49` in `3.0` images to support lineage for tables created using the Lakehouse Runtime catalog.

### Breaking

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):

* **Preconfigured Conda channels removed:** Preconfigured conda channels (such as `conda-forge`) have been removed from configurations. All image version aliases now point to the latest image without conda channel configuration. Support for earlier images with conda channels configuration to be announced in upcoming release notes. Recommendation: Migrate to the latest image versions as soon as possible.
  + **Affected image versions:** `1.3.96+`, `1.4.81+`, `1.5.92+`, `2.0.161+`, `2.1.119+`, `2.2.87+`, and `2.3.36+`.
  + **Impact:** Additional conda package installation using the `dataproc:conda.packages` cluster property or direct `conda install <package>` command will fail.
  + **Workaround:**
    - Use the `<channel>::<package>==<version>` specification for the `dataproc:conda.packages` property (for example: `dataproc:conda.packages=conda-forge::pip==24.0`).
    - Specify the channel name on the command line when running `conda install` (for example: `conda install <packages> -c conda-forge`).
* **google-guest-agent upgraded:** Upgraded `google-guest-agent` on Debian and Rocky Linux images (remediating CVE-2026-33186).
* **SSH metadata restriction:** Stricter SSH metadata restrictions are enforced by default; metadata SSH keys mapped directly to root are ignored. Connect using a standard non-root user (such as `dataproc`) with `sudo`, or use Google Cloud OS Login.

### Fixed

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): Fixed a segmentation fault when OpenLineage parses complex SQL query strings with the Lakehouse Runtime catalog.

---
## 2026-09-01

### Feature

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): [Lightning Engine with Native Query Execution (NQE) is now supported on ARM](https://docs.cloud.google.com/managed-spark/docs/guides/lightning-engine#native-query-execution-on-arm) for image version [`2.3 clusters`](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-2.3) (`2.3-ubuntu22-arm`), enabling accelerated vectorized query execution on Google Axion (C4A) instances for Apache Spark SQL, Cloud Storage Parquet, Apache Iceberg, and Delta Lake workloads.

---
## 2026-08-31

### Announcement

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): The following subminor image versions announced on [August 19, 2026](https://cloud.google.com/managed-spark/docs/release-notes#August_19_2026) have been rolled back:

* 2.2.86-debian12, 2.2.86-rocky9, 2.2.86-ubuntu22, 2.2.86-ubuntu22-arm

---
## 2026-08-25

### Announcement

New [**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark) subminor runtime version](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-3.0):

* `3.0.14` (image `3.0.20260809_212300-RC01-spark`)

Key updates in this runtime version include:

* Upgraded Cloud Storage Connector to version `3.1.16`.
* Upgraded Conda installer to Miniforge3 `25.9.1`.
* Upgraded OpenLineage to version `1.49.1` to support lineage for tables created using the Lakehouse Runtime catalog, and fixed a segmentation fault when OpenLineage parses complex SQL query strings.
* Upgraded Spark RAPIDS to version `26.04.2`.
* Upgraded Metastore Proxy to version `v0.0.79`.

---
## 2026-08-19

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.1.118-debian11, 2.1.118-rocky8, 2.1.118-ubuntu20, 2.1.118-ubuntu20-arm
* 2.2.86-debian12, 2.2.86-rocky9, 2.2.86-ubuntu22, 2.2.86-ubuntu22-arm
* 2.3.35-debian12, 2.3.35-ml-ubuntu22, 2.3.35-rocky9, 2.3.35-ubuntu22, 2.3.35-ubuntu22-arm
* 3.0.1-debian13, 3.0.1-ml-ubuntu24, 3.0.1-rocky9, 3.0.1-ubuntu24

Key updates in these image versions include:

* **Iceberg updates**: In the `2.3` image version, 2.3 clusters with Lightning Engine now use Iceberg version `1.10` by default.
* **OpenLineage updates**: In the `2.2` and `2.3` image versions:
  + Upgraded OpenLineage to version `1.49` to support lineage for tables created using the Lakehouse Runtime catalog.

**Rollback Notice:** The `2.2.86` image versions were rolled back on [August 31, 2026](https://cloud.google.com/managed-spark/docs/release-notes#August_31_2026).

### Fixed

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): Fixed a segmentation fault when OpenLineage parses complex SQL query strings.

---
## 2026-08-12

### Announcement

New [**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark) subminor runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions#supported-dataproc-serverless-for-spark-runtime-versions):

* 1.2.86
* 2.2.86
* 2.3.39

Key updates in these runtime versions include:

* **OpenLineage updates**: In the `2.3` runtime:
  + Upgraded OpenLineage to version `1.49` to support lineage for tables created using the Lakehouse Runtime catalog.
  + Fixed a segmentation fault when OpenLineage parses complex SQL query strings.

---
## 2026-08-10

### Fixed

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):

A critical bug related to Conda channels has been fixed in-place in image versions
`1.4.81`, `1.5.92`, `2.1.117`, and `2.2.85`. These image versions were released without pre-configured Conda channels.

**Required customer actions:** To comply with Google requirements, recreate
the following resources if they were created using these image versions on or
before August 10, 2026:

* Custom images
* Clusters

---
## 2026-08-07

### Announcement

New **Managed Service for Apache Spark** (formerly Google Cloud Serverless for
Apache Spark) [subminor runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions#supported-dataproc-serverless-for-spark-runtime-versions):

* 1.2.85
* 2.2.85
* 2.3.38

Notes:

* Apache Spark upgraded to `3.5.3` in `2.2` runtime.
* Apache Gluten upgraded to `1.6` in `2.3` runtime.

### Change

**Managed Service for Apache Spark** latest image and runtime versions:

* Configured `spark.scheduler.listenerbus.exitTimeout` to 30s.

---
## 2026-07-30

### Announcement

New [**Managed Service for Apache Spark on Google Kubernetes Engine** (formerly Dataproc on Google Kubernetes Engine) subminor image version](https://docs.cloud.google.com/managed-spark/docs/guides/dpgke/gke-versions):

* 3.5-dataproc-28

Key updates in this image version include:

* **Conda channels**: The new `3.5-dataproc-28` subminor image version doesn't have preconfigured Conda channels, and is mapped to default aliases (such as `3.5` and `latest`).
  + **Impact:** When creating clusters with `3.5-dataproc-28` or using default aliases (`3.5`, `latest`), packages cannot be installed using Conda unless channels are manually configured during cluster initialization.
  + **Mitigation:** If your workloads require preconfigured Conda channels, pin your clusters to the previous image versions before August 25, 2026.
  + **Default change schedule:** All workloads must transition to image versions without preconfigured Conda channels after August 25, 2026 since the use of prior subminor versions with preconfigured Conda channels will be disallowed.

**You may need to delete and replace existing clusters** After August 25, 2026,
existing clusters created with images that have preconfigured Conda channels
(even if cluster jobs don't use Conda to install packages) need to be deleted
and replaced with new
[clusters created](https://docs.cloud.google.com/managed-spark/docs/guides/dpgke/quickstarts/gke-quickstart-create-cluster#create-dpgke-cluster)
or [recreated](https://docs.cloud.google.com/managed-spark/docs/guides/dpgke/gke-recreate-cluster#recreate-gke-cluster)
with images that don't have preconfigured Conda channels.

---
## 2026-07-28

### Announcement

Starting with Managed Service for Apache Spark [image version `3.0`](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-3.0),
clusters that are created without a specified machine type for a node are created with a
[Flex VM](https://docs.cloud.google.com/managed-spark/docs/concepts/configuring-clusters/flexible-vms)
configuration for the node.

---
## 2026-07-15

### Announcement

Announcing the [General Availability (GA)](https://cloud.google.com/products#product-launch-stages) release of Managed Service for Apache Spark cluster
image version [`3.0`](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-3.0),
as follows:

* `3.0.0-debian13`, `3.0.0-ml-ubuntu24`, `3.0.0-rocky9`, and `3.0.0-ubuntu24`.

  + The `3.0.0-ml-ubuntu24` image extends the 3.0 base image with ML-specific libraries.

Image version `3.0` is a lightweight image that contains the following
pre-installed core components, reducing exposure to Common Vulnerabilities and Exposures (CVEs):

* Apache Hadoop 3.5.0.
* Apache Hive 4.2.0
* Apache Spark 4.1.2
* Apache Tez 0.10.5
* Cloud Storage Connector 3.1.13
* Conscrypt 2.6
* Java 21
* Python 3.12
* R 4.5
* Scala 2.13.17
* Spark-BigQuery Connector 0.44.1-preview

You can add
[listed optional components](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-release-3.0)
when you create a `3.0` image version cluster.

**Recommendation:** Use the `3.0` (and later) image versions to meet security
compliance requirements.

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.3.34-debian12, 2.3.34-ml-ubuntu22, 2.3.34-rocky9, 2.3.34-ubuntu22, 2.3.34-ubuntu22-arm
* 3.0.0-debian13, 3.0.0-ml-ubuntu24, 3.0.0-rocky9, 3.0.0-ubuntu24

---
## 2026-07-13

### Feature

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):

* The `2.1`, `2.2` and `2.3` cluster image versions now support
  [Confidential Compute](https://docs.cloud.google.com/managed-spark/docs/concepts/configuring-clusters/confidential-compute)
  for the
  [`g4-standard-48`](https://docs.cloud.google.com/compute/docs/gpus#rtx-6000-gpus)
  GPU machine type.

### Change

**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark):

* The [3.0 runtime](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/spark-runtime-3.0)
  now uses fewer executors, as follows:

  + 0 min executors for `spark.dynamicAllocation.minExecutors` property
  + 1 min executor for `spark.executor.instances` and `spark.dynamicAllocation.initialExecutors` properties
* All runtimes now configure `spark.scheduler.listenerbus.exitTimeout` to `30` seconds.

---
## 2026-06-30

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.1.117-debian11, 2.1.117-rocky8, 2.1.117-ubuntu20, 2.1.117-ubuntu20-arm
* 2.2.85-debian12, 2.2.85-rocky9, 2.2.85-ubuntu22, 2.2.85-ubuntu22-arm
* 2.3.33-debian12, 2.3.33-ml-ubuntu22, 2.3.33-rocky9, 2.3.33-ubuntu22, 2.3.33-ubuntu22-arm

Key updates in these image versions include:

* **Conda channels**: The new `2.1.117` and `2.2.85` subminor image versions don't have preconfigured Conda channels, and are not mapped to default aliases (such as `2.1-debian11` and `2.2-debian12`) until August 25, 2026.
  + **Impact:** When creating clusters with these image versions, specify the exact subminor version (for example, `2.1.117-debian11` or `2.2.85-debian12`). Packages cannot be installed using Conda unless channels are manually configured during cluster initialization.
  + **Mitigation:** If your workloads require preconfigured Conda channels or default aliases, pin your clusters to the previous image versions (for example, `2.1.116-debian11` or `2.2.84-debian12`).
  + **Default change schedule:** After August 25, 2026, the default aliases for `2.1` and `2.2` will point to image versions without preconfigured Conda channels (the latest subminor versions). All workloads must transition to these new images after August 25, 2026 since the use of prior subminor versions with preconfigured Conda channels will be disallowed.

**You may need to delete and replace existing clusters** After August 25, 2026,
existing clusters created with images that have preconfigured Conda channels
(even if cluster jobs don't use Conda to install packages) need to be deleted
and replaced with new
[clusters created](https://docs.cloud.google.com/managed-spark/docs/guides/create-cluster#creating_a_cloud_dataproc_cluster)
or [recreated](https://docs.cloud.google.com/managed-spark/docs/guides/recreate-cluster#recreate_and_update_a_cluster_2)
with images that don't have preconfigured Conda channels.

---
## 2026-06-22

### Breaking

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):
The following new subminor image versions, `1.3.96`, `1.4.81`, `1.5.92`, `2.0.161`, and `2.3.32`,
don't have preconfigured Conda channels, and are not mapped to default aliases
(such as `2.3-debian12` and `2.3-ubuntu22`) until August 25, 2026.
The new 2.1 and 2.2 subminor images continue to have preconfigured Conda channels,
but note the following **Default change schedule:**, which will impact all supported
image versions.

* **Impact:** When creating clusters with these image versions, specify the exact subminor version (for example, `2.3.32-debian12`). Packages cannot be installed using Conda unless channels are manually configured during cluster initialization.
* **Mitigation:** If your workloads require preconfigured Conda channels or default aliases, pin your clusters to the previous image versions.
* **Default change schedule:** The subminor versions `1.3.96`, `1.4.81`, `1.5.92`, and `2.0.161` will become default after August 25, 2026.
  Additionally, newer subminor versions for `2.1`, `2.2`, and `2.3` released after August 25, 2026 will not have preconfigured Conda channels and will be mapped to default aliases.
  All workloads must use new images after August 25, 2026
  since the use of prior subminor versions with preconfigured Conda
  channels will be disallowed.

**You may need to delete and replace existing clusters** After August 25, 2026,
existing clusters created with images that have preconfigured Conda channels
(even if cluster jobs don't use Conda to install packages) need to be deleted
and replaced with new
[clusters created](https://docs.cloud.google.com/managed-spark/docs/guides/create-cluster#creating_a_cloud_dataproc_cluster)
or [recreated](https://docs.cloud.google.com/managed-spark/docs/guides/recreate-cluster#recreate_and_update_a_cluster_2)
with images that don't have preconfigured Conda channels.

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 1.3.96-debian10, 1.3.96-ubuntu18
* 1.4.81-debian10, 1.4.81-ubuntu18
* 1.5.92-debian10, 1.5.92-rocky8, 1.5.92-ubuntu18
* 2.0.161-debian10, 2.0.161-rocky8, 2.0.161-ubuntu18
* 2.1.115-debian11, 2.1.115-rocky8, 2.1.115-ubuntu20, 2.1.115-ubuntu20-arm
* 2.1.116-debian11, 2.1.116-rocky8, 2.1.116-ubuntu20, 2.1.116-ubuntu20-arm
* 2.2.83-debian12, 2.2.83-rocky9, 2.2.83-ubuntu22, 2.2.83-ubuntu22-arm
* 2.2.84-debian12, 2.2.84-rocky9, 2.2.84-ubuntu22, 2.2.84-ubuntu22-arm
* 2.3.31-debian12, 2.3.31-ml-ubuntu22, 2.3.31-rocky9, 2.3.31-ubuntu22, 2.3.31-ubuntu22-arm
* 2.3.32-debian12, 2.3.32-ml-ubuntu22, 2.3.32-rocky9, 2.3.32-ubuntu22, 2.3.32-ubuntu22-arm

### Announcement

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):
Key updates in these image versions include:

* **Iceberg support**: Added support for Iceberg 1.10 in Dataproc 2.3 images. This change only applies to 2.3 clusters created with the `ICEBERG` optional component. Users can opt-in to Iceberg 1.10 by setting the `dataproc:dataproc.iceberg.version` cluster property to `1.10` during cluster creation.
* **Spark optimizations**: Enabled Spark skewed-join and self-join optimizations by default in new GCE image versions.
* **Scheduler exitTimeout**: Configured `spark.scheduler.listenerbus.exitTimeout` to 30s for Compute Engine deployments.

---
## 2026-06-16

### Announcement

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): Rollout of the [new sub-minor versions without pre-configured channels](https://docs.cloud.google.com/dataproc/docs/concepts/versioning/dataproc-version-clusters#supported-dataproc-image-versions) will begin on June 22, 2026, delayed from the previously planned date of June 15, 2026 ETA.

---
## 2026-06-09

### Announcement

New [**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark) subminor runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions):

* 1.2.82
* 2.2.82
* 2.3.35

Key updates in these runtime versions include:

* **Spark optimizations**: Enabled Spark skewed-join and self-join optimizations by default.

---
## 2026-05-29

### Announcement

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):
Added support for selecting specific [Confidential Computing](https://docs.cloud.google.com/managed-spark/docs/concepts/configuring-clusters/confidential-compute) technologies (AMD SEV, AMD SEV-SNP, Intel TDX) when creating clusters using the new `--confidential-compute-type` flag in `gcloud` and the `confidentialInstanceType` field in the API. The boolean `--enable-confidential-compute` flag is now deprecated but will continue to function, defaulting to AMD SEV for backward compatibility.

* Introduced `confidentialInstanceType` enum in the [API](https://docs.cloud.google.com/managed-spark/docs/reference/rest/v1/ClusterConfig#confidentialinstanceconfig).
* The `--enable-confidential-compute` flag and `enableConfidentialCompute` field are deprecated in favor of the new type-specific flag/field.
* Clusters created with the deprecated boolean flag will default to `SEV`.
* Added validation for machine type compatibility for `SEV`, `SEV-SNP`, and `TDX`.
* Updated live migration logic to support compatible machine types and CPU platforms for each technology, including N2D and C3D for SEV.

---
## 2026-05-25

### Announcement

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine): The following subminor image versions announced on [May 19, 2026](https://docs.cloud.google.com/managed-spark/docs/release-notes#May_19_2026) have been rolled back:

* 2.2.82-debian12, 2.2.82-rocky9, 2.2.82-ubuntu22, 2.2.82-ubuntu22-arm

---
## 2026-05-19

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versioning/image-version-lists#supported-dataproc-image-versions):

* 2.1.114-debian11, 2.1.114-rocky8, 2.1.114-ubuntu20, 2.1.114-ubuntu20-arm
* 2.2.82-debian12, 2.2.82-rocky9, 2.2.82-ubuntu22, 2.2.82-ubuntu22-arm
* 2.3.30-debian12, 2.3.30-ml-ubuntu22, 2.3.30-rocky9, 2.3.30-ubuntu22, 2.3.30-ubuntu22-arm

**Rollback Notice:** The `2.2.82` image versions were rolled back on [May 25, 2026](https://cloud.google.com/managed-spark/docs/release-notes#May_25_2026).

### Breaking

**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine):
The configuration for Spark shuffle partitions (`spark.sql.shuffle.partitions`) has changed from an integer to a string type.

This change impacts image versions `2.3.30` and later in version `2.3`, and `2.2.82` and later in version `2.2`.

* **Impact:** This change only affects users who are programmatically setting the configuration in code using `spark.conf.set()` with an integer literal.
  + **Impacted example:** `spark.conf.set("spark.sql.shuffle.partitions", 100)`
* **User action:** Update your code to pass a string literal instead of an integer.
  + **Example fix:** `spark.conf.set("spark.sql.shuffle.partitions", "100")`
* **Not impacted:** Setting the configuration via command-line arguments (e.g., `spark-submit --conf spark.sql.shuffle.partitions=100`), properties files, or Spark SQL commands (`spark.sql("SET spark.sql.shuffle.partitions=100")`) remains unaffected, as these methods naturally parse the input as strings.

---
## 2026-05-11

### Announcement

New [**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark) subminor runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions):

* 1.2.80
* 2.2.80
* 2.3.33

---
## 2026-05-03

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/dataproc/docs/concepts/versioning/dataproc-version-clusters#supported-dataproc-image-versions) for 3.0 (Preview):

* 3.0.0-RC2-debian13, 3.0.0-RC2-ml-ubuntu24, 3.0.0-RC2-rocky9, 3.0.0-RC2-ubuntu24

**Key updates in this release**:

* The debian image for 3.0 is upgraded to **Debian 13**.
* The default Java runtime is upgraded to **Java 21**.
* Apache Hadoop upgraded to **3.5.0**.
* Apache Spark upgraded to **4.1.1**.
* Apache Hive upgraded to **4.2.0**.
* Trino upgraded to **480**.
* Apache Solr upgraded to **9.10.1**.
* Apache Kafka upgraded to **3.9.2**.
* Docker upgraded to **28.1**.
* Apache Flink upgraded to **2.2.0**.
* Scala upgraded to **2.13.17**.
* Cloud Storage Connector upgraded to **3.1.13**.
* Apache Zookeeper upgraded to **3.9.5**.
* BigQuery Connector upgraded to **0.44.1-Preview**.
* Zeppelin Notebook upgraded to **0.12.0**.
* JupyterLab upgraded to **4.5.7**.
* **[Pixi](https://pixi.prefix.dev)** is used as python package manager instead of conda.

### Announcement

New [**Managed Service for Apache Spark** (formerly Google Cloud Serverless for Apache Spark) subminor runtime versions](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions):

* 1.2.79
* 2.2.79
* 2.3.32

**Key updates in this release**:

* Upgraded Metastore Proxy version to `v0.0.79`.
* Upgraded Spark RAPIDS to version `26.04.0` version in the Managed Service
  for Apache Spark version `3.0` serverless runtime.

---
## 2026-04-27

### Announcement

New [**Managed Service for Apache Spark** (formerly Dataproc on Compute Engine) subminor cluster image versions](https://docs.cloud.google.com/dataproc/docs/concepts/versioning/dataproc-version-clusters#supported-dataproc-image-versions):

* 2.1.113-debian11, 2.1.113-rocky8, 2.1.113-ubuntu20, 2.1.113-ubuntu20-arm
* 2.2.81-debian12, 2.2.81-rocky9, 2.2.81-ubuntu22, 2.2.81-ubuntu22-arm
* 2.3.29-debian12, 2.3.29-ml-ubuntu22, 2.3.29-rocky9, 2.3.29-ubuntu22, 2.3.29-ubuntu22-arm

---
