# Memorystore for Redis

## 2026-11-09

### Feature

Memorystore for Redis supports the `CLIENT` command and the following
subcommands:

* `CLIENT` | `CACHING`
* `CLIENT` | `GETNAME`
* `CLIENT` | `GETREDIR`
* `CLIENT` | `HELP`
* `CLIENT` | `ID`
* `CLIENT` | `INFO`
* `CLIENT` | `KILL`
* `CLIENT` | `LIST`
* `CLIENT` | `NO-TOUCH`
* `CLIENT` | `REPLY`
* `CLIENT` | `SETNAME`
* `CLIENT` | `TRACKING`
* `CLIENT` | `TRACKINGINFO`

For more information about the `CLIENT` command and its supported subcommands,
see [Supported and blocked commands](https://docs.cloud.google.com/memorystore/docs/redis/supported-commands).
This feature is [generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-10-08

### Feature

To help protect your data and provide a baseline level of persistence, RDB snapshots are enabled by default when you [create an instance](https://docs.cloud.google.com/memorystore/docs/redis/manage-rdb-snapshots) using the Google Cloud console. This feature is [generally available](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-09-03

### Feature

You can use [client-side metrics](https://docs.cloud.google.com/memorystore/docs/redis/about-client-side-metrics)
to troubleshoot why your application might experience high latency. This feature
is [generally available](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-06-17

### Feature

Memorystore for Redis supports the [General Availability](https://docs.cloud.google.com/products#product-launch-stages)
of the following health issues:

* [**Expensive commands**](https://docs.cloud.google.com/memorystore/docs/redis/expensive-commands):
  resolve performance issues that are associated with using Redis commands that
  are resource-intensive (expensive).
* [**High resource utilization**](https://docs.cloud.google.com/memorystore/docs/redis/high-resource-utilization):
  resolve issues that are associated with instances not performing optimally.
* [**Maintenance policy not set**](https://docs.cloud.google.com/memorystore/docs/redis/maintenance-policy-not-set):
  check whether users set maintenance windows for instances. If there's an optimal
  time slot for the maintenance windows when there's low traffic, then the health
  issue provides this slot.

---
## 2026-04-17

### Feature

The [Memorystore for Redis remote MCP server](https://docs.cloud.google.com/memorystore/docs/redis/use-memorystore-mcp) is [Generally Available](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-04-06

### Feature

You can use the [Memorystore for Redis remote MCP server](https://docs.cloud.google.com/memorystore/docs/redis/use-memorystore-mcp).
This server lets you connect to Memorystore for Redis instances from LLMs, AI
applications, and AI-enabled development platforms. This feature is available in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-03-18

### Feature

You can deploy instances in the [`asia-southeast3` (Bangkok)](https://docs.cloud.google.com/memorystore/docs/redis/regions)
region.

---
## 2025-10-22

### Feature

We have implemented a [security fix](https://docs.cloud.google.com/memorystore/docs/redis/security-bulletins#gcp-2025-061) for [CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844).

---
## 2025-08-26

### Feature

You can now use Cloud Logging to query and view maintenance logs for a Memorystore for Redis instance. For more information, see [View maintenance logs](https://cloud.google.com/memorystore/docs/redis/view-maintenance-logs). This feature is [Generally Available](https://cloud.google.com/products#product-launch-stages).

---
