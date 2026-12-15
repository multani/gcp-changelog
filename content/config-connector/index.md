# Config Connector

## 2026-12-14

### Announcement

Config Connector version 1.163.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `AIPlatformNasJob`: [Gemini platform Neural Architecture Search jobs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.nasJobs) for running Neural Architecture Search (NAS) jobs.
* `APIHubDependency`: [Apigee API hub dependencies](https://docs.cloud.google.com/apigee/docs/reference/apis/apihub/rest/v1/projects.locations.dependencies) for describing dependencies between API operations, or between an API operation and an external API.
* `APIHubDeployment`: [Apigee API hub deployments](https://docs.cloud.google.com/apigee/docs/reference/apis/apihub/rest/v1/projects.locations.deployments) for recording details of the deployments where APIs are hosted.
* `AgentIdentityAuthProvider`: [Agent Identity auth providers](https://docs.cloud.google.com/iam/docs/reference/agentidentity/rest/v1/projects.locations.authProviders) for configuring OAuth and API key authentication for agents.
* `BigLakeHiveCatalog`: [Lakehouse Hive catalogs](https://docs.cloud.google.com/lakehouse/docs/reference/rest/v1/hive.v1.projects.catalogs) for containing Apache Spark and Apache Hive databases and tables.
* `BigLakeHiveDatabase`: [Lakehouse Hive databases](https://docs.cloud.google.com/lakehouse/docs/reference/rest/v1/hive.v1.projects.catalogs.databases) for storing Hive database information such as the description, location, and properties.
* `BigLakeHiveTable`: [Lakehouse Hive tables](https://docs.cloud.google.com/lakehouse/docs/reference/rest/v1/hive.v1.projects.catalogs.databases.tables) for storing Hive table information such as the schema, data location, and storage format.
* `BigLakeIcebergCatalog`: [Lakehouse Iceberg catalogs](https://docs.cloud.google.com/lakehouse/docs/reference/rest/v1/iceberg.v1.restcatalog.extensions.projects.catalogs) for managing Apache Iceberg REST catalogs.
* `BigLakeIcebergNamespace`: [Lakehouse Iceberg namespaces](https://docs.cloud.google.com/lakehouse/docs/reference/rest/v1/iceberg.v1.restcatalog.v1.projects.catalogs.namespaces) for organizing tables and views in Iceberg catalogs.
* `CCInsightsConversation`: [Customer Experience Insights conversations](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.conversations) for storing customer conversations for analysis.
* `CCInsightsQaQuestion`: [Customer Experience Insights QA questions](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.qaScorecards.revisions.qaQuestions) for defining the individual questions that are scored during quality analysis.
* `CCInsightsView`: [Customer Experience Insights views](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.views) for saving filters that reduce conversation results to a specific subset.
* `CESTool`: [CX Agent Studio tools](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/reference/rest/v1/projects.locations.apps.tools) for defining the actions that agents can take to achieve their goals.
* `CESToolset`: [CX Agent Studio toolsets](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/reference/rest/v1/projects.locations.apps.toolsets) for grouping dynamically managed tools that agents can use.
* `CesAgent`: [CX Agent Studio agents](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/reference/rest/v1/projects.locations.apps.agents) for providing instructions to the large language model for executing specific tasks.
* `CloudBuildBuild`: [Cloud Build builds](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.locations.builds) for running builds.
* `CloudDeployRelease`: [Cloud Deploy releases](https://docs.cloud.google.com/deploy/docs/api/reference/rest/v1/projects.locations.deliveryPipelines.releases) for creating releases in delivery pipelines.
* `CloudDeployRollout`: [Cloud Deploy rollouts](https://docs.cloud.google.com/deploy/docs/api/reference/rest/v1/projects.locations.deliveryPipelines.releases.rollouts) for deploying releases to targets.
* `ComputeCompositeHealthCheck`: [Compute Engine regional composite health checks](https://docs.cloud.google.com/compute/docs/reference/rest/v1/regionCompositeHealthChecks) for delivering the aggregated health result from health sources to a health destination.
* `ComputeHealthSource`: [Compute Engine regional health sources](https://docs.cloud.google.com/compute/docs/reference/rest/v1/regionHealthSources) for determining the aggregated health status of source resources based on a health aggregation policy.
* `ComputeLicense`: [Compute Engine licenses](https://docs.cloud.google.com/compute/docs/reference/rest/v1/licenses) for representing billing and aggregate usage data for public and Cloud Marketplace images.
* `ConnectorsConnection`: [Integration Connectors connections](https://docs.cloud.google.com/integration-connectors/docs/reference/rest/v1/projects.locations.connections) for creating instances of connectors.
* `DLPConnection`: [Sensitive Data Protection connections](https://docs.cloud.google.com/sensitive-data-protection/docs/reference/rest/v2/projects.locations.connections) for profiling data in locations that require additional configuration.
* `DataMigrationMappingRule`: [Database Migration Service mapping rules](https://docs.cloud.google.com/database-migration/docs/reference/rest/v1/projects.locations.conversionWorkspaces.mappingRules) for defining transformations that are applied to entities in the source schema.
* `DatabaseMigrationPrivateConnection`: [Database Migration Service private connections](https://docs.cloud.google.com/database-migration/docs/reference/rest/v1/projects.locations.privateConnections) for establishing private connectivity with your network.
* `DataformWorkspace`: [Dataform workspaces](https://docs.cloud.google.com/dataform/reference/rest/v1/projects.locations.repositories.workspaces) for creating Git workspaces in Dataform repositories.
* `DataplexAspectType`: [Knowledge Catalog aspect types](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.aspectTypes) for defining templates for the aspects that are attached to entries.
* `DataplexEntryLink`: [Knowledge Catalog entry links](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.entryGroups.entryLinks) for linking two entries.
* `DataplexMetadataFeed`: [Knowledge Catalog metadata feeds](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.metadataFeeds) for publishing metadata changes to Pub/Sub topics.
* `DesignCenterApplication`: [Application Design Center applications](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.applications) for deploying applications from catalog entries or application templates.
* `DesignCenterApplicationTemplate`: [Application Design Center application templates](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.applicationTemplates) for designing applications from components and connections.
* `DesignCenterCatalog`: [Application Design Center catalogs](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.catalogs) for collecting templates.
* `DesignCenterCatalogTemplate`: [Application Design Center catalog templates](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.catalogs.templates) for adding templates to catalogs.
* `DesignCenterCatalogTemplateRevision`: [Application Design Center catalog template revisions](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.catalogs.templates.revisions) for managing revisions of templates in catalogs.
* `DesignCenterComponent`: [Application Design Center components](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.applicationTemplates.components) for adding components to application templates.
* `DesignCenterConnection`: [Application Design Center connections](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.applicationTemplates.components.connections) for connecting components in application templates.
* `DesignCenterPolicy`: [Application Design Center policies](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.applicationTemplates.policies) for attaching policies that you author outside of Application Design Center to application templates.
* `DesignCenterShare`: [Application Design Center catalog shares](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces.catalogs.shares) for sharing catalogs between spaces.
* `DesignCenterSpace`: [Application Design Center spaces](https://docs.cloud.google.com/application-design-center/docs/reference/rest/v1/projects.locations.spaces) for managing teams that build applications.
* `DevConnectInsightsConfig`: [Developer Connect insights configurations](https://docs.cloud.google.com/developer-connect/docs/api/reference/rest/v1/projects.locations.insightsConfigs) for capturing events from your software development lifecycle.
* `DialogflowCXGenerator`: [Dialogflow CX generators](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.generators) for defining prompts that are sent to a large language model to generate text.
* `DialogflowCXTool`: [Dialogflow CX tools](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.tools) for providing actions that playbooks can use to attain their goals.
* `DialogflowCompanionAgent`: [Dialogflow ES companion agents](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.companionAgents) for configuring the skills and tools of companion agents.
* `DialogflowConversationProfile`: [Dialogflow ES conversation profiles](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.conversationProfiles) for defining the services that connect to incoming conversations.
* `DialogflowGenerator`: [Dialogflow ES generators](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.generators) for configuring large language model generators and when they are triggered in conversations.
* `DialogflowGeneratorEvaluation`: [Dialogflow ES generator evaluations](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.generators.evaluations) for evaluating the results of generators.
* `DialogflowSipTrunk`: [Dialogflow ES SIP trunks](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.sipTrunks) for connecting to the Google Telephony platform SIP trunking service.
* `DiscoveryEngineConversation`: [Agent Search conversations](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.collections.dataStores.conversations) for storing the messages of conversations in data stores.
* `DiscoveryEngineWidgetConfig`: [Agent Search widget configurations](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.collections.dataStores.widgetConfigs) for configuring widgets.
* `FTPUser`: [Cloud FTP users](https://docs.cloud.google.com/cloud-ftp/reference/rest/v1/projects.locations.servers.users) for configuring user credentials and storage directory mappings on servers.
* `GKEHubFleet`: [Fleet management fleets](https://docs.cloud.google.com/kubernetes-engine/fleet-management/docs/reference/rest/v1/projects.locations.fleets) for configuring fleet-wide metadata and configuration.
* `GeminiDataAnalyticsConversation`: [Data Agents conversations](https://docs.cloud.google.com/gemini/data-agents/reference/rest/v1/projects.locations.conversations) for creating conversations with data agents.
* `GeminiDataAnalyticsDataAgent`: [Data Agents data agents](https://docs.cloud.google.com/gemini/data-agents/reference/rest/v1/projects.locations.dataAgents) for configuring data analytics agents and their data sources.
* `HypercomputeClusterCluster`: [Cluster Director clusters](https://docs.cloud.google.com/cluster-director/docs/reference/rest/v1/projects.locations.clusters) for running large-scale, tightly coupled high-performance computing workloads.
* `IAPTunnelDestGroup`: [Identity-Aware Proxy tunnel destination groups](https://docs.cloud.google.com/iap/docs/reference/rest/v1/projects.iap_tunnel.locations.destGroups) for grouping the CIDR ranges and FQDNs that tunnels apply to.
* `LicenseManagerConfiguration`: [License Manager configurations](https://docs.cloud.google.com/compute/docs/licensemanager/rest/v1/projects.locations.configurations) for configuring Google SPLA products.
* `LustreInstance`: [Google Cloud Managed Lustre instances](https://docs.cloud.google.com/managed-lustre/docs/reference/rest/v1/projects.locations.instances) for creating Managed Lustre file system instances.
* `ManagedKafkaSchemaRegistry`: [Managed Service for Apache Kafka schema registries](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/reference/rest/v1/projects.locations.schemaRegistries) for creating schema registry instances.
* `MemorystoreACLPolicy`: [Memorystore for Valkey ACL policies](https://docs.cloud.google.com/memorystore/docs/valkey/reference/rest/v1/projects.locations.aclPolicies) for defining ACL rules.
* `MigrationCenterImportDataFile`: [Migration Center import data files](https://docs.cloud.google.com/migration-center/docs/reference/rest/v1/projects.locations.importJobs.importDataFiles) for adding payload files to import jobs.
* `MigrationCenterImportJob`: [Migration Center import jobs](https://docs.cloud.google.com/migration-center/docs/reference/rest/v1/projects.locations.importJobs) for importing asset frames.
* `NetAppStoragePool`: [NetApp Volumes storage pools](https://docs.cloud.google.com/netapp/volumes/docs/reference/rest/v1/projects.locations.storagePools) for providing volumes with a service level and capacity.
* `NetAppVolume`: [NetApp Volumes volumes](https://docs.cloud.google.com/netapp/volumes/docs/reference/rest/v1/projects.locations.volumes) for providing file systems that you can mount.
* `NetappQuotaRule`: [NetApp Volumes quota rules](https://docs.cloud.google.com/netapp/volumes/docs/reference/rest/v1/projects.locations.volumes.quotaRules) for limiting the disk space that a user or group can use within a volume.
* `NetappReplication`: [NetApp Volumes replications](https://docs.cloud.google.com/netapp/volumes/docs/reference/rest/v1/projects.locations.volumes.replications) for replicating volumes between regions.
* `NetworkConnectivityMulticloudDataTransferConfig`: [Network Connectivity multicloud data transfer configurations](https://docs.cloud.google.com/network-connectivity/docs/reference/networkconnectivity/rest/v1/projects.locations.multicloudDataTransferConfigs) for listing the services that you configure for Data Transfer Essentials billing and metering.
* `NetworkConnectivityPolicyBasedRoute`: [Network Connectivity policy-based routes](https://docs.cloud.google.com/network-connectivity/docs/reference/networkconnectivity/rest/v1/projects.locations.global.policyBasedRoutes) for routing traffic based on the source IP address, protocol, and other criteria in addition to the destination IP address.
* `NetworkConnectivityServiceConnectionToken`: [Network Connectivity service connection tokens](https://docs.cloud.google.com/network-connectivity/docs/reference/networkconnectivity/rest/v1/projects.locations.serviceConnectionTokens) for generating tokens that are associated with a VPC network.
* `NetworkManagementVPCFlowLogsConfig`: [Network Intelligence Center VPC Flow Logs configurations](https://docs.cloud.google.com/network-intelligence-center/docs/reference/networkmanagement/rest/v1/projects.locations.vpcFlowLogsConfigs) for generating VPC Flow Logs.
* `NetworkSecurityMirroringDeploymentGroup`: [Network Security Integration mirroring deployment groups](https://docs.cloud.google.com/network-security-integration/docs/reference/rest/v1/projects.locations.mirroringDeploymentGroups) for aggregating zonal mirroring deployments into a single global mirroring service.
* `NetworkSecurityURLList`: [Secure Web Proxy URL lists](https://docs.cloud.google.com/secure-web-proxy/docs/reference/network-security/rest/v1/projects.locations.urlLists) for defining reusable lists of hosts, host patterns, URLs, and URL patterns.
* `NetworkServicesAuthzExtension`: [Service Extensions authorization extensions](https://docs.cloud.google.com/service-extensions/docs/reference/rest/v1/projects.locations.authzExtensions) for forwarding traffic to a callout backend service to make authorization decisions.
* `ObservabilityLink`: [Google Cloud Observability links](https://docs.cloud.google.com/stackdriver/docs/reference/observability/api/rest/v1/projects.locations.buckets.datasets.links) for making datasets accessible to BigQuery through linked datasets.
* `RetailCatalog`: [AI Commerce Search catalogs](https://docs.cloud.google.com/gemini-enterprise-cx/ai-commerce-search/reference/rest/v2/projects.locations.catalogs) for configuring catalogs.
* `SQLAdminBackup`: [Cloud SQL backups](https://docs.cloud.google.com/sql/docs/mysql/admin-api/rest/v1/Backups) for managing backups of instances.
* `SQLBlueGreenDeployment`: [Cloud SQL blue-green deployments](https://docs.cloud.google.com/sql/docs/mysql/admin-api/rest/v1/blueGreenDeployments) for setting up blue-green deployments of instances.
* `SecuritycenterEventThreatDetectionCustomModule`: [Security Command Center Event Threat Detection custom modules](https://docs.cloud.google.com/security-command-center/docs/reference/rest/v1/organizations.eventThreatDetectionSettings.customModules) for creating custom modules at the organization, folder, or project level.
* `SpannerInstancePartition`: [Spanner instance partitions](https://docs.cloud.google.com/spanner/docs/reference/rest/v1/projects.instances.instancePartitions) for providing isolated sets of resources that databases can define placements on.
* `StorageInsightsDatasetConfig`: [Storage Insights dataset configurations](https://docs.cloud.google.com/storage/docs/insights/reference/rest/v1/projects.locations.datasetConfigs) for configuring the properties of Storage Insights datasets.
* `TranscoderJobTemplate`: [Transcoder API job templates](https://docs.cloud.google.com/transcoder/docs/reference/rest/v1/projects.locations.jobTemplates) for defining reusable transcoding job configurations.
* `TranslateDataset`: [Cloud Translation datasets](https://docs.cloud.google.com/translate/docs/reference/rest/v3/projects.locations.datasets) for hosting the sentence pairs that are used for translation models.
* `VMMigrationGroup`: [Migrate to Virtual Machines groups](https://docs.cloud.google.com/migrate/virtual-machines/docs/5.0/reference/rest/v1/projects.locations.groups) for grouping migrating VMs.
* `VMMigrationTargetProject`: [Migrate to Virtual Machines target projects](https://docs.cloud.google.com/migrate/virtual-machines/docs/5.0/reference/rest/v1/projects.locations.targetProjects) for defining the target Compute Engine project for a migration or a clone.
* `VectorSearchCollection`: [Agent Retrieval collections](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/vector-search-2/reference/rest/v1/projects.locations.collections) for defining the data and vector schemas of collections.

### Feature

New Fields:

* [`ComputeBackendService`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computebackendservice) ([#16211](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16211))

  + Added support for the `spec.strongSessionAffinityCookie` field.
* [`ContainerCluster`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster) ([#15980](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15980))

  + Added support for the `spec.addonsConfig.rayOperatorConfig` field.
* [`FirestoreDatabase`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/firestore/firestoredatabase) ([#12446](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12446))

  + Added support for the `spec.type` field.
* [`FirestoreIndex`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/firestore/firestoreindex) ([#12446](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12446))

  + Added support for the `spec.apiScope` field.
* [`MemorystoreInstance`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance) ([#15519](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15519))

  + Added support for the `spec.zoneDistributionConfig.zones` and `status.observedState.zoneDistributionConfig.activeZones` fields.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to an additional resource, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resource now has direct reconciliation support:

* `AppEngineDomainMapping`

### Feature

New Features:

* [`AlloyDBCluster`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/alloydb/alloydbcluster) ([#16892](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16892))

  + Added support for the `POSTGRES_19` database version in the `spec.databaseVersion` field.
* Updated the operator to immediately restart the Config Connector manager when the experimental `spec.experiments.multiClusterLease` field changes. In namespaced mode, all namespace managers apply the change immediately instead of waiting for the next periodic reconciliation ([#16345](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16345)).
* Raised the default memory request and limit for the experimental multi-cluster `syncer-controller-manager` component from `64Mi`/`128Mi` to `256Mi`/`1Gi` to prevent out-of-memory restarts ([#16574](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16574)).

### Fixed

Bug Fixes:

* `ComputeBackendBucketSignedURLKey` ([#15069](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15069))

  + Fixed a reconciliation failure that occurred after the controller restarted.
* [`ContainerNodePool`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool) ([#16434](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16434))

  + Fixed an infinite update loop caused by GKE-managed `goog-gke*` labels, such as `goog-gke-node-pool-provisioning-model`, in the `spec.nodeConfig.resourceLabels` field.
* [`RedisCluster`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/redis/rediscluster) ([#15609](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15609))

  + Fixed an issue where reconciliation cleared cluster endpoints when the `spec.clusterEndpoints` field was unset, which removed user-created Private Service Connect connections and left the resource in the `Ready=False` state.
* [`SQLInstance`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance) ([#15518](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15518))

  + Fixed an issue where database version upgrades of Cloud SQL instances were skipped.
* Fixed an issue where `DiscoveryEngine` direct controllers failed with an HTTP 400 `INVALID_ARGUMENT` error when the `spec.location` field was set to a non-global multi-region. Requests route to the appropriate regional API endpoint ([#16814](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16814)).
* Fixed an issue in experimental multi-cluster leader election where standby clusters didn't receive the leader's `spec.resourceID` field, which could cause duplicate resources after failover for kinds with service-generated IDs, such as [`MonitoringGroup`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/monitoring/monitoringgroup) ([#16432](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16432)).
* Fixed crash loops in the experimental standby KRMSyncer controller when it watched resource kinds that weren't installed on the cluster ([#16446](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/16446)).
* Fixed an issue where direct controllers sent Kubernetes-specific label keys from the `metadata.labels` field to Google Cloud APIs, which could cause the APIs to reject requests ([#15528](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15528)).
* Fixed an issue where direct controllers issued redundant Kubernetes status updates when the computed status was unchanged ([#15079](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15079)).

---
## 2026-11-20

### Announcement

Config Connector version 1.162.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `AIPlatformContext`: [Gemini Enterprise Agent Platform metadata contexts](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.metadataStores.contexts) for grouping lineage and metadata artifacts in metadata stores.
* `APIHubAPI`: [Apigee API hub APIs](https://docs.cloud.google.com/apigee/docs/reference/apis/apihub/rest/v1/projects.locations.apis) for registering and tracking APIs in API hub.
* `APIHubAttribute`: [Apigee API hub attributes](https://docs.cloud.google.com/apigee/docs/reference/apis/apihub/rest/v1/projects.locations.attributes) for defining custom metadata attributes and attaching them to resources in API hub.
* `APIHubCuration`: [Apigee API hub curations](https://docs.cloud.google.com/apigee/docs/reference/apis/apihub/rest/v1/projects.locations.curations) for configuring curation endpoints that process API metadata.
* `BigQueryReservationReservationGroup`: [BigQuery reservation groups](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rest/v1/projects.locations.reservationGroups) for grouping and organizing BigQuery reservations.
* `CCInsightsPhraseMatcher`: [Customer Experience Insights phrase matchers](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.phraseMatchers) for matching phrases and words in conversation transcripts.
* `CCInsightsQAScorecard`: [Customer Experience Insights QA scorecards](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.qaScorecards) for defining collections of questions to score conversations during quality analysis.
* `CloudBuildConnection`: [Cloud Build connections](https://docs.cloud.google.com/build/docs/api/reference/rest/v2/projects.locations.connections) for connecting source code management systems such as GitHub, GitLab, and Bitbucket.
* `ConfigDeliveryFleetPackage`: [Config Sync fleet packages](https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/reference/rest/v1/projects.locations.fleetPackages) for packaging and deploying Kubernetes configurations across fleets of clusters.
* `DatabaseMigrationConversionWorkspace`: [Database Migration Service conversion workspaces](https://docs.cloud.google.com/database-migration/docs/reference/rest/v1/projects.locations.conversionWorkspaces) for converting database schemas and code during migrations.
* `DataformFolder`: [Dataform folders](https://docs.cloud.google.com/dataform/reference/rest/v1/projects.locations.folders) for organizing files and folders with hierarchical access controls.
* `DataformReleaseConfig`: [Dataform release configurations](https://docs.cloud.google.com/dataform/reference/rest/v1/projects.locations.repositories.releaseConfigs) for compiling Dataform repositories into release compilation results.
* `DataformTeamFolder`: [Dataform team folders](https://docs.cloud.google.com/dataform/reference/rest/v1/projects.locations.teamFolders) for organizing Dataform repositories and folders at the project level with hierarchical access controls.
* `DataformWorkflowConfig`: [Dataform workflow configurations](https://docs.cloud.google.com/dataform/reference/rest/v1/projects.locations.repositories.workflowConfigs) for scheduling and executing Dataform workflow invocations.
* `DataplexAsset`: [Knowledge Catalog assets](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.lakes.zones.assets) for managing Cloud Storage buckets and BigQuery datasets within zones in a lake.
* `DataplexDataAsset`: [Knowledge Catalog data assets](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataProducts.dataAssets) for packaging and sharing BigQuery datasets and tables in data products.
* `DataplexDataScan`: [Knowledge Catalog data scans](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans) for running data quality checks and data profiling jobs on data sources.
* `DataplexGlossary`: [Knowledge Catalog glossaries](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.glossaries) for organizing business glossary categories and terms.
* `DevConnectAccountConnector`: [Developer Connect account connectors](https://docs.cloud.google.com/developer-connect/docs/api/reference/rest/v1/projects.locations.accountConnectors) for configuring OAuth provider connections to external developer tools.
* `DeviceStreamingSession`: [Device Streaming device sessions](https://docs.cloud.google.com/device-streaming/docs/reference/rest/v1/projects.deviceSessions) for allocating remote physical Android devices for interactive streaming.
* `DialogflowConversationDataset`: [Dialogflow ES conversation datasets](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.conversationDatasets) for importing conversation data to train conversation models.
* `DiscoveryEngineControl`: [Agent Search controls](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.collections.dataStores.controls) for conditioning search and recommendation serving behavior.
* `DiscoveryEngineSampleQuerySet`: [Agent Search sample query sets](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1beta/projects.locations.sampleQuerySets) for grouping sample queries used to evaluate search quality.
* `NetworkSecurityAddressGroup`: [Cloud Next Generation Firewall address groups](https://docs.cloud.google.com/firewall/docs/reference/network-security/rest/v1/projects.locations.addressGroups) for defining reusable IP address and domain collections in firewall policies.
* `NetworkSecurityBackendAuthenticationConfig`: [Cloud Load Balancing backend authentication configurations](https://docs.cloud.google.com/load-balancing/docs/reference/network-security/rest/v1/projects.locations.backendAuthenticationConfigs) for configuring TLS trust and backend authentication settings on load balancers.
* `NetworkSecurityGatewaySecurityPolicy`: [Secure Web Proxy gateway security policies](https://docs.cloud.google.com/secure-web-proxy/docs/reference/network-security/rest/v1/projects.locations.gatewaySecurityPolicies) for defining security policy rules on Secure Web Proxy gateways.
* `NetworkSecurityInterceptDeployment`: [Network Security Integration intercept deployments](https://docs.cloud.google.com/network-security-integration/docs/reference/rest/v1/projects.locations.interceptDeployments) for deploying zonal packet-intercept backends for network traffic inspection.
* `SaaSServiceMgmtUnitKind`: [App Lifecycle Manager unit kinds](https://docs.cloud.google.com/app-lifecycle-manager/reference/rest/v1/projects.locations.unitKinds) for defining shared release models and rollout templates for SaaS deployment units.
* `VertexAIFeatureOnlineStore`: [Feature Store on Gemini Enterprise Agent Platform feature online stores](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.featureOnlineStores) for serving machine learning features and embedding indexes at low latency.
* `WebSecurityScannerScanConfig`: [Security Command Center Web Security Scanner scan configurations](https://docs.cloud.google.com/security-command-center/docs/reference/web-security-scanner/rest/v1/projects.scanConfigs) for configuring automated vulnerability scans of web applications.

### Feature

New Fields:

* [`MemorystoreInstance`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance) ([#15095](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15095))
  + Added support for the `spec.endpoints[].connections[].pscAutoConnection.ipVersion` and `status.observedState.endpoints[].connections[].pscAutoConnection.ipVersion` fields.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to an additional resource, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resource now has direct reconciliation support:

* `DialogflowCXAgent`

The following resources now use the direct reconciler by default:

* `AccessContextManagerGCPUserAccessBinding`
* `ApigeeAddonsConfig`
* `ApigeeNATAddress`
* `ApigeeSyncAuthorization`
* `AppEngineFirewallRule`
* `AppEngineFlexibleAppVersion`
* `AppEngineServiceSplitTraffic`
* `AppEngineStandardAppVersion`
* `BigQueryDatasetAccess`
* `ComputeMachineImage`
* `ComputeNetworkEndpoint`
* `ComputeRegionPerInstanceConfig`
* `DocumentAIProcessorDefaultVersion`
* `FirebaseProject`
* `HealthcareConsentStore`
* `KMSCryptoKeyVersion`
* `KMSKeyRingImportJob`
* `KMSSecretCiphertext`
* `NetworkServicesEdgeCacheService`

### Feature

New Features:

* Configured the controller manager to fail closed at startup when `--leader-election-type=multicluster` is enabled and no `spec.experiments.multiClusterLease` configuration is found on the `ConfigConnector` object.
* Updated Config Connector container images to build with Go 1.26.11 (and Go 1.27.4 for the operator) and upgraded dependencies ([#15447](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15447)).

### Fixed

Bug Fixes:

* [`ComputeForwardingRule`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeforwardingrule) ([#14421](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/14421))

  + Fixed Private Service Connect forwarding rules so `spec.ipAddress.addressRef` resolves to the [`ComputeAddress`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeaddress) `selfLink` instead of the IP literal, and when omitted, `spec.loadBalancingScheme` defaults to `""` instead of `"EXTERNAL"`.
* Fixed a proto comparison issue where direct reconcilers could be continuously invoked due to output-only or unmapped fields on resources including [`OrgPolicyPolicy`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/orgpolicy/orgpolicypolicy), [`APIQuotaPreference`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/cloudquota/apiquotapreference), `GKEBackupBackupPlan`, `MetastoreService`, `DataCatalogTag`, and [`DataformRepository`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/dataform/dataformrepository) ([#15233](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15233)).
* Fixed an issue where dynamic CRD schema updates were not propagated to running Terraform- and DCL-backed resource controllers until `cnrm-controller-manager` Pods were restarted ([#15034](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/15034)).

---
## 2026-11-16

### Announcement

Config Connector version 1.161.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

Added the following Alpha resources (direct reconciler):

* `AIPlatformCustomJob`: [Gemini Enterprise Agent Platform custom jobs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.customJobs) for running custom machine learning training workloads.
* `AIPlatformFeatureView`: [Feature Store on Gemini Enterprise Agent Platform feature views](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.featureOnlineStores.featureViews) for defining a logical collection of features synced to an online store for serving.
* `BigQueryAnalyticsHubQueryTemplate`: [BigQuery sharing query templates](https://docs.cloud.google.com/bigquery/docs/reference/analytics-hub/rest/v1/projects.locations.dataExchanges.queryTemplates) for sharing reusable SQL queries in data clean rooms.
* `ComposerUserWorkloadsConfigMap`: [Managed Service for Apache Airflow user workloads ConfigMaps](https://docs.cloud.google.com/composer/docs/reference/rest/v1/projects.locations.environments.userWorkloadsConfigMaps) for supplying configuration data to Airflow tasks.
* `ComposerUserWorkloadsSecret`: [Managed Service for Apache Airflow user workloads Secrets](https://docs.cloud.google.com/composer/docs/reference/rest/v1/projects.locations.environments.userWorkloadsSecrets) for passing sensitive data to Airflow tasks.
* `ConfigDeliveryRelease`: [Config Sync resource bundle releases](https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/reference/rest/v1/projects.locations.resourceBundles.releases) for managing versioned configuration releases for fleet deployment.
* `DataplexEntry`: [Knowledge Catalog entries](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.entryGroups.entries) for cataloging metadata items in entry groups.
* `LoggingLogScope`: [Cloud Logging log scopes](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/projects.locations.logScopes) for defining a group of resources to view or analyze log entries from.
* `ManagedKafkaACL`: [Managed Service for Apache Kafka ACLs](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/reference/rest/v1/projects.locations.clusters.acls) for controlling access permissions on Apache Kafka topics and consumer groups.
* `SecureSourceManagerBranchRule`: [Secure Source Manager branch rules](https://docs.cloud.google.com/secure-source-manager/docs/reference/rest/v1/projects.locations.repositories.branchRules) for enforcing branch protection policies on repositories.
* `VectorsearchIndex`: [Agent Retrieval collection indexes](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/vector-search-2/reference/rest/v1/projects.locations.collections.indexes) for serving large-scale vector similarity search over collections.

### Feature

New Fields:

* [`BigQueryReservationReservation`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/bigqueryreservation/bigqueryreservationreservation)

  + Added support for the `spec.schedulingPolicy` and `spec.reservationGroupRef` fields.
* [`ComputeManagedSSLCertificate`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computemanagedsslcertificate) ([#14720](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/14720))

  + Added support for the `status.observedState.managed.status` and `status.observedState.managed.domainStatus` fields in the direct controller.
* `DiscoveryEngineDataStore`

  + Added support for the `spec.skipDefaultSchemaCreation` field.
* [`SQLInstance`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)

  + Added support for the `spec.settings.ipConfiguration.serverCAMode`, `spec.settings.ipConfiguration.serverCAPoolRef`, and `spec.settings.ipConfiguration.customSubjectAlternativeNames` fields.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resource now has direct reconciliation support:

* [`ContainerNodePool`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool)

The following resources now use the direct reconciler by default:

* `APIKeysKey`
* `BigQueryReservationCapacityCommitment`
* `ComputeAutoscaler`
* `ComputeBackendServiceSignedURLKey`
* `ComputeDiskResourcePolicyAttachment`
* `DNSResponsePolicy`
* `FirebaseHostingSite`
* `OSLoginSSHPublicKey`

### Feature

New Features:

* Added support for multi-architecture (`amd64` and `arm64`) container image builds.
* Updated Config Connector container images to build with Go 1.26.10 (and Go 1.27.3 for the operator), which distrusts certificate chains issued through compromised eMudhra and emSign intermediate CAs ([golang/go#82345](https://github.com/golang/go/issues/82345)).
* Added the experimental `spec.experiments.maxConcurrentReconcilesOverrides` field to `ConfigConnector` and `ConfigConnectorContext` for configuring per-resource maximum concurrent reconciles.
* Added [`IAMPolicyMember`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/iam/iampolicymember) support for [`LoggingLogView`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/logging/logginglogview).

### Fixed

Bug Fixes:

* [`ComputeReservation`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computereservation) ([#14007](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/14007))

  + Fixed an issue where the `ComputeReservation` direct controller failed reconciliation when optional immutable fields (such as `description` or `minCpuPlatform`) were set in Google Cloud but omitted from `spec`.
* [`ComputeURLMap`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeurlmap) ([#13343](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13343))

  + Fixed an issue that prevented switching between mutually exclusive fields (`defaultService`, `defaultUrlRedirect`, and `defaultRouteAction`) on `ComputeURLMap`.
* [`StorageAnywhereCache`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/storage/storageanywherecache) ([#14012](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/14012))

  + Fixed repeated update loops when `admissionPolicy` is set to `admit-on-second-miss` by treating it as `admit-on-first-miss` to match the Cloud Storage API, and updated `desiredState: paused` (no longer supported by the Cloud Storage API) to report a clear error instead of calling the removed pause API.
* Fixed an issue where the [`BigQueryAnalyticsHubDataExchange`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/bigqueryanalyticshub/bigqueryanalyticshubdataexchange), [`VertexAIDataset`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/vertexai/vertexaidataset), and [`VertexAIEndpoint`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/vertexai/vertexaiendpoint) CRDs were excluded from release bundles ([#14120](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/14120)).

---
## 2026-10-27

### Announcement

Config Connector version 1.160.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `CCInsightsAnalysisRule`

  + Manage [Customer Experience Insights analysis rules](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.analysisRules) to define rules for analyzing conversational data.
* `ConfigDeploymentGroup`

  + Manage [Infrastructure Manager deployment groups](https://docs.cloud.google.com/infrastructure-manager/docs/reference/rest/v1/projects.locations.deploymentGroups) to orchestrate and manage deployments collectively.
* `DataLineageProcess`

  + Manage [Knowledge Catalog data lineage processes](https://docs.cloud.google.com/knowledge-catalog/docs/reference/data-lineage/rest/v1/projects.locations.processes) to track data origin and movement.
* `DataplexDataProduct`

  + Manage [Knowledge Catalog data products](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataProducts) to package and share data assets across an enterprise.
* `DialogflowKnowledgeBase`

  + Manage [Dialogflow ES knowledge bases](https://docs.cloud.google.com/dialogflow/es/docs/reference/rest/v2/projects.locations.knowledgeBases) to provide FAQs and articles for agent answers.
* `DiscoveryEngineSchema`

  + Manage [Agent Search schemas](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.collections.dataStores.schemas) to define document structures and schemas for data stores.
* `DiscoveryEngineSession`

  + Manage [Agent Search sessions](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.collections.dataStores.sessions) to maintain conversation context and history for search and recommendations.
* `DiscoveryEngineSitemap`

  + Manage [Agent Search sitemaps](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.collections.dataStores.siteSearchEngine.sitemaps) to crawl web pages for search data stores.
* `ManagedKafkaConnectCluster`

  + Manage [Managed Service for Apache Kafka Connect clusters](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/reference/rest/v1/projects.locations.connectClusters) to run connectors that integrate Apache Kafka with Google Cloud and external systems.
* `MigrationCenterPreferenceSet`

  + Manage [Migration Center preference sets](https://docs.cloud.google.com/migration-center/docs/reference/rest/v1/projects.locations.preferenceSets) to specify migration preferences and target cloud architecture assumptions.
* `MigrationCenterSource`

  + Manage [Migration Center sources](https://docs.cloud.google.com/migration-center/docs/reference/rest/v1/projects.locations.sources) to configure data sources for importing asset data.
* `NetAppActiveDirectory`

  + Manage [NetApp Volumes Active Directory configurations](https://docs.cloud.google.com/netapp/volumes/docs/reference/rest/v1/projects.locations.activeDirectories) to enable SMB and NFS domain-joined authentication.
* `NetAppHostGroup`

  + Manage [NetApp Volumes host groups](https://docs.cloud.google.com/netapp/volumes/docs/reference/rest/v1/projects.locations.hostGroups) to group client hosts for volume access.
* `NetworkConnectivityTransport`

  + Manage [Network Connectivity transports](https://docs.cloud.google.com/network-connectivity/docs/reference/networkconnectivity/rest/v1/projects.locations.transports) for connecting network endpoints.
* `NetworkSecurityMirroringEndpointGroupAssociation`

  + Manage [Network Security Integration mirroring endpoint group associations](https://docs.cloud.google.com/network-security-integration/docs/reference/rest/v1/projects.locations.mirroringEndpointGroupAssociations) to associate packet mirroring endpoint groups with Virtual Private Cloud (VPC) networks.
* `NetworkServicesLBEdgeExtension`

  + Manage [Service Extensions load balancing edge extensions](https://docs.cloud.google.com/service-extensions/docs/reference/rest/v1/projects.locations.lbEdgeExtensions) to customize Cloud CDN and edge proxy traffic processing.
* `NetworkServicesLBTrafficExtension`

  + Manage [Service Extensions load balancing traffic extensions](https://docs.cloud.google.com/service-extensions/docs/reference/rest/v1/projects.locations.lbTrafficExtensions) to customize request and response processing in Application Load Balancers.
* `NetworkServicesServiceLBPolicy`

  + Manage [Cloud Service Mesh service load balancing policies](https://docs.cloud.google.com/service-mesh/docs/reference/network-services/rest/v1/projects.locations.serviceLbPolicies) to configure fine-grained traffic distribution across backend services.
* `SaaSServiceMgmtUnit`

  + Manage [App Lifecycle Manager units](https://docs.cloud.google.com/app-lifecycle-manager/reference/rest/v1/projects.locations.units) to manage SaaS deployment units.
* `StorageInsightsReportConfig`

  + Manage [Storage Insights report configurations](https://docs.cloud.google.com/storage/docs/insights/reference/rest/v1/projects.locations.reportConfigs) to generate inventory and audit reports for Cloud Storage buckets.
* `WorkloadManagerEvaluation`

  + Manage [Workload Manager evaluations](https://docs.cloud.google.com/workload-manager/docs/reference/rest/v1/projects.locations.evaluations) to scan and evaluate workloads against best-practice rules.

### Feature

New Fields:

* [`BigtableTable`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/bigtable/bigtabletable)

  + Added support for `spec.columnFamily[].type`.
* [`MemorystoreInstance`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance)

  + Added support for `spec.gcsSource`.
* [`MonitoringDashboard`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/monitoring/monitoringdashboard)

  + Added support for `timeSeriesQuery.opsAnalyticsQuery` in dashboard widgets.

### Feature

New Features:

* Added support for a configurable maximum exponential backoff delay ceiling and retry halting for direct controllers by using the `cnrm.cloud.google.com/backoff-max-delay-in-seconds` annotation.
* Updated resource actuation to halt delete operations when the `cnrm.cloud.google.com/actuation-mode` annotation is set to `Paused` on an individual resource.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resources now have direct reconciliation support:

* [`ComputeNetworkFirewallPolicy`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computenetworkfirewallpolicy)

  + Added support for direct reconciliation (opt-in).
* [`ComputeProjectMetadata`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeprojectmetadata)

  + Added support for direct reconciliation (opt-in).
* `FirebaseHostingSite`

  + Added support for direct reconciliation (opt-in).
* `NetworkServicesEdgeCacheService`

  + Added support for direct reconciliation (opt-in).
* `OSLoginSSHPublicKey`

  + Added support for direct reconciliation (opt-in).
* [`SQLSSLCert`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlsslcert)

  + Added support for direct reconciliation (opt-in).

### Fixed

Bug Fixes:

* [`AlloyDBCluster`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/alloydb/alloydbcluster) ([#13963](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13963))

  + Fixed false-positive diffs on `labels`, `initialUser`, and `network` during takeover and re-reconciliation in the direct controller.
* [`ArtifactRegistryRepository`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/artifactregistry/artifactregistryrepository) ([#13873](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13873))

  + Fixed migration diffs on `cleanupPolicies` and `cleanupPolicyDryRun` when switching from the Terraform-based controller to the direct controller.
* [`ComputeRouterNAT`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouternat) ([#13787](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13787))

  + Fixed creation default and deletion behavior mismatches between the direct controller and the legacy controller.
* [`ComputeSecurityPolicy`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/compute/computesecuritypolicy) ([#12775](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12775))

  + Fixed an issue where setting `rateLimitOptions.enforceOnKeyConfigs` failed with an API error unless `enforceOnKey: ""` was explicitly specified.
* [`EssentialContactsContact`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/essentialcontacts/essentialcontactscontact) ([#13845](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13845))

  + Fixed `409 ALREADY_EXISTS` reconciliation errors by automatically acquiring an existing contact by email.
* [`MemorystoreInstance`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance) ([#13962](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13962))

  + Fixed unwanted drift when `maintenanceVersion` is omitted from the resource configuration by leaving the field unmanaged.

---
## 2026-10-13

### Announcement

Config Connector version 1.159.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `AIPlatformReasoningEngine`

  + Manage [Gemini Enterprise Agent Platform reasoning engines](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.reasoningEngines) to deploy and run customized reasoning applications.
* `CloudDeployCustomTargetType`

  + Manage [Cloud Deploy custom target types](https://docs.cloud.google.com/deploy/docs/api/reference/rest/v1/projects.locations.customTargetTypes) to define custom deployment targets and rendering actions.
* `EventarcPipeline`

  + Manage [Eventarc pipelines](https://docs.cloud.google.com/eventarc/docs/reference/rest/v1/projects.locations.pipelines) to transform and route events across Google Cloud services.
* `LiveStreamChannel`

  + Manage [Live Stream channels](https://docs.cloud.google.com/livestream/docs/reference/rest/v1/projects.locations.channels) to ingest, encode, and distribute live video streams.
* `LiveStreamInput`

  + Manage [Live Stream inputs](https://docs.cloud.google.com/livestream/docs/reference/rest/v1/projects.locations.inputs) to configure video ingestion endpoints.
* `MapManagementStyleConfig`

  + Manage [Map Management API style configurations](https://developers.google.com/maps/documentation/mapmanagement/reference/rest/v2/projects.styleConfigs) to define custom map styles.
* `NetworkSecurityDNSThreatDetector`

  + Manage [Network Security DNS threat detectors](https://docs.cloud.google.com/dns/docs/reference/dns-armor/rest/v1/projects.locations.dnsThreatDetectors) to monitor and mitigate DNS-based threats.

### Feature

New Fields:

* [`ArtifactRegistryRepository`](https://cloud.google.com/config-connector/docs/reference/resource-docs/artifactregistry/artifactregistryrepository)

  + Added support for `spec.remoteRepositoryConfig.commonRepository`.
* [`ComposerEnvironment`](https://cloud.google.com/config-connector/docs/reference/resource-docs/composer/composerenvironment)

  + Added support for updating `spec.config.workloadsConfig.dagProcessor` in Cloud Composer 3 environments.
* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)

  + Added support for `spec.privilegedAdmissionConfig` to configure privileged admission in Autopilot clusters.
* [`SQLInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)

  + Added support for disaster recovery observed state fields under `status.observedState.replicationCluster` (`failoverDRReplicaName`, `drReplica`, `psaWriteEndpoint`) and `status.observedState.masterInstanceName`.

### Feature

New Features:

* Added support for Cloud SQL Enterprise Plus edition disaster recovery (DR) pair setup and drift suppression for `SQLInstance` by using the `cnrm.cloud.google.com/sqlinstance-advanced-dr: "enabled"` annotation.
* Manager Pods now restart automatically when `resourceSettings` changes in the operator configuration.
* Added [a guide for managing Config Connector by using GitOps tools](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/docs/guides/gitops-argocd.md) (such as Argo CD).

### Fixed

Bug Fixes:

* [`BigQueryDataset`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigquery/bigquerydataset) ([#13352](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13352))

  + Fixed false-positive diffs for access entries and avoided redundant `PATCH` requests when the resource is already up to date.
* [`ComputeRouterNAT`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouternat) ([#13472](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13472))

  + Fixed false drift and steady-state reconciliation issues during direct controller takeover.
* [`MonitoringDashboard`](https://cloud.google.com/config-connector/docs/reference/resource-docs/monitoring/monitoringdashboard) ([#13574](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/13574))

  + Fixed reconciliation errors caused by unrecognized enum values by migrating the direct controller to the Google REST client.

---
## 2026-10-06

### Announcement

Config Connector version 1.158.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `AgentRegistryBinding`

  + Manage [Agent Registry bindings](https://docs.cloud.google.com/agent-registry/reference/rest/v1/projects.locations.bindings) to connect agent tools and authentication configurations.
* `AIPlatformPersistentResource`

  + Manage [Gemini Enterprise Agent Platform persistent resources](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.persistentResources) for cluster computing and training jobs.
* `AssuredWorkloadsWorkload`

  + Manage [Assured Workloads](https://cloud.google.com/assured-workloads/docs/reference/rest/v1/organizations.locations.workloads) to enforce security and compliance controls for regulated workloads.
* `BigtableSchemaBundle`

  + Manage [Bigtable schema bundles](https://cloud.google.com/bigtable/docs/reference/admin/rest/v2/projects.instances.tables.schemaBundles) for storing protocol buffer (protobuf) schemas in Bigtable.
* `CloudNumberRegistryRegistryBook`

  + Manage [Cloud Number Registry registry books](https://docs.cloud.google.com/number-registry/reference/rest/v1alpha/projects.locations.registryBooks) to organize IP address management (IPAM) information and discovered IP address ranges.
* `EventarcMessageBus`

  + Manage [Eventarc message buses](https://cloud.google.com/eventarc/docs/reference/rest/v1/projects.locations.messageBuses) to route events from publishers to subscribers.
* `ModelArmorFloorSetting`

  + Manage [Model Armor floor settings](https://docs.cloud.google.com/model-armor/reference/rest/v1/FloorSetting) at project, folder, or organization scope to enforce baseline safety and security filters for LLMs.

### Feature

New Fields:

* [`BackupDRBackupPlanAssociation`](https://cloud.google.com/config-connector/docs/reference/resource-docs/backupdr/backupdrbackupplanassociation)

  + Added `spec.resource.sqlInstanceRef` field to support backing up Cloud SQL instances.
* `ComputeNetworkFirewallPolicyRule`

  + Added `spec.match.srcNetworkContext` and `spec.match.destNetworkContext` fields.
* [`ComputeRegionNetworkEndpointGroup`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeregionnetworkendpointgroup)

  + Added `INTERNET_IP_PORT`, `INTERNET_FQDN_PORT`, and `GCE_VM_IP_PORTMAP` values for `spec.networkEndpointType`.
* [`RedisCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/redis/rediscluster)

  + Added `spec.clusterEndpoints` and `status.clusterEndpoints` fields.
  + Added `spec.gcsSource` field.
  + Added `spec.managedBackupSource` field.
* [`SQLInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)

  + Added `spec.settings.databaseReplicationEnabled` field.

### Feature

New Features:

* Added support for pausing and unpausing actuation at the individual resource level by using the `cnrm.cloud.google.com/actuation-mode` annotation.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resources now have direct reconciliation support:

* [`FilestoreInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/filestore/filestoreinstance)
  + Added support for direct reconciliation (opt-in).

### Fixed

Bug Fixes:

* [`BigQueryDataset`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigquery/bigquerydataset) ([#12383](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12383))

  + Fixed a reconciliation failure in projects with a project ID that contains a colon (such as domain-scoped projects `example.com:my-project`), where creation previously failed with an invalid ID format error and `resourceID` and `selfLink` were not populated.
* [`ComposerEnvironment`](https://cloud.google.com/config-connector/docs/reference/resource-docs/composer/composerenvironment) ([#12795](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12795))

  + Fixed infinite reconciliation loops, false drift, and HTTP 400 errors when using empty map fields (`envVariables: {}`, `labels: {}`), partial `workloadsConfig` blocks, or disabling `scheduledSnapshotsConfig`.
* [`ComputeRouterNAT`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouternat) ([#12813](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12813))

  + Fixed reference validation and resolution in the direct controller so that `spec.routerRef` accepts both short router names and canonical long paths.
* Removed empty `status.observedState` fields from `v1alpha1` CRDs to align with Kubernetes structural schema requirements ([#12627](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12627)).

---
## 2026-09-23

### Announcement

Config Connector version 1.157.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `AIPlatformModel`

  + Manage [Vertex AI models](https://cloud.google.com/vertex-ai/docs/model-registry/introduction).
* `APIHubExternalAPI`

  + Manage [API Hub external APIs](https://cloud.google.com/apigee/docs/reference/apis/apihub/rest/v1/projects.locations.externalApis).
* `NotebookInstanceV2`

  + Manage [Agent Platform Workbench instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/rest/v2/projects.locations.instances).
* `RedisClusterEndpoint`

  + Manage [Memorystore for Redis Cluster endpoints](https://cloud.google.com/memorystore/docs/cluster/reference/rest/v1/projects.locations.clusters#ClusterEndpoint).

### Feature

New Fields:

* `NetworkServicesEdgeCacheService`
  + Added `routeMethods` and `compressionMode` support.

### Fixed

Bug Fixes:

* [`NetworkConnectivityInternalRange`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12615)
  + Fixed continuous reconciliation loop and 400 error on `NetworkConnectivityInternalRange` when auto-allocation fields are set.

### Change

Other:

* **BeyondCorpClientGateway**: Removed support for the deprecated BeyondCorp Enterprise client connector.

---
## 2026-09-08

### Announcement

Config Connector version 1.156.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `CCInsightsQAScorecard`

  + Manage [Contact Center Insights QA scorecards](https://docs.cloud.google.com/gemini-enterprise-cx/insights/reference/rest/v1/projects.locations.qaScorecards) to manage and evaluate agent performance.
* `ContentWarehouseSynonymSet`

  + Manage [Document AI Warehouse Synonym Sets](https://docs.cloud.google.com/document-warehouse/docs/reference/rest/v1/projects.locations.synonymSets) to manage custom synonym groups for searches.
* `DevConnectAccountConnector`

  + Manage [Developer Connect Account Connectors](https://cloud.google.com/developer-connect/docs) to connect GKE clusters to developer systems.
* `DiscoveryEngineEngine`

  + Manage [Discovery Engine search engines](https://cloud.google.com/generative-ai-app-builder/docs) to power search experiences.
* `DiscoveryEngineServingConfig`

  + Manage [Discovery Engine serving configurations](https://cloud.google.com/generative-ai-app-builder/docs) to control search, recommendation, and listing features.
* `GKEHubFleet`

  + Manage [GKE Hub Fleets](https://cloud.google.com/kubernetes-engine/fleet-management/docs) to logically group and manage clusters.
* `ModelArmorTemplate`

  + Manage [Model Armor templates](https://docs.cloud.google.com/model-armor/manage-templates) to define safety and security policies for large language models.
* `NetworkSecurityAuthzPolicy`

  + Manage [Network Security Authorization Policies](https://cloud.google.com/service-mesh/docs/tutorials/authz) to authorize traffic.
* `RapidMigrationAssessmentCollector`

  + Manage [Rapid Migration Assessment collectors](https://cloud.google.com/migration-center/docs) to gather environment discovery data for cloud migration.
* `SecurityCenterManagementEventThreatDetectionCustomModule`

  + Manage [Security Command Center event threat detection custom modules](https://cloud.google.com/security-command-center/docs) to customize threat detection.
* `StorageInsightsDatasetConfig`

  + Manage [Cloud Storage Insights dataset configurations](https://docs.cloud.google.com/storage/docs/insights/datasets) to automatically inventory and analyze storage datasets.
* `VectorSearchCollection`

  + Manage [Vertex AI Vector Search collections](https://docs.cloud.google.com/vertex-ai/docs/vector-search/overview) to manage similarity search indexes.

### Feature

New Fields:

* [`BigtableTable`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigtable/bigtabletable)

  + Added `spec.automatedBackupPolicy.locations` field.
* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)

  + Added `spec.nodeConfig.swapConfig` field.
* [`ContainerNodePool`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool)

  + Added `spec.nodeConfig.swapConfig` field.
* [`DataprocCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dataproc/dataproccluster)

  + Added `spec.secondaryWorkerConfig.instanceFlexibilityPolicy` field.
* `NetworkSecurityFirewallEndpoint`

  + Added `spec.organizationRef` field to support organizing resources at the organization level, and made `spec.projectRef` optional.

### Feature

New Features:

* **Optional NAT IP Allocate Option**: Made `natIpAllocateOption` an optional field in `ComputeRouterNat` to support dynamic allocation.
* **Preview Summary CLI Improvements**: Added namespace and current status to the preview summary report.

### Change

Reconciliation Improvements:

We have added support for direct reconciliation to more resources, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resources now have direct reconciliation support:

* `VertexAITensorboard`
  + Support direct reconciliation (opt-in).

---
## 2026-08-20

### Announcement

Config Connector version 1.155.1 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* `DiscoveryEngineLicenseConfig`

  + Manage [Discovery Engine license configurations](https://cloud.google.com/generative-ai-app-builder/docs) to manage application licenses.
* `StorageManagedFolder`

  + Manage [Google Cloud Storage managed folders](https://cloud.google.com/storage/docs/managed-folders) to apply granular access control policies to subsets of storage objects.
* `VertexAITensorboardExperiment`

  + Manage [Vertex AI Tensorboard experiments](https://cloud.google.com/vertex-ai/docs/tensorboard) to organize and track runs.

### Feature

New Fields:

* [`BigtableTable`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigtable/bigtabletable)

  + Added `spec.automatedBackupPolicy` field.
* [`CertificateManagerDNSAuthorization`](https://cloud.google.com/config-connector/docs/reference/resource-docs/certificatemanager/certificatemanagerdnsauthorization)

  + Added `spec.type` field.
* [`ComputeForwardingRule`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeforwardingrule)

  + Added `spec.target.redisClusterServiceAttachment` field.
* [`ComputeURLMap`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeurlmap)

  + Added `spec.tests[].expectedOutputURL` field.
  + Added `spec.tests[].expectedRedirectResponseCode` field.
* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)

  + Added `spec.nodeConfig.kubeletConfig.imageGcLowThresholdPercent` field.
  + Added `spec.nodeConfig.kubeletConfig.imageGcHighThresholdPercent` field.
  + Added `spec.nodeConfig.kubeletConfig.imageMinimumGcAge` field.
  + Added `spec.nodeConfig.kubeletConfig.imageMaximumGcAge` field.
  + Added `spec.nodeConfig.containerdConfig` field.
  + Added `spec.inTransitEncryptionConfig` field.
  + Added `spec.disableL4LbFirewallReconciliation` field.
  + Added `spec.nodeConfig.resourceManagerTags` field.
  + Added `spec.nodePoolAutoConfig.resourceManagerTags` field.
* [`ContainerNodePool`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool)

  + Added `spec.nodeConfig.kubeletConfig.imageGcLowThresholdPercent` field.
  + Added `spec.nodeConfig.kubeletConfig.imageGcHighThresholdPercent` field.
  + Added `spec.nodeConfig.kubeletConfig.imageMinimumGcAge` field.
  + Added `spec.nodeConfig.kubeletConfig.imageMaximumGcAge` field.
  + Added `spec.nodeConfig.containerdConfig` field.
  + Added `spec.nodeConfig.resourceManagerTags` field.
* [`StorageBucket`](https://cloud.google.com/config-connector/docs/reference/resource-docs/storage/storagebucket)

  + Added `spec.autoclass.terminalStorageClass` field.
  + Added `status.observedState.storageClass` field.

### Feature

New Features:

* **Configurable metrics server address**: Made the manager's built-in metrics server bind address configurable.
* **Brownfield state comparison**: Added a generic helper function to compare desired and actual states in brownfield resources, improving reconciliation reliability.
* **Irregular shortname pluralization**: Added support for irregular shortname pluralization of "corpus" to "corpora".

### Change

Reconciliation Improvements:

We have added support for direct reconciliation to more resources, with opt-in behavior. The API is unchanged. To use the direct reconciler, add the `cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object.

* [`NetworkServicesHTTPRoute`](https://cloud.google.com/config-connector/docs/reference/resource-docs/networkservices/networkserviceshttproute)
  + Support direct reconciliation (opt-in).

### Fixed

Bug Fixes:

* [`ComposerEnvironment`](https://cloud.google.com/config-connector/docs/reference/resource-docs/composer/composerenvironment)

  + Improved reconciliation, diffing, and update logic for `ComposerEnvironment` in the direct reconciler. ([GitHub PR #12364](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12365))
  + Skip the update of a ComposerEnvironment when the state of the underlying Google Cloud Composer environment is not RUNNING. ([GitHub PR #12365](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/12365))
* [`ComputeReservation`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computereservation)

  + Ignore diff for `specificReservation.inUseCount` to prevent infinite/unwanted reconciliations.
* [`RedisInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/redis/redisinstance)

  + Marked `MaintenanceSchedule` field as output only to align with GCP's behavior.
* [`SQLInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)

  + Fixed legacy fuzzer roundtrip mismatch for `PscAutoConnectionPolicyEnabled`.
* [`CloudFunctions2Function`](https://cloud.google.com/config-connector/docs/reference/resource-docs/cloudfunctions/cloudfunctions2function)

  + Declared source fields mutable-but-unreadable to avoid spurious diffs.

---
## 2026-07-30

### Announcement

Config Connector version 1.154.1 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `ApigeeApiProduct`
  + Manage [Apigee API products](https://cloud.google.com/apigee/docs/api-platform/publish/what-api-product) to bundle APIs and make them available to developers.
* `ApigeeRegistryApi`
  + Manage [Apigee Registry APIs](https://cloud.google.com/apigee/docs/api-hub/registry-overview) to catalog and manage APIs.
* `ApigeeRegistryArtifact`
  + Manage [Apigee Registry artifacts](https://cloud.google.com/apigee/docs/api-hub/registry-overview) associated with APIs, versions, or specs.
* `APIHubExternalAPI`
  + Manage [API Hub external APIs](https://cloud.google.com/apigee/docs/api-hub/api-hub-overview) to track APIs hosted outside of Google Cloud.
* `APIHubInstance`
  + Manage [API Hub instances](https://cloud.google.com/apigee/docs/api-hub/api-hub-overview) to enable enterprise API management.
* `AppOptimizeReport`
  + Manage [App Hub Optimize reports](https://cloud.google.com/app-hub/docs/overview).
* `ArtifactRegistryVPCSCConfig`
  + Manage [Artifact Registry VPC Service Controls configurations](https://cloud.google.com/artifact-registry/docs/vpc-sc) to secure repository access.
* `BigQueryMigrationMigrationWorkflow`
  + Manage [BigQuery Migration workflows](https://cloud.google.com/bigquery/docs/migration-intro) to orchestrate data migration to BigQuery.
* `BlockchainNodeEngineBlockchainNode`
  + Manage [Blockchain Node Engine blockchain nodes](https://cloud.google.com/blockchain-node-engine/docs) to deploy and manage dedicated blockchain nodes.
* `CCInsightsConversation`
  + Manage [Contact Center Insights conversations](https://cloud.google.com/contact-center/insights/docs) to analyze customer interactions.
* `CCInsightsIssueModel`
  + Manage [Contact Center Insights issue models](https://cloud.google.com/contact-center/insights/docs) to categorize conversation topics.
* `CCInsightsPhraseMatcher`
  + Manage [Contact Center Insights phrase matchers](https://cloud.google.com/contact-center/insights/docs) to detect specific phrases in conversations.
* `CESApp`
  + Manage [Consumer Experience Suite (CES) applications](https://cloud.google.com/ces/docs).
* `CloudBuildConnection`
  + Manage [Cloud Build 2nd gen connections](https://cloud.google.com/build/docs/submitting-builds/git-repos/connect-repo-github) to integrate external source repositories.
* `CloudSecurityComplianceFramework`
  + Manage [Cloud Security Compliance frameworks](https://cloud.google.com/security-command-center/docs/compliance-standards).
* `ConnectorsConnection`
  + Manage [Integration Connectors connections](https://cloud.google.com/integration-connectors/docs) to connect to SaaS, databases, and enterprise systems.
* `ContentWarehouseDocument`
  + Manage [Document AI Warehouse documents](https://cloud.google.com/document-ai/docs/warehouse).
* `ContentWarehouseRuleSet`
  + Manage [Document AI Warehouse rule sets](https://cloud.google.com/document-ai/docs/warehouse) to enforce document policies.
* `ContentWarehouseSynonymSet`
  + Manage [Document AI Warehouse synonym sets](https://cloud.google.com/document-ai/docs/warehouse) to expand search queries.
* `DatabaseMigrationPrivateConnection`
  + Manage [Database Migration Service private connections](https://cloud.google.com/database-migration/docs) to securely connect source databases to Google Cloud.
* `DataformFolder`
  + Manage [Dataform folders](https://cloud.google.com/dataform/docs) in Dataform repositories.
* `DataformTeamFolder`
  + Manage [Dataform team folders](https://cloud.google.com/dataform/docs) to organize repository assets.
* `DataLabelingDataset`
  + Manage [AI Platform Data Labeling datasets](https://cloud.google.com/ai-platform/data-labeling/docs) for annotating training data.
* `DataLabelingEvaluationJob`
  + Manage [AI Platform Data Labeling evaluation jobs](https://cloud.google.com/ai-platform/data-labeling/docs) to assess model quality.
* `DataLineageProcess`
  + Manage [Dataplex Data Lineage processes](https://cloud.google.com/dataplex/docs/data-lineage) to track data origin and movement.
* `DataplexAspectType`
  + Manage [Dataplex aspect types](https://cloud.google.com/dataplex/docs) to define metadata schemas.
* `DataplexDataAttributeBinding`
  + Manage [Dataplex data attribute bindings](https://cloud.google.com/dataplex/docs) to map security and governance attributes to assets.
* `DataplexDataScan`
  + Manage [Dataplex data scans](https://cloud.google.com/dataplex/docs/data-profile-overview) for data profiling and quality.
* `DataplexDataTaxonomy`
  + Manage [Dataplex data taxonomies](https://cloud.google.com/dataplex/docs) to organize business metadata.
* `DataplexGlossary`
  + Manage [Dataplex business glossaries](https://cloud.google.com/dataplex/docs) for consistent vocabulary.
* `DataplexMetadataJob`
  + Manage [Dataplex metadata jobs](https://cloud.google.com/dataplex/docs) for metadata extraction.
* `DevConnectConnection`
  + Manage [Developer Connect connections](https://cloud.google.com/developer-connect/docs) to securely link third-party Git hosts.
* `DialogflowConversationDataset`
  + Manage [Dialogflow conversation datasets](https://cloud.google.com/dialogflow/cx/docs) for agent training.
* `DialogflowSecuritySettings`
  + Manage [Dialogflow security settings](https://cloud.google.com/dialogflow/cx/docs) for data redaction and access control.
* `DialogflowSipTrunk`
  + Manage [Dialogflow SIP trunks](https://cloud.google.com/dialogflow/cx/docs) for telecom integration.
* `DiscoveryEngineControl`
  + Manage [Discovery Engine controls](https://cloud.google.com/generative-ai-app-builder/docs) to boost or filter search results.
* `DiscoveryEngineSampleQuerySet`
  + Manage [Discovery Engine sample query sets](https://cloud.google.com/generative-ai-app-builder/docs) to evaluate search performance.
* `DLPConnection`
  + Manage [Sensitive Data Protection (DLP) connections](https://cloud.google.com/security-command-center/docs/sensitive-data-protection).
* `DLPDiscoveryConfig`
  + Manage [Sensitive Data Protection (DLP) discovery configurations](https://cloud.google.com/security-command-center/docs/sensitive-data-protection) for profiling data assets.
* `EventarcGoogleApiSource`
  + Manage [Eventarc Google API sources](https://cloud.google.com/eventarc/docs) to configure event routing.
* `GeminiDataAnalyticsConversation`
  + Manage [Gemini Data Analytics conversations](https://cloud.google.com/gemini/docs).
* `GKEBackupBackupChannel`
  + Manage [Backup for GKE backup channels](https://cloud.google.com/kubernetes-engine/docs/add-on/backup-for-gke).
* `LiveStreamAsset`
  + Manage [Live Stream assets](https://cloud.google.com/livestream/docs) for processing live video.
* `ManagedKafkaConnectCluster`
  + Manage [Apache Kafka for BigQuery connections](https://cloud.google.com/managed-kafka/docs).
* `MigrationCenterGroup`
  + Manage [Migration Center groups](https://cloud.google.com/migration-center/docs) to organize assets for migration assessment.
* `NetworkSecurityAddressGroup`
  + Manage [Network Security address groups](https://cloud.google.com/vpc/docs/configure-firewall-policies-address-groups) to define reusable network criteria.
* `NetworkSecurityAuthzPolicy`
  + Manage [Network Security authorization policies](https://cloud.google.com/secure-web-proxy/docs) to secure network paths.
* `NetworkSecurityFirewallEndpoint`
  + Manage [Network Security firewall endpoints](https://cloud.google.com/firewall/docs/about-cloud-firewall-plus) for Cloud Firewall Plus threat inspection.
* `NetworkSecurityFirewallEndpointAssociation`
  + Manage [Network Security firewall endpoint associations](https://cloud.google.com/firewall/docs/about-cloud-firewall-plus) to apply threat inspection to networks.
* `NetworkSecurityGatewaySecurityPolicy`
  + Manage [Network Security gateway security policies](https://cloud.google.com/secure-web-proxy/docs) for Secure Web Proxy configurations.
* `NetworkSecurityPartnerSSEGateway`
  + Manage [Network Security partner Secure Service Edge (SSE) gateways](https://cloud.google.com/secure-web-proxy/docs).
* `NetworkSecurityPartnerSSERealm`
  + Manage [Network Security partner Secure Service Edge (SSE) realms](https://cloud.google.com/secure-web-proxy/docs).
* `NetworkSecuritySecurityProfile`
  + Manage [Network Security security profiles](https://cloud.google.com/firewall/docs/about-cloud-firewall-plus) to group threat prevention policies.
* `NetworkSecurityTLSInspectionPolicy`
  + Manage [Network Security TLS inspection policies](https://cloud.google.com/secure-web-proxy/docs/configure-tls-inspection) to inspect encrypted traffic.
* `NetworkServicesAuthzExtension`
  + Manage [Network Services authorization extensions](https://cloud.google.com/service-extensions/docs) to integrate third-party callouts.
* `NotebooksSchedule`
  + Manage [Vertex AI Workbench schedules](https://cloud.google.com/vertex-ai/docs/workbench) to run automated notebooks.
* `RedisClusterEndpoint`
  + Manage [Google Cloud Memorystore for Redis Cluster endpoints](https://cloud.google.com/memorystore/docs/cluster).
* `RunWorkerPool`
  + Manage [Cloud Run worker pools](https://cloud.google.com/run/docs) for long-running non-HTTP workloads.
* `SaasServiceMgmtRelease`
  + Manage [SaaS Service Management releases](https://cloud.google.com/service-infrastructure/docs).
* `SQLAdminBackup`
  + Manage [Cloud SQL backups](https://cloud.google.com/sql/docs) (read-only/reference representation).
* `StorageInsightsDatasetConfig`
  + Manage [Storage Insights dataset configurations](https://cloud.google.com/storage/docs/insights/using-storage-insights) to generate storage inventories.
* `TestingDeviceSession`
  + Manage [Firebase Test Lab device sessions](https://firebase.google.com/docs/test-lab).
* `TranslateAdaptiveMtDataset`
  + Manage [Cloud Translation adaptive machine translation datasets](https://cloud.google.com/translate/docs/adaptive-mt).
* `VectorSearchCollection`
  + Manage [Vertex AI Vector Search collections](https://cloud.google.com/vertex-ai/docs/vector-search).
* `VertexAIFeatureGroup`
  + Manage [Vertex AI Feature Store feature groups](https://cloud.google.com/vertex-ai/docs/featurestore/overview) to organize features.
* `VertexAIFeatureOnlineStore`
  + Manage [Vertex AI Feature Store feature online stores](https://cloud.google.com/vertex-ai/docs/featurestore/overview) for low-latency serving.
* `VertexAIPipelineJob`
  + Manage [Vertex AI pipeline jobs](https://cloud.google.com/vertex-ai/docs/pipelines) to run machine learning pipelines.
* `VertexAISpecialistPool`
  + Manage [Vertex AI specialist pools](https://cloud.google.com/vertex-ai/docs) for human labeling.
* `VertexAIStudy`
  + Manage [Vertex AI Vizier studies](https://cloud.google.com/vertex-ai/docs/vizier) for hyperparameter tuning.
* `VertexAITuningJob`
  + Manage [Vertex AI model tuning jobs](https://cloud.google.com/vertex-ai/docs) for model customization.
* `VideoStitcherCDNKey`
  + Manage [Video Stitcher CDN keys](https://cloud.google.com/video-stitcher/docs) to authenticate to external CDNs.
* `VisionProduct`
  + Manage [Cloud Vision products](https://cloud.google.com/vision/product-search/docs) for product search cataloging.
* `VMwareEnginePrivateConnection`
  + Manage [VMware Engine private connections](https://cloud.google.com/vmware-engine/docs) to connect private clouds to other services.

### Feature

New Fields:

* [`ComputeSubnetwork`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computesubnetwork)
  + Added `spec.reservedInternalRange` field.
* [`NetworkConnectivityInternalRange`](https://cloud.google.com/config-connector/docs/reference/resource-docs/networkconnectivity/networkconnectivityinternalrange)
  + Added `spec.allocationOptions` field.
* [`ComputeNetwork`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computenetwork)
  + Added `spec.networkProfile` field.
* [`ComputeSecurityPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computesecuritypolicy)
  + Added `spec.region` field.
* [`DNSRecordSet`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dns/dnsrecordset)
  + Added support for routing policy `healthCheckRef` and `rrdatasRefs` fields.
* [`ComputeAddress`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeaddress)
  + Added `spec.ipCollection` field.
* [`ComputeURLMap`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeurlmap)
  + Added `spec.defaultCustomErrorResponsePolicy` field.
  + Added `spec.test[].expectedOutputUrl` and `spec.test[].expectedRedirectResponseCode` fields.
* [`RedisCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/redis/rediscluster)
  + Added `spec.crossClusterReplicationConfig` field.
* [`MonitoringAlertPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/monitoring/monitoringalertpolicy)
  + Added `spec.conditions[].conditionSql` field (SQL Condition).
* [`StorageBucket`](https://cloud.google.com/config-connector/docs/reference/resource-docs/storage/storagebucket)
  + Added `spec.ipFilter` field.
* [`PubSubTopic`](https://cloud.google.com/config-connector/docs/reference/resource-docs/pubsub/pubsubtopic)
  + Added `spec.messageStoragePolicy.enforceInTransit` field.
* [`ComputeRouterNAT`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouternat)
  + Added Private NAT feature support.

### Change

Reconciliation Improvements:

We have added support for direct reconciliation to more resources, with opt-in behaviour. The API is unchanged. To use the direct reconciler, add the `cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object.

* [`BigQueryReservationCapacityCommitment`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigqueryreservation/bigqueryreservationcapacitycommitment)
* [`BigtableGCPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigtable/bigtablegcpolicy)
* [`BillingBudgetsBudget`](https://cloud.google.com/config-connector/docs/reference/resource-docs/billingbudgets/billingbudgetsbudget)
* [`CertificateManagerCertificateMap`](https://cloud.google.com/config-connector/docs/reference/resource-docs/certificatemanager/certificatemanagercertificatemap)
* [`CertificateManagerCertificateMapEntry`](https://cloud.google.com/config-connector/docs/reference/resource-docs/certificatemanager/certificatemanagercertificatemapentry)
* [`ComputeAddress`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeaddress)
* [`ComputeAutoscaler`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeautoscaler)
* [`ComputeBackendServiceSignedURLKey`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computebackendservicesignedurlkey)
* [`ComputeDisk`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computedisk)
* [`ComputeDiskResourcePolicyAttachment`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computediskresourcepolicyattachment)
* [`ComputeExternalVPNGateway`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeexternalvpngateway)
* [`ComputeFirewall`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computefirewall)
* [`ComputeFirewallPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computefirewallpolicy)
* [`ComputeHTTPHealthCheck`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computehttphealthcheck)
* [`ComputeHTTPSHealthCheck`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computehttpshealthcheck)
* [`ComputeImage`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeimage)
* [`ComputeInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeinstance)
* [`ComputeInstanceGroup`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeinstancegroup)
* [`ComputeInstanceGroupManager`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeinstancegroupmanager)
* [`ComputeNetwork`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computenetwork)
* [`ComputeNodeTemplate`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computenodetemplate)
* [`ComputeRoute`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeroute)
* [`ComputeRouter`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouter)
* [`ComputeRouterInterface`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouterinterface)
* [`ComputeRouterNAT`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computerouternat)
* [`ComputeSSLPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computesslpolicy)
* [`ComputeSecurityPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computesecuritypolicy)
* [`ComputeTargetHTTPSProxy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computetargethttpsproxy)
* [`ComputeURLMap`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeurlmap)
* [`DataflowJob`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dataflow/dataflowjob)
* [`DataprocAutoscalingPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dataproc/dataprocautoscalingpolicy)
* [`DataprocCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dataproc/dataproccluster)
* [`DNSResponsePolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dns/dnsresponsepolicy)
* [`KMSCryptoKey`](https://cloud.google.com/config-connector/docs/reference/resource-docs/kms/kmscryptokey)
* [`KMSKeyRing`](https://cloud.google.com/config-connector/docs/reference/resource-docs/kms/kmskeyring)
* [`LoggingLogExclusion`](https://cloud.google.com/config-connector/docs/reference/resource-docs/logging/logginglogexclusion)
* [`MonitoringAlertPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/monitoring/monitoringalertpolicy)
* [`NetworkServicesGateway`](https://cloud.google.com/config-connector/docs/reference/resource-docs/networkservices/networkservicesgateway)
* [`PrivateCACertificateAuthority`](https://cloud.google.com/config-connector/docs/reference/resource-docs/privateca/privatecacertificateauthority)
* [`PrivateCACertificateTemplate`](https://cloud.google.com/config-connector/docs/reference/resource-docs/privateca/privatecacertificatetemplate)
* [`PubSubSubscription`](https://cloud.google.com/config-connector/docs/reference/resource-docs/pubsub/pubsubsubscription)
* [`RecaptchaEnterpriseKey`](https://cloud.google.com/config-connector/docs/reference/resource-docs/recaptchaenterprise/recaptchaenterprisekey)
* [`RedisInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/redis/redisinstance)
* [`ServiceDirectoryEndpoint`](https://cloud.google.com/config-connector/docs/reference/resource-docs/servicedirectory/servicedirectoryendpoint)
* [`ServiceDirectoryNamespace`](https://cloud.google.com/config-connector/docs/reference/resource-docs/servicedirectory/servicedirectorynamespace)
* [`Service`](https://cloud.google.com/config-connector/docs/reference/resource-docs/serviceusage/service)
* [`ServiceIdentity`](https://cloud.google.com/config-connector/docs/reference/resource-docs/serviceusage/serviceidentity)

### Fixed

Bug Fixes:

* [`ComposerEnvironment`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/11001): Fix storageConfig.bucketRef mapping.
* [`MemorystoreInstance`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/11547): Prevent infinite reconciliation drift loop by aligning connections list length.
* [`MemorystoreInstance`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/11559): Prevent false drift and update attempts on unspecified immutable fields.
* [`ComputeBackendService`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/11800): Fix config-connector export tool to export `backend` field.
* [`KMSAutokeyConfig`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/9658): Clean up and improve autokey config identity and deletion resolution.
* [`BigQuery`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/9623): Fix perpetual diff on tables inheriting dataset encryption.
* [`NotebooksInstance`](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/9810): Fix direct controller for NotebookInstance to resolve references.

---
## 2026-07-01

### Announcement

Config Connector version 1.153.0 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* [`OrgPolicyPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/orgpolicy/orgpolicypolicy)
  + Manage [Organization Policies](https://cloud.google.com/resource-manager/docs/organization-policy/overview) to configure constraints across your Google Cloud resources.

New Alpha Resources (Direct Reconciler):

* `AIStreamsCluster`
  + Manage [AI Streams](https://cloud.google.com/ai-streams/docs) clusters to ingest and process real-time video streams.
* `AutoMLDataset`
  + Manage [AutoML datasets](https://cloud.google.com/vertex-ai/docs/datasets/overview) in Vertex AI.
* `CloudBatchResourceAllowance`
  + Manage [Batch resource allowances](https://cloud.google.com/batch/docs) to control resource usage and limits for batch jobs.
* `BeyondCorpClientGateway`
  + Manage [BeyondCorp client gateways](https://cloud.google.com/beyondcorp/docs) to secure access to private applications.
* `BigLakeDatabase`
  + Manage [BigLake databases](https://cloud.google.com/bigquery/docs/biglake-intro) for unified analytics over data lakes.
* `BigtableAuthorizedView`
  + Manage [Bigtable authorized views](https://cloud.google.com/bigtable/docs/authorized-views) to control access to specific subsets of data in a table.
* `BigtableBackup`
  + Manage [Bigtable backups](https://cloud.google.com/bigtable/docs/backups) to preserve table data.
* `BillingAccount`
  + Manage [Billing accounts](https://cloud.google.com/billing/docs) (read-only/reference representation).
* `CertificateManagerCertificateIssuanceConfig`
  + Manage [Certificate Manager certificate issuance configurations](https://cloud.google.com/certificate-manager/docs/issuance-configs) for automated certificate provisioning.
* `CloudDeployDeployPolicy`
  + Manage [Cloud Deploy deploy policies](https://cloud.google.com/deploy/docs) to define deployment constraints and approvals.
* `FirestoreBackupSchedule`
  + Manage [Firestore backup schedules](https://cloud.google.com/firestore/docs/backups) for automated database backups.
* `IAMDenyPolicy`
  + Manage [IAM deny policies](https://cloud.google.com/iam/docs/deny-overview) to explicitly deny permissions.
* `NetworkSecurityMirroringDeployment`
  + Manage [Network Security mirroring deployments](https://cloud.google.com/secure-web-proxy/docs) to mirror network traffic for inspection.
* `NetworkSecurityMirroringEndpointGroup`
  + Manage [Network Security mirroring endpoint groups](https://cloud.google.com/secure-web-proxy/docs) to associate mirroring endpoints.
* `SecurityCenterBigQueryExport`
  + Manage [Security Command Center BigQuery exports](https://cloud.google.com/security-command-center/docs/how-to-analyze-findings-in-bigquery) to automatically export findings to BigQuery.
* `SecurityCenterMuteConfig`
  + Manage [Security Command Center mute configs](https://cloud.google.com/security-command-center/docs/how-to-mute-findings) to control finding visibility.
* `VertexAIExampleStore`
  + Manage [Vertex AI example stores](https://cloud.google.com/vertex-ai/docs) for managing example data.

### Feature

New Fields:

* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Added `spec.confidentialNodes.confidentialInstanceType` and `spec.nodeConfig.confidentialNodes.confidentialInstanceType` fields.
* [`ContainerNodePool`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool)
  + Added `spec.nodeConfig.confidentialNodes.confidentialInstanceType` field.
  + Added `spec.nodeConfig.windowsNodeConfig` field.
* [`RedisCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/redis/rediscluster)
  + Added `spec.automatedBackupConfig` field.
  + Added `spec.crossClusterReplicationConfig` field.
  + Added `spec.kmsKeyRef` field.
  + Added `spec.maintenancePolicy` and `status.observedState.maintenancePolicy` fields.
  + Added `status.observedState.pscServiceAttachments` field.
* [`MemorystoreInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance)
  + Added `spec.maintenancePolicy` and `status.observedState.maintenancePolicy` fields.
  + Added `spec.kmsKeyRef` field.
  + Added `status.observedState.encryptionInfo` field.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behaviour. The API is unchanged. To use the direct reconciler, add the `cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resources now have direct reconciliation support:

* [`ArtifactRegistryRepository`](https://cloud.google.com/config-connector/docs/reference/resource-docs/artifactregistry/artifactregistryrepository)
* [`CertificateManagerCertificate`](https://cloud.google.com/config-connector/docs/reference/resource-docs/certificatemanager/certificatemanagercertificate)
* [`DNSManagedZone`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dns/dnsmanagedzone)
* [`DNSPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dns/dnspolicies)
* [`LoggingLogBucket`](https://cloud.google.com/config-connector/docs/reference/resource-docs/logging/logginglogbucket)
* [`LoggingLogSink`](https://cloud.google.com/config-connector/docs/reference/resource-docs/logging/logginglogsink)
* [`LoggingLogView`](https://cloud.google.com/config-connector/docs/reference/resource-docs/logging/logginglogview)
* [`PubSubSchema`](https://cloud.google.com/config-connector/docs/reference/resource-docs/pubsub/pubsubschema)
* [`PubSubTopic`](https://cloud.google.com/config-connector/docs/reference/resource-docs/pubsub/pubsubtopic)
* [`ServiceDirectoryService`](https://cloud.google.com/config-connector/docs/reference/resource-docs/servicedirectory/servicedirectoryservice)

### Fixed

Bug Fixes:

* [#9114](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/9114): `ComposerEnvironment`: Support resource reference resolution and fix drift on private environment config.
* [#10414](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/10414): `ComputeBackendService`: Prevent the automatic injection of `subsetting: { policy: "NONE" }` for regional backend services with `INTERNAL_SELF_MANAGED` load balancing scheme.
* [#7222](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7222): `DataprocCluster`: `userServiceAccountMapping` field in DataprocCluster resources is now mutable.
* [#9594](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/9594): `DNSPolicy`: Fixes to DNSPolicy for real GCP integration.
* [#10417](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/10417): `MemorystoreInstance`: Fix crossInstanceReplicationConfig field, allowing replication roles to be synced and updated correctly.
* [#8828](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/8828): `NetworkSecurity`: Fix UpdateAuthorizationPolicy panic with empty updateMask.
* [#7567](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7567): `PrivilegedAccessManager`: Fix mock drift in PrivilegedAccessManager by correcting Delete LRO and array element retention.
* [#9602](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/9602): `RedisCluster`: Fix permanent diff caused by automated backup configuration default value.

---
## 2026-06-23

### Announcement

Config Connector version 1.152.0 is now available.

### Feature

New Fields:

* [`ComputeReservation`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computereservation)
  + Added `spec.shareSettings` field.
* [`ComputeForwardingRule`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computeforwardingrule)
  + Added `status.target` field.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behaviour. The API is unchanged. To use the direct reconciler, add the `cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resources now have direct reconciliation support:

* [`ComputeReservation`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computereservation)
* [`FirestoreIndex`](https://cloud.google.com/config-connector/docs/reference/resource-docs/firestore/firestoreindex)

### Fixed

Bug Fixes:

* [#8025](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/8025): `SQLInstance`: Fixed case sensitivity in `availabilityType`.
* [#7743](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7743): `Preview Tool`: Fixed crash on typed resources and hang on defaulting in preview mode.
* [#7371](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7371): `ComputeForwardingRule`: Fixed target field matching.
* [#8479](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/8479): `ComputeFutureReservation`: Fixed validation logic for future reservation times.

---
## 2026-05-19

### Announcement

Config Connector version 1.151.0 is now available.

### Change

New Alpha Resources (Direct Reconciler):

* CloudDeployAutomation
* ComputeFutureReservation
* GKEHubMembershipBinding
* GKEHubNamespace
* GKEHubScopeRBACRoleBinding
* NetworkServicesWasmPlugin
* VertexAIDataLabelingJob

### Feature

New Fields:

* [`MemorystoreInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance)
  + Added `spec.automatedBackupConfig` field.
  + Added `spec.crossInstanceReplicationConfig` field.
  + Added `spec.maintenanceVersion` field.
  + Added `status.observedState.availableMaintenanceVersions` field.
  + Added `status.observedState.crossInstanceReplicationConfig` field.
  + Added `status.observedState.effectiveMaintenanceVersion` field.
  + Added `status.observedState.pscAttachmentDetails` field.

### Fixed

* [`BigQueryDataTransferConfig`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/bigquerydatatransfer/bigquerydatatransferconfig)
  + Fix resource duplication loop.
* [`ContainerCluster`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Enable projectID to projectNumber transform in fields in Container LROs.

---
## 2026-05-12

### Announcement

Config Connector version 1.150.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `GKEHubScope`
  + Manage [Google Kubernetes Engine Hub Scopes](https://cloud.google.com/anthos/fleet-management/docs/concepts#fleet-level-features) which let you group fleet resources for fine-grained management.
* `CloudDeployTarget`
  + Manage [Cloud Deploy targets](https://cloud.google.com/deploy/docs/targets) which define where your application is deployed.

### Feature

New Fields:

* [`CertificateManagerCertificate`](https://cloud.google.com/config-connector/docs/reference/resource-docs/certificatemanager/certificatemanagercertificate)
  + Added `status.observedState` field, which includes `managed.state`, `managed.authorizationAttemptInfo`, and `managed.provisioningIssue`. This enables tracking the current state of the certificate even when `state-into-spec: absent` is used.
* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Added `spec.ipAllocationPolicy.additionalIpRangesConfigs` field.
* [`ContainerNodePool`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool)
  + Added `spec.networkConfig.subnetworkRef` field.

### Feature

Improved resource creation logging for both Direct and DCL-based controllers by including structured diffs.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behaviour. The API is unchanged. To use the direct reconciler, add the `cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object. The following resources now have direct reconciliation support:

* [`BigqueryTable`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigquery/bigquerytable)
  + Fixed a permanent difference in the `policyTag` field when using the direct controller, ensuring safer upgrades.
* [`SQLInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)
  + Added detailed diff reporting for the `userLabels` field.
* [`DataplexLake`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dataplex/dataplexlake)
  + Added structured diff reporting to improve visibility into resource changes.

### Fixed

Bug Fixes:

* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Fixed a permanent difference in the `databaseEncryption.state` field and added support for the `ALL_OBJECTS_ENCRYPTION_ENABLED` value.
* [`MemorystoreInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/memorystore/memorystoreinstance)
  + Updated the controller to use change cookies, improving reconciliation stability and correctness.

---
## 2026-05-05

### Announcement

Config Connector version 1.149.1 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* [`NetworkServicesLBRouteExtension`](https://cloud.google.com/config-connector/docs/reference/resource-docs/networkservices/networkserviceslbrouteextension) [#6957](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6957)
  + Manage [load balancing route extensions](https://cloud.google.com/service-extensions/docs/optimize-proxies-lb-route-extensions) which let you inject custom logic into the load balancing path.
* [`ParameterManagerParameterVersion`](https://cloud.google.com/config-connector/docs/reference/resource-docs/parametermanager/parametermanagerparameterversion) [#7140](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7140)
  + Manage [Parameter Manager parameter versions](https://cloud.google.com/secret-manager/docs/parameter-manager) which lets you to manage regional parameters.

### Feature

New Fields:

* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster) [#7336](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7336)
  + Added `spec.nodeConfig.ephemeralStorageLocalSsdConfig.dataCacheCount` field to support GKE Data Cache.
* [`ContainerNodePool`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containernodepool) [#7336](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7336)
  + Added `spec.nodeConfig.ephemeralStorageLocalSsdConfig.dataCacheCount` field to support GKE Data Cache.

### Feature

New Features:

* [Controlled CR reconciliation](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6243) Added support for unmanaging specific resources through `resourceSettings` in `ConfigConnector` (global) and `ConfigConnectorContext` (per-namespace). This lets you to selectively disable reconciliation for specific Group/Kinds to save memory or manage resources differently.

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in behaviour. The API is unchanged. To use the direct reconciler, add the `cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding Config Connector object.

* [`BigQueryDatasetAccess`](https://cloud.google.com/config-connector/docs/reference/resource-docs/bigquery/bigquerydatasetaccess) [#7000](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7000)

### Fixed

Bug Fixes:

* [Preview Tool](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7642) Fixed a connection error in the Config Connector preview tool and enforced read-only access to the cluster for improved security.

---
## 2026-04-22

### Announcement

Config Connector version 1.148.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* [`ParameterManagerParameterVersion`](https://cloud.google.com/config-connector/docs/reference/resource-docs/parametermanager/parametermanagerparameterversion)
  + Configure [Parameter Manager parameter versions](https://cloud.google.com/secret-manager/docs/parameter-manager) which lets you manage regional parameters.

### Feature

New features:

* [#6919](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6919): `MultiClusterLeaseSpec` now supports integration with a syncer for KRM objects. This helps Config Connector take ownership of resources with service generated IDs.
* [#7202](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7202): `kompanion`: Added a Model Context Protocol (MCP) server to the `kompanion` tool to enable AI IDEs and assistants to interact with Config Connector resources.
* [#7075](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7075): `Config Connector controllers`: Added a `--skip-name-validation` flag to bypass duplicate controller name checks during registration, facilitating integration tests and multi-manager scenarios.

### Fixed

Bug Fixes:

* [#7145](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7145): `SQLInstance`: Fixed an issue where `settings.dataCacheConfig` was incorrectly detected as different when `dataCacheEnabled` was `false`.
* [#7200](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7200): `SQLInstance`: Updated matching functions to treat nil values in KRM as equivalent to empty or default objects in Google Cloud, preventing unnecessary re-reconciliation loops.
* [#6943](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6943): `TagKey/TagValue`: Handle `ALREADY_EXISTS` error in TagKey and TagValue controllers by acquiring the existing resource.
* [#6774](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6774): `BigQueryAnalyticsHubDataExchange`: Added structured reporting diff to improve visibility into resource changes and fixed reconciliation logic errors.
* [#7115](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/7115): `CloudBuildTrigger`: Restored missing descriptions in the CRD.
* [#6693](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6693): `RunService`: Fixed a typo in environment variable values in samples and test fixtures.

### Feature

Documentation:

* Added [a guide for controller configuration](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/docs/features/controller-configuration.md), detailing Direct, Terraform, and DCL controllers, including precedence rules and overrides.
* Added [a guide for enabling VerticalPodAutoscaler (VPA) for Config Connector Pods](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/docs/features/containerresource.md) using `ControllerResource` and `NamespacedControllerResource`.
* Added [a guide for the `config-connector` CLI and specifically for the `preview` command.](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/docs/cli/README.md).

---
## 2026-03-25

### Announcement

Config Connector version 1.147.1 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `CloudDeployCustomTargetType`
  + Please replace any instances of the `DeployCustomTargetType` resource with the new `CloudDeployCustomTargetType` (v1alpha1) resource.

### Change

Reconciliation Improvements:

* Improved structured reporting diffs to provide better visibility into what changed during reconciliation for the following resources:
  + `BigQueryDataset`
  + `BigQueryReservationAssignment`
  + `BigQueryTable`
  + `CertificateManagerDNSAuthorization`
  + `CloudIdentityGroup`
  + `DataformRepository`
  + `MetastoreService`
  + `PrivilegedAccessManagerEntitlement`
  + `WorkflowsWorkflow`

### Feature

New features:

* Enhanced `config-connector preview` to support side-by-side comparison between default and alternative controllers.
* Added a `--skip-name-validation` flag to Config Connector controllers to bypass duplicate controller name checks during registration.

### Fixed

Bug Fixes:

* Added CRD filtering for the preview recorder to skip non-CNRM objects.

---
## 2026-03-10

### Breaking

Config Connector version 1.144.0 was identified as a bad release. Do not use this version - upgrade directly to 1.145.0 or later.

### Announcement

Config Connector version 1.146.0 is now available.

### Feature

New Alpha Resources (Direct Reconciler):

* `ParameterManagerParameter`
  + Manage [Parameter Manager Parameters](https://cloud.google.com/secret-manager/parameter-manager/docs/overview).

### Feature

New Fields:

* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Added `spec.controlPlaneEndpointsConfig.dnsEndpointConfig.enableK8sTokensViaDns` field.

### Change

Improvements:

* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Made `spec.clusterAutoscaling.autoProvisioningDefaults.bootDiskKMSKeyRef` mutable.
* `NetworkServicesWasmPlugin`
  + Introduced identity and reference.
* Added structured reporting diff to numerous direct controllers to enhance diff visibility.

### Fixed

Bug Fixes:

* [`SQLInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)
  + Added client-side default for `RetainedBackups` and `RetentionUnit`, and validated the `edition` field.
  + Added `replicaConfiguration` as an unmanageable field.
  + Controller now correctly defaults the field `enablePrivatePathForGoogleCloudServices` to `false`.
* [`CertificateManagerDnsAuthorization`](https://cloud.google.com/config-connector/docs/reference/resource-docs/certificatemanager/certificatemanagerdnsauthorization)
  + Sanitized Kubernetes labels to avoid 400 errors from invalid characters.
* `ConfigConnector` Core
  + `preview` now performs an early exit when no resources are found to reconcile.
  + Fixed CRD field description for shared parent.
  + Fixed incorrect exit status in lint filter.
  + Updated `mockgcp` to improve compute regional resource mocks and defaults.

---
## 2026-02-22

### Change

Added support for structured diff reporting to the following direct controllers to improve logging and debugging:

* [`ApigeeEnvgroup`](https://cloud.google.com/config-connector/docs/reference/resource-docs/apigee/apigeeenvgroup)
* [`ApigeeInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/apigee/apigeeinstance)
* [`AssetFeed`](https://cloud.google.com/config-connector/docs/reference/resource-docs/asset/assetfeed)
* [`AssetSavedQuery`](https://cloud.google.com/config-connector/docs/reference/resource-docs/asset/assetsavedquery)
* BackupVaultIdentity
* BigtableLogicalView
* [`CloudDeployDeliveryPipeline`](https://cloud.google.com/config-connector/docs/reference/resource-docs/clouddeploy/clouddeploydeliverypipeline)
* ColabRuntime
* [`RedisCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/redis/rediscluster)
* [`SpannerBackupSchedule`](https://cloud.google.com/config-connector/docs/reference/resource-docs/spanner/spannerbackupschedule)
* [`SpannerInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/spanner/spannerinstance)
* SpannerInstanceConfig
* TaskQueue
* [`WorkstationConfig`](https://cloud.google.com/config-connector/docs/reference/resource-docs/workstations/workstationconfig)

### Feature

New Fields:

* [`ContainerCluster`](https://cloud.google.com/config-connector/docs/reference/resource-docs/container/containercluster)
  + Added `spec.clusterAutoscaling.defaultComputeClassConfig` field.
* [`RunJob`](https://cloud.google.com/config-connector/docs/reference/resource-docs/run/runjob)
  + Added `spec.template.template.volumes.nfs` field to support NFS backed Volumes.
  + Added `spec.template.template.volumes.gcs` field to support GCS backed Volumes.
* [`SQLInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/sql/sqlinstance)
  + Added `spec.settings.failoverDrReplicaRef` field to support designating CloudSQL Enterprise Plus DR Replicas.

### Feature

New Beta Resources (Direct Reconciler):

* [`ComputeSecurityPolicy`](https://cloud.google.com/config-connector/docs/reference/resource-docs/compute/computesecuritypolicy)
  + Manage Google Cloud Armor security policies.
* `MemorystoreInstance`
  + Manage [Memorystore for Valkey Instances](https://cloud.google.com//memorystore/docs/valkey/reference/rest/v1/projects.locations.instances).

### Announcement

Config Connector version 1.145.0 is now available.

### Feature

New features:

* Added the `preview` command to the `config-connector` CLI. The `preview` command has been removed from the experimental `kompanion` tool.

### Fixed

Bug Fixes:

* [`DataformRepository`](https://cloud.google.com/config-connector/docs/reference/resource-docs/dataform/dataformrepository)
  + Fixed a bug where the `serviceAccountRef` field could not be updated.
* [`SpannerBackupSchedule`](https://cloud.google.com/config-connector/docs/reference/resource-docs/spanner/spannerbackupschedule)
  + Fixed an issue with invalid update masks by handling output-only fields.

---
## 2026-01-27

### Feature

[#6065](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6065): Enabled Vertical Pod Autoscaler (VPA) support. You can enable VPA for Config Connector components via `ControllerResource` and `NamespacedControllerResource` to automatically adjust resource requests.

### Announcement

Config Connector version 1.134.4 is now available.

### Fixed

Bug Fixes:

* [#6035](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/6035): Fixed an issue where `managedFields` metadata could be incorrectly attributed to the `status` subresource during spec updates, causing "Location must be set" errors.

---
## 2026-01-23

### Feature

New Fields:

* `AlloyDBInstance`
  + Added `spec.connectionPoolConfig` field.
  + Added `status.connectionPoolConfig` field.

### Announcement

Config Connector version 1.143.0 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* `ArtifactRegistryRepository`
* `LoggingLink`
* `MemorystoreInstance`
* `PrivateCACAPool`

### Feature

New Alpha Resources (Direct Reconciler):

* `ParameterManagerParameter`

### Feature

New Features:

* Set `GOMEMLIMIT` for KCC workloads to improve memory management and stability.

### Change

Reconciliation Improvements:

* `TagsTagBinding`

  + Added support for `organizations` in `parentRef`.
  + Added support for multiple targets in `parentRef`.
* Resource References (refs.Ref) support added for the following resources to improve reference resolution:

  + `BigQueryTable`
  + `BigQueryDataset`
  + `CloudRunService`
  + `CloudRunJob`
  + `ArtifactRegistryRepository`
  + `StorageBucket`

### Fixed

Bug Fixes:

* [Issue 6221](https://github.com/GoogleCloudPlatform/k8s-config-connector/issues/6221): `ComputeBackendService` can now correctly refer to `clientTLSPolicy`.
* [Issue 6156](https://github.com/GoogleCloudPlatform/k8s-config-connector/issues/6156): `BigQueryTable` now ignores `int64` to `int32` schema changes when configured.
* [Issue 6026](https://github.com/GoogleCloudPlatform/k8s-config-connector/issues/6026): Fixed identity parsing for `TagsTagValue`.

---
## 2026-01-09

### Change

Reconciliation Improvements:

Added support for direct reconciliation to more resources, with opt-in
behaviour. The API is unchanged. To use the direct reconciler, add the
`alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the corresponding
Config Connector object. The following resources now have direct reconciliation
support:

* `TagsLocationTagBinding`: Now supports direct reconciliation.

### Feature

New Features:

* IAM: Added support for `iam.cnrm.cloud.google.com/disable-dependent-services` annotation.
* Added support for Cilium cluster-wide network policy.

### Feature

New Fields:

* `AlloyDBInstance`
  + Added `spec.observabilityConfig` and `spec.queryInsightsConfig` fields.
* `ContainerNodePool`
  + Added `spec.nodeConfig.enableNestedVirtualization` field.
* `MonitoringDashboard`
  + Added support for `spec.charts[].dataSets[].timeSeriesQuery.opsAnalyticsQuery.sqlQueryRef`

### Fixed

Bug Fixes:

* `BatchJob`: Fixed a bug where the resource could not be created.
* `FirewallPolicyRule`: Fixed an issue with updating the resource.
* `IAMServiceAccountKey`: Fixed an issue causing unnecessary re-reconciliation.
* Fixed a bug where `ComputeBackendService` could not refer to `clientTLSPolicy` due to an invalid format.
* Fixed a bug where interconnect attachments were not ignored.
* Fixed a bug in the GitHub MCP server.
* Fixed a bug in the private cluster endpoint for `mockgcp`.

### Announcement

Config Connector version 1.142.0 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* `AlloyDBBackup`
* `AccessContextManagerAccessLevel`

---
## 2025-12-19

### Announcement

Config Connector version 1.141.0 is now available.

### Feature

New Features:

* Enabled Vertical Pod Autoscaler (VPA) support for Config Connector controllers.
* Added `verticalPodAutoscalerMode` field to `ConfigConnector` and `ConfigConnectorContext` resources.

### Fixed

Bug Fixes:

* Fixed various issues in `observedState` handling for resources with reference fields.
* Fixed an issue where IAMPolicy and IAMPartialPolicy controllers would alphabetize the members field within the resource spec and write it back. This behavior can conflict with intent-based reconciliation from GitOps systems such as Config Sync, causing a loop of updates and potentially exhausting IAM read quotas.

### Feature

New Fields:

* RunJob

  + Added `spec.template.spec.containers[].port` field.
* DataplexTask

  + Replaced `project` with `projectRef`.
  + Replaced `serviceAccount` with `serviceAccountRef`.
  + Replaced `kmsKey` with `kmsKeyRef`.

---
## 2025-12-15

### Announcement

Config Connector version 1.140.2 is now available.

### Fixed

* Fixed a bug where the IAMPolicy and IAMPartialPolicy controllers would alphabetize the members field within the resource spec and write it back. This behavior can conflict with intent-based reconciliation from GitOps systems such as Config Sync, causing a loop of updates and potentially exhausting IAM read quotas. This issue affected versions 1.140.0 and has now been patched in version 1.140.2.

---
## 2025-12-04

### Announcement

Config Connector version 1.140.0 is now available.

### Change

New Alpha Resources (Direct Reconciler):

* `AssuredWorkloadsWorkload`
  + Manage Assured Workloads workloads to support compliance and security requirements.
* `ConfigDeliveryResourceBundle`
  + Manage Config Delivery resource bundles for Config Sync.

### Change

Reconciliation Improvements:

* Integrated Multi-Cluster Leader Election for improved reliability in multi-cluster setups.

### Feature

New Beta Resources (Direct Reconciler):

* `CertificateManagerCertificateIssuanceConfig`
  + Manage Certificate Manager certificate issuance configurations for automating certificate issuance.

### Feature

New Fields:

* `AlloyDBCluster`
  + Added `spec.restoreContinuousBackupSource` and `spec.restoreBackupSource` fields to support restoring from a backup.
* `BigQueryReservationAssignment`
  + Added `spec.jobType` field.
* `FirestoreDatabase`
  + Added `spec.deleteProtectionState` field.
* `FirestoreField`
  + Added `spec.ttlConfig` field.
* `RunJob`
  + Added `spec.template.template.containers.dependsOn` field.

### Fixed

* Fixed an issue where `BigQueryReservationAssignment` was not exposing `externalRef`.
* Fixed an issue with `CertificateManagerDNSAuthorization` API, Fuzzer and Mapper.
* Fixed an issue with `FirestoreDatabase` defaulting logic.

---
## 2025-11-20

### Announcement

Config Connector version 1.139.0 is now available.

### Change

Reconciliation Improvements:

* `IAM partial policy management`

### Feature

New Features:

* The controller type is now reported at the start and end of reconciliation.
* Mockgcp now supports `iap oauth brands` and `bigtable materializedview`.

### Fixed

* Reduced the memory footprint of the recorder.
* `SQLInstance`: Fixed an issue where empty `maintenanceVersion` patches were sent. The `settings` and `maintenanceVersion` fields are now unmanaged.
* `FirestoreDatabase`: Fixed boolean value exports.

### Change

New Alpha Resources (Direct Reconciler):

* `FirestoreField`

---
## 2025-11-14

### Announcement

Config Connector version 1.138.0 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* `BackupDRBackupVault`
* `OrgPolicyCustomConstraint`

### Fixed

Bug Fixes:

* Fixed format validation issue in the `DataflowFlexTemplateJob` direct controller when the
  `spec.subnetworkRef.external` field contains full URL.
* Updated `status.observedGeneration` in `ConfigConnector` object.

### Feature

New Alpha Resources (Direct Reconciler):

* `FirestoreBackupSchedule`
* `FirestoreDocument`

### Changed

Reconciliation Improvements:

* Improved Normalization logic for `OrgPolicy`, `RunJob`, `TagsTagBinding`, and `VertexAIIndex` resources.

---
## 2025-10-16

### Announcement

Config Connector version 1.137.0 is now available.

### Feature

New Fields:

* `BigtableMaterializedView`: Added `spec.sourceTableRef` and `spec.definition`.
* `BackupDRBackupPlan`: Added `spec.backupConfig.retentionPeriodDays` and `spec.backupConfig.backupWindow`.
* `MemorystoreInstance`: Added support for `MEMCACHE` and `REDIS` instance types.

### Changed

Reconciliation Improvements:

* Enabled opt-in for IAM partial policy management.
* Enabled server-side apply for KMS resources.
* Improved reconciliation for `BigtableLogicalView` by using deep reflection.
* Improved reconciliation for `FirestoreDatabase` with identity pattern and export support.
* Improved reconciliation for `RunJob` with export support.
* Unified `ComputeTargetTCPProxy` direct API and controller.

### Fixed

Bug Fixes:

* Fixed an issue where `ComputeBackendService` backends were not sorted.
* Fixed an issue where `CloudFunctionsFunction` runtime was not a supported value.
* Fixed an issue with labels for `BackupDRBackupPlan`.
* Fixed an issue with labels for `RunJob`.
* Fixed a fuzzing issue for `FirestoreField`.
* Fixed an issue with `KMSCryptoKey` import.
* Fixed a flakiness issue in the `MonitoringDashboard` fuzzer.
* Fixed a flakiness issue in tests.
* Fixed an issue with bad labels in tests.
* Fixed an issue with `etag` in direct reconciliation.

### Changed

New Alpha Resources (Direct Reconciler):

* `BigtableMaterializedView`

### Changed

New Beta Resources (Direct Reconciler):

* `DocumentAIProcessorVersion`
* `EssentialContactsContact`
* `BigQueryBigLakeTable`
* `BackupDRBackupPlan`

---
## 2025-10-07

### Fixed

Bug Fixes:

* Added support for checking `etag` in spec for alpha resources.
* Fixed an issue where `CloudIdentityMembership` roles comparison would fail.
* Fixed a bug where the wrong GVK was reported in IAM controller.
* Fixed a bug where errors were swallowed when reading a Secret.
* Fixed an issue with LRO endTime in mockgcp.
* Fixed a bug in the `etag` mapper.
* Fixed a bug in the mapper generator for slice and single object map.
* Fixed a bug in the mapper generator for OneOf if the input is not proto.Message.
* Fixed an import for refs in the same package in `controllerbuilder`.

### Announcement

Config Connector version 1.136.1 is now available.

### Changed

New Beta Resources (Direct Reconciler):

* [`AssetFeed`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/asset/assetfeed)
* [`BigQueryReservationAssignment`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/bigqueryreservation/bigqueryreservationassignment)
* [`CloudDeployDeliveryPipeline`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/clouddeploy/clouddeploydeliverypipeline)
* [`ComposerEnvironment`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/composer/composerenvironment)

### Feature

New Fields:

* [`ComposerEnvironment`](https://docs.cloud.google.com/config-connector/docs/reference/resource-docs/composer/composerenvironment)
  + Added `spec.storageConfig` field.
  + Added `spec.config.workloadsConfig.dagProcessor` field.
  + Added `spec.config.workloadsConfig.triggerer` field.
  + Added `spec.config.softwareConfig.webServerPluginsMode` field.
  + Added `spec.config.softwareConfig.cloudDataLineageIntegration` field.

### Changed

Reconciliation Improvements:

* Introduced [Stateful Reconciliation for Direct Controllers](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/docs/designs/stateful-reconciliation-with-cookie.md). With stateful reconciliation, the direct controller stores a hash of the last successfully applied `.spec` in the resource's `.status`. This provides a lightweight, GitOps-safe record when a user has modified the desired state of the resource.

---
## 2025-09-24

### Announcement

Config Connector version 1.134.1 is now available.

### Fixed

Bug Fixes:

* [#5230](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/5230): Fixed an issue that could lead to premature certificate rotation by ensuring errors are not swallowed when reading a Secret.
* [#5231](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/5231): Add more verbose logging during certificate validation to assist with debugging.

---
## 2025-09-22

### Announcement

Config Connector version 1.135.0 is now available.

### Changed

New Beta Resources (Direct Reconciler):

* `AssetSavedQuery`
* `PubSubSnapshot`

### Changed

Modified Beta Reconciliation:
We migrated the following resources from the Terraform-based or DCL-based controller to the new Direct Controller.

* `VMWareEngineExternalAddress`

### Feature

New Fields:

* `AlloyDBCluster`
  + Added `spec.databaseVersion` field

### Fixed

Bug Fixes:

* [PR#5009](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/5009)
  Fix the nil pointer dereference error in AlloyDB direct controller

---
## 2025-09-03

### Announcement

Config Connector version 1.134.0 is now available.

### Changed

Improved reconciliation by migrating the following resources from the Terraform-based or DCL-based controller to the new direct controller. These resources are migrated automatically and you no longer need to apply the `opt-in` annotation to enable the direct controller:

* [`CloudIdentityGroup`](https://cloud.google.com/config-connector/docs/reference/resource-docs/cloudidentity/cloudidentitygroup)
* [`CloudIdentityMembership`](https://cloud.google.com/config-connector/docs/reference/resource-docs/cloudidentity/cloudidentitymembership)

### Changed

New Fields:

* `ContainerCluster`: DNS endpoint is supported in ContainerCluster.

### Fixed

Bug Fixes:

* `ConfigConnectorContext`:
  + [PR#4995](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/4995): `status.observedGeneration` is now being set on the ConfigConnectorContext.
  + [PR#4657](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/4657): Added `spec.managerNamespace`.
* `SQLInstance`:
  + [PR#4838](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/4838): Fixed bug in SQLInstance `maintenanceVersion` UPDATE operation
  + [PR#4843](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/4843): Set status on acquisition for SQLInstance controller
  + [PR#4857](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/4857): Support SQLInstance `maintenanceVersion` in CREATE operation

---
## 2025-07-30

### Announcement

Config Connector version 1.133.0 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* [`APIGatewayAPI`](https://cloud.google.com/config-connector/docs/reference/docs/reference/resource-docs/apigateway/apigatewayapi.md)
* [`AppHubApplication`](https://cloud.google.com/config-connector/docs/reference/docs/reference/resource-docs/apphub/apphubapplication.md)
* `StorageAnywhereCache`

### Changed

New Alpha Resources (Direct Reconciler):

* `BigtableLogicalView`

### Changed

Reconciliation Improvements

Added support for direct reconciliation to more resources, with opt-in behaviour. The API is backward compatible. The following resources now have direct reconciliation support

* `BigQueryTable`
  + Use the `alpha.cnrm.cloud.google.com/reconciler: direct` annotation on the `BigQueryTable` CR object to opt-in the direct controller.
  + The direct controller also supports adding BigQueryDataPolicies directly to BigQueryTable columns within `spec.schema`.

### Fixed

* [PR#4808](https://github.com/GoogleCloudPlatform/k8s-config-connector/pull/4808)
  filtered out Kubernetes labels that are invalid for Google Cloud in the
  `ComputeForwardingRule` direct controller, ensuring backward compatibility
  after migrating to the direct controller.

---
## 2025-07-14

### Announcement

Config Connector version 1.132.1 is now available.

### Changed

Reconciliation Improvements:

* [SpannerInstance](https://cloud.google.com/config-connector/docs/reference/resource-docs/spanner/spannerinstance)
  + You can opt-in the direct controller by adding the
    `alpha.cnrm.cloud.google.com/reconciler: direct` annotation to the
    `SpannerInstance` resource`.
  + Direct controller is opt-in if using the following fields:
    - `spec.labels`
    - `spec.defaultBackupScheduleType`
    - `spec.edition`
    - `spec.autoscalingConfig`

---
## 2025-06-10

### Announcement

Config Connector version 1.132.0 is now available.

### Feature

New Beta Resources (Direct Reconciler):

* [`SpeechCustomClass`](https://cloud.google.com/config-connector/docs/reference/resource-docs/speech/speechcustomclass)
* [`SpeechPhraseSet`](https://cloud.google.com/config-connector/docs/reference/resource-docs/speech/speechphraseset)
* [`SpeechRecognizer`](https://cloud.google.com/config-connector/docs/reference/resource-docs/speech/speechrecognizer)
* [`VertexAINotebooksInstance`](https://cloud.google.com/config-connector/docs/reference/resource-docs/notebooks/notebookinstance)
* [`VertexAIMetadataStore`](https://cloud.google.com/config-connector/docs/reference/resource-docs/vertexai/vertexaimetadatastore)

### Changed

New Alpha Resources (Direct Reconciler):

* `OrgPolicyPolicy`
* `OrgPolicyCustomConstraint`
* `SpeechRecognizer`
* `StorageAnywhereCache`

### Feature

New Fields:

* [SpannerInstance](https://cloud.google.com/config-connector/docs/reference/resource-docs/spanner/spannerinstance)
  For opt-in direct controller,
  + Added `spec.labels` field.
  + Added `spec.defaultBackupScheduleType` field.
* [SecretManagerSecret](https://cloud.google.com/config-connector/docs/reference/resource-docs/secretmanager/secretmanagersecret)
  For opt-in direct controller,
  + Added `spec.labels` field.

---
