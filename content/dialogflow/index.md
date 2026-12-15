# Dialogflow

## 2026-12-14

### Change

In Dialogflow CX, the `Execution Sequence` list in
[`QueryResult.diagnostic_info`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/QueryResult#FIELDS.diagnostic_info)
limits response size for large responses: individual top-level parameter values
larger than 64 KiB are replaced with a byte-size omission note (full
final-turn values remain in `QueryResult.parameters`), and if the sequence still
exceeds 1 MiB, it retains the initial state step and as many of the most recent
steps as fit with an omission summary marker in between.

### Deprecated

The legacy Dialogflow ES [Slack](https://docs.cloud.google.com/dialogflow/es/docs/integrations/slack)
test-bot integration (**Test In Slack** / `@dialogflow-bot`) is deprecated and
no longer processes webhook events or starts new test-bot sessions (start
requests fail with `FAILED_PRECONDITION`). Customer-owned Slack apps
configured through the Slack Developer Console are unaffected.

### Feature

Dialogflow CX virtual-agent sessions using
[`Participants.BidiStreamingAnalyzeContent`](https://docs.cloud.google.com/dialogflow/es/docs/reference/rpc/google.cloud.dialogflow.v2#google.cloud.dialogflow.v2.Participants.BidiStreamingAnalyzeContent)
support bidirectional streaming connections of up to 30 minutes, increased
from 15 minutes.

### Breaking

In Dialogflow CX, the
[`$sys.func.SUBSTITUTE`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-substitute),
[`$sys.func.JOIN`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-join),
and
[`$sys.func.CONCATENATE`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-concatenate)
system functions enforce a maximum output length of 1,000,000 characters and
fail with an error when exceeded. `$sys.func.SUBSTITUTE` also fails if a
replacement string's `$` character count multiplied by a match length exceeds
1,000,000 characters, even if the expanded output would fit.

### Security

The Dialogflow ES
[Dialogflow Messenger](https://docs.cloud.google.com/dialogflow/es/docs/integrations/dialogflow-messenger)
webhook strips caller-supplied `session` fields and non-public request and
response fields. It also restricts
incoming `DetectIntentRequest` payloads to the fields sent by the Dialogflow
Messenger widget (`queryInput.text` with `text` and `languageCode`,
`queryInput.event` with `name`, `parameters`, and `languageCode`, and
`queryParams.timeZone`, `queryParams.geoLocation`, and `queryParams.payload`),
dropping other fields such as `queryParams.contexts` and rejecting requests missing
`text` or `event` input with HTTP `400 Bad Request`.

### Feature

In Dialogflow CX, you can enable
[advanced timeout-based end of speech sensitivity](https://docs.cloud.google.com/dialogflow/cx/docs/concept/advanced-speech#advanced-end-of-speech-sensitivity)
(`use_timeout_based_endpointing`) independently at the flow, page, parameter
(API), playbook, and playbook handler fulfillment levels without enabling it at
the agent level first. In the console, clicking **Customize** on a lower-level
resource initializes its speech settings from the inherited upper level and
lets you enable or disable timeout-based endpointing per level.

### Breaking

Dialogflow CX no longer includes raw value
authentication credentials (API keys, OAuth client secrets, bearer tokens,
username/password, and static HTTP `Authorization` headers) when exporting
agents, flows, playbooks, or tools. Migrate affected
[webhooks](https://docs.cloud.google.com/dialogflow/cx/docs/concept/webhook#secret-manager-auth) and
[OpenAPI tools](https://docs.cloud.google.com/dialogflow/cx/docs/concept/playbook/tool#secret-manager-auth)
to Secret Manager authentication to preserve credentials across export and
restore workflows. If you previously exported agents, flows, playbooks, or
tools containing raw credentials, review those exports and rotate any exposed
credentials. Additionally,
[`Playbooks.ImportPlaybook`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.playbooks/import)
clears embedded raw authentication credentials from imported playbook tools
(including playbooks exported before December 14, 2026), retaining only Secret
Manager references and pure `$session.params.<path>` or
`$request.payload.<path>` parameter references for bearer tokens and connector
end-user authentication. For imported OAuth tools, `client_id` is also cleared
and must be re-entered after import, even when `client_secret` uses Secret
Manager.

---
## 2026-12-07

### Security

The Dialogflow ES WeChat integration enforces SHA-1 signature verification on
incoming POST webhook requests using the `signature`, `timestamp`, and `nonce`
query parameters. Requests with missing parameters, timestamps outside a
5-minute window, or invalid signatures fail with an HTTP `400 Bad Request`
error. Make sure any proxy forwards these query parameters unmodified.

### Breaking

In Dialogflow CX,
[`Flows.ImportFlow`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.flows/import)
runs full
[webhook validation](https://docs.cloud.google.com/dialogflow/cx/docs/concept/webhook)
(matching `Webhooks.CreateWebhook` and `Webhooks.UpdateWebhook`) on every
webhook written by the `IMPORT_STRATEGY_CREATE_NEW`,
`IMPORT_STRATEGY_THROW_ERROR`, `IMPORT_STRATEGY_REPLACE`, and non-conflicting
`IMPORT_STRATEGY_KEEP` import strategies. Imports fail if a written webhook
uses a non-HTTPS webhook or OAuth `token_endpoint` URL, a malformed Secret
Manager secret version path, a cross-region Service Directory configuration,
or a configuration that exceeds agent system limits. Conflicting webhooks
skipped under `IMPORT_STRATEGY_KEEP` aren't re-validated.

---
## 2026-12-03

### Security

Following the October 29, 2026 notice and advance notification period, the
Dialogflow ES
[LINE integration](https://docs.cloud.google.com/dialogflow/es/docs/integrations/line#signature-verification)
enforces `X-Line-Signature` HMAC-SHA256 verification by default on incoming
POST webhook requests using your channel secret. Dialogflow ES returns HTTP
`400 Bad Request` for missing, duplicate, or invalid signatures. Make sure your
configured **Channel secret** matches your LINE Messaging API channel. Also
verify that any proxy forwards the `X-Line-Signature` header and raw request
body unmodified.

### Security

The Dialogflow ES
[Workplace from Facebook integration](https://docs.cloud.google.com/dialogflow/es/docs/integrations/workplace)
verifies the `X-Hub-Signature-256` (or deprecated `X-Hub-Signature`) HMAC
header on incoming POST webhook requests and rejects requests with missing,
duplicate, or invalid signatures with an HTTP `403 Forbidden` error.

---
## 2026-12-02

### Breaking

In Dialogflow CX, the
[`$sys.func.SPLIT`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-split)
and
[`$sys.func.SUBSTITUTE`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-substitute)
system functions use
[RE2 regular expression syntax](https://github.com/google/re2/wiki/Syntax)
instead of
[Java regular expressions](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).
Lookarounds, backreferences, and the `\Z` anchor aren't supported (use `\z`
instead), and patterns that compile to more than 10,000 instructions (such as
large nested counted repetitions) fail with an error.

### Fixed

Fixed Dialogflow CX
[`Environments.DeployFlow`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.environments/deployFlow)
failing with an `INVALID_ARGUMENT` error when the target environment also
contains deployed playbook or tool versions.

### Fixed

Fixed Dialogflow CX
[`Sessions.MatchIntent`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.sessions/matchIntent)
with `persist_parameter_changes` enabled so it honors
`QueryParameters.session_ttl` for cached session state instead of always using
a 30-minute expiration, and fixed `DetectIntent` and `MatchIntent` to round
positive sub-second `session_ttl` values up to 1 second so cached session state
expires.

### Fixed

Fixed Dialogflow CX
[`Environments.DeployFlow`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.environments/deployFlow)
and
[`Environments.UpdateEnvironment`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.environments/patch)
overwriting stored
[environment-specific webhook](https://docs.cloud.google.com/dialogflow/cx/docs/concept/webhook#environment-specific)
passwords and OAuth client secrets with `"REDACTED"`. Any webhook overrides
previously overwritten require re-entering their credentials.

### Change

In Dialogflow CX, agent and flow import and restore operations (`ImportAgent`,
`RestoreAgent`, and `ImportFlow`) register webhook
[mutual TLS client certificates](https://docs.cloud.google.com/dialogflow/cx/docs/concept/webhook) under the
destination webhook, requiring valid certificate and key data with Secret
Manager read access for the destination project's Dialogflow Service Agent.
Importing or restoring with `FALLBACK` conflict options clears existing webhook
client certificates.

### Security

Dialogflow CX legacy
[Google Chat](https://docs.cloud.google.com/dialogflow/cx/docs/concept/integration/google-chat) HTTP webhooks
verify incoming Google Chat bearer tokens against Google Chat public
certificates and require the token audience to match the agent's Google Cloud
project number, rejecting requests with HTTP `401` or `403` when verification
fails or project-number authentication is missing. Google Chat integrations also
require the Google Chat app and the Dialogflow CX agent to belong to the same
Google Cloud project.

### Breaking

In Dialogflow CX, agent, flow, playbook, and tool import and restore operations
(`ImportAgent`, `RestoreAgent`, `ImportFlow`, `ImportTools`, `ImportPlaybook`,
and `RestoreToolVersion`) and full-replacement `Tools.UpdateTool` calls with an
empty update mask reject new Dialogflow Service Agent access-token
authentication configurations (see
[webhook authentication](https://docs.cloud.google.com/dialogflow/cx/docs/concept/webhook#auth) and
[tool authentication](https://docs.cloud.google.com/dialogflow/cx/docs/concept/playbook/tool#openapi_tool_api_authentication)),
matching `CreateWebhook` and `CreateTool`. Existing resources that already use
access-token authentication and `Backups.RestoreBackup` operations remain
unaffected.

### Fixed

Fixed Dialogflow CX versioned flow loading to return the underlying Cloud
Storage error code (such as `PERMISSION_DENIED`, `FAILED_PRECONDITION`,
`RESOURCE_EXHAUSTED`, `UNAVAILABLE`, or `DEADLINE_EXCEEDED`) instead of
returning `NOT_FOUND` for all storage failures.

### Security

Dialogflow CX [Slack](https://docs.cloud.google.com/dialogflow/cx/docs/concept/integration/slack) webhooks
validate the `X-Slack-Request-Timestamp` header and reject requests with invalid
timestamps or timestamps more than five minutes from the current request time
with HTTP `403`.

### Breaking

In Dialogflow CX, updating a webhook, tool, or environment webhook override
endpoint with
[`Webhooks.UpdateWebhook`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.webhooks/patch),
[`Tools.UpdateTool`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.tools/patch),
or
[`Environments.UpdateEnvironment`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.environments/patch)
requires re-supplying or clearing stored inline credentials (passwords, API
keys, bearer tokens, or OAuth client secrets) instead of keeping `"REDACTED"`
values. Additionally, `Tools.UpdateTool`, `Tools.CreateToolVersion`, and
`Tools.RestoreToolVersion` redact stored tool credentials from API responses.

### Fixed

Fixed false-positive syntax error highlights for `${...}` expressions inside
Python f-strings in Dialogflow CX playbook
[code blocks](https://docs.cloud.google.com/dialogflow/cx/docs/concept/playbook/code-block).

### Change

In Dialogflow CX,
[`Webhooks.UpdateWebhook`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.webhooks/patch)
enforces Cloud Run and Cloud Functions invoker IAM permission checks for
Service Directory URIs and flexible webhook host templates targeting `run.app`
or `cloudfunctions.net` subdomains, and runtime VPC Service Controls egress
waivers apply only to `https` URLs matching those exact subdomains.

### Feature

Dialogflow CX
[conversation history](https://docs.cloud.google.com/dialogflow/cx/docs/concept/conversation-history#summary)
**Flow** filters match newly logged conversations by the flow in which the
conversation started, even when the first turn transitions directly to another
flow.

---
## 2026-11-16

### Breaking

Dialogflow's default mutual TLS (mTLS) client certificate for webhook and Dialogflow CX tool requests is moving from Google Trust Services (`CN=*.dialogflow.com`) to SSL.com (`CN=Google LLC`). The legacy Google Trust Services certificate remains available only as a temporary fallback until December 1, 2026; update your server's trust store (and any certificate subject allowlists) to trust `SSL.com Root Certification Authority RSA` before that date. For details, see the mTLS documentation for [Dialogflow CX](https://docs.cloud.google.com/dialogflow/cx/docs/concept/mtls) and [Dialogflow ES](https://docs.cloud.google.com/dialogflow/es/docs/fulfillment-mtls).

---
## 2026-11-14

### Change

On rare occasions when a server restarts, an active
[`BidiStreamingAnalyzeContent` RPC](https://docs.cloud.google.com/dialogflow/es/docs/reference/rpc/google.cloud.dialogflow.v2#google.cloud.dialogflow.v2.Participants.BidiStreamingAnalyzeContent)
stream can return a `generic::aborted: Please restart stream` error after the
current turn finishes. Retry the RPC by opening a new stream for the same
session to continue the conversation.

---
## 2026-10-29

### Security

**Dialogflow ES**: The Dialogflow ES [LINE integration](https://docs.cloud.google.com/dialogflow/es/docs/integrations/line#signature-verification) validates the `X-Line-Signature` HTTP header on incoming webhook requests using your LINE channel secret and rejects requests with missing, duplicate, or invalid signatures with an HTTP `400 Bad Request` error. Make sure your configured channel secret matches your LINE Messaging API channel and that any intermediate proxy forwards the `X-Line-Signature` header and raw request body unmodified.

---
## 2026-10-19

### Feature

**Dialogflow CX**: You can set the `telephony_disable_voice_processing` session parameter to `true` to turn off speech recognition and accept only DTMF input for the rest of the session. This helps in noisy environments, where speech recognition can transcribe background noise as end-user input. See [Turn off speech recognition for telephony](https://docs.cloud.google.com/dialogflow/cx/docs/concept/parameter#session-disable-voice).

---
## 2026-10-16

### Feature

`gemini-3.5-flash-lite` has become generally available (GA). See
[Generative quotas](https://docs.cloud.google.com/dialogflow/quotas#generative)
for how to request quota for Gemini 3 and later models.

---
## 2026-09-30

### Fixed

**Dialogflow CX**: An issue in Dialogflow CX was identified where sensitive authentication tokens stored in conversational session parameters could be returned in cleartext via `DetectIntent` API responses. A server-side fix has been applied to redact and sanitize authentication credentials from conversational API outputs. No customer configuration changes or updates are required.

### Deprecated

**All generative features**: `gemini-2.5-flash` and `gemini-2.5-flash-lite` models will be deprecated by Dec 23, 2026. Upgrade to newer Gemini models such as `gemini-3.1-flash-lite` before the deprecation date.

### Feature

[BidiStreamingAnalyzeContent](https://docs.cloud.google.com/dialogflow/es/docs/reference/rpc/google.cloud.dialogflow.v2#participants) API has become generally available (GA).

---
## 2026-05-07

### Fixed

A Missing Authorization vulnerability in the playbook import functionality in Dialogflow CX on Google Cloud Platform allows an authenticated user with specific roles to escalate privileges and potentially take over a project using a maliciously crafted playbook import.
This vulnerability was patched on 15 March 2026, and no customer action is needed.

---
## 2025-12-11

### Feature

**Conversational Agents (Dialogflow CX)**: Conversational Agents now supports log splitting for [large Cloud Logging log entries](https://docs.cloud.google.com/dialogflow/cx/docs/concept/agent-settings#logging-settings).

### Security

**Conversational Agents (Dialogflow CX)**: Dialogflow CX Messenger [integration](https://docs.cloud.google.com/dialogflow/cx/docs/concept/integration/dialogflow-messenger) contained a vulnerability that allowed for authentication bypass when an agent was configured to use an authenticated API with a 3rd party identity. **All versions released after August 20th, 2025 have been updated to protect from this vulnerability. No user action is required.**

### Feature

**Conversational Agents (Dialogflow CX)**: New *Responsible AI* fields are now available for the [`v3`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3#raisettings) and [`v3beta1`](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3beta1#raisettings) API endpoints. Responsible AI allows you to flag, filter or block harmful content.

---
## 2025-11-06

### Feature

**Conversational Agents (Dialogflow CX)**:You can now specify custom voice in the **Conversation profiles** menu in the console.

---
## 2025-10-23

### Feature

**Conversational Agents (Dialogflow CX)**: The **Entity Types** console menu now allows you to set a page size for entity entries and excluded phrases. Pagination options are automatically displayed if there are more than 10 items listed.

### Feature

**Conversational Agents (Dialogflow CX)**:The [Block none](https://cloud.google.com/dialogflow/cx/docs/concept/agent-settings) safety feature in agent settings is no longer restricted access.

### Feature

**Conversational Agents (Dialogflow CX)**: New fields `temperature`, `input_token_limit` and `output_token_limit` are now available for [`LlmModelSettings`](https://cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3beta1#llmmodelsettings) in the v3beta1 API. This allows you to adjust the model per playbook.

### Feature

**Conversational Agents (Dialogflow CX)**: You can now configure service account authorization for both tools and webhooks. See the [reference documentation](https://cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3#serviceaccountauthconfig) for details.

---
## 2025-10-16

### Deprecated

**Dialogflow CX (Conversational Agents)**: The [Dialogflow CX console](https://dialogflow.cloud.google.com/cx/projects) will be deprecated on **October 31, 2025**. After that date all users will be automatically routed to the [Conversational Agents console](https://conversational-agents.cloud.google.com/projects).

### Changed

**Dialogflow CX (Conversational Agents)**: The default models for data stores and playbooks have been upgraded as follows:

* Data stores

  + Default voice mode summarization from `gemini-2.0-flash-lite-001` to `gemini-2.5-flash-lite`.
  + Default text mode summarization from `gemini-2.0-flash-001` to `gemini-2.5-flash`.
  + Default text mode rewriter from `gemini-2.0-flash-lite-001` to `gemini-2.5-flash-lite`.
* Playbooks:

  + All newly-created playbooks use default model `gemini-2.5-flash`.

---
## 2025-09-04

### Announcement

**Dialogflow CX (Conversational Agents)**: *This is a correction of the release note posted on [August 7, 2025](https://cloud.google.com/dialogflow/docs/release-notes#August_07_2025)*. All deactivated models are now automatically upgraded to model `gemini- 2.5-flash` with the exception of **generative fallback**, which is automatically upgraded to `gemini-2.5-flash-lite`.

### Feature

**Dialogflow CX (Conversational Agents)**: The following regions are now available:

* `asia-southeast2`
* `europe-west4`
* `europe-west6`

### Feature

**Dialogflow CX (Conversational Agents)**: New prompt security controls are available in **agent settings**. See the [agent settings documentation](https://cloud.google.com/dialogflow/cx/docs/concept/agent-settings#settings-generative-prompt-security) for details.

### Feature

**Dialogflow CX (Conversational Agents)** The [model](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions) `gemini-2.5-flash-lite` is now available in all regions, and `gemini-2.5-flash` is now GA. These changes apply to the following features:

* Generators
* Playbooks
* Data store tools

---
## 2025-08-07

### Deprecated

**Dialogflow CX and Vertex AI**: The `gemini-1.0-pro`, `gemini-1.5-pro` and `gemini-1.5-flash` models will be deprecated on **September 1, 2025** and automatically upgraded to the `gemini-2.0-flash-001` model. This change applies to Vertex AI agents and the following Conversational Agents generative features:

* Playbooks
* Data stores
* Generators
* Generative Fallback

After the upgrade on September 1, 2024, `gemini-2.0-flash-001` will be automatically selected in the console. We recommend that you upgrade to the new model early to allow enough time for testing and to ensure that your solution works as intended.

---
## 2025-07-31

### Feature

**Conversational Agents**: [Routine playbooks](https://cloud.google.com/dialogflow/cx/docs/concept/playbook#routine) are now generally available.

### Feature

**Conversational Agents**: [Parameter passing](https://cloud.google.com/dialogflow/cx/docs/concept/playbook/parameter#passing-parameters) is now available and documented between routine playbooks, task playbooks, and flows.

---
## 2025-07-24

### Feature

**Conversational Agents**: 21 new [Chirp 3 HD voices](https://cloud.google.com/text-to-speech/docs/chirp3-hd) are now available across 34 locales.

### Feature

**Conversational Agents data stores**: Conversational Agents now supports AlloyDB AI, Bigtable, Firestore, Spanner and Cloud SQL data store source as public GA features; Microsoft Entra ID source has now private GA support. See the [data store documentation](https://cloud.google.com/dialogflow/cx/docs/concept/data-store) for a complete list.

---
## 2025-07-17

### Feature

**Conversational Agents**: CMEK is now available in EU regions.

### Feature

**Conversational Agents**: The [conversational history flow analysis feature](https://cloud.google.com/dialogflow/cx/docs/concept/conversation-history#flow-analysis-table) is now available.

### Feature

**Conversational Agents**: The [model](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions) `gemini-2.5-flash` is now available in all regions. This change applies to the following features:

* Generators
* Playbooks (Public Preview)
* Data stores tools (Public Preview)

---
## 2025-06-26

### Feature

**Conversational Agents data stores**: Conversational Agents now supports AlloyDB, Bigtable, Firestore, Spanner and Cloud SQL [data store sources](https://cloud.google.com/dialogflow/cx/docs/concept/data-store#sources) as public GA features. Microsoft Entra ID source has now private GA support.

### Feature

**Conversational Agents data stores**: You can now create some data store types directly within the Conversational Agents console rather than needing to use AI Applications. See the [data store creation documentation](https://cloud.google.com/dialogflow/cx/docs/concept/data-store/handler#data-store-console) for details.

---
## 2025-06-12

### Feature

**Conversational Agents**: New [Chirp 3 HD](https://cloud.google.com/text-to-speech/docs/chirp3-hd) Cloud Text-to-Speech voice **Autonoe** is now available.

### Feature

**Conversational Agents**: Conversational Agents console now supports [test cases](https://cloud.google.com/dialogflow/cx/docs/concept/test-case).

### Announcement

**Conversational Agents**: Service agent access tokens used for authentication by both webhooks and tools are now discontinued as mentioned in notification emails to customers earlier this year. Most customers can use service accounts instead.

### Changed

**Data store handlers**: Data store handler use tracking for billing purposes has been corrected.

---
