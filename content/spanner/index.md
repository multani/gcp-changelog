# Spanner

## 2026-12-14

### Feature

The Spanner hotspots insights dashboard provides a latency impact correlation
score. This score indicates whether a split is likely saturating server
resources and affecting latency, helping you prioritize unsplittable hot splits
during troubleshooting.

For more information, see
[Split statistics](https://docs.cloud.google.com/spanner/docs/introspection/hot-split-statistics) and
[Find hotspots in your database](https://docs.cloud.google.com/spanner/docs/find-hotspots-in-database).

---
## 2026-12-09

### Feature

Spanner
[remote functions](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function)
are generally available
([GA](https://cloud.google.com/products#product-launch-stages)). Remote
functions now also support the PostgreSQL dialect, in addition to
GoogleSQL.

### Feature

Spanner supports
[User-defined SQL functions (SQL UDFs)](https://docs.cloud.google.com/spanner/docs/user-defined-functions)
for both GoogleSQL and PostgreSQL dialects.

### Feature

QueryData and conversational analytics for Spanner now support [PostgreSQL
dialect databases](https://docs.cloud.google.com/spanner/docs/postgresql-interface). This feature is
available in [Preview](https://docs.cloud.google.com/products#product-launch-stages). For more information,
see [QueryData overview](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/data-agent-overview)
and [Conversational analytics for Spanner overview](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/spanner).

---
## 2026-12-07

### Libraries

### Python

#### [3.72.2](https://github.com/googleapis/google-cloud-python/compare/google-cloud-spanner-v3.72.1...google-cloud-spanner-v3.72.2) (2026-12-03)

##### Bug Fixes

* **spanner:** add checksum iterator and harden DB-API retry error matching ([#19125](https://github.com/googleapis/google-cloud-python/issues/19125)) ([f89a5e8](https://github.com/googleapis/google-cloud-python/commit/f89a5e8a05862ad5165b1f5ef6e92c9a87eb0c99))
* **spanner:** avoid mutating caller RequestOptions in place ([#19187](https://github.com/googleapis/google-cloud-python/issues/19187)) ([e281fa2](https://github.com/googleapis/google-cloud-python/commit/e281fa26583019abd5e43e31bf401790425742c1))
* **spanner:** close underlying stream on streamed result set teardown ([#19156](https://github.com/googleapis/google-cloud-python/issues/19156)) ([ea5494c](https://github.com/googleapis/google-cloud-python/commit/ea5494c6a9e86ecb02090dfa5b63f29b1a47ae3e))
* **spanner:** eliminate silent SQL truncation in DB-API ([#19046](https://github.com/googleapis/google-cloud-python/issues/19046)) ([8dcaede](https://github.com/googleapis/google-cloud-python/commit/8dcaedeac0348bdf9761c006745c9d5e0de71822))
* **spanner:** escape identifier delimiters and validate table names ([#19052](https://github.com/googleapis/google-cloud-python/issues/19052)) ([8dcaede](https://github.com/googleapis/google-cloud-python/commit/8dcaedeac0348bdf9761c006745c9d5e0de71822))
* **spanner:** forward client\_options in spanner\_dbapi.connect() ([#19183](https://github.com/googleapis/google-cloud-python/issues/19183)) ([9529bf8](https://github.com/googleapis/google-cloud-python/commit/9529bf89be84ace6a99bc95a3b4a2ea778819a67))
* **spanner:** harden identifier escaping in dbapi driver ([#19054](https://github.com/googleapis/google-cloud-python/issues/19054)) ([8dcaede](https://github.com/googleapis/google-cloud-python/commit/8dcaedeac0348bdf9761c006745c9d5e0de71822))
* **spanner:** honor session and pool database\_role when creating sessions ([#19273](https://github.com/googleapis/google-cloud-python/issues/19273)) ([8754c11](https://github.com/googleapis/google-cloud-python/commit/8754c1109d36edf26b96bd539adf3be9f62d838e))
* **spanner:** preserve client\_options, client\_info, instance\_type, and TLS settings in Client.copy() ([#19193](https://github.com/googleapis/google-cloud-python/issues/19193)) ([6a00b4a](https://github.com/googleapis/google-cloud-python/commit/6a00b4a64500c6cce9b697a88e1f0f26a6d9c535))
* **spanner:** preserve emulator\_host and labels in Instance.copy() ([#19302](https://github.com/googleapis/google-cloud-python/issues/19302)) ([a601f5f](https://github.com/googleapis/google-cloud-python/commit/a601f5feea4b9fc25466559435293bfb07effdc9))
* **spanner:** preserve explicit DB-API transactions across retries ([#19289](https://github.com/googleapis/google-cloud-python/issues/19289)) ([3c4fc46](https://github.com/googleapis/google-cloud-python/commit/3c4fc4602310780a4b30bde35aba5f0fc1ed948a))
* **spanner:** propagate mid-stream fetch errors in DB-API cursor ([#19121](https://github.com/googleapis/google-cloud-python/issues/19121)) ([624637b](https://github.com/googleapis/google-cloud-python/commit/624637b1a2cab23f5c3c3cde26464fd9408480fa)), refs [#19079](https://github.com/googleapis/google-cloud-python/issues/19079)
* **spanner:** quote database names when creating databases ([#19053](https://github.com/googleapis/google-cloud-python/issues/19053)) ([8dcaede](https://github.com/googleapis/google-cloud-python/commit/8dcaedeac0348bdf9761c006745c9d5e0de71822))
* **spanner:** retry additional transient InternalServerError errors ([#19175](https://github.com/googleapis/google-cloud-python/issues/19175)) ([c7c957d](https://github.com/googleapis/google-cloud-python/commit/c7c957d6674606972d4653bd393a1363fa6e5483))
* **spanner:** support parameters and preserve safety in partitioned DML ([#19035](https://github.com/googleapis/google-cloud-python/issues/19035)) ([8dcaede](https://github.com/googleapis/google-cloud-python/commit/8dcaedeac0348bdf9761c006745c9d5e0de71822))

##### Documentation

* **spanner:** document DB-API partition ID contents and trust model ([#19292](https://github.com/googleapis/google-cloud-python/issues/19292)) ([c140818](https://github.com/googleapis/google-cloud-python/commit/c140818577943a159dcded80c38b2095e32c1c6d))

### Java

#### [1.98.0](https://github.com/googleapis/google-cloud-java/compare/v1.97.0...v1.98.0) (2026-12-04)

##### Features

* **spanner:** add BatchWrite timeout configurator, client context support, and retry prerequisites ([#15194](https://github.com/googleapis/google-cloud-java/issues/15194)) ([9f21dd0](https://github.com/googleapis/google-cloud-java/commit/9f21dd0c201e2acfa9bccdc080c3990522515925))
* **spanner:** support per-client built-in Cloud Monitoring metrics ([#15261](https://github.com/googleapis/google-cloud-java/issues/15261)) ([e902bb0](https://github.com/googleapis/google-cloud-java/commit/e902bb01f8034e57fe547725df07897729567136))

##### Bug Fixes

* **spanner:** add read timeout and disconnect to GCE metadata probe ([#15288](https://github.com/googleapis/google-cloud-java/issues/15288)) ([0095e08](https://github.com/googleapis/google-cloud-java/commit/0095e08de8c5013cc0024c5c422c04f9f4596b70))
* **spanner:** avoid writing bound parameter values to SpannerException at FINEST logging ([#15275](https://github.com/googleapis/google-cloud-java/issues/15275)) ([ebdb08d](https://github.com/googleapis/google-cloud-java/commit/ebdb08d6e4f58cd557211040ec84674ac764bc06))
* **spanner:** clear CallCredentialsProvider under usePlainText and emulator mode ([#15276](https://github.com/googleapis/google-cloud-java/issues/15276)) ([5db6049](https://github.com/googleapis/google-cloud-java/commit/5db6049522179c0a34132fce447ac574652f9919))
* **spanner:** disable built-in Cloud Monitoring metrics for custom non-default hosts without an explicit target ([#15252](https://github.com/googleapis/google-cloud-java/issues/15252)) ([2c52d5e](https://github.com/googleapis/google-cloud-java/commit/2c52d5ea1e69b86ca957885f8295fcb6378795d2))
* **spanner:** disable default built-in metrics for non-standard endpoints and custom channel providers ([#15272](https://github.com/googleapis/google-cloud-java/issues/15272)) ([3fd923e](https://github.com/googleapis/google-cloud-java/commit/3fd923ec4c91e085a2d659bbbb129f0089bb1a48))
* **spanner:** dispatch PG SET SPANNER.EXCLUDE\_TXN\_FROM\_CHANGE\_STREAMS correctly ([#15282](https://github.com/googleapis/google-cloud-java/issues/15282)) ([df54279](https://github.com/googleapis/google-cloud-java/commit/df5427961a209be887d49dcf495cba6cf5f278c1))
* **spanner:** honor GOOGLE\_CLOUD\_UNIVERSE\_DOMAIN when universe domain is unset ([#15142](https://github.com/googleapis/google-cloud-java/issues/15142)) ([f067ab2](https://github.com/googleapis/google-cloud-java/commit/f067ab2818ef17328fa7032ca8aaafbaf7fa3485))
* **spanner:** include channelProvider in SpannerPoolKey for pool isolation ([#15281](https://github.com/googleapis/google-cloud-java/issues/15281)) ([c30ff49](https://github.com/googleapis/google-cloud-java/commit/c30ff49b77e6633843bec94f6b337ec0578db2c4))
* **spanner:** preserve per-call CallCredentials on DirectPath-to-CloudPath fallback ([#15283](https://github.com/googleapis/google-cloud-java/issues/15283)) ([67d14cf](https://github.com/googleapis/google-cloud-java/commit/67d14cf0609d81d131d736d531a64d5b47b3a7ce))
* **spanner:** recompute default host on toBuilder().setUniverseDomain() ([#15134](https://github.com/googleapis/google-cloud-java/issues/15134)) ([0c8bb83](https://github.com/googleapis/google-cloud-java/commit/0c8bb8327270660be0dd1af8c83e2354fd14e22b))
* **spanner:** reject point-at-infinity and non-canonical EC points in OPAQUE ([#15146](https://github.com/googleapis/google-cloud-java/issues/15146)) ([420f49e](https://github.com/googleapis/google-cloud-java/commit/420f49e4b784ec3425f4a5cca84660ae89a7b299))
* **spanner:** resolve default host from universeDomain in ConnectionOptions.getChannelProvider() ([#15135](https://github.com/googleapis/google-cloud-java/issues/15135)) ([17fe76d](https://github.com/googleapis/google-cloud-java/commit/17fe76dd22abeace50aff7a75b93446e69546ba8))
* **spanner:** skip Cloud Monitoring built-in metrics for unauthenticated clients ([#15259](https://github.com/googleapis/google-cloud-java/issues/15259)) ([1c0a358](https://github.com/googleapis/google-cloud-java/commit/1c0a358f74be88c913e5ed1cbe59536e284686f3))
* **spanner:** unify streaming retry delay sanitization and backoff ([#15271](https://github.com/googleapis/google-cloud-java/issues/15271)) ([2c38865](https://github.com/googleapis/google-cloud-java/commit/2c38865247985a6fa48ad6af90df2e629d26f832))
* **spanner:** validate defaultSequenceKind and databaseName before DDL formatting ([#15280](https://github.com/googleapis/google-cloud-java/issues/15280)) ([c86bb3f](https://github.com/googleapis/google-cloud-java/commit/c86bb3f39643ad60dc065eb86be73074fc00b126))

##### Performance Improvements

* **spanner:** make async query execution event-driven ([#14933](https://github.com/googleapis/google-cloud-java/issues/14933)) ([1413eeb](https://github.com/googleapis/google-cloud-java/commit/1413eeb2a54f19a224423be6234369284ee98256))

---
## 2026-12-01

### Feature

Visual graph modeling in Spanner Studio is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). You can also
use it to model schemaless property graphs. Visual modeling supports the
following approaches:

* For schema-based property graphs, you can visually create and modify schemas
  from scratch, from existing tables, or from a combination of both. Spanner
  generates DDL statements that follow
  [Best practices for designing a Spanner Graph schema](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema).
* For schemaless property graphs, you can use a guided workflow that creates a
  node table and an edge table, or maps existing tables. The workflow
  configures
  [dynamic labels](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data#dynamic-label)
  and, optionally,
  [dynamic properties](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data#dynamic-properties)
  and static properties.

For more information, see
[Create and manage a Spanner Graph schema visually](https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema-visually),
[Create a schemaless graph](https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema-visually#create-schemaless-graph),
and [Manage schemaless data](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data).

---
## 2026-11-30

### Libraries

### Node.js

#### [9.1.1](https://github.com/googleapis/google-cloud-node/compare/spanner-v9.1.0...spanner-v9.1.1) (2026-11-23)

##### Bug Fixes

* **spanner:** Respect universeDomain and custom endpoints in metrics ([#9957](https://github.com/googleapis/google-cloud-node/issues/9957)) ([#9964](https://github.com/googleapis/google-cloud-node/issues/9964)) ([441be8a](https://github.com/googleapis/google-cloud-node/commit/441be8ae6dc8dd0692174ba6cd4251abec522ca1))

---
## 2026-11-23

### Libraries

### Python

#### [3.72.1](https://github.com/googleapis/google-cloud-python/compare/google-cloud-spanner-v3.72.0...google-cloud-spanner-v3.72.1) (2026-11-22)

##### Bug Fixes

* **spanner:** respect universe\_domain and client\_options in metrics exporter ([#19172](https://github.com/googleapis/google-cloud-python/issues/19172)) ([6160b0d](https://github.com/googleapis/google-cloud-python/commit/6160b0d0fd6ca20d2481859e9c2035ffab2c60a6))

### Go

#### [1.96.2](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.96.1...spanner/v1.96.2) (2026-11-22)

##### Bug Fixes

* **spanner:** Respect universe domain in built-in metrics exporter ([#20953](https://github.com/googleapis/google-cloud-go/issues/20953)) ([#20956](https://github.com/googleapis/google-cloud-go/issues/20956)) ([45a2d87](https://github.com/googleapis/google-cloud-go/commit/45a2d87ef2a7121c6f7bd631e05c06b0458d409a))

---
## 2026-11-18

### Feature

QueryData generates Graph Query Language (GQL) queries from natural language
questions about your Spanner Graph property graphs. Your AI agent and
LLM applications can explore connected data without writing GQL. Specify
`graph_ids` in your request to generate GQL, and use optional
[context sets](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/context-sets-overview)
to improve accuracy.

This feature is available in [Preview](https://docs.cloud.google.com/products#product-launch-stages). For
more information, see
[QueryData overview](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/data-agent-overview).

---
## 2026-11-16

### Libraries

### Java

#### [1.97.0](https://github.com/googleapis/google-cloud-java/compare/v1.96.0...v1.97.0) (2026-11-12)

##### Bug Fixes

* **spanner:** fix PG SHOW isolation level statements ([#14904](https://github.com/googleapis/google-cloud-java/issues/14904)) ([bc917ed](https://github.com/googleapis/google-cloud-java/commit/bc917edc5ea870007c88dd36a8730ae1a068d68d))

##### Documentation

* **spanner:** update CHANGELOG.md for java spanner releases ([#14935](https://github.com/googleapis/google-cloud-java/issues/14935)) ([956681e](https://github.com/googleapis/google-cloud-java/commit/956681e6726a99b27fd1b495a3d25217180ebdd2))

### Python

#### [3.72.0](https://github.com/googleapis/google-cloud-python/compare/google-cloud-spanner-v3.71.0...google-cloud-spanner-v3.72.0) (2026-11-12)

##### Features

* **dbapi:** wire timeout parameter through Connection to execute\_sql ([#18484](https://github.com/googleapis/google-cloud-python/issues/18484)) ([98fc304](https://github.com/googleapis/google-cloud-python/commit/98fc3045ce3e3c5979f7bc7536bc7d0ef8f9a43b))
* declare Python3.15 support ([8775794](https://github.com/googleapis/google-cloud-python/commit/8775794508e17150023c8e7152543410014458bf))
* **spanner:** auth login support for Spanner Omni endpoints ([#18273](https://github.com/googleapis/google-cloud-python/issues/18273)) ([9e0548d](https://github.com/googleapis/google-cloud-python/commit/9e0548de1f8292968e0b0047ea5ddda175830908))
* update API sources and regenerate ([#18797](https://github.com/googleapis/google-cloud-python/issues/18797)) ([be4d954](https://github.com/googleapis/google-cloud-python/commit/be4d954baf9a27cad04637183047b156afa4784a))

##### Bug Fixes

* **google-cloud-spanner:** clear buffered DDL statements on rollback and flush on autocommit ([#18636](https://github.com/googleapis/google-cloud-python/issues/18636)) ([15d6a2c](https://github.com/googleapis/google-cloud-python/commit/15d6a2c84ce7303d177e2618284953fcd6aab3b7))
* **google-cloud-spanner:** do not replay DDL statements on transaction retry ([#18625](https://github.com/googleapis/google-cloud-python/issues/18625)) ([78b9da2](https://github.com/googleapis/google-cloud-python/commit/78b9da2ed66434099f786b6d785d3855e5457075))
* **spanner:** correctly wrap async streaming calls in metrics interceptor ([#18581](https://github.com/googleapis/google-cloud-python/issues/18581)) ([2d19b0a](https://github.com/googleapis/google-cloud-python/commit/2d19b0a652cbe79005da2b55b553d2c99fe95da9))
* **spanner:** eliminate duplicate metrics capture and measure full streaming latency ([#18605](https://github.com/googleapis/google-cloud-python/issues/18605)) ([a7678fd](https://github.com/googleapis/google-cloud-python/commit/a7678fd8c797e20d6f1fe0c8af84e7ded451f923))
* **spanner:** record streaming operation completion when stream finishes ([#18704](https://github.com/googleapis/google-cloud-python/issues/18704)) ([ddeae47](https://github.com/googleapis/google-cloud-python/commit/ddeae47a5e5a18bee826b92eafb2d58d859538ff))
* **spanner:** release transaction lock if inline begin fails ([#18409](https://github.com/googleapis/google-cloud-python/issues/18409)) ([dd24029](https://github.com/googleapis/google-cloud-python/commit/dd2402999bdaae9b96380486c8bfd7d89c612b31))
* **spanner:** stop deleting multiplexed sessions on rotation and close ([#18332](https://github.com/googleapis/google-cloud-python/issues/18332)) ([c38e960](https://github.com/googleapis/google-cloud-python/commit/c38e960ae0349f9856c012c668c07fac24f8f0dc))

##### Performance Improvements

* **spanner:** add fast-path for multiplexed session acquisition ([#18317](https://github.com/googleapis/google-cloud-python/issues/18317)) ([9569b39](https://github.com/googleapis/google-cloud-python/commit/9569b3989e94de9808c9343039535c2492204a72))
* **spanner:** avoid allocating empty RequestOptions on read and query paths ([#18422](https://github.com/googleapis/google-cloud-python/issues/18422)) ([3743ff0](https://github.com/googleapis/google-cloud-python/commit/3743ff0c65044aa204f29ec8b758f3c60ca93737))
* **spanner:** build ExecuteSqlRequest on the raw protobuf message ([#18379](https://github.com/googleapis/google-cloud-python/issues/18379)) ([6d91fec](https://github.com/googleapis/google-cloud-python/commit/6d91fecb4009e6abfe5f114645556c5092b14df2))
* **spanner:** eliminate redundant tracing span in run\_in\_transaction ([#18357](https://github.com/googleapis/google-cloud-python/issues/18357)) ([181e26a](https://github.com/googleapis/google-cloud-python/commit/181e26a2475a028b2781caa75c10af0a99256431))
* **spanner:** optimize built-in metrics hot path and harden concurrency ([#18329](https://github.com/googleapis/google-cloud-python/issues/18329)) ([f2a791f](https://github.com/googleapis/google-cloud-python/commit/f2a791f3c30d800ebe637e41ba88e99130142a11))
* **spanner:** optimize query option merging and prevent in-place mutation ([#18358](https://github.com/googleapis/google-cloud-python/issues/18358)) ([8cb3c6a](https://github.com/googleapis/google-cloud-python/commit/8cb3c6a6556ccac9cef008bf34aee51aa70d8ead))
* **spanner:** optimize query parameter encoding with direct type dispatch ([#18359](https://github.com/googleapis/google-cloud-python/issues/18359)) ([f06497c](https://github.com/googleapis/google-cloud-python/commit/f06497cdf17f77d87e9f056c428aad20b630b1e1))
* **spanner:** optimize query result decoding and type resolution ([#18330](https://github.com/googleapis/google-cloud-python/issues/18330)) ([ce72986](https://github.com/googleapis/google-cloud-python/commit/ce72986884938bceeabd251bfd0212f1760f83ff))
* **spanner:** optimize request ID header generation and retry closures ([#18408](https://github.com/googleapis/google-cloud-python/issues/18408)) ([ad03b95](https://github.com/googleapis/google-cloud-python/commit/ad03b95d16184762176614c5adb556c7f33c654b))
* **spanner:** optimize row popping in StreamedResultSet ([#18316](https://github.com/googleapis/google-cloud-python/issues/18316)) ([e66103d](https://github.com/googleapis/google-cloud-python/commit/e66103d450af97e8aa51319e1e814e075d3a89c7))
* **spanner:** optimize single-chunk results and single-row lookups ([#18602](https://github.com/googleapis/google-cloud-python/issues/18602)) ([05b3775](https://github.com/googleapis/google-cloud-python/commit/05b37756b0c4cb43ae978c928e90b1ff40a07ccd))
* **spanner:** prune lock and begin event allocations on single-use snapshots ([#18420](https://github.com/googleapis/google-cloud-python/issues/18420)) ([ab56473](https://github.com/googleapis/google-cloud-python/commit/ab564738979f07c29ffb5774cdaa47307540ebe0))
* **spanner:** short-circuit trace\_call when tracing is inactive ([#18356](https://github.com/googleapis/google-cloud-python/issues/18356)) ([58031be](https://github.com/googleapis/google-cloud-python/commit/58031bed73f1d759081dbf9ffbe84fb4955c9ff7))
* **spanner:** support PartialResultSet.last with background stream draining ([#18320](https://github.com/googleapis/google-cloud-python/issues/18320)) ([80efd63](https://github.com/googleapis/google-cloud-python/commit/80efd633fde5480d83c6889f8a3bf2e98a73370c))

##### Documentation

* fix typos ([#18979](https://github.com/googleapis/google-cloud-python/issues/18979)) ([5c8baeb](https://github.com/googleapis/google-cloud-python/commit/5c8baeb753c29e5bf00428a4471d530179b50649))

---
## 2026-11-13

### Feature

You can create dual-region Spanner instances in Northern Europe by using the
`dual-region-europe-north1` configuration, which replicates data across
Hamina, Finland (`europe-north1`) and Stockholm, Sweden (`europe-north2`).
This configuration is available in the Spanner Enterprise
Plus edition. For more information, see
[Dual-region configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations#dual-region-configurations)
and [Spanner pricing](https://cloud.google.com/spanner/pricing).

---
## 2026-11-10

### Feature

Spanner [parameterized views](https://docs.cloud.google.com/spanner/docs/parameterized-views)
are now generally available ([GA](https://docs.cloud.google.com/products#product-launch-stages)).
Parameterized views let you dynamically
filter data based on session context parameters passed with queries, helping you
isolate tenant data and restrict data access in AI agent and LLM applications.

For more information, see [Create a parameterized view](https://docs.cloud.google.com/spanner/docs/create-manage-views#create-parameterized-view)
and [Use parameterized views](https://docs.cloud.google.com/spanner/docs/use-parameterized-views).

---
## 2026-11-09

### Libraries

### Java

#### [1.95.0](https://github.com/googleapis/google-cloud-java/compare/v1.94.0...v1.95.0) (2026-11-02)

##### Bug Fixes

* **spanner:** attach routing hints to read-write transaction requests ([#14786](https://github.com/googleapis/google-cloud-java/issues/14786)) ([54e0585](https://github.com/googleapis/google-cloud-java/commit/54e0585f4bd423f6acff3713f8ff9e1ddff5ad59))
* **spanner:** cancel queries promptly on close and synchronize error handling ([#14887](https://github.com/googleapis/google-cloud-java/issues/14887)) ([323a8f7](https://github.com/googleapis/google-cloud-java/commit/323a8f72ae35953022baf146f10c706441c9a9a8))
* **spanner:** do not cache retryable errors in AbstractLazyInitializer ([#14752](https://github.com/googleapis/google-cloud-java/issues/14752)) ([6a9ac76](https://github.com/googleapis/google-cloud-java/commit/6a9ac76d47b8e4c26fef3996d9a25dd72b3ea882))
* **spanner:** restore setCall overload for stream test compatibility ([#14885](https://github.com/googleapis/google-cloud-java/issues/14885)) ([cfe728e](https://github.com/googleapis/google-cloud-java/commit/cfe728e8118a98c9e54aa4080ecc5705202bc562))
* **spanner:** synchronize stream lifecycle and retry buffering in ResumableStreamIterator ([#14770](https://github.com/googleapis/google-cloud-java/issues/14770)) ([4edefc5](https://github.com/googleapis/google-cloud-java/commit/4edefc527a742a9d61ba3c78acf4cf8c9f227ce8))
* **spanner:** trigger best-effort rollback on indeterminate commit failures ([#14831](https://github.com/googleapis/google-cloud-java/issues/14831)) ([b9d1b95](https://github.com/googleapis/google-cloud-java/commit/b9d1b95cfefa4b322811e85585d7693363355359))

---
## 2026-10-30

### Feature

Spanner supports equality and ordering comparisons on JSONB and JSON values.
You can use these values in `GROUP_BY` and `ORDER BY` clauses without first
converting them to another data type.

In GoogleSQL, you can also convert other data types to
`JSON` using `CAST(expression AS JSON)` and compare JSON values
directly with non-JSON values. Spanner can implicitly coerces the non-JSON
value to `JSON` for comparison.

Additionally, you can use
search indexes to accelerate equality comparisons such as `=` or `IN` on JSONB
and JSON columns and subpaths.

For more information, see
[JSON comparison and sorting](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#comparison_and_sorting)
, [JSON comparison coercion](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/conversion_rules#json_comparison_coercion)
, [CAST AS JSON](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/conversion_functions#cast_as_json)
, [JSON search indexes](https://docs.cloud.google.com/spanner/docs/full-text-search/json-indexes)
, and [Working with JSONB](https://docs.cloud.google.com/spanner/docs/working-with-jsonb).

### Feature

Spanner Graph supports the following enhancements:

* You can create property graphs from SQL views that call
  [remote functions](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function)
  ([Preview](https://cloud.google.com/products#product-launch-stages)) to
  compute node and edge properties. For more information, see
  [Compute properties with remote functions](https://docs.cloud.google.com/spanner/docs/graph/graph-with-views-how-to#remote-functions-views).
* You can write simplified queries on schemaless dynamic properties without
  explicit conversions to SQL data types. This lets you group and sort
  dynamic properties, and compare them directly with literal values or other
  dynamic properties. For more information, see
  [Filter, compare, and sort by dynamic properties](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data#filter-property-values)
  and
  [JSON comparison and sorting](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#comparison_and_sorting).

---
## 2026-10-27

### Feature

Spanner supports the `ON DELETE SET NULL` foreign key action for GoogleSQL and
PostgreSQL dialects. Use `ON DELETE SET NULL` when you delete a referenced row
to set the referencing columns to `NULL`.

For more information, see [Foreign key actions](https://docs.cloud.google.com/spanner/docs/foreign-keys/overview#how-to-define-foreign-key-action)
and [Create and manage foreign key relationships](https://docs.cloud.google.com/spanner/docs/foreign-keys/how-to).

---
## 2026-10-20

### Feature

Spanner supports approximate aggregate functions for both GoogleSQL and
PostgreSQL dialects. These functions produce
statistical estimates of distinct counts, allowing you to compute results faster
and save resources on large datasets compared to exact aggregation.

For more information, see approximate aggregate functions
([GoogleSQL](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/approximate_aggregate_functions) and
[PostgreSQL](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions#approximate-aggregate)),
[HyperLogLog++ functions](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/hll_functions), and
[Sketches](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/sketches).

---
## 2026-09-18

### Feature

Spanner supports automatic parameterization of SQL query literals
to improve query performance, reduce latency, and lower CPU costs.
Spanner converts literal values hardcoded in CRUD-style queries, such as
primary key lookups, index lookups, and primary key joins, into query parameters,
allowing execution plans to be cached and reused to reduce latency and CPU costs.

For more information, see
[Use query parameters](https://docs.cloud.google.com/spanner/docs/sql-best-practices#query-parameters)
and statement hints ([GoogleSQL](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#statement_hints)
and [PostgreSQL](https://docs.cloud.google.com/spanner/docs/reference/postgresql/query-syntax#statement-hints)).

---
## 2026-09-17

### Feature

Spanner queues are [generally available (GA)](https://cloud.google.com/products/#product-launch-stages).
Spanner queues provide transactional messaging to help you
manage asynchronous work. The feature pairs this capability with the
scalability and reliability of Spanner, letting you build
event-driven applications. For more information, see the [Spanner
queues overview](https://docs.cloud.google.com/spanner/docs/queues/queues-overview).

---
## 2026-09-11

### Feature

Spanner Graph supports the following enhancements for `CREATE PROPERTY GRAPH`:

* **Semantic options for labels and properties**: You can configure `OPTIONS`
  (`description` and `synonyms`) on labels and properties to provide context
  and improve discoverability for natural language querying interfaces.
* **Element key uniqueness validation option**: You can configure the
  `validate_element_key_uniqueness` option in the property graph `OPTIONS`
  clause to control whether Spanner Graph validates element key
  uniqueness at schema creation time.

For more information, see
[CREATE PROPERTY GRAPH statement](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-schema-statements#create_property_graph)
and [Disabled key validation](https://docs.cloud.google.com/spanner/docs/graph/graph-with-views-overview#disabled-key-validation).

---
## 2026-09-03

### Feature

Spanner supports the following PostgreSQL-dialect database operators:

* `ILIKE` (`~~*`)
* `NOT ILIKE` (`!~~*`)

Spanner supports the following PostgreSQL-dialect database functions:

* `pg.ilike`
* `pg.not_ilike`

For more information, see
[Pattern matching operators](https://docs.cloud.google.com/spanner/docs/reference/postgresql/operators#pattern-matching-operators)
and [Functions](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions).

---
## 2026-09-02

### Feature

Spanner supports using the `TABLESAMPLE` operator in PostgreSQL-dialect
databases to select a random sample of a dataset.

For more information, see
[`TABLESAMPLE` operator](https://docs.cloud.google.com/spanner/docs/reference/postgresql/query-syntax#tablesample_operator).

---
## 2026-08-28

### Feature

Spanner supports creating secondary indexes based on scalar expressions that apply to one or more table columns. Expression indexes eliminate the need to create and maintain a dedicated generated column in your table for indexing purposes. For more information, see [Create an index based on a scalar expression](https://docs.cloud.google.com/spanner/docs/secondary-indexes#expression-index).

---
## 2026-08-11

### Feature

For DML statements, Spanner now enforces the 80,000 mutation limit (including indexes) per statement rather than cumulatively across the transaction. This allows a transaction to execute multiple DML statements that collectively exceed the limit, as long as each individual statement remains under it. For the Mutation API, the 80,000 limit applies to all mutations in the commit. All transactions are still subject to the 100 MiB commit size limit.

---
## 2026-08-10

### Feature

Dynamic channel pooling (DCP) for gRPC channels in the Spanner Go and Java client
libraries is
generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

DCP prevents performance
issues from under-provisioned or over-provisioned channels and reduces configuration
overhead. DCP is disabled by default.

For more information, see
[Configure the number of sessions and gRPC channels in the pools](https://docs.cloud.google.com/spanner/docs/sessions#configure_the_number_of_sessions_and_grpc_channels_in_the_pools).

---
## 2026-07-28

### Feature

Spanner supports creating tables without defining primary keys.
When you create a table without a primary key, Spanner creates a
hidden `rowid` column that serves as the primary key. For more information, see
[Create a table without defining a primary key](https://docs.cloud.google.com/spanner/docs/primary-key-default-value#tables-without-primary-keys).

---
## 2026-07-06

### Feature

You can use Gemini in Spanner Studio to fix errors in your SQL
queries. When you run a query that contains an error, you can click **Fix** to
view a line-by-line comparison of your query and a recommended correction, along
with an explanation of the change. This feature is available in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-06-23

### Feature

Spanner supports
[direct connectivity](https://docs.cloud.google.com/spanner/docs/latency-points#direct_connectivity).
When enabled, your application traffic is routed directly to
Spanner servers, bypassing the Google Front End (GFE) servers.
This can reduce your overall latency.
Direct connectivity is
[generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-06-15

### Feature

You can publish a [Spanner conversational analytics agent in
Gemini Enterprise](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/spanner/create-data-agents#publish-agent-gemini-enterprise).
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-05-27

### Feature

Spanner Graph supports a suite of
[graph algorithms](https://docs.cloud.google.com/spanner/docs/graph/graph-algorithms-overview) covering
use cases such as fraud detection, entity resolution, and recommendations.
You can invoke graph algorithms as built-in function calls in Spanner Graph
queries. You can save your output to Cloud Storage or Spanner.
This feature is available in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-05-18

### Feature

You can optimize Spanner Graph query performance by using factorized
execution. If a graph pattern traversal generates duplicate intermediate
results, add the `@{factorize_mode}` hint to the pattern traversal or at the
query level to optimize the query.

For more information, see
[Use factorized execution to optimize queries](https://docs.cloud.google.com/spanner/docs/graph/best-practices-tuning-queries#use-factorized-execution).

---
## 2026-05-15

### Feature

Spanner Studio supports query parameters, which let you bind
literal values to a templated SQL statement at query time in the
Google Cloud console.
For more information, see [query parameters](https://docs.cloud.google.com/spanner/docs/sql-best-practices#query-parameters).

---
## 2026-05-14

### Feature

Spanner supports the `FACTORIZED_MODE` join hint. You can control
which sides of a join to factorize (deduplicate) before executing the join by
using the `FACTORIZE_LEFT`, `FACTORIZE_RIGHT`, or `FACTORIZE_BOTH` hint values.
For more information, see
[Factorized mode](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#factorized_mode).

### Announcement

The Spanner change streams default [retention period](https://docs.cloud.google.com/spanner/docs/change-streams#data-retention) has been increased from 1 day to 7 days.
This change affects both new and existing change streams that don't have a retention period explicitly set.
You can always specify the retention period through [create change stream](https://docs.cloud.google.com/spanner/docs/change-streams/manage#create) or [alter change stream](https://docs.cloud.google.com/spanner/docs/change-streams/manage#modify) DDL statements to override the default.

### Feature

You can populate new PostgreSQL dialect databases in an existing
Spanner instance from sample datasets that help you explore
Spanner capabilities.

For more information, see [Create and manage databases](https://docs.cloud.google.com/spanner/docs/create-manage-databases#use-datasets).

---
## 2026-05-04

### Feature

Spanner [vector index](https://docs.cloud.google.com/spanner/docs/vector-indexes) and
[approximate nearest neighbor (ANN)](https://docs.cloud.google.com/spanner/docs/find-approximate-nearest-neighbors)
distance functions are
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA) for PostgreSQL databases.

---
## 2026-04-21

### Feature

Spanner full-text search supports
[custom dictionaries](https://docs.cloud.google.com/spanner/docs/full-text-search/search-query-enhancement#custom-dictionaries)
to create custom synonym mappings. You can use custom dictionaries with the
`SEARCH`, `SCORE`, and `SNIPPET` functions.

---
## 2026-04-20

### Feature

The [Spanner remote MCP server](https://docs.cloud.google.com/spanner/docs/use-spanner-mcp)
is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).
The Spanner remote MCP server lets you interact with
Spanner instances from LLMs, AI applications, and
AI-enabled development platforms.

### Feature

You can use the
[Database Insights remote MCP server](https://docs.cloud.google.com/spanner/docs/reference/mcp/databaseinsights/mcp)
to analyze Spanner's performance and system metrics.
This feature is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

### Feature

You can now use Spanner Studio to
[visually create and manage a Spanner Graph schema](https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema-visually).
Visual modeling simplifies graph design by enabling you to map nodes and edges
through an intuitive interface instead of creating manual DDL statements. This
feature is available in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-04-17

### Feature

Repeatable read isolation is [generally available](https://docs.cloud.google.com/products#product-launch-stages).
You can use it to reduce latency and transaction failure rates for workloads
that have many reads contending with fewer writes. For more information, see
[Repeatable read isolation](https://docs.cloud.google.com/spanner/docs/isolation-levels#repeatable-read).

### Feature

Spanner supports Gemini Cloud Assist investigation
capabilities. You can create, run, and edit
[Gemini Cloud Assist investigations](https://docs.cloud.google.com/cloud-assist/investigations)
only if you have a [Premium support contract](https://cloud.google.com/support/premium).

For more information, see
[monitor and troubleshoot your Spanner instance with AI assistance](https://docs.cloud.google.com/spanner/docs/monitor-troubleshoot-with-ai).

### Feature

Columnar engine for Spanner is now [generally available
(GA)](https://cloud.google.com/products/#product-launch-stages). Columnar engine
is a storage technique used with analytical queries to make scans up to 200
times faster on live operational data without affecting transaction workloads.
This release enables support for Columnar Engine in databases that use the
[Postgres interface](https://docs.cloud.google.com/spanner/docs/configure-columnar-engine#enable-columnar-engine-postgres).

For more information, see the
[Columnar engine for Spanner overview](https://docs.cloud.google.com/spanner/docs/configure-columnar-engine#enable-columnar-engine-postgres).

---
## 2026-04-13

### Feature

Spanner supports importing data from Cloud SQL for MySQL.
This feature lets you migrate the schema and perform a one-time bulk data load
to evaluate Spanner for your use case.
For more information, see
[Import from Cloud SQL to Spanner](https://docs.cloud.google.com/spanner/docs/import-database-cloudsql).

This feature is [generally available](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-04-06

### Feature

The QueryData tool lets you to query the data in your database using
conversational language and build data agents. For more information, see
[QueryData tool overview](https://docs.cloud.google.com/spanner/docs/data-agent-overview).
This feature is available in
([Preview](https://cloud.google.com/products#product-launch-stages)).

The preview release increases the accuracy of SQL generation with value search
queries which match values and their context within a database. Value search
queries trigger automatically.

---
## 2026-03-30

### Feature

Spanner offers conversational analytics, which lets users query their
operational data using natural language. This feature is powered by the
[Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview),
which can help you translate complex human dialog into precise database queries
to provide actionable insights. This feature is in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see [Conversational analytics for Spanner overview](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/spanner).

### Feature

You can create BigQuery
[non-incremental materialized views over Spanner data](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#spanner)
to improve query performance by periodically caching results. This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can use
[Cloud resource connections with `EXPORT DATA` statements](https://docs.cloud.google.com/bigquery/docs/export-to-spanner#export_using_a_cloud_resource_connection)
to reverse ETL (extract, transform, load) BigQuery data to
Spanner. This feature is
[generally available (GA)](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-25

### Feature

The Spark Spanner connector supports writing a Spark Dataframe to a Spanner
table using the Spark data source API. For more information, see
[Use the Spark Spanner connector](https://docs.cloud.google.com/dataproc/docs/tutorials/spanner-connector-spark-example#write-spanner-tables).

---
## 2026-03-19

### Feature

Spanner now offers [AI functions](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions),
as a part of machine learning functions, that help you perform semantic
operations using Large Language Models (LLMs) in SQL to classify, evaluate, and
rank your data:

* [`AI.CLASSIFY`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#aiclassify):
  Classify a natural language input into user-defined categories.
* [`AI.IF`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#aiif): Evaluate a
  condition described in natural language.
* [`AI.SCORE`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#aiscore): Rate
  natural language input and assign it a score.

---
## 2026-03-10

### Feature

Spanner supports the optimistic concurrency control mode.
Optimistic concurrency control is suitable for transactional workloads with low
read-write contention. It assumes that conflicts in transactions are rare. Reads
and queries within a read-write transaction proceed without acquiring
locks. For more information, see [Concurrency control](https://docs.cloud.google.com/spanner/docs/concurrency-control).

---
## 2026-03-04

### Feature

You can use [continuous queries to stream BigQuery data to
Spanner in real
time](https://docs.cloud.google.com/bigquery/docs/export-to-spanner#export_continuously). This feature is
[generally available (GA)](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-03

### Feature

Spanner supports the `ON CONFLICT` clause for
GoogleSQL `INSERT` statements to handle unique constraint
violations. For more information, see [`ON CONFLICT DO
NOTHING`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/dml-syntax#insert-on-conflict-do-nothing)
and [`ON CONFLICT DO
UPDATE`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/dml-syntax#insert-on-conflict-do-update).

---
## 2026-02-27

### Feature

Spanner supports using the pending commit timestamp function
as a default value and an `ON UPDATE` expression for column definitions. For
more information, see the GoogleSQL
[`ON UPDATE` clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-definition-language#spanner-on-update)
and the PostgreSQL
[`ON UPDATE` clause](https://docs.cloud.google.com/spanner/docs/reference/postgresql/data-definition-language#postgresql-on-update).

---
## 2026-02-26

### Feature

Spanner provides JSON string versions of the following statistics
columns for PostgreSQL-dialect databases:

* `TOTAL_LATENCY_DISTRIBUTION_JSON_STRING` in
  [Transaction statistics](https://docs.cloud.google.com/spanner/docs/introspection/transaction-statistics)
* `OPERATIONS_BY_TABLE_JSON_STRING` in
  [Transaction statistics](https://docs.cloud.google.com/spanner/docs/introspection/transaction-statistics)
* `LATENCY_DISTRIBUTION_JSON_STRING` in
  [Query statistics](https://docs.cloud.google.com/spanner/docs/introspection/query-statistics)
* `SAMPLE_LOCK_REQUESTS_JSON_STRING` in
  [Lock statistics](https://docs.cloud.google.com/spanner/docs/introspection/lock-statistics)

You can use these columns to retrieve statistics in JSON format from the
`SPANNER_SYS` tables.

---
## 2026-02-25

### Feature

Spanner supports the following:

* [Monitor the usage of Enterprise edition and
  Enterprise Plus edition features](https://docs.cloud.google.com/spanner/docs/editions-overview#monitor-edition-feature-usage)
  in your Spanner instance.
* [Downgrade the instance's edition using the Google Cloud console](https://docs.cloud.google.com/spanner/docs/create-manage-instances#downgrade-edition).
* [Verify edition compatibility when restoring from a backup](https://docs.cloud.google.com/spanner/docs/backup/restore-backups).
  If the database uses higher-tier features, you must restore the backup to a
  destination instance that uses the same or a higher-tier edition.
* [Set custom edition constraints within your organization policies](https://docs.cloud.google.com/spanner/docs/spanner-custom-constraints#google-managed_constraints),
  limiting the edition of your instance that your users can create.

### Feature

Spanner supports the following [managed autoscaler](https://docs.cloud.google.com/spanner/docs/managed-autoscaler)
features:

* Autoscaling based on [total CPU utilization target](https://docs.cloud.google.com/spanner/docs/managed-autoscaler#how_managed_autoscaler_works).
  When an instance's total CPU utilization exceeds or falls below the target
  that you have set, Spanner adds or removes compute capacity.
* Autoscaling for [instance partitions (in Preview)](https://docs.cloud.google.com/spanner/docs/geo-partitioning).

For more information, see [Managed autoscaler](https://docs.cloud.google.com/spanner/docs/managed-autoscaler).

---
## 2026-02-24

### Feature

Spanner provides `UNSPLITTABLE_REASONS` in hotspot insights and
split statistics views to detect when splits can't be split further.
Unsplittable reasons can help you identify schema anti-patterns that require
intervention. For more information, see
[Find hotspots in your database](https://docs.cloud.google.com/spanner/docs/find-hotspots-in-database)
and
[Split statistics](https://docs.cloud.google.com/spanner/docs/introspection/hot-split-statistics).

This feature is [generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-02-17

### Deprecated

Control of MCP use with organization policies is deprecated.
After March 17, 2026, organization policies that use the
`gcp.managed.allowedMCPServices` constraint won't work, and
you can control MCP use with IAM deny policies.

For more information about controlling MCP use, see
[Control MCP use with IAM](https://docs.cloud.google.com/mcp/control-mcp-use-iam).

### Change

After March 17, 2026, when you enable Spanner, the
Spanner MCP server is automatically enabled.

### Announcement

New best practices are available for securing generative AI agents using
Model Context Protocol (MCP) with Google Cloud databases. This guide covers
key security measures like least privilege, native database controls, and secure
agent design to help you build safer AI applications. For more information, see
[Best practices for securing agent interactions with Model Context Protocol](https://docs.cloud.google.com/spanner/docs/secure-agent-interactions-mcp).

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-10

### Feature

You can use the
[Spanner remote MCP server](https://docs.cloud.google.com/spanner/docs/use-spanner-mcp) to
interact with Spanner instances and databases from agentic AI
applications such as Gemini CLI, agent
mode in Gemini Code Assist, or Claude.ai.

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-09

### Feature

You can right-click a node in a Spanner Graph query
visualization to access options like expanding or collapsing adjacent nodes,
highlighting or hiding nodes, and viewing only a node's neighbors.

For more information, see
[Work with visualizations](https://docs.cloud.google.com/spanner/docs/graph/work-with-visualizations#choose-nodes-to-display).

---
## 2026-02-02

### Feature

You can create and host
[remote functions](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function)
in Cloud Run and call them from Spanner queries
using the GoogleSQL dialect. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-01-30

### Feature

Spanner supports the `UUID` data type for both
GoogleSQL and PostgreSQL-dialect databases. This
data type stores universally unique identifiers (UUIDs) as 128-bit values.

You can use the GoogleSQL
[`NEW_UUID()`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/utility-functions#new_uuid)
function or the PostgreSQL
[`gen_random_uuid()`](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions#utility) to
function to create UUID values.

For more information, see
[Use a universally unique identifier (UUID)](https://docs.cloud.google.com/spanner/docs/schema-design#uuid_primary_key).

---
## 2026-01-28

### Feature

Spanner supports the following compression functions:

* [`ZSTD_COMPRESS`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/compression-functions#zstd_compress)
* [`ZSTD_DECOMPRESS_TO_BYTES`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/compression-functions#zstd_decompress_to_bytes)
* [`ZSTD_DECOMPRESS_TO_STRING`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/compression-functions#zstd_decompress_to_string)

These functions use the Zstandard (Zstd) lossless data compression algorithm to
compress and decompress `STRING` or `BYTES` values. For more information, see
[Compression functions](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/compression-functions).

---
## 2026-01-26

### Feature

Columnar engine for Spanner is now in [Public
Preview](https://cloud.google.com/products#product-launch-stages). Columnar
engine is a storage technique used with analytical queries to speed up scans up
to 200 times faster on live operational data without affecting transaction
workloads. In databases or tables enabled with columnar engine, this release:

* Supports the ability to execute columnar queries automatically and perform
  faster columnar scans using vectorized execution.
* Provides a new [major compaction API](https://docs.cloud.google.com/spanner/docs/manual-data-compaction)
  to accelerate the conversion of non-columnar data into columnar data.

For more information, see the
[Columnar engine for Spanner overview](https://docs.cloud.google.com/spanner/docs/columnar-engine).

---
## 2026-01-20

### Feature

You can create Spanner [regional instance configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations#available-configurations-regional)
in Bangkok, Thailand (`asia-southeast3`). For more information, see
[Google Cloud locations](https://cloud.google.com/about/locations) and
[Spanner pricing](https://cloud.google.com/spanner/pricing).

---
## 2026-01-13

### Feature

Several updates have been made to [full-text search](https://docs.cloud.google.com/spanner/docs/full-text-search):

* [Named schemas](https://docs.cloud.google.com/spanner/docs/full-text-search/search-indexes#create_and_query_a_search_index_for_a_named_schema)
  support full-text search.
* Spanner search indexes can
  [accelerate pattern matching expressions](https://docs.cloud.google.com/spanner/docs/full-text-search/pattern-matching-function-acceleration)
  such as `LIKE`, `STARTS_WITH`, and `ENDS_WITH` for pattern matching, and
  `REGEXP_CONTAINS` for regular expression matching.
* [`TOKENIZE_FULLTEXT`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/search_functions#tokenize_fulltext)
  has an argument for removing diacritics. `SEARCH` and `SCORE`
  use this if the data was tokenized with this option.
* [`TOKENIZE_SUBSTRING`](https://docs.cloud.google.com/spanner/docs/full-text-search/substring-search)
  supports emojis.

---
## 2026-01-05

### Feature

You can use [SQL views](https://docs.cloud.google.com/spanner/docs/views) to create a graph. For
requirements, considerations, and the benefits of using SQL views to create a
graph, see
[Overview of graphs created from SQL views](https://docs.cloud.google.com/spanner/docs/graph/graph-with-views-overview).
To learn how to create a graph from views, see
[Create a property graph from SQL views](https://docs.cloud.google.com/spanner/docs/graph/graph-with-views-how-to).

---
## 2025-12-18

### Feature

The GoogleSQL function
[`ELEMENT_DEFINITION_NAME`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-gql-functions#element_definition_name)
is available. `ELEMENT_DEFINITION_NAME` returns the name of the graph element
table underlying a graph element.

---
## 2025-12-17

### Feature

You can build data agents that interact with the data in your
database using conversational language. Use these data agents as tools to
empower your applications. For more information, see [Data agents overview](https://docs.cloud.google.com/spanner/docs/data-agent-overview). This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages), and access to it requires a [sign-up](https://forms.gle/pJByTWfenZAWbaXo7).

---
## 2025-12-12

### Feature

Spanner now supports the PostgreSQL `generate_series()` function. You can use
this function to create a sequence of numbers. For more information, see
[Set returning functions](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions#set-returning-functions).

---
## 2025-12-11

### Feature

Spanner [Data Boost](https://docs.cloud.google.com/spanner/docs/databoost/databoost-overview) now includes a
new quota, [Data Boost concurrent requests in milli-operations per second per
region](https://docs.cloud.google.com/spanner/docs/databoost/databoost-quotas), which applies more
fine-grained control over how multiple concurrent requests for your project
share Data boost resources. Instead of counting 1 request against 1 unit of
quota under the existing [concurrency quota regime](https://docs.cloud.google.com/spanner/docs/databoost/databoost-quotas),
Data Boost now splits a request at a granularity of 1/1000, allowing for a
greater number of concurrent requests to make progress. For more information,
see [Quotas and limits](https://docs.cloud.google.com/spanner/quotas#data_boost_limits).

### Feature

Spanner Graph supports using the
[`ANY CHEAPEST`](https://docs.cloud.google.com/spanner/docs/graph/work-with-paths#any-cheapest) path search
prefix in a query to return the path with the lowest total compute cost. For
more information, see
[Path search prefix](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-patterns#search_prefix)
in the [Graph Query Language](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-intro)
reference.

---
## 2025-12-10

### Feature

Spanner now supports the following new columns in the `SPANNER_SYS`
[oldest active queries](https://docs.cloud.google.com/spanner/docs/introspection/oldest-active-queries)
table:

* `CLIENT_IP_ADDRESS`
* `API_CLIENT_HEADER`
* `USER_AGENT_HEADER`
* `SERVER_REGION`
* `PRIORITY`
* `TRANSACTION_TYPE`

You can also view these columns in the Spanner **query insights** page
on the Google Cloud console. For more information, see
[Monitor active queries](https://docs.cloud.google.com/spanner/docs/monitor-active-queries#view-longest-running-queries).

---
## 2025-12-03

### Change

String values in
[Spanner Studio query results](https://docs.cloud.google.com/spanner/docs/manage-data-using-console#create-modify-query-data)
are now enclosed in double quotes, providing a clear visual cue to differentiate
string values from other data types. This enhancement is for display purposes
only and does not affect how data is exported or accessed.

---
## 2025-11-20

### Feature

Query optimizer version 8 is now the [default version](https://docs.cloud.google.com/spanner/docs/query-optimizer/versions) for Spanner.

---
## 2025-11-11

### Feature

[Spanner Studio](https://docs.cloud.google.com/spanner/docs/manage-data-using-console)
now supports several new export options for your query results. You can export
to a CSV or JSON file, Google Sheets, or copy the results to a clipboard. For
more information, see
[Create, modify, and query your data](https://docs.cloud.google.com/spanner/docs/manage-data-using-console#create-modify-query-data).

---
## 2025-11-10

### Feature

Spanner now automatically provides recommendations to apply
[schema design best practices](https://docs.cloud.google.com/spanner/docs/schema-design)
to your databases. You can view these schema issue recommendations on the
Spanner Studio page for your database. For more information, see
[View schema design best practice recommendations](https://docs.cloud.google.com/spanner/docs/manage-data-using-console#recommend-schema-best).
This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages%22%3E).

---
## 2025-10-31

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://docs.cloud.google.com/sdk).

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.102.1](https://github.com/googleapis/java-spanner/compare/v6.102.0...v6.102.1) (2025-10-23)

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.63.0 ([c1a8238](https://github.com/googleapis/java-spanner/commit/c1a8238af33a083411f63cf6276eb683ee67ac6a))
* Do a quick check if the application runs on Google Cloud ([#4163](https://github.com/googleapis/java-spanner/issues/4163)) ([b9d7daf](https://github.com/googleapis/java-spanner/commit/b9d7daf000c0fb8b67142c6161bb578cadf49b18))
* Migrate away from GoogleCredentials.fromStream() usages ([#4151](https://github.com/googleapis/java-spanner/issues/4151)) ([94d0474](https://github.com/googleapis/java-spanner/commit/94d0474ace62ea1059e5b69243f0b6eef31ddd06))

##### Dependencies

* Update actions/checkout action to v5 ([#4158](https://github.com/googleapis/java-spanner/issues/4158)) ([b32ebcf](https://github.com/googleapis/java-spanner/commit/b32ebcf96bbf696b1eb84204622463fac59be017))
* Update actions/checkout action to v5 ([#4161](https://github.com/googleapis/java-spanner/issues/4161)) ([02a17c6](https://github.com/googleapis/java-spanner/commit/02a17c6e6253e026cb3c6360eb925a322143b518))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.53.0 ([#4178](https://github.com/googleapis/java-spanner/issues/4178)) ([24fe194](https://github.com/googleapis/java-spanner/commit/24fe194fa3595b2ab817b9fc4cd57840250fef1f))
* Update dependency net.bytebuddy:byte-buddy to v1.17.8 ([#4154](https://github.com/googleapis/java-spanner/issues/4154)) ([c911381](https://github.com/googleapis/java-spanner/commit/c911381c2ca9cd46fbeb831c659aaf55f21437f2))
* Update dependency net.bytebuddy:byte-buddy-agent to v1.17.8 ([#4155](https://github.com/googleapis/java-spanner/issues/4155)) ([3075df7](https://github.com/googleapis/java-spanner/commit/3075df714b1787512174b3f18cbc802359d442dc))
* Update googleapis/sdk-platform-java action to v2.63.0 ([#4179](https://github.com/googleapis/java-spanner/issues/4179)) ([5f48191](https://github.com/googleapis/java-spanner/commit/5f481913d60372fccf399c5c0e168b7d0c553ba0))

##### Documentation

* Add warning for encoded credential ([#4182](https://github.com/googleapis/java-spanner/issues/4182)) ([92620f9](https://github.com/googleapis/java-spanner/commit/92620f969908a8ba7fcf92d0b350a8c4d05398f8))

#### [6.102.0](https://github.com/googleapis/java-spanner/compare/v6.101.1...v6.102.0) (2025-10-08)

##### Features

* Add connection property for gRPC interceptor provider ([#4149](https://github.com/googleapis/java-spanner/issues/4149)) ([deb8dff](https://github.com/googleapis/java-spanner/commit/deb8dff6c01c37a3158e8f4a28ef5e821d10092a))
* Support statement\_timeout in connection url ([#4103](https://github.com/googleapis/java-spanner/issues/4103)) ([542c6aa](https://github.com/googleapis/java-spanner/commit/542c6aa63bfdd526070f14cb76921dd34527c1f9))

##### Bug Fixes

* Automatically set default\_sequence\_kind for CREATE SEQUENCE ([#4105](https://github.com/googleapis/java-spanner/issues/4105)) ([3beea6a](https://github.com/googleapis/java-spanner/commit/3beea6ac4eb53b70db34e0a2d2e33e56f450c88b))
* **deps:** Update the Java code generator (gapic-generator-java) to 2.62.3 ([7047a3a](https://github.com/googleapis/java-spanner/commit/7047a3ae31aae51e9e23758fe004b93855a0ee4b))

##### Dependencies

* Update actions/checkout action to v5 ([#4069](https://github.com/googleapis/java-spanner/issues/4069)) ([4c88eb9](https://github.com/googleapis/java-spanner/commit/4c88eb91a321aa718f957296012f9e7501c7caec))
* Update actions/checkout action to v5 ([#4106](https://github.com/googleapis/java-spanner/issues/4106)) ([14ebdb3](https://github.com/googleapis/java-spanner/commit/14ebdb35c33442c4e0f70d63dce3425edb730525))
* Update actions/setup-java action to v5 ([#4071](https://github.com/googleapis/java-spanner/issues/4071)) ([e23134a](https://github.com/googleapis/java-spanner/commit/e23134a2f864e8abd2890ac3a81ff6b668afbe63))
* Update all dependencies ([#4099](https://github.com/googleapis/java-spanner/issues/4099)) ([b262edc](https://github.com/googleapis/java-spanner/commit/b262edcfc4713bb64986bc4acd3f02b69d3367f8))
* Update dependency com.google.api.grpc:grpc-google-cloud-monitoring-v3 to v3.77.0 ([#4117](https://github.com/googleapis/java-spanner/issues/4117)) ([2451ca2](https://github.com/googleapis/java-spanner/commit/2451ca2abe1dd2de3907b88e8d18beab1a15a634))
* Update dependency com.google.api.grpc:proto-google-cloud-monitoring-v3 to v3.77.0 ([#4143](https://github.com/googleapis/java-spanner/issues/4143)) ([6c9dc26](https://github.com/googleapis/java-spanner/commit/6c9dc26330cf66f196adc2203323a482e08f0325))
* Update dependency com.google.api.grpc:proto-google-cloud-trace-v1 to v2.76.0 ([#4144](https://github.com/googleapis/java-spanner/issues/4144)) ([d566a42](https://github.com/googleapis/java-spanner/commit/d566a4295be018070169ba082a018394a2e60b45))
* Update dependency com.google.cloud:google-cloud-monitoring to v3.77.0 ([#4145](https://github.com/googleapis/java-spanner/issues/4145)) ([8917c05](https://github.com/googleapis/java-spanner/commit/8917c054410e4035d6d4e201e43599d5ddc1fadd))
* Update dependency com.google.cloud:google-cloud-monitoring to v3.77.0 ([#4146](https://github.com/googleapis/java-spanner/issues/4146)) ([4ebea1a](https://github.com/googleapis/java-spanner/commit/4ebea1adf726069084087ce46900f3174658055c))
* Update dependency com.google.cloud:google-cloud-trace to v2.76.0 ([#4147](https://github.com/googleapis/java-spanner/issues/4147)) ([4b1d4af](https://github.com/googleapis/java-spanner/commit/4b1d4af19336e493af38a1e58c95786da3892d34))
* Update dependency com.google.cloud:google-cloud-trace to v2.76.0 ([#4148](https://github.com/googleapis/java-spanner/issues/4148)) ([8f91a89](https://github.com/googleapis/java-spanner/commit/8f91a894771653213b6fcded5795349ad7ea6724))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.52.3 ([#4107](https://github.com/googleapis/java-spanner/issues/4107)) ([8a8a042](https://github.com/googleapis/java-spanner/commit/8a8a042494b092b3dddd0c9606a63197d8a23555))
* Update dependency org.json:json to v20250517 ([#3881](https://github.com/googleapis/java-spanner/issues/3881)) ([5658c83](https://github.com/googleapis/java-spanner/commit/5658c8378aa2e8028d4ef7dfaf94b647f33cd812))
* Update googleapis/sdk-platform-java action to v2.62.3 ([#4108](https://github.com/googleapis/java-spanner/issues/4108)) ([65913ec](https://github.com/googleapis/java-spanner/commit/65913ec0638fec4ea536cf42f8fe25460133f68e))

### Node.js

### Changes for [@google-cloud/spanner](https://github.com/googleapis/nodejs-spanner)

#### [8.2.2](https://github.com/googleapis/nodejs-spanner/compare/v8.2.1...v8.2.2) (2025-10-07)

##### Bug Fixes

* Correctly determine project ID for metrics export ([#2427](https://github.com/googleapis/nodejs-spanner/issues/2427)) ([0d63312](https://github.com/googleapis/nodejs-spanner/commit/0d633126a87c1274abfd59550cb94052a819fcaa))
* Metrics Export Error log ([#2425](https://github.com/googleapis/nodejs-spanner/issues/2425)) ([110923e](https://github.com/googleapis/nodejs-spanner/commit/110923ea1dc6f6c891e0f70406b3839224a25b9e))

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.59.0](https://github.com/googleapis/python-spanner/compare/v3.58.0...v3.59.0) (2025-10-18)

##### Features

* **spanner:** Add lazy decode to partitioned query ([#1411](https://github.com/googleapis/python-spanner/issues/1411)) ([a09961b](https://github.com/googleapis/python-spanner/commit/a09961b381314e3f06f1ff4be7b672cd9da9c64b))

##### Bug Fixes

* **spanner:** Resolve TypeError in metrics resource detection ([#1446](https://github.com/googleapis/python-spanner/issues/1446)) ([7266686](https://github.com/googleapis/python-spanner/commit/7266686d6773f39a30603061ae881e258421d927))

##### Documentation

* Add snippet for Repeatable Read configuration at client and transaction ([#1326](https://github.com/googleapis/python-spanner/issues/1326)) ([58e2406](https://github.com/googleapis/python-spanner/commit/58e2406af3c8918e37e0daadefaf537073aed1a4))

---
## 2025-10-29

### Feature

[Named schemas](https://docs.cloud.google.com/spanner/docs/named-schemas) are supported in Spanner Graph. For more information, see [Spanner Graph schema overview](https://docs.cloud.google.com/spanner/docs/graph/schema-overview).

---
## 2025-10-21

### Feature

[Schema object drop protection](https://docs.cloud.google.com/spanner/docs/schema-drop-protection) is now generally available. This feature protects schema objects such as tables, indexes, and columns from accidental deletion.

---
## 2025-10-20

### Feature

You can now use the GoogleSQL [`ML.PREDICT` function](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#mlpredict) to convert your natural language query text into an embedding and perform approximate nearest neighbors (ANN) vector search.

---
## 2025-10-02

### Feature

You can now use repeatable read isolation (in [Preview](https://cloud.google.com/products#product-launch-stages0)) to reduce latency and transaction abort rates for workloads that have many reads contending with fewer writes. For more information, see [Repeatable read isolation](https://cloud.google.com/spanner/docs/isolation-levels#repeatable-read).

---
## 2025-10-01

### Feature

The [Spanner CLI](https://cloud.google.com/spanner/docs/spanner-cli) is generally available. Bundled with gcloud, you can use the Spanner command-line interface to open an interactive session or automate SQL executions from the shell or an input file.

---
## 2025-09-30

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [spanner/admin/database/apiv1](https://github.com/googleapis/google-cloud-go/tree/main/spanner/admin/database/apiv1)

#### [1.86.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.85.1...spanner/v1.86.0) (2025-09-26)

##### Features

* **spanner:** Support "readOnly" column tag parsing for Go struct operations ([#12895](https://github.com/googleapis/google-cloud-go/issues/12895)) ([003abca](https://github.com/googleapis/google-cloud-go/commit/003abca9172082ad1f2fbcc9b37639f389ade8ee))

##### Bug Fixes

* **spanner:** Use fresh context for rollback ([#12897](https://github.com/googleapis/google-cloud-go/issues/12897)) ([99c7eeb](https://github.com/googleapis/google-cloud-go/commit/99c7eeb6ff95af9c967c78764069f752d3c26d34))

#### [1.85.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.84.1...spanner/v1.85.0) (2025-08-28)

##### Features

* **spanner:** Enable multiplex sessions by default for all operations ([#12734](https://github.com/googleapis/google-cloud-go/issues/12734)) ([0491ba6](https://github.com/googleapis/google-cloud-go/commit/0491ba6f258600cc518a5a2c274caa0fb6105c8a))

##### Performance Improvements

* **spanner:** Improve mutationProto allocations and performance ([#12740](https://github.com/googleapis/google-cloud-go/issues/12740)) ([2a4add5](https://github.com/googleapis/google-cloud-go/commit/2a4add5405205fea315b17e4f70096d4be78b506))

#### [1.85.1](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.85.0...spanner/v1.85.1) (2025-09-12)

##### Bug Fixes

* **spanner:** Disable afe\_connectivity\_error\_count metric ([#12866](https://github.com/googleapis/google-cloud-go/issues/12866)) ([baab714](https://github.com/googleapis/google-cloud-go/commit/baab714b87311822a7c8c5202430a0cd7e11cc7d))

##### Documentation

* **spanner:** A comment for enum Kind is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum Priority is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum value LOCK\_HINT\_EXCLUSIVE in enum LockHint is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum value LOCK\_HINT\_UNSPECIFIED in enum LockHint is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum value ORDER\_BY\_PRIMARY\_KEY in enum OrderBy is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum value ORDER\_BY\_UNSPECIFIED in enum OrderBy is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum value PROFILE in enum QueryMode is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for enum value SERIALIZABLE in enum IsolationLevel is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field approximate\_last\_use\_time in message .google.spanner.v1.Session is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field auto\_failover\_disabled in message .google.spanner.v1.DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field columns in message .google.spanner.v1.Mutation is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field data\_boost\_enabled in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field data\_boost\_enabled in message .google.spanner.v1.ReadRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field exclude\_replicas in message .google.spanner.v1.DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field exclude\_txn\_from\_change\_streams in message .google.spanner.v1.BatchWriteRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field include\_replicas in message .google.spanner.v1.DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field index in message .google.spanner.v1.PlanNode is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field insert\_or\_update in message .google.spanner.v1.Mutation is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field key\_set in message .google.spanner.v1.Mutation is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field key\_set in message .google.spanner.v1.PartitionReadRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field key\_set in message .google.spanner.v1.ReadRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field kind in message .google.spanner.v1.PlanNode is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field last\_statement in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field last\_statements in message .google.spanner.v1.ExecuteBatchDmlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field limit in message .google.spanner.v1.ReadRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field location in message .google.spanner.v1.DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field max\_commit\_delay in message .google.spanner.v1.CommitRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field max\_partitions in message .google.spanner.v1.PartitionOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field multiplexed in message .google.spanner.v1.Session is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field mutation\_key in message .google.spanner.v1.BeginTransactionRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field optimizer\_statistics\_package in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field optimizer\_version in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field order\_by in message .google.spanner.v1.ReadRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field param\_types in message .google.spanner.v1.ExecuteBatchDmlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field param\_types in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field param\_types in message .google.spanner.v1.PartitionQueryRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field params in message .google.spanner.v1.ExecuteBatchDmlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field params in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field params in message .google.spanner.v1.PartitionQueryRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field partition\_size\_bytes in message .google.spanner.v1.PartitionOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field partition\_token in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field partition\_token in message .google.spanner.v1.Partition is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field partition\_token in message .google.spanner.v1.ReadRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field plan\_nodes in message .google.spanner.v1.QueryPlan is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field precommit\_token in message .google.spanner.v1.CommitRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field precommit\_token in message .google.spanner.v1.ExecuteBatchDmlResponse is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field ranges in message .google.spanner.v1.KeySet is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field replace in message .google.spanner.v1.Mutation is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field request\_options in message .google.spanner.v1.BeginTransactionRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field request\_tag in message .google.spanner.v1.RequestOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field return\_commit\_stats in message .google.spanner.v1.CommitRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field seqno in message .google.spanner.v1.ExecuteBatchDmlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field seqno in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field session\_count in message .google.spanner.v1.BatchCreateSessionsRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field session\_template in message .google.spanner.v1.BatchCreateSessionsRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field short\_representation in message .google.spanner.v1.PlanNode is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field single\_use\_transaction in message .google.spanner.v1.CommitRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field sql in message .google.spanner.v1.PartitionQueryRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field transaction in message .google.spanner.v1.ExecuteSqlRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field transaction in message .google.spanner.v1.PartitionQueryRequest is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field transaction\_tag in message .google.spanner.v1.RequestOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field values in message .google.spanner.v1.Mutation is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for field variable in message .google.spanner.v1.PlanNode is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for message DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for message DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for message DirectedReadOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for message Mutation is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for message PartitionOptions is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for message PlanNode is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method BatchWrite in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method Commit in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method CreateSession in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method DeleteSession in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method ExecuteSql in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method ExecuteStreamingSql in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method GetSession in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method PartitionQuery in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method PartitionRead in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method Read in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))
* **spanner:** A comment for method Rollback in service Spanner is changed ([51583bd](https://github.com/googleapis/google-cloud-go/commit/51583bd5c9b886d22b45da092dc8311422b8b5ac))

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.99.0](https://github.com/googleapis/java-spanner/compare/v6.98.1...v6.99.0) (2025-08-26)

##### Features

* Support read lock mode for R/W transactions ([#4010](https://github.com/googleapis/java-spanner/issues/4010)) ([7d752d6](https://github.com/googleapis/java-spanner/commit/7d752d686e638b6266aab3a5188c01641d2f9adc))

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.62.0 ([52c68db](https://github.com/googleapis/java-spanner/commit/52c68db5c75f24a066c2e828ed79917c824f699b))
* GetCommitResponse() should return error if tx has not committed ([#4021](https://github.com/googleapis/java-spanner/issues/4021)) ([a2c179f](https://github.com/googleapis/java-spanner/commit/a2c179f2e7c19d295bdbf9cf1bbd1c5562dd9e21))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.52.0 ([#4024](https://github.com/googleapis/java-spanner/issues/4024)) ([7e3294f](https://github.com/googleapis/java-spanner/commit/7e3294f6d42bddb4cfff67334118f615c90c3bb7))

#### [6.100.0](https://github.com/googleapis/java-spanner/compare/v6.99.0...v6.100.0) (2025-09-11)

##### Features

* Read\_lock\_mode support for connections ([#4031](https://github.com/googleapis/java-spanner/issues/4031)) ([261abb4](https://github.com/googleapis/java-spanner/commit/261abb4b9c5ff00fac2d816a31926b23264657c4))

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.62.1 ([e9773a7](https://github.com/googleapis/java-spanner/commit/e9773a7aa27a414d56093b4e09e0f197a07b5980))
* Disable afe\_connectivity\_error\_count metric ([#4041](https://github.com/googleapis/java-spanner/issues/4041)) ([f89c1c0](https://github.com/googleapis/java-spanner/commit/f89c1c0517ba6b895f405b0085b8df41aac952be))
* Skip session delete in case of multiplexed sessions ([#4029](https://github.com/googleapis/java-spanner/issues/4029)) ([8bcb09d](https://github.com/googleapis/java-spanner/commit/8bcb09d141fe986c92ccacbaa9a45302c5c8e79d))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.52.1 ([#4034](https://github.com/googleapis/java-spanner/issues/4034)) ([13bfa7c](https://github.com/googleapis/java-spanner/commit/13bfa7c68c7ea887e679fb5504dceb85cbb43cb9))

##### Documentation

* A comment for field `ranges` in message `.google.spanner.v1.KeySet` is changed ([e9773a7](https://github.com/googleapis/java-spanner/commit/e9773a7aa27a414d56093b4e09e0f197a07b5980))

#### [6.101.1](https://github.com/googleapis/java-spanner/compare/v6.101.0...v6.101.1) (2025-09-26)

##### Bug Fixes

* Potential NullPointerException in LocalConnectionChecker ([#4092](https://github.com/googleapis/java-spanner/issues/4092)) ([3b9f597](https://github.com/googleapis/java-spanner/commit/3b9f597ba60199a16556824568b24908ce938a69))

#### [6.101.0](https://github.com/googleapis/java-spanner/compare/v6.100.0...v6.101.0) (2025-09-26)

##### Features

* Add transaction\_timeout connection property ([#4056](https://github.com/googleapis/java-spanner/issues/4056)) ([cdc52d4](https://github.com/googleapis/java-spanner/commit/cdc52d49b39c57e7255f4e09fb33a41f4810397d))
* TPC support ([#4055](https://github.com/googleapis/java-spanner/issues/4055)) ([7625cce](https://github.com/googleapis/java-spanner/commit/7625cce9ad48b14a1cff9c2ede86a066ea292bef))

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.62.2 ([8d6cbf6](https://github.com/googleapis/java-spanner/commit/8d6cbf6bea9cbd823b8f0070516e34b4d8428e87))
* Potential NullPointerException in Value#hashCode ([#4046](https://github.com/googleapis/java-spanner/issues/4046)) ([74abb34](https://github.com/googleapis/java-spanner/commit/74abb341e2ea42bbf0a2de4ec3e3555335b5fd9f))
* Recalculate remaining statement timeout after retry ([#4053](https://github.com/googleapis/java-spanner/issues/4053)) ([5e26596](https://github.com/googleapis/java-spanner/commit/5e26596f4f9c924260da0908920854d8ddfc626b))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.52.2 ([#4057](https://github.com/googleapis/java-spanner/issues/4057)) ([d782aff](https://github.com/googleapis/java-spanner/commit/d782aff63ff81e1b760690d4dee3e566028d522e))

### Node.js

### Changes for [@google-cloud/spanner](https://github.com/googleapis/nodejs-spanner)

#### [8.2.0](https://github.com/googleapis/nodejs-spanner/compare/v8.1.0...v8.2.0) (2025-08-26)

##### Features

* **spanner:** Add support for multiplexed session for r/w transactions ([#2351](https://github.com/googleapis/nodejs-spanner/issues/2351)) ([6a9f1a2](https://github.com/googleapis/nodejs-spanner/commit/6a9f1a2b2c0dad955593571c71e9d4b6c9e7eeee))
* **spanner:** Support setting read lock mode ([#2388](https://github.com/googleapis/nodejs-spanner/issues/2388)) ([bd66f61](https://github.com/googleapis/nodejs-spanner/commit/bd66f61f3ecac65678d31cbc841c11cd0fb7c3da))

##### Bug Fixes

* **deps:** Add uuid to dependencies ([#2376](https://github.com/googleapis/nodejs-spanner/issues/2376)) ([0b2060b](https://github.com/googleapis/nodejs-spanner/commit/0b2060b4ad7302ab23ac757e79fe760e34e81083))
* **deps:** Update dependency @grpc/proto-loader to ^0.8.0 ([#2354](https://github.com/googleapis/nodejs-spanner/issues/2354)) ([75dc4da](https://github.com/googleapis/nodejs-spanner/commit/75dc4daf114cbc4eb4669ed6cb042af051cdce63))
* **deps:** Update dependency google-gax to v5.0.1 ([#2362](https://github.com/googleapis/nodejs-spanner/issues/2362)) ([9223470](https://github.com/googleapis/nodejs-spanner/commit/922347014ac3966ec4a48116b61ba4850edf0b50))
* Provide option to disable built in metrics ([#2380](https://github.com/googleapis/nodejs-spanner/issues/2380)) ([b378e2e](https://github.com/googleapis/nodejs-spanner/commit/b378e2ed6739acf76f3f3f27090311129dd83473))
* Race condition among transactions when running parallely ([#2369](https://github.com/googleapis/nodejs-spanner/issues/2369)) ([f8b6f63](https://github.com/googleapis/nodejs-spanner/commit/f8b6f6340f4f04e04213fdf0a9665d643f474eeb))

#### [8.2.1](https://github.com/googleapis/nodejs-spanner/compare/v8.2.0...v8.2.1) (2025-09-12)

##### Bug Fixes

* **deps:** Update dependency google-gax to v5.0.3 ([#2371](https://github.com/googleapis/nodejs-spanner/issues/2371)) ([8a175e2](https://github.com/googleapis/nodejs-spanner/commit/8a175e2e5cc8d0ed81faee7b24b59b5026758a59))
* Disable afe\_connectivity\_error\_count metric ([af72d70](https://github.com/googleapis/nodejs-spanner/commit/af72d707c8857d5596bd2b93830e52c8e152967f))

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.58.0](https://github.com/googleapis/python-spanner/compare/v3.57.0...v3.58.0) (2025-09-10)

##### Features

* **spanner:** Support setting read lock mode ([#1404](https://github.com/googleapis/python-spanner/issues/1404)) ([ee24c6e](https://github.com/googleapis/python-spanner/commit/ee24c6ee2643bc74d52e9f0a924b80a830fa2697))

##### Dependencies

* Remove Python 3.7 and 3.8 as supported runtimes ([#1395](https://github.com/googleapis/python-spanner/issues/1395)) ([fc93792](https://github.com/googleapis/python-spanner/commit/fc9379232224f56d29d2e36559a756c05a5478ff))

---
## 2025-09-29

### Feature

You can now create BigQuery [non-incremental materialized views over Spanner data](https://cloud.google.com/bigquery/docs/materialized-views-create#spanner) to improve query performance by periodically caching results. This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-09-25

### Feature

The Cassandra interface for Spanner is now generally available. The Cassandra interface lets you take advantage of Spanner's fully managed, scalable, and highly available infrastructure using familiar Cassandra tools and syntax. For more information, see [Cassandra interface](https://cloud.google.com/spanner/docs/non-relational/cassandra-overview), [Migrate from Cassandra to Spanner](https://cloud.google.com/spanner/docs/non-relational/migrate-from-cassandra-to-spanner), and [Connect to Spanner using the Cassandra interface](https://cloud.google.com/spanner/docs/non-relational/connect-cassandra-adapter).

---
## 2025-09-23

### Feature

You can now use [read lease](https://cloud.google.com/spanner/docs/read-lease) regions to reduce latency for strong reads in multi-region or dual-region instances. Read leases use designated non-leader, read-write or read-only regions to serve strong reads locally, eliminating the network round trip to the leader region that is typically required. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use the dedicated [Gemini CLI extension for Spanner](https://cloud.google.com/spanner/docs/pre-built-tools-with-mcp-toolbox) to execute SQL statements and query your Spanner instance using natural language controls.

---
## 2025-09-22

### Feature

You can now run federated queries against [PostgreSQL dialect databases in Spanner](https://cloud.google.com/spanner/docs/reference/postgresql/overview) using [BigQuery external datasets](https://cloud.google.com/bigquery/docs/spanner-external-datasets) using GoogleSQL; this includes [cross-region federated queries](https://cloud.google.com/bigquery/docs/spanner-federated-queries#cross_region_queries). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.58.0](https://github.com/googleapis/python-spanner/compare/v3.57.0...v3.58.0) (2025-09-10)

##### Features

* **spanner:** Support setting read lock mode ([#1404](https://github.com/googleapis/python-spanner/issues/1404)) ([ee24c6e](https://github.com/googleapis/python-spanner/commit/ee24c6ee2643bc74d52e9f0a924b80a830fa2697))

##### Dependencies

* Remove Python 3.7 and 3.8 as supported runtimes ([#1395](https://github.com/googleapis/python-spanner/issues/1395)) ([fc93792](https://github.com/googleapis/python-spanner/commit/fc9379232224f56d29d2e36559a756c05a5478ff))

---
## 2025-09-17

### Feature

Spanner Graph support of schemaless schemas is [generally available](https://cloud.google.com/products#product-launch-stages) (GA). For more information, see [Manage schemaless data with Spanner Graph](https://cloud.google.com/spanner/docs/graph/manage-schemaless-data).

---
## 2025-09-15

### Feature

The Cassandra interface for Spanner is now generally available. The Cassandra interface lets you take advantage of Spanner's fully managed, scalable, and highly available infrastructure using familiar Cassandra tools and syntax. For more information, see [Cassandra interface](https://cloud.google.com/spanner/docs/non-relational/cassandra-overview), [Migrate from Cassandra to Spanner](https://cloud.google.com/spanner/docs/non-relational/migrate-from-cassandra-to-spanner), and [Connect to Spanner using the Cassandra interface](https://cloud.google.com/spanner/docs/non-relational/connect-cassandra-adapter).

---
## 2025-09-03

### Feature

You can import your own data into a Spanner database by using a CSV file, a MySQL dump file, or a PostgreSQL dump file.

Additionally, you can populate new databases in an existing Spanner instance from sample datasets that
help you explore Spanner capabilities such as its relational model, full-text search, vector search, or Spanner Graph.

For more information, see [Create and manage databases](https://cloud.google.com/spanner/docs/create-manage-databases).

---
## 2025-08-29

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [spanner/admin/database/apiv1](https://github.com/googleapis/google-cloud-go/tree/main/spanner/admin/database/apiv1)

#### [1.84.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.83.0...spanner/v1.84.0) (2025-08-05)

##### Features

* **spanner/adapter:** Add last field in AdaptMessageResponse for internal optimization usage ([c574e28](https://github.com/googleapis/google-cloud-go/commit/c574e287f49cc1c3b069b35d95b98da2bc9b948f))
* **spanner/admin/database:** Proto changes for an internal api ([eeb4b1f](https://github.com/googleapis/google-cloud-go/commit/eeb4b1fe8eb83b73ec31b0bd46e3704bdc0212c3))
* **spanner:** A new field `snapshot_timestamp` is added to message `.google.spanner.v1.CommitResponse` ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** Add Google Cloud standard otel attributes ([#11652](https://github.com/googleapis/google-cloud-go/issues/11652)) ([f59fcff](https://github.com/googleapis/google-cloud-go/commit/f59fcfffdfcd01ef5b436b76fa83351e2b695920))

##### Bug Fixes

* **spanner:** Context cancel in traces in case of skipping trailers ([#12635](https://github.com/googleapis/google-cloud-go/issues/12635)) ([509dc90](https://github.com/googleapis/google-cloud-go/commit/509dc90cd13061f8302d20451af1d9f7e186641f))
* **spanner:** Enforce only one resource header ([#12618](https://github.com/googleapis/google-cloud-go/issues/12618)) ([4e04b7e](https://github.com/googleapis/google-cloud-go/commit/4e04b7efd68a979837f78d94ac1dbc930c2e5efb))
* **spanner:** Fix blind retry for ResourceExhausted ([#12523](https://github.com/googleapis/google-cloud-go/issues/12523)) ([f9b6e88](https://github.com/googleapis/google-cloud-go/commit/f9b6e88bd3fce735ea58f70e3a7634837886d393))
* **spanner:** Remove stream wrapper for direct path check ([#12622](https://github.com/googleapis/google-cloud-go/issues/12622)) ([88a36cd](https://github.com/googleapis/google-cloud-go/commit/88a36cdfb7f7d1d265f45ed8795b6c08915fe183))

##### Documentation

* **spanner:** A comment for enum value `OPTIMISTIC` in enum `ReadLockMode` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for enum value `PESSIMISTIC` in enum `ReadLockMode` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for enum value `READ_LOCK_MODE_UNSPECIFIED` in enum `ReadLockMode` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for field `commit_stats` in message `.google.spanner.v1.CommitResponse` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for field `exclude_txn_from_change_streams` in message `.google.spanner.v1.TransactionOptions` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for field `multiplexed_session_previous_transaction_id` in message `.google.spanner.v1.TransactionOptions` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for field `precommit_token` in message `.google.spanner.v1.CommitResponse` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for message `.google.spanner.v1.MultiplexedSessionPrecommitToken` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))
* **spanner:** A comment for message `.google.spanner.v1.TransactionOptions` is changed ([ac4970b](https://github.com/googleapis/google-cloud-go/commit/ac4970b5a6318dbfcdca7da5ee256852ca49ea23))

#### [1.84.1](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.84.0...spanner/v1.84.1) (2025-08-06)

##### Features

* **spanner:** Release 1.84.1 ([#12663](https://github.com/googleapis/google-cloud-go/issues/12663)) ([8b410ec](https://github.com/googleapis/google-cloud-go/commit/8b410ec689591a591aecb46831f2f50706cb973f))

##### Miscellaneous Chores

* **spanner:** Release 1.84.1 ([#12665](https://github.com/googleapis/google-cloud-go/issues/12665)) ([a1ce8c2](https://github.com/googleapis/google-cloud-go/commit/a1ce8c26651e7a0ba4f1b20aba4c0fefbab0b972))

**DO NOT USE**
This version is retracted due to https://github.com/googleapis/google-cloud-go/issues/12659, use version >=v1.84.1

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.98.0](https://github.com/googleapis/java-spanner/compare/v6.97.1...v6.98.0) (2025-07-31)

##### Features

* Proto changes for an internal api ([675e90b](https://github.com/googleapis/java-spanner/commit/675e90b4582b4fc968118121e6c23ec98ee178e9))
* **spanner:** A new field `snapshot_timestamp` is added to message `.google.spanner.v1.CommitResponse` ([675e90b](https://github.com/googleapis/java-spanner/commit/675e90b4582b4fc968118121e6c23ec98ee178e9))
* Support Exemplar ([#3997](https://github.com/googleapis/java-spanner/issues/3997)) ([fcf0a01](https://github.com/googleapis/java-spanner/commit/fcf0a0182a33f229e865e4593635efaed34d6dac))
* Use multiplex sessions for RW and Partition Ops ([#3996](https://github.com/googleapis/java-spanner/issues/3996)) ([a882204](https://github.com/googleapis/java-spanner/commit/a882204e07a2084b228c14fb37ac53e4e33d0f59))

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.60.2 ([675e90b](https://github.com/googleapis/java-spanner/commit/675e90b4582b4fc968118121e6c23ec98ee178e9))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.50.2 ([#4004](https://github.com/googleapis/java-spanner/issues/4004)) ([986c0e0](https://github.com/googleapis/java-spanner/commit/986c0e07fddecd51cd310a9759ce1d41c1f5c657))

#### [6.98.1](https://github.com/googleapis/java-spanner/compare/v6.98.0...v6.98.1) (2025-08-11)

##### Bug Fixes

* Add missing span.end calls for AsyncTransactionManager ([#4012](https://github.com/googleapis/java-spanner/issues/4012)) ([1a4adb4](https://github.com/googleapis/java-spanner/commit/1a4adb4d70c3a3822fa6bda93d689f2dae1835fa))
* **deps:** Update the Java code generator (gapic-generator-java) to 2.61.0 ([8156ef3](https://github.com/googleapis/java-spanner/commit/8156ef31d93932c14f9fdd13c8c5e5b7ce370ba5))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.51.0 ([#4013](https://github.com/googleapis/java-spanner/issues/4013)) ([4e90c29](https://github.com/googleapis/java-spanner/commit/4e90c29ce3447d14411368e45a39c7b0965cb40a))

### Node.js

### Changes for [@google-cloud/spanner](https://github.com/googleapis/nodejs-spanner)

#### [8.1.0](https://github.com/googleapis/nodejs-spanner/compare/v8.0.0...v8.1.0) (2025-07-28)

##### Features

* Add Custom OpenTelemetry Exporter in for Service Metrics ([#2272](https://github.com/googleapis/nodejs-spanner/issues/2272)) ([610d1b9](https://github.com/googleapis/nodejs-spanner/commit/610d1b989ba186c0758791343deaa7f683c4bd26))
* Add methods from gax to cache proto root and process custom error details ([#2330](https://github.com/googleapis/nodejs-spanner/issues/2330)) ([1b3931a](https://github.com/googleapis/nodejs-spanner/commit/1b3931a799bdd052adc91703e59e1d0c83270065))
* Add metrics tracers ([#2319](https://github.com/googleapis/nodejs-spanner/issues/2319)) ([192bf2b](https://github.com/googleapis/nodejs-spanner/commit/192bf2bb603bca4ac481fcfd1f04974173adc6a1))
* Add support for AFE latency metrics ([#2348](https://github.com/googleapis/nodejs-spanner/issues/2348)) ([0666f05](https://github.com/googleapis/nodejs-spanner/commit/0666f05d589e2f229b44dffae8e9649220bccf8b))
* Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https://github.com/GoogleCloudPlatform/spanner-migration-tool ([#2304](https://github.com/googleapis/nodejs-spanner/issues/2304)) ([a29af56](https://github.com/googleapis/nodejs-spanner/commit/a29af56ae3c31f07115cb938bcf3f0f77241b725))
* Operation, Attempt, and GFE metrics ([#2328](https://github.com/googleapis/nodejs-spanner/issues/2328)) ([646e6ea](https://github.com/googleapis/nodejs-spanner/commit/646e6ea6f1dc5fa1937e512ae9e81ae4d2637ed0))
* Proto changes for an internal api ([#2356](https://github.com/googleapis/nodejs-spanner/issues/2356)) ([380e770](https://github.com/googleapis/nodejs-spanner/commit/380e7705a23a692168db386ba5426c91bf1587b6))
* **spanner:** A new field `snapshot_timestamp` is added to message `.google.spanner.v1.CommitResponse` ([#2350](https://github.com/googleapis/nodejs-spanner/issues/2350)) ([0875cd8](https://github.com/googleapis/nodejs-spanner/commit/0875cd82e99fa6c95ab38807e09c5921303775f8))
* **spanner:** Add new change\_stream.proto ([#2315](https://github.com/googleapis/nodejs-spanner/issues/2315)) ([57d67be](https://github.com/googleapis/nodejs-spanner/commit/57d67be2e3b6d6ac2a8a903acf8613b27a049c3b))
* **spanner:** Add tpc support ([#2333](https://github.com/googleapis/nodejs-spanner/issues/2333)) ([a381cab](https://github.com/googleapis/nodejs-spanner/commit/a381cab92c31373a6a10edca0f8a8bdfc4415e4b))
* Track precommit token in r/w apis(multiplexed session) ([#2312](https://github.com/googleapis/nodejs-spanner/issues/2312)) ([3676bfa](https://github.com/googleapis/nodejs-spanner/commit/3676bfa60725c43f85a04ead87943be92e4a99f0))

##### Bug Fixes

* Docs-test ([#2297](https://github.com/googleapis/nodejs-spanner/issues/2297)) ([61c571c](https://github.com/googleapis/nodejs-spanner/commit/61c571c729c2a065df6ff166db784a6e6eaef74d))
* Ensure context propagation works in Node.js 22 with async/await ([#2326](https://github.com/googleapis/nodejs-spanner/issues/2326)) ([e8cdbed](https://github.com/googleapis/nodejs-spanner/commit/e8cdbedd55f049b8c7766e97388ed045fedd1b4e))
* Pass the Span correctly ([#2332](https://github.com/googleapis/nodejs-spanner/issues/2332)) ([edaee77](https://github.com/googleapis/nodejs-spanner/commit/edaee7791b2d814f749ed35119dd705924984a78))
* System test against emulator ([#2339](https://github.com/googleapis/nodejs-spanner/issues/2339)) ([2a6af4c](https://github.com/googleapis/nodejs-spanner/commit/2a6af4c36484f44929a2fac80d8f225dad5d702c))
* Unhandled exceptions from gax ([#2338](https://github.com/googleapis/nodejs-spanner/issues/2338)) ([6428bcd](https://github.com/googleapis/nodejs-spanner/commit/6428bcd2980852c1bdbc4c3d0ab210a139e5f193))

##### Performance Improvements

* Skip gRPC trailers for StreamingRead & ExecuteStreamingSql ([#2313](https://github.com/googleapis/nodejs-spanner/issues/2313)) ([8bd0781](https://github.com/googleapis/nodejs-spanner/commit/8bd0781e8b434a421f0e0f3395439a5a86c7847c))

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.57.0](https://github.com/googleapis/python-spanner/compare/v3.56.0...v3.57.0) (2025-08-14)

##### Features

* Support configuring logger in dbapi kwargs ([#1400](https://github.com/googleapis/python-spanner/issues/1400)) ([ffa5c9e](https://github.com/googleapis/python-spanner/commit/ffa5c9e627583ab0635dcaa5512b6e034d811d86))

---
## 2025-08-25

### Feature

You can now terminate multiple active queries in your Spanner instance. Active queries are long-running queries that might affect the performance of your instance. Monitoring these queries can help you identify causes of instance latency and high CPU usage. Terminating queries might help free up resources and reduce the load on your instance.

For more information, see [Monitor active queries](https://cloud.google.com/spanner/docs/monitor-active-queries#terminate-query).

---
## 2025-08-14

### Feature

You can now use [cross region federated queries](https://cloud.google.com/bigquery/docs/spanner-federated-queries#cross_region_queries) to query Spanner tables from regions other than the source BigQuery region. These cross region queries incur additional [Spanner network egress charges](https://cloud.google.com/spanner/pricing#network). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-08-13

### Feature

Spanner offers a predefined library of over [80 MySQL functions](https://cloud.google.com/spanner/docs/reference/mysql/user_defined_functions_all) that you can install in a database. These functions let you perform operations that are common in the MySQL environments directly with Spanner. They can help reduce the changes required when migrating workloads from MySQL to Spanner.

These functions are packaged as user-defined functions that can be installed from an open-source DDL script hosted on GitHub. For more information, see [Install MySQL functions in Spanner](https://cloud.google.com/spanner/docs/install-mysql-functions).

---
## 2025-08-05

### Feature

Columnar engine for Spanner is now in Preview. Columnar engine is a storage technique used with analytics queries to speed up scans. Spanner columnar engine accelerates analytical query performance on live operational data by up to 200 times without affecting transaction workloads. This eliminates the need for ETL into separate data warehouses while maintaining strong consistency. For more information, see the [Columnar engine for Spanner overview](https://cloud.google.com/spanner/docs/columnar-engine).

---
## 2025-08-01

### Feature

When you create the free trial instance using the Google Cloud console, Spanner creates and preloads it with a sample database for an ecommerce store. You can use the free trial instance to explore the dataset and learn about Spanner capabilities with pre-loaded queries.

For more information, see [Spanner free trial instances](https://cloud.google.com/spanner/docs/free-trial-instance).

---
## 2025-07-31

### Feature

You can use [continuous queries](https://cloud.google.com/bigquery/docs/continuous-queries-introduction) to [export BigQuery data into Spanner in real time](https://cloud.google.com/bigquery/docs/export-to-spanner). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.96.1](https://github.com/googleapis/java-spanner/compare/v6.96.0...v6.96.1) (2025-06-30)

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.59.0 ([2836042](https://github.com/googleapis/java-spanner/commit/2836042217fe29bb967fe892bd6b492391ded95c))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.50.0 ([#3925](https://github.com/googleapis/java-spanner/issues/3925)) ([1372bbd](https://github.com/googleapis/java-spanner/commit/1372bbd82b7828629cbc407b78878469bc477977))

#### [6.97.0](https://github.com/googleapis/java-spanner/compare/v6.96.1...v6.97.0) (2025-07-10)

##### Features

* Next release from main branch is 6.97.0 ([#3984](https://github.com/googleapis/java-spanner/issues/3984)) ([5651f61](https://github.com/googleapis/java-spanner/commit/5651f6160e1e655f118aa2e7f0203a47cd6914c0))

##### Bug Fixes

* Drop max message size ([#3987](https://github.com/googleapis/java-spanner/issues/3987)) ([3eee899](https://github.com/googleapis/java-spanner/commit/3eee89965547dfa49b4282b470f625d43c92f4fd))
* Return non-empty metadata for DataBoost queries ([#3936](https://github.com/googleapis/java-spanner/issues/3936)) ([79c0684](https://github.com/googleapis/java-spanner/commit/79c06848c0ac4eff8410dd3bd63db8675c202d94))

#### [6.97.1](https://github.com/googleapis/java-spanner/compare/v6.97.0...v6.97.1) (2025-07-15)

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.50.1 ([#3992](https://github.com/googleapis/java-spanner/issues/3992)) ([69ffd72](https://github.com/googleapis/java-spanner/commit/69ffd7282220b8b12c6b9b64d8856ff88068ffa2))
* Update googleapis/sdk-platform-java action to v2.60.1 ([#3926](https://github.com/googleapis/java-spanner/issues/3926)) ([7001b7f](https://github.com/googleapis/java-spanner/commit/7001b7faaff581e26ec81c4db2c99a1e8726d5eb))

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.56.0](https://github.com/googleapis/python-spanner/compare/v3.55.0...v3.56.0) (2025-07-24)

##### Features

* Add support for multiplexed sessions - read/write ([#1389](https://github.com/googleapis/python-spanner/issues/1389)) ([ce3f230](https://github.com/googleapis/python-spanner/commit/ce3f2305cd5589e904daa18142fbfeb180f3656a))
* Add support for multiplexed sessions ([#1383](https://github.com/googleapis/python-spanner/issues/1383)) ([21f5028](https://github.com/googleapis/python-spanner/commit/21f5028c3fdf8b8632c1564efbd973b96711d03b))
* Default enable multiplex session for all operations unless explicitly set to false ([#1394](https://github.com/googleapis/python-spanner/issues/1394)) ([651ca9c](https://github.com/googleapis/python-spanner/commit/651ca9cd65c713ac59a7d8f55b52b9df5b4b6923))
* **spanner:** Add new change\_stream.proto ([#1382](https://github.com/googleapis/python-spanner/issues/1382)) ([ca6255e](https://github.com/googleapis/python-spanner/commit/ca6255e075944d863ab4be31a681fc7c27817e34))

##### Performance Improvements

* Skip gRPC trailers for StreamingRead & ExecuteStreamingSql ([#1385](https://github.com/googleapis/python-spanner/issues/1385)) ([cb25de4](https://github.com/googleapis/python-spanner/commit/cb25de40b86baf83d0fb1b8ca015f798671319ee))

---
## 2025-07-14

### Feature

[Spanner Data Boost](https://cloud.google.com/spanner/docs/databoost/databoost-overview) supports data stored on hard disk drives (HDD). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-07-01

### Changed

The performance of the `ANY` and the [`ANY SHORTEST`](https://cloud.google.com/spanner/docs/graph/work-with-paths#any-shortest) algorithms have been improved. These algorithms are used to find Spanner Graph paths. For more information, see [`ANY` and `ANY SHORTEST` paths](https://cloud.google.com/spanner/docs/graph/queries-overview#any-and-any-shortest-paths).

---
## 2025-06-30

### Feature

Spanner supports the following new client-side metrics to the Spanner API frontend (AFE) and Google frontend (GFE) for Java and Go applications:

* AFE connectivity error count
* AFE latencies
* GFE connectivity error count
* GFE latencies

These metrics can be used with server-side metrics to enable faster troubleshooting of performance and latency issues. For more information, see
[Client-side metrics descriptions](https://cloud.google.com/spanner/docs/client-side-metrics-descriptions).

### Feature

To troubleshoot or understand your Spanner queries better, you can download and save your [query execution plan](https://cloud.google.com/spanner/docs/query-execution-plans) as a JSON file. You can now use the content of this file to see a visualization of the query execution plan in Spanner Studio. For more information, see [Take a tour of the query plan visualizer](https://cloud.google.com/spanner/docs/tune-query-with-visualizer#visual-plan-tour).

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [spanner/admin/database/apiv1](https://github.com/googleapis/google-cloud-go/tree/main/spanner/admin/database/apiv1)

#### [1.83.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.82.0...spanner/v1.83.0) (2025-06-27)

##### Features

* **spanner/spansql:** Add support for TOKENIZE\_JSON. ([#12338](https://github.com/googleapis/google-cloud-go/issues/12338)) ([72225a5](https://github.com/googleapis/google-cloud-go/commit/72225a52c0f6bc6eac6d4e450dad0b566e79553f))
* **spanner/spansql:** Support EXISTS in query parsing ([#12439](https://github.com/googleapis/google-cloud-go/issues/12439)) ([f5cb67b](https://github.com/googleapis/google-cloud-go/commit/f5cb67b104e4d99196064fb4474e0644e90c9a00))
* **spanner:** Add new change\_stream.proto ([40b60a4](https://github.com/googleapis/google-cloud-go/commit/40b60a4b268040ca3debd71ebcbcd126b5d58eaa))
* **spanner:** Add option for how to call BeginTransaction ([#12436](https://github.com/googleapis/google-cloud-go/issues/12436)) ([2cba13b](https://github.com/googleapis/google-cloud-go/commit/2cba13b8fef80b6cb5980e3b5b2bfc6dc796a03e))
* **spanner:** Wrap proto mutation ([#12497](https://github.com/googleapis/google-cloud-go/issues/12497)) ([e655889](https://github.com/googleapis/google-cloud-go/commit/e655889e2fd6a55f901d1d8b146e7aa5efdca705))

##### Bug Fixes

* **spanner:** Pointer type custom struct decoder ([#12496](https://github.com/googleapis/google-cloud-go/issues/12496)) ([ac3cafb](https://github.com/googleapis/google-cloud-go/commit/ac3cafbac435a3ac98fd4693bac84a3f4a260c5b))

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.95.0](https://github.com/googleapis/java-spanner/compare/v6.94.0...v6.95.0) (2025-06-05)

##### Features

* Enable ALTS hard bound token in DirectPath ([#3904](https://github.com/googleapis/java-spanner/issues/3904)) ([2b0f2ff](https://github.com/googleapis/java-spanner/commit/2b0f2ff214f4b68dd5957bc4280edb713b77a763))
* Enable grpc and afe metrics ([#3896](https://github.com/googleapis/java-spanner/issues/3896)) ([706f794](https://github.com/googleapis/java-spanner/commit/706f794f044c2cb1112cfdae6f379e5f2bc3f26f))
* Last statement sample ([#3830](https://github.com/googleapis/java-spanner/issues/3830)) ([2f62816](https://github.com/googleapis/java-spanner/commit/2f62816b0af9aced1b73e25525f60f8e3e923454))
* **spanner:** Add new change\_stream.proto ([f385698](https://github.com/googleapis/java-spanner/commit/f38569865de7465ae9a37b844a9dd983571d3688))

##### Bug Fixes

* Directpath\_enabled attribute ([#3897](https://github.com/googleapis/java-spanner/issues/3897)) ([53bc510](https://github.com/googleapis/java-spanner/commit/53bc510145921d00bc3df04aa4cf407179ed8d8e))

##### Dependencies

* Update dependency io.opentelemetry:opentelemetry-bom to v1.50.0 ([#3887](https://github.com/googleapis/java-spanner/issues/3887)) ([94b879c](https://github.com/googleapis/java-spanner/commit/94b879c8c1848fa0b14dbe8cda8390cfe9e8fce6))

#### [6.95.1](https://github.com/googleapis/java-spanner/compare/v6.95.0...v6.95.1) (2025-06-06)

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.49.0 ([#3909](https://github.com/googleapis/java-spanner/issues/3909)) ([3de8502](https://github.com/googleapis/java-spanner/commit/3de8502b98ebb90526fc2339e279f9b710816b3b))
* Update googleapis/sdk-platform-java action to v2.59.0 ([#3910](https://github.com/googleapis/java-spanner/issues/3910)) ([aed8bd6](https://github.com/googleapis/java-spanner/commit/aed8bd6d5a0b1e0dfab345e0de68f285e8b8aedb))

#### [6.96.0](https://github.com/googleapis/java-spanner/compare/v6.95.1...v6.96.0) (2025-06-27)

##### Features

* Allow JDBC to configure directpath for connection ([#3929](https://github.com/googleapis/java-spanner/issues/3929)) ([d754f1f](https://github.com/googleapis/java-spanner/commit/d754f1f99294d86ec881583f217fa09f291a3d7a))
* Support getOrNull and getOrDefault in Struct ([#3914](https://github.com/googleapis/java-spanner/issues/3914)) ([1dc5a3e](https://github.com/googleapis/java-spanner/commit/1dc5a3ec0ca9ea530e8691df5c2734c0a1ece559))
* Use multiplexed sessions for read-only transactions ([#3917](https://github.com/googleapis/java-spanner/issues/3917)) ([37fdc27](https://github.com/googleapis/java-spanner/commit/37fdc27aab4e71ac141c2a2c979f864e97395a97))

##### Bug Fixes

* Allow zero durations to be set for connections ([#3916](https://github.com/googleapis/java-spanner/issues/3916)) ([43ea4fa](https://github.com/googleapis/java-spanner/commit/43ea4fa68eac00801beb8e58c1eb09e9f32e5ce5))

##### Documentation

* Add snippet for Repeatable Read configuration at client and transaction ([#3908](https://github.com/googleapis/java-spanner/issues/3908)) ([ff3d212](https://github.com/googleapis/java-spanner/commit/ff3d212c98276c4084f44619916d0444c9652803))
* Update SpannerSample.java to align with best practices ([#3625](https://github.com/googleapis/java-spanner/issues/3625)) ([7bfc62d](https://github.com/googleapis/java-spanner/commit/7bfc62d3d9e57242e0dfddea090208f8c65f0f8e))

---
## 2025-06-24

### Feature

You can directly connect and interact with your Spanner database using the Spanner CLI, an interactive shell for Spanner that is built into the Google Cloud CLI. You can use the Spanner CLI to start an interactive session and automate SQL executions from the shell or an input file. This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [Spanner CLI quickstart](https://cloud.google.com/spanner/docs/spanner-cli).

---
## 2025-06-20

### Feature

A new free trial creation work flow makes it easier to start your Spanner free trial. With a free trial instance, you can learn and explore Spanner for 90 days at no cost. You can create relational (GoogleSQL and PostgreSQL) databases and deploy NoSQL models (Spanner Graph, Vector search, and Full-text search) in a single, fully managed database. For more information, see [Spanner free trial instances overview](https://cloud.google.com/spanner/docs/free-trial-instance).

---
## 2025-06-11

### Feature

Column operations statistics are [generally available](https://cloud.google.com/products#product-launch-stages). They help you get insights into and monitor the usage of columns in your database. For more information, see [Column operations statistics](https://cloud.google.com/spanner/docs/introspection/column-operations-statistics).

---
## 2025-06-02

### Feature

BigQuery now supports using [Spanner external datasets](https://cloud.google.com/bigquery/docs/spanner-external-datasets) with [authorized views](https://cloud.google.com/bigquery/docs/authorized-views), [authorized routines](https://cloud.google.com/bigquery/docs/authorized-routines), and [Cloud resource connections](https://cloud.google.com/bigquery/docs/create-cloud-resource-connection). This feature is [generally available](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages) (GA).

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [spanner/admin/database/apiv1](https://github.com/googleapis/google-cloud-go/tree/main/spanner/admin/database/apiv1)

#### [1.81.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.80.0...spanner/v1.81.0) (2025-05-09)

##### Features

* **spanner/spansql:** Add support for DROP SEARCH INDEX and ALTER SEARCH INDEX ([#11961](https://github.com/googleapis/google-cloud-go/issues/11961)) ([952cd7f](https://github.com/googleapis/google-cloud-go/commit/952cd7fd419af9eb74f5d30a111ae936094b0645))

##### Bug Fixes

* **spanner:** Row mismatch in SelectAll using custom type ([#12222](https://github.com/googleapis/google-cloud-go/issues/12222)) ([ce6a23a](https://github.com/googleapis/google-cloud-go/commit/ce6a23a45fe66cc12e1b5014d2d45f1968ddc067))

#### [1.81.1](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.81.0...spanner/v1.81.1) (2025-05-15)

##### Features

* **spanner:** Add support of AFE and GRPC metrics in client-side metrics ([#12067](https://github.com/googleapis/google-cloud-go/issues/12067)) ([7b77038](https://github.com/googleapis/google-cloud-go/commit/7b77038eb4afe31b1a0d42f7c35aeabce0f48810))

#### [1.82.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.81.1...spanner/v1.82.0) (2025-05-20)

##### Features

* **spanner/admin/database:** Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https ([#12287](https://github.com/googleapis/google-cloud-go/issues/12287)) ([2a9d8ee](https://github.com/googleapis/google-cloud-go/commit/2a9d8eec71a7e6803eb534287c8d2f64903dcddd))

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.92.0](https://github.com/googleapis/java-spanner/compare/v6.91.1...v6.92.0) (2025-04-29)

* **spanner:** Do not export metrics during shutdown if prev export was less than 30 seconds ago ([#12266](https://github.com/googleapis/google-cloud-go/issues/12266)) ([8ad7511](https://github.com/googleapis/google-cloud-go/commit/8ad75111433be5424f9fff8aafd73463cb467734))
* **spanner:** Fix invalid trace in case of skipping trailers ([#12235](https://github.com/googleapis/google-cloud-go/issues/12235)) ([e54c439](https://github.com/googleapis/google-cloud-go/commit/e54c4398831b5a1c2998f9e8d159f0118aee1d0b))
  ### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)
  #### [6.94.0](https://github.com/googleapis/java-spanner/compare/v6.93.0...v6.94.0) (2025-05-21)

##### Features

* [Internal] client-side metrics for afe latency and connectivity error ([#3819](https://github.com/googleapis/java-spanner/issues/3819)) ([a8dba0a](https://github.com/googleapis/java-spanner/commit/a8dba0a83939fdbbc324f0a7aa6c44180462fa3a))
* Support begin with AbortedException for manager interface ([#3835](https://github.com/googleapis/java-spanner/issues/3835)) ([5783116](https://github.com/googleapis/java-spanner/commit/578311693bed836c8916f4b4ffa0782a468c1af3))
* Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https://github.com/GoogleCloudPlatform/spanner-migration-tool ([3070f1d](https://github.com/googleapis/java-spanner/commit/3070f1db97788c2a55c553ab8a4de3419d1ccf5c))
* Enable AFE and gRPC metrics for DP ([#3852](https://github.com/googleapis/java-spanner/issues/3852)) ([203baae](https://github.com/googleapis/java-spanner/commit/203baae3996378435095cb90e3b2c7ee71a643cd))

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.56.2 ([11bfd90](https://github.com/googleapis/java-spanner/commit/11bfd90daa244dbd31a76bc5a1d2e694e43fa292))
* **deps:** Update the Java code generator (gapic-generator-java) to 2.58.0 ([3070f1d](https://github.com/googleapis/java-spanner/commit/3070f1db97788c2a55c553ab8a4de3419d1ccf5c))
* Remove trailing semicolons in DDL ([#3879](https://github.com/googleapis/java-spanner/issues/3879)) ([ca3a67d](https://github.com/googleapis/java-spanner/commit/ca3a67db715f398943382df1f8a9979905811ff8))
* Change server timing duration attribute to float as per w3c ([#3851](https://github.com/googleapis/java-spanner/issues/3851)) ([da8dd8d](https://github.com/googleapis/java-spanner/commit/da8dd8da3171a073d7b450d4413936351a4c1060))
* **deps:** Update the Java code generator (gapic-generator-java) to 2.57.0 ([23b985c](https://github.com/googleapis/java-spanner/commit/23b985c9a04837b0b38f2cfc5d96469e1d664d67))
* Non-ASCII Unicode characters in code ([#3844](https://github.com/googleapis/java-spanner/issues/3844)) ([85a0820](https://github.com/googleapis/java-spanner/commit/85a0820505889ae6482a9e4f845cd53430dd6b44))
* Only close and return sessions once ([#3846](https://github.com/googleapis/java-spanner/issues/3846)) ([32b2373](https://github.com/googleapis/java-spanner/commit/32b2373d62cac3047d9686c56af278c706d7c488))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.46.2 ([#3836](https://github.com/googleapis/java-spanner/issues/3836)) ([2ee7f97](https://github.com/googleapis/java-spanner/commit/2ee7f971f3374b01d22e5a7f8f2483cf60c3363d))

#### [6.93.0](https://github.com/googleapis/java-spanner/compare/v6.92.0...v6.93.0) (2025-05-09)

* Update dependency com.google.cloud:sdk-platform-java-config to v3.48.0 ([#3869](https://github.com/googleapis/java-spanner/issues/3869)) ([afa17f7](https://github.com/googleapis/java-spanner/commit/afa17f73beab80639467916bc73b5c96305093aa))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.48.0 ([#3880](https://github.com/googleapis/java-spanner/issues/3880)) ([f3b00b6](https://github.com/googleapis/java-spanner/commit/f3b00b663aa897fda1bc21222d29726e6be630cb))
* Update dependency com.google.cloud.opentelemetry:exporter-metrics to v0.34.0 ([#3861](https://github.com/googleapis/java-spanner/issues/3861)) ([676b14f](https://github.com/googleapis/java-spanner/commit/676b14f916dea783b40ddec4061bd7af157b5d98))
* Update dependency commons-io:commons-io to v2.19.0 ([#3863](https://github.com/googleapis/java-spanner/issues/3863)) ([80a6af8](https://github.com/googleapis/java-spanner/commit/80a6af836ca29ec196a2f509831e1d36c557168f))
* Update dependency io.opentelemetry:opentelemetry-bom to v1.50.0 ([#3865](https://github.com/googleapis/java-spanner/issues/3865)) ([ae63050](https://github.com/googleapis/java-spanner/commit/ae6305089b394be0c1eaf8ff7e188711288d87ad))
* Update googleapis/sdk-platform-java action to v2.58.0 ([#3870](https://github.com/googleapis/java-spanner/issues/3870)) ([d1e45fa](https://github.com/googleapis/java-spanner/commit/d1e45fa88bb005529bcfb2a6ff2df44065be0fd2))
* Update opentelemetry.version to v1.50.0 ([#3866](https://github.com/googleapis/java-spanner/issues/3866)) ([f7e09b8](https://github.com/googleapis/java-spanner/commit/f7e09b8148c0e51503255694bd3347c637724b34))

##### Documentation

* Add samples for unnamed (positional) parameters ([#3849](https://github.com/googleapis/java-spanner/issues/3849)) ([035cadd](https://github.com/googleapis/java-spanner/commit/035cadd5bb77a8f9f6fb25ac8c8e5a3e186d9a22))

### Node.js

### Changes for [@google-cloud/spanner](https://github.com/googleapis/nodejs-spanner)

#### [8.0.0](https://github.com/googleapis/nodejs-spanner/compare/v7.21.0...v8.0.0) (2025-05-12)

##### ⚠ BREAKING CHANGES

* remove the arrify package ([#2292](https://github.com/googleapis/nodejs-spanner/issues/2292))
* migrate to Node 18 ([#2271](https://github.com/googleapis/nodejs-spanner/issues/2271))

##### Features

* Add promise based signatures for createQueryPartitions ([#2284](https://github.com/googleapis/nodejs-spanner/issues/2284)) ([255d8a6](https://github.com/googleapis/nodejs-spanner/commit/255d8a6a5749b6a05cd87dd7444cab7dd75d3e42))
* Add promise based signatures on createReadPartitions ([#2300](https://github.com/googleapis/nodejs-spanner/issues/2300)) ([7b8a1f7](https://github.com/googleapis/nodejs-spanner/commit/7b8a1f70f0de3aa5886a2cde9325c9a36222a311))
* Support promise based signatures for execute method ([#2301](https://github.com/googleapis/nodejs-spanner/issues/2301)) ([bb857e1](https://github.com/googleapis/nodejs-spanner/commit/bb857e18459f717d67b9b3d144c2b022178363cb))

##### Bug Fixes

* **deps:** Update dependency @google-cloud/kms to v5 ([#2289](https://github.com/googleapis/nodejs-spanner/issues/2289)) ([1ccb505](https://github.com/googleapis/nodejs-spanner/commit/1ccb505935e70b6f576f06e566325146ee68f3ff))
* **deps:** Update dependency @google-cloud/precise-date to v5 ([#2290](https://github.com/googleapis/nodejs-spanner/issues/2290)) ([44f7575](https://github.com/googleapis/nodejs-spanner/commit/44f7575efd3751d0595beef2ec4eb9f39bc426d7))
* **deps:** Update dependency big.js to v7 ([#2286](https://github.com/googleapis/nodejs-spanner/issues/2286)) ([0911297](https://github.com/googleapis/nodejs-spanner/commit/0911297cc33aec93c09ef2be42413f20c75fc2bf))

##### Miscellaneous Chores

* Migrate to Node 18 ([#2271](https://github.com/googleapis/nodejs-spanner/issues/2271)) ([cab3f22](https://github.com/googleapis/nodejs-spanner/commit/cab3f229ccb2189bd5af0c25a3006b553f8a5453))
* Remove the arrify package ([#2292](https://github.com/googleapis/nodejs-spanner/issues/2292)) ([e8f5ca1](https://github.com/googleapis/nodejs-spanner/commit/e8f5ca15125d570949769e6e66f0d911cb21f58d))

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.54.0](https://github.com/googleapis/python-spanner/compare/v3.53.0...v3.54.0) (2025-04-28)

##### Features

* Add interval type support ([#1340](https://github.com/googleapis/python-spanner/issues/1340)) ([6ca9b43](https://github.com/googleapis/python-spanner/commit/6ca9b43c3038eca1317c7c9b7e3543b5f1bc68ad))
* Add sample for pre-split feature ([#1333](https://github.com/googleapis/python-spanner/issues/1333)) ([ca76108](https://github.com/googleapis/python-spanner/commit/ca76108809174e4f3eea38d7ac2463d9b4c73304))
* Add SQL statement for begin transaction isolation level ([#1331](https://github.com/googleapis/python-spanner/issues/1331)) ([3ac0f91](https://github.com/googleapis/python-spanner/commit/3ac0f9131b38e5cfb2b574d3d73b03736b871712))
* Support transaction isolation level in dbapi ([#1327](https://github.com/googleapis/python-spanner/issues/1327)) ([03400c4](https://github.com/googleapis/python-spanner/commit/03400c40f1c1cc73e51733f2a28910a8dd78e7d9))

##### Bug Fixes

* Improve client-side regex statement parser ([#1328](https://github.com/googleapis/python-spanner/issues/1328)) ([b3c259d](https://github.com/googleapis/python-spanner/commit/b3c259deec817812fd8e4940faacf4a927d0d69c))

#### [3.55.0](https://github.com/googleapis/python-spanner/compare/v3.54.0...v3.55.0) (2025-05-28)

##### Features

* Add a `last` field in the `PartialResultSet` ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* Add support for multiplexed sessions ([#1381](https://github.com/googleapis/python-spanner/issues/1381)) ([97d7268](https://github.com/googleapis/python-spanner/commit/97d7268ac12a57d9d116ee3d9475580e1e7e07ae))
* Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https://github.com/GoogleCloudPlatform/spanner-migration-tool ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* Support fine-grained permissions database roles in connect ([#1338](https://github.com/googleapis/python-spanner/issues/1338)) ([064d9dc](https://github.com/googleapis/python-spanner/commit/064d9dc3441a617cbc80af6e16493bc42c89b3c9))

##### Bug Fixes

* E2E tracing metadata append issue ([#1357](https://github.com/googleapis/python-spanner/issues/1357)) ([3943885](https://github.com/googleapis/python-spanner/commit/394388595a312f60b423dfbfd7aaf2724cc4454f))
* Pass through kwargs in dbapi connect ([#1368](https://github.com/googleapis/python-spanner/issues/1368)) ([aae8d61](https://github.com/googleapis/python-spanner/commit/aae8d6161580c88354d813fe75a297c318f1c2c7))
* Remove setup.cfg configuration for creating universal wheels ([#1324](https://github.com/googleapis/python-spanner/issues/1324)) ([e064474](https://github.com/googleapis/python-spanner/commit/e0644744d7f3fcea42b461996fc0ee22d4218599))

##### Documentation

* A comment for field `chunked_value` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `precommit_token` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `precommit_token` in message `.google.spanner.v1.ResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `query_plan` in message `.google.spanner.v1.ResultSetStats` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `row_count_lower_bound` in message `.google.spanner.v1.ResultSetStats` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `row_type` in message `.google.spanner.v1.ResultSetMetadata` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `rows` in message `.google.spanner.v1.ResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `stats` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `stats` in message `.google.spanner.v1.ResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `values` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for message `ResultSetMetadata` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for message `ResultSetStats` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* Fix markdown formatting in transactions page ([#1377](https://github.com/googleapis/python-spanner/issues/1377)) ([de322f8](https://github.com/googleapis/python-spanner/commit/de322f89642a3c13b6b1d4b9b1a2cdf4c8f550fb))

---
## 2025-05-27

### Feature

Spanner now supports [cross regional federated queries](https://cloud.google.com/bigquery/docs/spanner-federated-queries#cross_region_queries) from BigQuery, which allows BigQuery users to query Spanner tables from regions other than their BigQuery region. Users will not incur any Spanner [network egress charges](https://cloud.google.com/spanner/pricing#network) during the preview period. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
