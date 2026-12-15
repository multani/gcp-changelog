# Identity and Access Management

## 2026-12-14

### Feature

When you use extended session length for Workforce Identity Federation, you can
define the attribute sync interval to configure how often user attributes are
synced from your OIDC workforce identity provider. For more information, see
[Configure the attribute sync interval](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation#configure-attribute-sync-interval).

---
## 2026-12-08

### Change

The following Privileged Access Manager features
([Preview](https://cloud.google.com/products#product-launch-stages)) no longer
require the Security Command Center Premium or Enterprise tier:

* [Multi-level and multi-party approvals](https://docs.cloud.google.com/iam/docs/pam-overview#mp-approvals)
* [Scope customization](https://docs.cloud.google.com/iam/docs/pam-overview#customize-scope)

For more information, see
[Privileged Access Manager overview](https://docs.cloud.google.com/iam/docs/pam-overview).

### Feature

Regional and multi-regional endpoints for Agent Identity and its auth
manager
(`agentidentity.LOCATION.rep.googleapis.com` and
`agentidentitycredentials.LOCATION.rep.googleapis.com`)
are
[generally available](https://cloud.google.com/products#product-launch-stages)
in supported US regions and in the `us` and `eu` multi-regions.

You can meet data residency and data sovereignty requirements by using regional
and multi-regional endpoints. These endpoints let you route traffic, such as
auth provider management, credential retrieval, and 3-legged OAuth callbacks,
directly to resources in a specific location.

For more information, see [Configure regional and multi-regional endpoints for
Agent Identity](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints) and
[Agent Identity locations](https://docs.cloud.google.com/iam/docs/agent-identity-locations).

---
## 2026-11-23

### Feature

Authenticating agents on Google Cloud to external services and workloads hosted
on Cloud Run or Google Kubernetes Engine (GKE) by using an agent's own
identity is
[generally available](https://cloud.google.com/products#product-launch-stages).
Agent Identity issues OpenID Connect (OIDC) ID tokens that external
APIs, third-party cloud platforms, and on-premises backends can verify through
public Security Token Service discovery and JSON Web Key Set (JWKS) endpoints.

For more information, see
[Authenticate to external services using an agent's own identity](https://docs.cloud.google.com/iam/docs/auth-agent-own-identity-external).

---
## 2026-11-16

### Feature

Using System for Cross-domain Identity Management (SCIM) data as the source for
both user and group claims (`enabled-for-users-groups` mode) in
Workforce Identity Federation is
[generally available](https://cloud.google.com/products#product-launch-stages)
for Gemini Enterprise and Looker across web sign-in and OAuth
sign-in workflows.

For more information, see the following documentation:

* [SCIM provisioning for Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim)
* [Configure SCIM with Microsoft Entra ID](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra)
* [Configure SCIM with Okta](https://docs.cloud.google.com/iam/docs/configure-scim-okta)
* [Troubleshoot SCIM provisioning and synchronization](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-signin-users-groups-fail)

---
## 2026-10-29

### Feature

The Admin (`roles/admin`), Writer (`roles/writer`), and Reader (`roles/reader`)
basic roles are generally available
([GA](https://cloud.google.com/products#product-launch-stages)). For more
information, see [Basic roles](https://docs.cloud.google.com/iam/docs/roles-overview#basic).

The legacy basic roles—Owner (`roles/owner`), Editor (`roles/editor`), and
Viewer (`roles/viewer`)—are still available for use and are being
actively maintained. However, if you need to grant a basic role, we recommend
granting the Admin, Writer, or Reader role instead of a legacy basic role.
This is because the newer roles support additional features, such as the use of
[IAM Conditions](https://docs.cloud.google.com/iam/docs/conditions-overview).

---
## 2026-10-06

### Feature

Revoking active sessions and short-lived credentials for Workforce Identity
Federation users (principals) across all clients is
[generally available](https://cloud.google.com/products#product-launch-stages).
You can revoke workforce user sessions by using the gcloud CLI or the REST API.

For more information, see
[Revoke Workforce Identity Federation user sessions](https://docs.cloud.google.com/iam/docs/workforce-revoke-sessions).

---
## 2026-09-21

### Feature

You can use System for Cross-domain Identity Management (SCIM) data as the
source for both user and group claims in the OAuth sign-in workflows for Looker.
You can also use Extended Session Length (ESL) when using SCIM.

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see the following:

* [SCIM provisioning for Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim)
* [Configure SCIM with Microsoft Entra ID](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra)
* [Configure SCIM with Okta](https://docs.cloud.google.com/iam/docs/configure-scim-okta)
* [Troubleshoot SCIM provisioning and synchronization](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-signin-users-groups-fail)

---
## 2026-09-16

### Feature

The Cloud OAuth API (`cloudoauth.googleapis.com`) is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

The Cloud OAuth API provides dedicated OAuth 2.0 and OpenID Connect (OIDC)
token exchange and authentication endpoints for Workforce Identity Federation
integrations. Applications can use the Cloud OAuth API to exchange external
credentials, authorization codes, or refresh tokens for Google Cloud
access tokens, or to retrieve authenticated user profile claims and enterprise
group memberships.

For more information, see the following documentation:

* [Cloud OAuth API overview](https://docs.cloud.google.com/iam/docs/cloud-oauth-api-overview)
* [Exchange tokens with the Cloud OAuth API](https://docs.cloud.google.com/iam/docs/cloud-oauth-exchange-tokens)
* [Retrieve user info with the Cloud OAuth API](https://docs.cloud.google.com/iam/docs/cloud-oauth-userinfo)
* [Retrieve enterprise groups with the Cloud OAuth API](https://docs.cloud.google.com/iam/docs/cloud-oauth-groups)

---
## 2026-09-10

### Feature

The Identity and Access Management (IAM) Model Context Protocol
(MCP) server is [generally
available](https://cloud.google.com/products#product-launch-stages). You can
connect to the IAM remote MCP server from AI applications to
inspect and manage custom roles and deny policies across your resources.

For more information, see the following documentation:

* [Use the IAM remote MCP server](https://docs.cloud.google.com/iam/docs/use-iam-mcp)
* [IAM MCP reference](https://docs.cloud.google.com/iam/docs/reference/mcp)

---
## 2026-09-09

### Feature

You can get IAM role suggestions from Gemini
programmatically by using the Policy Assist API
([Preview](https://cloud.google.com/products#product-launch-stages)).

For more information, see the following documentation:

* [Get predefined role suggestions with Gemini assistance](https://docs.cloud.google.com/iam/docs/role-picker-gemini)
* [Policy Assist REST reference](https://docs.cloud.google.com/policy-intelligence/docs/reference/policyassist/rest)

---
## 2026-08-22

### Feature

The Agent Identity auth manager and the Agent Identity APIs
(`agentidentity.googleapis.com` and `agentidentitycredentials.googleapis.com`)
are [generally available](https://cloud.google.com/products#product-launch-stages).

Agent Identity auth manager provides a centralized credentials vault and
authentication broker that simplifies outbound tool authentication for 3-legged
OAuth, 2-legged OAuth, and API keys. The Agent Identity APIs replace the legacy
IAM Connectors API (`iamconnectors.googleapis.com`) for managing auth providers
and agent identities.

For more information, see the following documentation:

* [Agent Identity auth manager overview](https://docs.cloud.google.com/iam/docs/auth-manager-overview)
* [Manage Agent Identity auth providers](https://docs.cloud.google.com/iam/docs/manage-auth-providers-v2)
* [Agent Identity overview](https://docs.cloud.google.com/iam/docs/agent-identity-overview)
* [Agent Identity locations](https://docs.cloud.google.com/iam/docs/agent-identity-locations)

---
## 2026-08-14

### Feature

You can use custom constraints with Organization Policy to provide more
granular control over specific fields for Agent Identity resources, such as
`agentidentity.googleapis.com/AuthProvider`. For more information, see
[Use custom organization policies for Agent Identity](https://docs.cloud.google.com/iam/docs/agent-identity-custom-constraints).
This feature is in
[GA](https://cloud.google.com/products#product-launch-stages).

### Feature

Agent Identity VPC Service Controls (VPC Service Controls) integration is [generally available](https://cloud.google.com/products#product-launch-stages).
You can add the Agent Identity API (`agentidentity.googleapis.com`) and Agent Identity Credentials API (`agentidentitycredentials.googleapis.com`) to a service perimeter and specify agent identities in ingress and egress rules.

For more information, see [Agent Identity overview](https://docs.cloud.google.com/iam/docs/agent-identity-overview).

---
## 2026-08-12

### Change

The workflow for creating workforce identity pool providers in the
Google Cloud console changed. After submitting the initial provider configuration,
the console directs you to a centralized page to configure provider attributes,
including attribute mappings, attribute conditions, and extra attributes.

For more information, see
[Manage workforce identity pools and providers](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers).

---
## 2026-08-03

### Feature

Organization Policy Service custom constraints are available for
Privileged Access Manager (PAM). You can use custom constraints to restrict how users create
and modify entitlements and grants. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Use custom organization policies for
Privileged Access Manager](https://docs.cloud.google.com/iam/docs/pam-custom-constraints).

---
## 2026-07-27

### Feature

Managed workload identities for Compute Engine are
[generally available](https://cloud.google.com/products#product-launch-stages).

For more information, see [Configure managed workload identity authentication for Compute Engine](https://docs.cloud.google.com/iam/docs/create-managed-workload-identities).

---
## 2026-06-18

### Feature

The Agent Identity API (`agentidentity.googleapis.com`) is
available in [Preview](https://cloud.google.com/products#product-launch-stages).
This new API replaces the legacy IAM Connectors API
(`iamconnectors.googleapis.com`) for managing auth providers and agent
identities.

During the preview migration period, both APIs operate side-by-side. Existing
auth providers are automatically mirrored to the new V2 resource hierarchy
(`authProviders/`), allowing you to migrate your IAM policies,
agent code, and client applications without downtime.

---
## 2026-06-15

### Feature

You can use the error ID provided in permission error messages to help
troubleshoot access. Error IDs provide context for the error, including the
principal, resource, permission, and supported IAM conditions.
This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see
[Permission error messages](https://docs.cloud.google.com/iam/docs/permission-error-messages).

---
## 2026-05-08

### Feature

You can use the IAM recommender to remediate excessive
permissions for Google groups by transitioning from permanent role
bindings to temporary, on-demand entitlements in Privileged Access Manager (PAM). This
feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

To learn how to remediate excessive permissions, see [Remediate excessive
permissions with Privileged Access Manager](https://docs.cloud.google.com/iam/docs/pam-remediate-iam-recommendations).

---
## 2026-04-22

### Feature

Privileged Access Manager supports [agent identities](https://docs.cloud.google.com/iam/docs/principal-identifiers#v1)
as grant requesters and approvers.

This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Privileged Access Manager overview](https://docs.cloud.google.com/iam/docs/pam-overview#supported-identities).

### Feature

**Agent Identity auth manager** is available in [preview](https://cloud.google.com/products#product-launch-stages).
You can use Agent Identity auth manager to help securely authenticate your agents
to third-party services using 3-legged OAuth, 2-legged OAuth, or API keys.

For more information, see [Agent Identity auth manager](https://docs.cloud.google.com/iam/docs/agent-identity-overview#agent-auth-manager).

### Feature

**Agent Identity** is generally available ([GA](https://cloud.google.com/products#product-launch-stages)). Agent Identity provides a strongly
attested, cryptographic identity for each agent that is tied to the lifecycle of
the resource hosting the agent.

For more information, see [Agent Identity overview](https://docs.cloud.google.com/iam/docs/agent-identity-overview).

---
## 2026-04-13

### Feature

Requesters can schedule grant requests in Privileged Access Manager up to seven days in
advance. This lets requesters align access with scheduled maintenance or on-call
shifts.

This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Privileged Access Manager overview](https://docs.cloud.google.com/iam/docs/pam-overview#grant-scheduling).

---
## 2026-04-07

### Feature

Organization Policy Service custom constraints are available for managed workload identity
and Workload Identity Federation. You can use custom constraints to control how
managed workload identity and Workload Identity Federation are used in your
organization. For more information, see
[Custom organization policy constraints for managed workload identity](https://docs.cloud.google.com/iam/docs/managed-workload-identity-custom-constraints)
and
[Custom organization policy constraints for Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-custom-constraints).

---
## 2026-04-03

### Deprecated

Extended attributes for Workforce Identity Federation are deprecated.
For group mapping, we recommend using
[SCIM](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim) instead of
extended attributes. For more information, see
[IAM deprecations](https://docs.cloud.google.com/iam/docs/deprecations).

---
## 2026-03-31

### Feature

Gemini assistance in the IAM role picker is [generally
available](https://cloud.google.com/products#product-launch-stages).

For more information, see [Get predefined role suggestions with
Gemini assistance](https://docs.cloud.google.com/iam/docs/role-picker-gemini).

---
## 2026-03-03

### Feature

[Service
account principal sets](https://docs.cloud.google.com/iam/docs/principals-overview#service-account) are [generally
available](https://cloud.google.com/products#product-launch-stages). You can use service account principal sets to reference all
service accounts or service agents in a project, folder, or organization when
writing allow policies, deny policies, and access policies.

---
## 2026-02-27

### Feature

The ability to self-grant missing permissions from permission error messages is
[generally available](https://cloud.google.com/products#product-launch-stages).

To learn how to request missing permissions, see [Request missing
permissions](https://docs.cloud.google.com/iam/docs/request-missing-permissions).

### Feature

You can disable the option to send auto-generated access requests from
permission error messages. This feature is in
[preview](https://cloud.google.com/products#product-launch-stages).

To learn how to disable these requests, see [Disable auto-generated access
request emails](https://docs.cloud.google.com/iam/docs/resolve-permission-errors#disable-autogenerated-requests).

---
## 2025-12-15

### Change

You can ask Gemini for predefined role suggestions
([preview](https://cloud.google.com/products#product-launch-stages)) without
enabling any APIs.

In addition, you can get custom role suggestions from Gemini
using the Cloud Assist panel in the Google Cloud console.

For more information, see [Get predefined role suggestions with
Gemini assistance](https://docs.cloud.google.com/iam/docs/role-picker-gemini).

### Feature

A new infinite-scrolling UI for audit logs is available on the
**Privileged Access Manager > Audit logs** page in the Google Cloud console.
This interface update replaces pagination with clear data loading indicators
and time boundaries to help facilitate event investigations.

This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-26

### Changed

For Privileged Access Manager, notification emails for grant activation, activation failure,
or denial no longer include approver details.

To learn how to view the approver details, see [Check grant status](https://docs.cloud.google.com/iam/docs/pam-request-temporary-elevated-access#check-status).

### Feature

[Privileged Access Manager (PAM)](https://docs.cloud.google.com/iam/docs/pam-overview)
offers the following features in [preview](https://cloud.google.com/products#product-launch-stages):

* [Multi-level and multi-party approvals](https://docs.cloud.google.com/iam/docs/pam-overview#mp-approvals)
* [Scope customization](https://docs.cloud.google.com/iam/docs/pam-overview#customize-scope)
* [Service account approvals](https://docs.cloud.google.com/iam/docs/pam-overview#ser-acc-approvals)
* [Inheritance support](https://docs.cloud.google.com/iam/docs/pam-overview#inheritance-support)
* [Notification preferences customization](https://docs.cloud.google.com/iam/docs/pam-overview#customize-settings)
* [Grant withdrawal](https://docs.cloud.google.com/iam/docs/pam-overview#grant-withdrawal)

---
## 2025-09-24

### Feature

[Privileged Access Manager (PAM)](https://cloud.google.com/iam/docs/pam-overview) now offers the following features in [preview](https://cloud.google.com/products#product-launch-stages):

* [Multi-level and multi-party approvals](https://cloud.google.com/iam/docs/pam-overview#mp-approvals)
* [Scope customization](https://cloud.google.com/iam/docs/pam-overview#customize-scope)
* [Service account approvals](https://cloud.google.com/iam/docs/pam-overview#ser-acc-approvals)
* [Inheritance support](https://cloud.google.com/iam/docs/pam-overview#inheritance-support)
* [Notification preferences customization](https://cloud.google.com/iam/docs/pam-overview#customize-settings)

### Changed

Notification emails for grant activation or denial no longer include approver details.

To view the approver details, navigate to the **IAM & Admin > Privileged Access Manager > Grants** page on the Google Cloud Console.

---
## 2025-09-12

### Feature

IAM offers predefined roles that are tailored to specific job functions. These roles cover all of the permissions that a user might need to perform their job. This feature is [generally available](https://cloud.google.com/products#product-launch-stages).

For more information, see [Predefined roles for job functions](https://cloud.google.com/iam/docs/job-functions/roles-for-job-functions).

### Feature

Permission errors in the Google Cloud console contain actionable steps for remediation. For more information, see [Troubleshoot permission error messages](https://cloud.google.com/iam/docs/permission-error-messages).

---
## 2025-07-21

### Feature

You can ask Gemini for predefined role suggestions using the IAM role picker in the Google Cloud Console. This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Get predefined role suggestions with Gemini assistance](https://cloud.google.com/iam/docs/role-picker-gemini).

---
## 2025-06-13

### Changed

Conditions that check the tags for a resource can also check other attributes, such as the resource name of the timestamp of the request. This feature is available in Preview. For more information, see [Resource tags](https://cloud.google.com/iam/docs/conditions-attribute-reference#resource-tags).

---
## 2025-05-28

### Feature

Workforce Identity Federation supports [detailed audit logging](https://cloud.google.com/iam/docs/workforce-identity-federation#detailed-audit-logging), which you can use to troubleshoot attribute mapping issues. This feature is [generally available](https://cloud.google.com/products#product-launch-stages).

---
