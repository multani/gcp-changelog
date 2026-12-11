# Google SecOps SOAR

## 2026-11-24

### Deprecated

**These SOAR Release Notes are now deprecated. For future updates on new features, changes, and announcements, see [Google SecOps Release Notes](https://docs.cloud.google.com/chronicle/docs/secops/release-notes).**

---
## 2026-11-15

### Announcement

Release 6.3.107 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Publisher Agent Version 2.7.2**

Publisher Agent Version 2.7.2 is now available.

This release includes the following updates and fixes for the Publisher and remote agent:

* **Alert lazy loading for remote actions:** Remote action tasks now support loading case data on demand from the server when alert lazy loading is enabled, reducing task payload sizes.
* **Integration dependency installation fix:** Fixed an issue where installing integrations with multiple interdependent dependency files could fail before all packages finished installing.
* **Remote agent deletion fix:** Fixed directory permissions when running the self-destruction script during remote agent deletion.
* **Publisher stability and security updates:** Improved Publisher resilience and addressed security vulnerabilities.

---
## 2026-11-14

### Announcement

[Release 6.3.106](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#November_08_2026) is now
available for all regions.

---
## 2026-11-08

### Announcement

Release 6.3.106 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

### Feature

**Case activity tagging**

You can now use custom tags for individual activities, comments, tasks, and
actions on the Case Wall, and filter the wall view by those tags. This allows
you to categorize specific observations and filter the timeline to view only the
entries relevant to your investigation or team.

For more information, see [Add a tag to a Case Wall activity](https://docs.cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/define-tags-in-cases-admin#add-activity-tag).

---
## 2026-11-01

### Announcement

Release 6.3.105 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-10-31

### Announcement

[Release 6.3.104](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#October_25_2026) is now
available for all regions.

---
## 2026-10-25

### Announcement

Release 6.3.104 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-10-24

### Announcement

[Release 6.3.103](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#October_18_2026) is now
available for all regions.

---
## 2026-10-18

### Announcement

Release 6.3.103 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

### Feature

**Specify whether to reopen closed cases when the grouping is by Source Grouping Identifier**

You can now specify whether Google SecOps reopens closed cases when grouping alerts by **Source Grouping Identifier**. When the option is enabled and a new alert is received with a source grouping identifier of a case that was previously closed in Google SecOps, then Google SecOps reopens the case. For more information, see [Configure alert grouping](https://docs.cloud.google.com/chronicle/docs/soar/investigate/working-with-alerts/alert-grouping-mechanism-admin).

### Deprecated

**Deprecation of the ListCaseEvents API endpoint**

Effective October 12, 2026, the ListCaseEvents API endpoint is deprecated. You should use the [ListCaseEvidenceData](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1alpha/projects.locations.instances.cases.caseEvidenceDatas/list) API endpoint instead.

---
## 2026-10-17

### Announcement

[Release 6.3.102](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#October_11_2026) is now
available for all regions.

---
## 2026-10-12

### Announcement

The deadline for the migration of SOAR APIs to the Chronicle API has been extended from November 30, 2026
until March 31, 2027.
For more information, refer to [SOAR Migration overview](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-to-gcp)

---
## 2026-10-11

### Announcement

Release 6.3.102 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-10-10

### Announcement

[Release 6.3.101](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#September_27_2026) is now
available for all regions.

---
## 2026-10-04

### Announcement

Release 6.3.101.2 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-10-03

### Announcement

Release 6.3.100.3 is now available for all regions.

---
## 2026-09-27

### Announcement

Release 6.3.101 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-09-26

### Announcement

[Release 6.3.100](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#September_06_2026) is now
available for all regions.

---
## 2026-09-06

### Announcement

Release 6.3.100 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Reaction triggers**

This feature is in preview. Google SecOps now supports reaction triggers. As
post-ingestion triggers, they allow playbooks to automatically fire in response
to real-time case or alert updates during active investigations, such as changes
to the case assignee, case tags, alert priority, or newly added entities.

For more information, see [Use reaction triggers in playbooks](https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/using-reaction-triggers-in-playbooks).

### Feature

**Case playbooks**

This feature is in preview. Google SecOps now supports case playbooks. You can
run playbooks or execute manual actions across an entire case container rather
than individual alerts, consolidating response tasks and reducing redundant
operations during investigations.

For more information, see [Case playbooks overview](https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/case-playbooks).

---
## 2026-09-05

### Announcement

[Release 6.3.99](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#August_30_2026) is now
available for all regions.

---
## 2026-08-30

### Announcement

Release 6.3.99 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-08-29

### Announcement

[Release 6.3.98](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#August_16_2026) is now
available for all regions.

---
## 2026-08-27

### Announcement

**Scheduled maintenance**

SOAR database and infrastructure maintenance is scheduled to take place during
the standard maintenance window on Sunday, August 30. During this window, your
system will experience a brief period of downtime. You don't need to take any
action.

---
## 2026-08-16

### Announcement

Release 6.3.98 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-08-15

### Announcement

[Release 6.3.97](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#August_09_2026) is now
available for all regions.

---
## 2026-08-13

### Announcement

**Scheduled Maintenance**

SOAR database and infrastructure maintenance is scheduled to take place during
the standard maintenance window on Sunday, August 16. During this window, your
system will experience a brief period of downtime. No customer action is
required.

---
## 2026-08-09

### Announcement

Release 6.3.97 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Updated rich-text editor**

Upgraded the rich-text editor across Google SecOps, including the Cases Wall,
Use Case Upload dialog, Report Template dialog, and Dashboard Editor widget.

Key changes include:

* **Simplified typography**: Choose font sizes using semantic options (Small,
  Normal, Large, Huge). Legacy font sizes on existing text are preserved.
* **Streamlined tables**: You can insert or remove entire tables. Formatting
  inside table cells is no longer supported.
* **Toolbar cleanup**: Removed the Cut, Copy, and Paste buttons from the toolbar.
  Standard OS keyboard shortcuts remain supported.
* **Visual alignment**: Improved visual consistency between editor content
  during editing and after submission.

---
## 2026-08-08

### Announcement

[Release 6.3.96](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#August_02_2026) is now
available for all regions.

---
## 2026-08-03

### Announcement

The deadline for Stage 2 of the SOAR migration to Google Cloud has been extended from September 30th to November 30th, 2026.
For more information, refer to the [SOAR migration guide](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-to-gcp).

---
## 2026-08-02

### Announcement

Release 6.3.96 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-08-01

### Announcement

[Release 6.3.95](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#July_26_2026) is now
available for all regions.

---
## 2026-07-26

### Announcement

Release 6.3.95 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-07-25

### Announcement

[Release 6.3.94](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#July_19_2026) is now
available for all regions.

---
## 2026-07-19

### Announcement

Release 6.3.94 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-07-18

### Announcement

[Release 6.3.93](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#July_12_2026) is now
available for all regions.

---
## 2026-07-12

### Announcement

Release 6.3.93 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Publisher Agent Version 2.7.0**

[Publisher Agent Version 2.7.0](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#July_05_2026)
is now available for all regions.

---
## 2026-07-11

### Announcement

[Release 6.3.92](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#July_5_2026) is now
available for all regions.

---
## 2026-07-07

### Feature

**SOAR migration to Google Cloud validation status**

You can now check if the SOAR migration was successful by going to the **SOAR Settings > License Management** page.
After successful completion of Stage 1, it will say **Google.com** after the system version number.
After successful completion of Stage 2 of SOAR permissions to IAM roles, it will say both **Google.com** and **CloudIAM Enabled** after the system version number.

For more information on the migration, see the [SOAR migration guide](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-to-gcp)

---
## 2026-07-05

### Announcement

Release 6.3.92 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Publisher Agent Version 2.7.0**

Publisher Agent Version 2.7.0 is being rolled out to the first phase of regions.

This release includes the following updates for the remote agent:

* **High Availability support:** Adds applicative support for Publisher high
  availability.
* **File transfer support:** You can now upload and download files using
  playbooks and the SDK on agents that have been migrated to the GCOM
  infrastructure.

---
## 2026-07-04

### Announcement

[Release 6.3.91](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#June_28_2026) is now
available for all regions.

---
## 2026-06-28

### Announcement

Release 6.3.91 is being rolled out to the first phase of regions as listed
[here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Announcement

**Remote Agents Version 2.6.7**

Remote Agents Version 2.6.7 is now available. This release contains minor bug
fixes.

---
## 2026-06-27

### Announcement

[Release 6.3.90](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#June_21_2026) is now
available for all regions.

---
## 2026-06-26

### Announcement

**Improved documentation portal navigation**

Finding help is now easier! We've updated the navigation of our documentation portal to be primarily user-centric. Sections have been reorganized and renamed to align with your workflows, providing a logical path through the documentation.

We've also added:

* A [**Support** tab](https://docs.cloud.google.com/chronicle/docs/secops/release-notes) for technical support, changelogs, and release notes
* A [**Use cases** tab](https://docs.cloud.google.com/chronicle/docs/use-cases) for persona-driven CUJs and workflows

**Note:** Content-level modifications are not included in this update and are scheduled for subsequent phases.

---
## 2026-06-23

### Breaking

**Critical Notice: Upcoming reservation of siemAlertId field**

Effective July 5, 2026, the `siemAlertId` field will be strictly reserved for
internal Chronicle SIEM alert IDs.

Starting July 5, the system will automatically overwrite any custom or
user-supplied data passed through this field. This change impacts all ingestion
methods, including the Ingestion API, webhooks, and both first-party and
third-party connectors. If you are currently utilizing a custom field named
`siemAlertId` in any of your alert ingestion configurations, please
migrate to a different field name immediately to prevent data loss.

---
## 2026-06-21

### Announcement

Release 6.3.90 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Announcement

**Scheduled Maintenance**

CloudSQL will undergo a scheduled minor upgrade.

---
## 2026-06-20

### Announcement

[Release 6.3.89](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#June_14_2026) is now available for all regions.

---
## 2026-06-16

### Announcement

**New Documentation changelogs**

Google SecOps is now releasing a monthly changelog to capture major documentation updates.

For more information, refer to [Documentation changelog](https://docs.cloud.google.com/chronicle/docs/changelogs/changelogs).

---
## 2026-06-14

### Announcement

Release 6.3.89 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-06-13

### Announcement

[Release 6.3.88](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#June_07_2026) is now available for all regions.

---
## 2026-06-07

### Announcement

Release 6.3.88 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-06-06

### Announcement

[Release 6.3.87](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#May_31_2026) is now available for all regions.

---
## 2026-05-31

### Announcement

Release 6.3.87 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-05-30

### Announcement

[Release 6.3.86](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#May_24_2026) is now available for all regions.

---
## 2026-05-28

### Feature

**Unified and Upgraded Chronicle API**

[Chronicle API](https://docs.cloud.google.com/chronicle/docs/reference/rest) has been unified with API resources from [legacy SOAR API](https://docs.cloud.google.com/chronicle/docs/soar/reference/working-with-chronicle-soar-apis). This unification provides a more robust, secure, and extensible experience. This upgrade signals API stability and functional completeness, enabling customer and partner adoption for production usage. We recommend that customers and partners use Chronicle API for a more robust, secure, and extensible experience. Learn more about [API Stability](https://google.aip.dev/181).

This update includes the following resources: [Case](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases), [CaseAlert](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.caseAlerts), [CaseStageDefinition](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.caseStageDefinitions), [CaseTagDefinition](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.caseTagDefinitions), [CaseQueueFilter](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.caseQueueFilters), [CaseCloseDefinition](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.caseCloseDefinitions), [ContextProperty](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.caseAlerts.contextProperties), [InvolvedEntity](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.caseAlerts.involvedEntities), [Task](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.tasks), [CaseComment](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.caseComments), [CaseWallRecord](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.caseWallRecords), [ChatMessage](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.chatMessages), [View](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.views), [VisualFamily](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.ontologyRecords.visualFamilies), [ChatMessages.attachment](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.cases.chatMessages.attachments), [ContentPack](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.contentHub.contentPacks), [SocRole](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.socRoles), [EmailTemplate](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.emailTemplates), [DynamicParameter](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.dynamicParameters), [EntitiesBlocklist](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.entitiesBlocklists), [Environment](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.environments), [EnvironmentGroup](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.environmentGroups), [Integration](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations), [Integrationaction](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.actions), [UserNotification](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers.userNotifications), [Integrationactionrevision](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.actions.revisions), [Connector](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.connectors), [ConnectorInstance](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.connectors.connectorInstances), [RemoteAgent](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.remoteAgents), [Connectorlog](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.connectors.connectorInstances.logs), [Connectorrevision](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.connectors.revisions), [IntegrationInstance](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.integrationInstances), [UniqueEntity](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.uniqueEntities), [Integrationsjob](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.jobs), [JobInstance](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.jobs.jobInstances), [JobInstances.log](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.jobs.jobInstances.logs), [Jobs.revision](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.jobs.revisions), [Integrationmanager](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.managers), [Integrationmanagerrevision](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.integrations.managers.revisions), [AlertGroupingRule](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.alertGroupingRules), [Announcement](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.announcements), [Attachment](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers.attachments), [CustomList](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.customLists), [FormDynamicParameter](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.formDynamicParameters), [MarketplaceIntegration](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.marketplaceIntegrations), [ModuleSetting](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.moduleSettings), [SlaDefinition](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.slaDefinitions), [NotificationSetting](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers/getNotificationSettings), [PropertySchemaDefinition](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.propertySchemaDefinitions), [RequestTemplate](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.requestTemplates), [SoarDomain](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.soarDomains), [SoarNetwork](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.soarNetworks), [WorkdeskLink](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers.workdeskLinks), [SystemNotification](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.systemNotifications), [WorkdeskContact](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers.workdeskContacts), [WorkdeskNote](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers.workdeskNotes), [LegacySoarUsers.localization](https://docs.cloud.google.com/chronicle/docs/reference/rest/v1/projects.locations.instances.legacySoarUsers/getLocalization).

For a full list of updated resources and links to the documentation, please see the [Chronicle API documentation](https://docs.cloud.google.com/chronicle/docs/reference/rest).

---
## 2026-05-24

### Feature

**Create and manage calculated fields**

The Calculated Fields feature is now available in Preview. With Calculated Fields, you can dynamically derive new data points within Google Security Operations cases and alerts. By defining logical formulas, you can compute values based on existing system or custom fields. The calculated value is automatically evaluated and stored in a user-selected, pre-existing custom field (labeled **Target Field**) in real time.

For more information, see [Create and manage calculated fields](https://docs.cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/calculated-fields).

### Announcement

Release 6.3.86 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-05-23

### Announcement

[Release 6.3.85](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#May_17_2026) is now available for all regions.

---
## 2026-05-17

### Announcement

Release 6.3.85 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-05-16

### Announcement

[Release 6.3.84](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#May_03_2026) is now available for all regions.

---
## 2026-05-03

### Announcement

Release 6.3.84 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Enhanced "Time to respond" options for multi-choice questions**

Google SecOps now provides more granular control over playbook execution when the "time to respond" for a **MultiChoiceQuestion** step is exceeded. When configuring a multi-choice question, you can now choose to proceed with one of the predefined answer branches or to create a dedicated branch to handle this scenario.

For more information, see [Add a multi-choice question flow](https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/using-flows-in-playbooks#multi-choice).

---
## 2026-05-02

### Announcement

[Release 6.3.83](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#April_12_2026) is now available for all regions.

---
## 2026-04-12

### Announcement

Release 6.3.83 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-04-11

### Announcement

[Release 6.3.82](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#April_05_2026) is now available for all regions.

---
## 2026-04-05

### Announcement

Release 6.3.82 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

### Feature

**Playbook Condition and Multi-Choice Question Flows**

The maximum number of branches supported in Playbook **Conditions** and **Multiple Choice Questions** has been increased from 6 to 20. This allows for more complex branching logic within a single step.

For more information, see [Use flows in playbooks](https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/using-flows-in-playbooks).

---
## 2026-04-04

### Announcement

[Release 6.3.81](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#March_29_2026) is now available for all regions.

---
## 2026-03-29

### Announcement

Release 6.3.81 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-03-28

### Announcement

[Release 6.3.80](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#March_15_2026) is now available for all regions.

---
## 2026-03-17

### Announcement

SOAR Permission Groups migration to Google Cloud IAM is now in General Availability (GA).
You can now leverage Google Cloud IAM for precise, granular feature access, moving away from legacy permission groups.

You can enable it by [migrating](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-to-gcp#permissions-iam) the legacy SOAR permission groups and permissions to Google Cloud IAM through a self-service migration available from January 26, 2026. Please check the [documentation](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-soar-permissions-iam) and [video](https://youtu.be/UBfwcgDvc0s) for full instructions.

This update is available to all customers who have completed [Stage 1](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-to-gcp#migration-stage-1-for-google-secops-unified-customers) of the SOAR migration to Google Cloud.

---
## 2026-03-16

### Announcement

Stage 2 of the SOAR migration to Google Cloud deadline has been extended from June 30th to September 30th, 2026.

---
## 2026-03-15

### Announcement

Release 6.3.80 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-03-14

### Announcement

[Release 6.3.79](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#March_08_2026) is now available for all regions.

---
## 2026-03-08

### Announcement

Release 6.3.79 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-03-07

### Announcement

[Release 6.3.78](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#March_01_2026) is now available for all regions.

---
## 2026-03-01

### Announcement

Release 6.3.78 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-02-28

### Announcement

[Release 6.3.77](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#February_22_2026) is now available for all regions.

---
## 2026-02-22

### Change

**Publisher Agent Version 2.6.4** removes support for **Python 3.7** from the remote agent.

### Announcement

Release 6.3.77 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

---
## 2026-02-21

### Announcement

[Release 6.3.76](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#February_15_2026) is now available for all regions.

---
## 2026-02-15

### Announcement

Release 6.3.76 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-02-14

### Announcement

[Release 6.3.75](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#February_08_2026) is now available for all regions.

---
## 2026-02-08

### Announcement

Release 6.3.75 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2026-02-07

### Announcement

[Release 6.3.74](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#February_01_2026) is now available for all regions.

---
## 2026-02-01

### Change

The **Case Federation** feature is no longer dependent on the **Case Federation** integration in the primary platform.

The primary platform sync job is now disabled. Do not attempt to re-enable it.

For more information, see [Set up case federation access for SOAR](https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/environments/case-federation).

### Announcement

Release 6.3.74 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

---
## 2026-01-31

### Announcement

[Release 6.3.73](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#January_25_2026) is now available for all regions.

---
## 2026-01-26

### Feature

**Timeline View for Alerts**

Visualize alert patterns over time using the new timeline view in the **Alerts** section of the **Cases Overview** tab.

---
## 2026-01-25

### Announcement

**Integration Rollback**

This [Integration Rollback](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#January_18_2026) feature is now in General Availability (GA).

Rollback is not supported for integrations built for Python 2.7 or 3.7. To perform a rollback, a snapshot must have been created during the previous upgrade process.
For more information, see [Roll back response integration version](https://docs.cloud.google.com/chronicle/docs/soar/respond/integrations-setup/version-rollback).

### Feature

**Structured SOAR Python integration logs**

Python integration logging has been upgraded to a structured format to eliminate visibility gaps and ensure comprehensive diagnostic coverage in Google Cloud.  
This upgrade changes how Python logs are interpreted in the GCP Cloud Logging Explorer. Previously, logs were bundled into a single block per execution. Now, every log line is interpreted as a separate entry, allowing for granular filtering, better searchability, and easier debugging of specific events.

**Recommended Actions:**

* **Update Log-Based Alerts:** Ensure alerts triggered by string matches are compatible with individual log entries rather than bundled blocks.
* **Review Automation Scripts:** Test any external scripts or BigQuery exports that parse textPayload against the new granular format.
* **Verify Dashboards:** Custom monitoring dashboards may show an increase in event counts as executions are no longer bundled.

For more information, see [Collect SOAR logs](https://docs.cloud.google.com/chronicle/docs/soar/investigate/collecting-soar-logs).

### Announcement

Release 6.3.73 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

---
## 2026-01-24

### Announcement

[Release 6.3.72](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#January_18_2026) is now available for all regions.

---
## 2026-01-18

### Announcement

Release 6.3.72 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

### Feature

**Integration Rollback**

This feature is currently in Preview.

You can now roll back commercial response integrations to their previously installed version. This action reverts all integration content, including standard code and any custom modifications, to the state of the last installed version. For more information, see [Roll back response integration version](https://docs.cloud.google.com/chronicle/docs/soar/respond/integrations-setup/version-rollback).

---
## 2026-01-17

### Announcement

[Release 6.3.71](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#January_11_2026) is now available for all regions.

---
## 2026-01-11

### Feature

**Custom Transformers and Logical Operators**

This feature is currently in Preview.

Playbook engineers can now extend platform capabilities by creating custom Python-based transformation functions and logical operators as part of Extension Packs directly within the IDE. For more information, see [Custom transformation functions and logical operators](https://docs.cloud.google.com/chronicle/docs/soar/respond/custom-transformers-logical-operators).

### Announcement

Release 6.3.71 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

### Change

**Terminate Playbook capability**

You can now manually terminate a running playbook directly from the Playbook Viewer in the Case Overview. This provides a mechanism to immediately end execution if a loop encounters unwanted or excessive iterations.

### Change

**Increased iteration and step limits for Playbook Loops**

To support larger automation requirements, the maximum number of iterations for a single loop has been increased to 1,000, and the number of supported steps within a loop has been increased to 100.

### Announcement

**Playbook Loops**

This feature is now in General Availability (GA).
For more information, see [Automate tasks with Playbook Loops](https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/playbook-loops).

---
## 2026-01-10

### Announcement

[Release 6.3.70](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#December_14_2025) is now available for all regions.

---
## 2025-12-14

### Announcement

Release 6.3.70 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-12-13

### Announcement

[Release 6.3.69](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#December_07_2025) is now available for all regions.

---
## 2025-12-07

### Announcement

Release 6.3.69 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-12-06

### Announcement

[Release 6.3.68](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#November_16_2025) is now available for all regions.

---
## 2025-11-19

### Feature

**Google Threat Intelligence**: Version 6.0

* The following new action has been added:

  + **Get Related Associations**

### Changed

**Splunk**: Version 59.0

* Refactored the following integration items to use the new API endpoints:

  + **Ping**
  + **Get Host Events**
  + **Splunk Notable Events Connector**
  + **Sync Splunk ES Closed Events**
  + **Sync Splunk ES Comments**

### Changed

**Cofense Triage**: Version 14.0

* Added the ability to filter based on category to the following connector:

  + **Cofense Triage - Reports Connector**

### Changed

**Google Chronicle**: Version 68.0

* Improved error handling in the following jobs:

  + **Google Chronicle Sync Job**
  + **Google Chronicle Alerts Creator Job**

### Changed

**Okta**: Version 11.0

* Updated the pagination processing mechanism in the following actions:

  + **List Users**
  + **Add Group**
  + **Get Group**
  + **List Providers**

### Changed

**SentinelOneV2**: Version 44.0

* Updated the mechanism for fetching agent information in the following actions:

  + **Disconnect Agent From Network**
  + **Enrich Endpoint**
  + **Get Agent Status**
  + **Get Application List For Endpoint**
  + **Get Events For Endpoint Hours Back**
  + **Initiate Full Scan**
  + **Move Agents**
  + **Reconnect Agent To The Network**

---
## 2025-11-16

### Announcement

Release 6.3.68 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

### Feature

**Change views per alert**

The **Alert Overview** page now includes a new option to select a specific view for each alert. If several playbooks have run on an alert, and those playbooks have customized views, you can now select and display any of those customized views for that alert.

---
## 2025-11-15

### Announcement

[Release 6.3.67](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#November_09_2025) is now available for all regions.

---
## 2025-11-12

### Feature

New **Azure Monitor** integration

### Feature

**Siemplify**: Version 95.0

* The following new action has been added:

  + **Get Case Alerts**

### Changed

**CrowdStrike Falcon**: Version 69.0

* Refactored the pagination and filtering mechanism in the following actions:

  + **List Uploaded IOCs**
  + **List Hosts**
* Added support for wildcards to `File Paths to Scan` in the following action:

  + **On-Demand Scan**

### Changed

**Cybereason**: Version 21.0

* **Integration**: Added ability to provide a CA Certificate file as part of the
  configuration.

### Changed

**Google Chronicle**: Version 67.0

* Updated curated detections processing logic in the following action:

  + **Get Detection Details**

### Changed

The following integrations are now GUS recommended:

* **CrowdStrike Falcon**: Version 69.0
* **Wiz**: Version .0
* **Fortigate**: Version 16.0

### Changed

Updated the dependency files in the following integrations:

* **Microsoft Graph Mail**: Version 33.0
* **Microsoft Graph Mail Delegated**: Version 10.0

### Changed

Updated action definitions to meet the new requirements of IDE in the following
integrations:

Updated Integrations (45)

* **Active Directory**: Version 38.0
* **AlienVault USM Appliance**: Version 22.0
* **AlienVault USM Anywhere**: Version 32.0
* **Area1**: Version 6.0
* **BulkWhoIs**: Version 16.0
* **CA Service Desk Manager**: Version 23.0
* **Carbon Black Response**: Version 35.0
* **Case Federation**: Version 6.0
* **ConnectWise**: Version 19.0
* **CSV**: Version 36.0
* **DeepSight**: Version 9.0
* **DomainTools**: Version 9.0
* **Email V2**: Version 36.0
* **Endgame**: Version 11.0
* **Exchange**: Version 116.0
* **F5 Big IQ**: Version 6.0
* **FileOperation**: Version 12.0
* **HTTP**: Version 12.0
* **IntSights**: Version 23.0
* **Jira**: Version 49.0
* **JuniperVSRX**: Version 8.0
* **McAfee EPO**: Version 17.0
* **McAfee NSM**: Version 8.0
* **Microsoft Graph Security**: Version 23.0
* **MSSQL**: Version 17.0
* **Palo Alto Next Gen Firewall**: Version 26.0
* **PhishRod**: Version 4.0
* **RSA NetWitness**: Version 17.0
* **Runners**: Version 5.0
* **Salesforce**: Version 12.0
* **SCC Enterprise**: Version 18.0
* **ServiceNow**: Version 59.0
* **Siemplify**: Version 95.0
* **SSH**: Version 18.0
* **Symantec Endpoint Protection**: Version 18.0
* **Symantec Endpoint Protection 12**: Version 13.0
* **Symantec ICDX**: Version 7.0
* **Tenable Security Center**: Version 18.0
* **Twilio**: Version 14.0
* **VSphere**: Version 8.0
* **VirusTotal**: Version 40.0
* **WildFire**: Version 8.0
* **WMI**: Version 10.0
* **XForce**: Version .0
* **Zabbix**: Version 14.0
* **Zendesk**: Version 10.0

### Changed

**Google Security Command Center**: Version 14.0

* Added the ability to ingest Toxic Combinations and Chokepoints in the
  following connector:

  + **Google Security Command Center - Findings Connector**

---
## 2025-11-09

### Announcement

Release 6.3.67 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-11-08

### Announcement

[Release 6.3.66](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#November_02_2025) is now available for all regions.

---
## 2025-11-05

### Feature

**SentinelOneV2**: Version 43.0

* The following new action has been added:

  + **Get Site Agents**

### Changed

**FortiAnalyzer**: Version 8.0

* Updated search processing logic in the following action:

  + **Search Logs**

### Changed

**Freshworks Freshservice**: Version 15.0

* Added the ability to provide a department in the integration configuration for
  the following action:

  + **Create Ticket**

### Changed

**Microsoft Teams**: Version 31.0

* **Integration**: Updated the integration's action definitions to meet the new
  requirements of the IDE.

### Feature

**Palo Alto XDR**: Version 20.0

* The following new action has been added:

  + **Scan Endpoint**

### Changed

**AWS Identity and Access Management**: Version 7.0

* Refactored the following actions:

  + **Create User**
  + **Create Group**
  + **Create Policy**
  + **List Users**
  + **List Groups**
  + **List Policies**

---
## 2025-11-02

### Announcement

Release 6.3.66 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-11-01

### Announcement

[Release 6.3.65](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#October_26_2025) is now available for all regions.

---
## 2025-10-29

### Changed

**Palo Alto Cortex XDR**: Version 19.0

* Updated incident processing logic in the following action:

  + **Get Incident Details**
* Added new filtering options, the ability to create a SecOps alert for every
  Palo Alto XDR alert, and the ability to track updates to an incident in the
  following connector:

  + **Palo Alto Cortex XDR Connector**

### Changed

**Tanium**: Version 15.0

* (REGRESSIVE) Updated JSON result to return data for multiple columns in the
  following action:

  + **Get Question Results**

### Changed

**ZScaler**: Version 10.0

* Added support for domain entity type in the following actions:

  + **Add to Whitelist**
  + **Lookup Entity**

### Changed

**Microsoft Graph Mail Delegated**: Version 9.0

* Updated the file management logic in the following action:

  + **Download Attachments from Email**

### Changed

**CSV**: Version 35.0

* Updated file path processing logic in the following connector:

  + **CSV Connector**

### Changed

**Exchange**: Version 115.0

* Updated the file management logic in the following action:

  + **Download Attachments**

### Changed

**Microsoft Graph Mail**: Version 32.0

* Updated the file management logic in the following action:

  + **Download Attachments from Email**

### Changed

**CrowdStrike Falcon**: Version 68.0

* Update the following action to check if there is an existing identical running
  scan for a provided hostname before creating a new one:

  + **On-Demand Scan**

---
## 2025-10-26

### Feature

**Delete high-load environments**

You can now easily delete environments with heavy loads directly from the platform.

### Announcement

Release 6.3.65 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

---
## 2025-10-25

### Announcement

[Release 6.3.64](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#October_19_2025) is now available for all regions.

---
## 2025-10-22

### Changed

**CrowdStrike Falcon**: Version 67.0

* Fixed a bug where the Contains filter would fail to find hosts when the
  `Max Hosts To Return` limit was applied in the following action:

  + **List Host**

### Feature

**SentinelOneV2**: Version 42.0

* The following new actions have been added:

  + **Create Device Control Rule**
  + **Delete Device Control Rule**
  + **Update Device Control Rule**

### Changed

**CSV**: Version 34.0

* Fixed a bug that caused inconsistent column order for the same JSON input by
  stabilizing the order based on the keys of the first object in the list in the
  following action:

  + **Save Json to CSV**

### Changed

**DomainTools**: Version 8.0

* Extended capabilities in the following action:

  + **Get Domain Risk**
* Added support for the domain entity type in the following actions:

  + **Get Domain Profile**
  + **Get Domain Risk**
  + **Reverse Domain**

---
## 2025-10-19

### Announcement

Release 6.3.64 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-10-18

### Announcement

[Release 6.3.63](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#October_05_2025) is now available for all regions.

---
## 2025-10-15

### Changed

**Microsoft Teams**: Version 30.0

* **Integration**: Fixed an issue with the special characters in the query
  parameters.

### Changed

**Okta**: Version 10.0

* Updated the pagination processing mechanism in the following actions:

  + **List Users**
  + **Add Group**
  + **Get Group**
  + **List Providers**

### Changed

**CrowdStrike Falcon**: Version 66.0

* Updated entity processing logic in the following actions:

  + **Contain Endpoint**
  + **Download File**
  + **Execute Command**
  + **Get Host Information**
  + **Lift Contained Endpoint**
  + **List Host Vulnerabilities**
  + **On-Demand Scan**
  + **Run Script**

### Changed

**Azure Active Directory**: Version 19.0

* Improved performance by implementing a direct API filter query for group name
  searches, which avoids fetching all groups and significantly reduces execution
  time in large-group environments, in the following action:

  + **List Members in Group**

### Changed

Updated dependencies in the following integrations:

* **Microsoft Teams**: Version 30.0
* **Microsoft Graph Mail Delegated**: Version 8.0
* **Exchange**: Version 114.0
* **Case Federation**: Version 5.0
* **Azure Security Center**: Version 12.0

### Changed

**UrlScan.io**: Version 26.0

* Added ability to scan domains and IPs in the following action:

  + **URL Check**

### Changed

**ThreatQ**: Version 15.0

* Updated the API request payload to align with a change in the ThreatQ API in
  the following actions:

  + **Enrich IP**
  + **Enrich URL**
  + **Enrich Email**
  + **Enrich Hash**
  + **Enrich CVE**

### Feature

**CrowdStrike Falcon**: Version 66.0

* The following new action has been added:

  + **Get Alert Details**

---
## 2025-10-09

### Changed

**Google Workspace**: Version 22.0

* Updated the action description to reflect that the action deletes the
  extension from the blocklist rather than deleting the extension from the
  organizational unit in the following action:

  + **Delete Extension**

### Changed

**Google Chronicle**: Version 66.0

* Updated processing of reference list rows in the following action:

  + **Get Reference Lists**

### Changed

**Google Threat Intelligence**: Version 5.0

* Added ability to filter by issue name in the following connector:

  + **Google Threat Intelligence - ASM Issues Connector**
* Added ability to filter events in the following connector:

  + **Google Threat Intelligence - DTM Alerts Connector**

### Changed

**Microsoft Teams**: Version 29.0

* Refactored action logic in the following actions:

  + **Get Authorization**
  + **Generate Token**

---
## 2025-10-05

### Announcement

Release 6.3.63 is being rolled out to the first phase of regions as listed [here](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-10-04

### Announcement

[Release 6.3.62](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#September_28_2025) is now available for all regions.

---
## 2025-09-28

### Announcement

Release 6.3.62 is being rolled out to the first phase of regions, as outlined in our [Google SecOps release plan](https://docs.cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following changes:

### Feature

**Podman support for Remote Agents**

You can now install a Remote Agent using Podman. This new functionality provides a streamlined deployment workflow—a lightweight alternative to existing installation methods.

For more information, see [Deploy an agent with Podman](https://docs.cloud.google.com/chronicle/docs/soar/working-with-remote-agents/deploy-agent-with-podman).

### Feature

**Deploy an agent with Debian**

You can now install a Remote Agent using Debian. This new functionality provides a streamlined deployment workflow—an alternative to existing installation methods.

For more information, see [Deploy an agent with Debian](https://docs.cloud.google.com/chronicle/docs/soar/working-with-remote-agents/create-agent-with-installer-on-debian).

### Announcement

Remote Agent, Release 2.5.0 contains the following changes:

### Changed

**Increased Alert Trimming limit for Remote Agent**

The default setting for Alert Trimming has been increased to 25 MB.

### Changed

**Publisher Connector package size limit enforced**

The maximum allowed size for a Publisher's Connector Package is now limited to 25 MB.

---
## 2025-09-27

### Announcement

[Release 6.3.61](https://docs.cloud.google.com/chronicle/docs/soar/release-notes#September_16_2025) is now available for all regions.

---
## 2025-09-25

### Feature

New **Apache Kafka** integration

### Feature

**Microsoft Azure Sentinel**: Version 57.0

* The following new job has been added:

  + **Sync Incidents**

### Changed

**Any.Run**: Version 8.0

* Updated the available privacy settings in the following actions:

  + **Analyze URL**
  + **Analyze File URL**
  + **Analyze File**

### Changed

**CrowdStrike Falcon**: Version 64.0

* Updated timeout handling in the following connector:

  + **Crowdstrike Falcon - Streaming Events Connector**
* **Integration**: Updated authentication to support multi-tenancy execution.

### Changed

**Google Workspace**: Version 21.0

* Expanded capabilities of the following action:

  + **List OU Of Account**
* Updated processing of the organization unit inside the following actions:

  + **Block Extension**
  + **Delete Extension**
  + **List OU Of Account**

### Changed

**Orca Security**: Version 12.0

* **Integration**: (REGRESSIVE) Updated to support the latest API version.

  Ontology has been updated. Overwrite current ontology mapping to align
  with the new API alert structure.

### Changed

**Google Chronicle**: Version 65.0

* Updated the filtering mechanism of the following action:

  + **Get Data Tables**

---
## 2025-09-17

### Feature

**SentinelOneV2**: Version 41.0

* The following new action has been added:

  + **Update Alert**
* The following new connector has been added:

  + **SentinelOne - Alert Connector**
* A new predefined widget has been added to the following action:

  + **Update Alert**

### Feature

**Google Threat Intelligence**: Version 4.0

* The following new action has been added:

  + **Set DTM Alert Analysis**

### Feature

**Palo Alto Cortex XDR**: Version 18.0

* The following new actions have been added:

  + **Add Comment To Incident**
  + **Execute XQL Search**
  + **Get Incident Details**

### Changed

**Google Threat Intelligence**: Version 4.0

* Updated the processing of the threat actor entity in the following action:

  + **Enrich Entities**
* Updated the predefined widget in the following actions:

  (REGRESSIVE) The widget now works with GTI information. To see the changes, the widget must be re-added to the existing views in playbooks.

  + **Enrich Entities**
  + **Enrich IOCs**
* Added JSON samples to the following action:

  + **Enrich Entities**

### Changed

**Trend Vision One**: Version 6.0

* Added support for Agent UUID in the following actions:

  + **Enrich Entities**
  + **Execute Custom Script**
  + **Isolate Endpoint**
  + **Unisolate Endpoint**

### Changed

**Splunk**: Version 58.0

* Updated the alert processing logic in the following connector:

  + **Splunk ES - Notable Events Connector**

### Changed

**Jira**: Version 48.0

* **Integration**: Updated the SDK version.

### Changed

Added the ability to modify the `API Root` and `Login API Root` in the following integrations:

* **Azure Active Directory**: Version 18.0
* **Azure AD Identity Protection**: Version 7.0
* **Microsoft Teams**: Version 28.0

### Changed

**Vertex AI**: Version 4.0

* **Integration**: Increased the default timeout for API requests.

### Changed

**Microsoft Azure Sentinel**: Version 56.0

* Updated mapping for the `ScheduledAlert` event types in the following connector:

  + **Microsoft Azure Sentinel Incident Connector v2**

---
## 2025-09-16

### Announcement

**Migrate SOAR to Google Cloud**

All customers and partners are being migrated from SOAR to Google Cloud. For more information, see [SOAR migration overview](https://cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-to-gcp) and [FAQ](https://cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-soar-faq).

### Announcement

Release 6.3.61 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-09-15

### Announcement

[Release 6.3.60](https://cloud.google.com/chronicle/docs/soar/release-notes#September_07_2025) is now available for all regions.

---
## 2025-09-07

### Announcement

Release 6.3.61 is being rolled out to the first phase of regions, as outlined in our [Google SecOps release plan](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following features:

### Feature

**Advanced job scheduling**

The job scheduling functionality has been enhanced with advanced options. This functionality provides more precise control and flexible, calendar-like scheduling for your scripts.

For more information, see [Configure a new job with advanced scheduling](https://cloud.google.com/chronicle/docs/soar/respond/jobs-scheduler/writing-jobs#advanced-scheduling).

### Feature

**Use custom fields in the Close Case dialog**

Administrators can now add custom fields to the **Close Case** dialog. This new functionality provides a more streamlined workflow and replaces the **Dynamic Fields** feature.

For more information, see [Use custom fields in the Close Case dialog](https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/custom-fields-in-case-closure).

---
## 2025-09-06

### Announcement

[Release 6.3.60](https://cloud.google.com/chronicle/docs/soar/release-notes#August_31_2025) is now available for all regions.

---
## 2025-09-03

### Changed

**Google Threat Intelligence**: Version 3.0

* Extended supported filters in the following connector:

  + **Google Threat Intelligence - ASM Issues Connector**

---
## 2025-08-31

### Announcement

Release 6.3.60 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-08-30

### Announcement

[Release 6.3.59](https://cloud.google.com/chronicle/docs/soar/release-notes#August_23_2025) is now available for all regions.

---
## 2025-08-27

### Feature

**Google Workspace**: Version 20.0

* The following new actions have been added:

  + **Block Extension**
  + **Delete Extension**
  + **Get Extension Details**
  + **Get Host Browser Details**
  + **Search User Activity Events**

### Changed

**Google Threat Intelligence**: Version 3.0

* **Integration:** Updated authentication flow.

---
## 2025-08-23

### Announcement

Release 6.3.59 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-08-22

### Announcement

[Release 6.3.58](https://cloud.google.com/chronicle/docs/soar/release-notes#August_17_2025) is now available for all regions.

---
## 2025-08-17

### Announcement

Release 6.3.58 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-08-16

### Announcement

[Release 6.3.57](https://cloud.google.com/chronicle/docs/soar/release-notes#August_10_2025) is now available for all regions.

---
## 2025-08-10

### Announcement

Release 6.3.57 is being rolled out to the first phase of regions, as outlined in our [Google SecOps release plan](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following features:

### Feature

**Expression Builder enhancements**

The **Expression Builder** has been enhanced with a new set of pre-built filters to help streamline query creation.

We've improved the information within the platform for all filters, both new and existing. The supporting documentation provides clearer descriptions and practical examples for each transformer, making it easier to understand their purpose and syntax.

For details, see [Use the Expression Builder](https://cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/using-the-expression-builder).

### Feature

**Remote agent notifications**

Agent notifications will alert you to new remote agent version releases and agent downtime based on your permissions and associated environments. Agent notifications are now enabled by default. You can opt out of these notifications at any time from your user preferences.

For details, see [Agent notifications](https://cloud.google.com/chronicle/docs/soar/working-with-remote-agents/what-is-a-remote-agent#agent-notifications).

---
## 2025-08-09

### Announcement

[Release 6.3.56](https://cloud.google.com/chronicle/docs/soar/release-notes#August_3_2025) is now available for all regions.

---
## 2025-08-03

### Announcement

Release 6.3.56 is rolling out to the first phase of regions, as outlined in our [Google SecOps release plan](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release includes the following features:

### Feature

**Automated retries for failed playbook actions**

This feature is in Preview.

Playbook functionality now supports automatic retries for individual actions that encounter temporary issues, such as network outages, API rate limits, or service unavailability. You can define the number of retry attempts and the intervals between retries directly at the step level within playbooks.

For more information on configuring and using action retries, see [Configure action retries in playbooks](https://cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/retry-actions).

### Feature

**Custom Fields Form widget is now supported in Playbook View**

The **Custom Fields Form** widget is now supported in Playbook View.

---
## 2025-08-02

### Announcement

[Release 6.3.55](https://cloud.google.com/chronicle/docs/soar/release-notes#July_27_2025) is now available for all regions.

---
## 2025-07-27

### Announcement

Release 6.3.55 is being rolled out to the first phase of regions, as outlined in our [Google SecOps release plan](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following features:

### Feature

**Automate tasks with Playbook Loops**

This feature is in Preview.

Playbook functionality has been enhanced to include **Playbook Loops**. This feature update lets playbooks iterate over lists or entities, performing one or more actions for each item. It streamlines automation by eliminating the need for duplicated steps or custom actions when processing multiple items. You can configure Playbook Loops directly within a playbook or inside a playbook block.

For setup instructions and use case examples , see [Automate tasks with Playbook Loops](https://cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/playbook-loops).

### Feature

**Playbook Simulator enhancements for loops**

The Playbook Simulator now supports visualization and debugging of playbooks that contain loops. This lets you clearly see and navigate through each loop iteration within the simulator viewer.

Additionally, the step display order has been updated to show actions from top to bottom (oldest at the top, newest at the bottom), with automatic scrolling to the most recent activity.

For more details, see [Loops in the Playbook Simulator](https://cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/playbook-loops#loops-in-the-playbook-simulator).

---
## 2025-07-26

### Announcement

[Release 6.3.54](https://cloud.google.com/chronicle/docs/soar/release-notes#July_20_2025) is now available for all regions.

---
## 2025-07-20

### Announcement

Release 6.3.54 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-07-19

### Announcement

[Release 6.3.53](https://cloud.google.com/chronicle/docs/soar/release-notes#July_13_2025) is now available for all regions.

---
## 2025-07-13

### Announcement

Release 6.3.53 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-07-12

### Announcement

[Release 6.3.52](https://cloud.google.com/chronicle/docs/soar/release-notes#July_06_2025) is now available for all regions.

---
## 2025-07-06

### Announcement

Release 6.3.52 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following feature:

### Feature

**Share Case Queue Filters**

You can now share case queue filters with other users. These filters can be saved with specific criteria, such as assignee roles, and shared with individual users, SOC roles, or all users in your organization for quick access.

For more information, see [Apply and save filters](https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/apply-and-save-filters).

---
## 2025-07-05

### Announcement

[Release 6.3.51](https://cloud.google.com/chronicle/docs/soar/release-notes#June_29_2025) is now available for all regions.

---
## 2025-06-29

### Announcement

Release 6.3.51 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains the following change.

### Changed

**Bulk Playbook Duplication Behavior Updated**

When duplicating playbooks in bulk, the original selection is now preserved. Newly created copies are no longer automatically selected in the platform.

---
## 2025-06-28

### Announcement

[Release 6.3.50](https://cloud.google.com/chronicle/docs/soar/release-notes#June_22_2025) is now available for all regions.

---
## 2025-06-22

### Announcement

Release 6.3.50 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/overview-and-introduction/soar-gradual-release).

This release contains internal and customer bug fixes.

---
## 2025-06-21

### Announcement

[Release 6.3.49](https://cloud.google.com/chronicle/docs/soar/release-notes#June_14_2025) is now available for all regions.

---
## 2025-06-14

### Announcement

Release 6.3.49 is being rolled out to the first phase of regions as listed [here](https://cloud.google.com/chronicle/docs/soar/release-notes#March_03_2025).

This release contains internal and customer bug fixes.

---
## 2025-06-13

### Announcement

[Release 6.3.48](https://cloud.google.com/chronicle/docs/soar/release-notes#June_07_2025) is now available for all regions.

---
## 2025-06-08

### Announcement

[Release 6.3.47](https://cloud.google.com/chronicle/docs/soar/release-notes#May_24_2025) is now available for all regions.

---
## 2025-06-07

### Announcement

Release 6.3.48 is being rolled out to the first phase of regions.

### Feature

**Playbook Permissions: Support for API Key Roles**

The platform has been updated to extend playbook permissions to also support the SOC Roles associated with API keys, in addition to the user SOC Roles.

This enhancement affects how integrations using API keys interact with playbooks that have specific permission configurations. For example, GitSync now uses this capability to synchronize playbooks with restricted permissions.

For more information on how playbook permissions work with users and API keys, see [Playbook permissions](http://cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/playbook-permissions).

For specific instructions on configuring GitSync with restricted playbooks, see [GitSync - Work with playbook permissions](https://cloud.google.com/chronicle/docs/soar/marketplace/power-ups/gitsync#work-with-playbook-permissions).

### Feature

**Advanced Reports: Case Custom Fields**

Advanced Reports (Looker) has been enhanced to include support for custom fields created for Cases.

This enhancement allows users to leverage organization-specific data captured in custom fields to gain deeper insights and create tailored visualizations within Looker reports. Specific LookML formulas and filtering guidance are now available.

For more information on how to use custom fields in Advanced Reports, see [Use Custom Fields in Advanced Reports](https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/adding-custom-fields#use-custom-fields-in-advanced-reports).

---
