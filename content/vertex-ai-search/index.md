# Vertex AI Search

## 2026-12-08

### Feature

**Agent Search: One-way synonyms serving controls**

You can configure one-way synonyms serving controls for search apps by using
the Discovery Engine API. A one-way synonyms control expands queries for
specified terms with synonyms in only one direction. It doesn't expand queries
for the synonyms with the original terms.

For more information, see [Create and attach one-way synonyms serving
controls](https://docs.cloud.google.com/generative-ai-app-builder/docs/configure-serving-controls#oneway-synonyms).
This feature is generally available (GA).

---
## 2026-12-07

### Feature

**Agent Search: Enhance queries with Google Knowledge Graph (Preview)**

A custom search app can now use Google's Knowledge Graph to enrich a
user's search query so that Agent Search returns related documents from
your data store, even when the user searches for a movie or television
show that your data store doesn't contain. For example, a video
streaming data store that doesn't contain the movie *Inception* can
still return related films like *Interstellar* and *The Prestige* for a
search on `inception`. Query knowledge enhancement is available for
custom search apps with structured data stores.

For more information, see [Enhance queries with Google Knowledge
Graph](https://docs.cloud.google.com/generative-ai-app-builder/docs/enhance-queries-with-knowledge-graph).

---
## 2026-11-24

### Deprecated

**Agent Search: Stream answers using agentic retrieval is deprecated**

Stream answers using agentic retrieval (GA with allowlist) is deprecated and
won't be available after January 31, 2027.

To generate streamed answers, use the [streaming answer
method](https://docs.cloud.google.com/generative-ai-app-builder/docs/stream-answer) without agentic
retrieval.

For more information, see [Stream answers using agentic
retrieval](https://docs.cloud.google.com/generative-ai-app-builder/docs/agentic-retrieval-stream-answer).

---
## 2026-11-10

### Feature

**Agent Search: Search-as-you-type for custom search apps (Preview)**

You can configure schema fields to support search-as-you-type in custom search
apps. Search-as-you-type returns a refreshed set of ranked documents on every
keystroke before a user finishes typing a full query. Unlike autocomplete,
which suggests query strings, search-as-you-type returns matching documents so
that users can browse an updating result list and find the right result
mid-query.

This feature is in Public Preview. For more information, see [Configure field
settings](https://docs.cloud.google.com/generative-ai-app-builder/docs/configure-field-settings).

---
## 2026-10-16

### Change

**Agent Search: Update to the stable model**

The `stable` model for answer generation is updated to
`gemini-3.5-flash/answer_gen/v1` from `gemini-2.5-flash/answer_gen/v1`.

For more information, see [Answer generation model versions and
lifecycle](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models).

---
## 2026-09-14

### Feature

**Agent Search: Rotate CMEK keys (GA)**

Rotating customer-managed encryption keys (CMEK) that protect your Agent
Search apps and data connectors is generally available (GA). When you make
a new version of a registered key the primary version in Cloud Key
Management Service (Cloud KMS), Agent Search detects the change and
re-encrypts your data with the new key version automatically.

For more information, see [Rotate Cloud KMS
keys](https://docs.cloud.google.com/generative-ai-app-builder/docs/cmek#rotate-keys).

### Feature

**Agent Search: Search query add-ons for configurable pricing (GA)**

Search query add-on specifications (`searchAddonSpec`) for configurable
pricing are generally available (GA) in the v1 API. You can use
`searchAddonSpec` when you want to save money by turning off add-ons for
individual search requests made programmatically.

For more information, see [About controlling which add-ons apply to a search
request](https://docs.cloud.google.com/generative-ai-app-builder/docs/enable-configurable-pricing#control-addons)
and [REST, per search
request](https://docs.cloud.google.com/generative-ai-app-builder/docs/enable-configurable-pricing#search-configurable)
in *Manage configurable pricing for search query add-ons*.

---
## 2026-08-13

### Feature

**Agent Search: Gemini 3.5 Flash answer generation**

You can generate answers with the Gemini 3.5 Flash model.

For more information, see [Answer generation model versions and
lifecycle](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models) and
[Gemini 3.5 Flash](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-5-flash).

---
## 2026-07-23

### Feature

**Agent Search: Decrease thresholds for configurable pricing**

You can decrease the storage size and queries per minute (QPM) subscription
thresholds for configurable pricing. Previously, you could only increase these
thresholds.

Decreased thresholds take effect at the start of the next billing cycle.

For more information, see [Modify subscription
thresholds](https://docs.cloud.google.com/generative-ai-app-builder/docs/enable-configurable-pricing#modify-thresholds).
This feature is generally available (GA).

---
## 2026-06-08

### Feature

**Agent Search: Prefix and partial matching for filtering search queries (Preview)**

You can configure schema fields to support prefix matching and partial matching
in filter expressions:

* Prefix matching lets you filter search results based on whether a field value
  starts with a specific string.
* Partial matching lets you filter results based on whether the query contains
  some of the words in the field value. Partial matching doesn't require a
  perfect match like the `ANY` operator does.

This feature is in Public Preview. For more information, see [Configure field
settings](https://docs.cloud.google.com/generative-ai-app-builder/docs/configure-field-settings).

### Feature

**Agent Search: `EXISTS` filter for filtering search queries (Preview)**

You can use the `EXISTS` filter to filter search results for documents.
Specifying `EXISTS` for a field means that a document can only be returned in a
search request if the field has a value and that value is not the default.
This
filter is available for custom search and for media search. Use `EXISTS` with
other filters such as `ANY` and `IN` to create expressions to scope the
documents that can be returned in a search query.

This feature is in Public Preview. For more information, see [Filter custom
search for structured or unstructured
data](https://docs.cloud.google.com/generative-ai-app-builder/docs/filter-search-metadata), [Filter website
search](https://docs.cloud.google.com/generative-ai-app-builder/docs/filter-website-search), and [Filter
media search](https://docs.cloud.google.com/generative-ai-app-builder/docs/filter-media-search).

---
## 2026-05-27

### Feature

**Agent Search: Table and image annotation in layout parser**

The table annotation and image annotation features of the layout parser are
generally available (GA).

You can ask the layout parser to annotate images or tables with
a descriptive block of text describing the information in the image or table.
The annotation can then be used as a source in a generated answer.
For more information, see [Layout
parser](https://docs.cloud.google.com/generative-ai-app-builder/docs/parse-chunk-documents#layout-parsing).

---
## 2026-05-15

### Deprecated

**Agent Search: Agent Search for healthcare is deprecated**

Agent Search for healthcare is deprecated.

For a comprehensive, managed
solution, consider building [custom search
apps](https://docs.cloud.google.com/generative-ai-app-builder/docs/about-generic-search)
on Agent Search.
Or, if you require fine-grained control over the underlying
retrieval mechanisms and are prepared for a more customer-managed integration,
use Agent Retrieval (formerly known as [Vector Search
2.0](https://docs.cloud.google.com/vertex-ai/docs/vector-search-2/overview)).

---
## 2026-05-13

### Feature

**Agent Search: Weight searchable fields (Preview)**

You can specify a weight for searchable fields in your schema to indicate their
relative importance in search results.

This feature is in Public Preview.
For more information, see [Weight searchable
fields](https://docs.cloud.google.com/generative-ai-app-builder/docs/configure-field-settings#weight-search).

### Feature

**Agent Search: Stream answers using agentic retrieval (GA with allowlist)**

You can use agentic retrieval with the streaming answer method.

Agentic retrieval can return better results as compared to the standard
streaming answer method. This is
because agentic retrieval can do multi-pass searches across multiple data stores.
The agent plans and executes searches sequentially, choosing the best tools,
such as Google Search and Google Maps, for each step.
Agentic retrieval also enables multi-turn search queries (follow-up questions)
on blended search apps.

For more information, see [Stream answers using agentic
retrieval](https://docs.cloud.google.com/generative-ai-app-builder/docs/agentic-retrieval-stream-answer).

This feature is GA with an allowlist, available for select customers.

---
## 2026-04-22

### Feature

**Agent Search: MCP server (GA)**

Agent Search has a Model Context Protocol (MCP) server hosted at the
following endpoint: `https://discoveryengine.googleapis.com/mcp`

This feature is generally available (GA). For more information, see [MCP Reference:
discoveryengine.googleapis.com](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/mcp).

### Feature

**Agent Search: Dense reciprocal rank for custom ranking**

You can use the dense reciprocal rank transformation function, `drr`, to
customize search result ranking. It's an improvement on the reciprocal rank
function, `rr`. Using the dense reciprocal rank function leads to higher
quality ranking when there are duplicate signal values.

Duplicate signal values are more common when the ranking formula contains
the following types of signal:

* The `boosting_factor` signal
* The `geo_distance()` function signal
* Categorical and integer custom signals

This feature is generally available (GA).
For more information, see [Customize search results
ranking](https://docs.cloud.google.com/generative-ai-app-builder/docs/custom-ranking).

### Feature

**Agent Search: Geodistance function for custom ranking (GA)**

The `geo_distance` function can be used in custom ranking formulas to calculate
the distance between a source location and a destination location. The function
supports query locations extracted from natural language, explicitly provided
coordinates, and addresses.

This feature is generally available (GA).
For more information, see [Custom ranking: Geodistance—a derived
signal](https://docs.cloud.google.com/generative-ai-app-builder/docs/custom-ranking#geodistance).

### Feature

**Agent Search: Filter searches by document-level relevance (GA)**

When searching in your Agent Search app, you can specify
document-level relevance filters so that only the documents that meet the
filter threshold are returned as results.

You can specify either the relevance threshold or semantic-relevance threshold
to filter documents by relevance based on keyword and semantic search
similarity.

This feature is Generally Available (GA). For more information, see
[Filter searches by document-level relevance](https://docs.cloud.google.com/generative-ai-app-builder/docs/filter-by-relevance).

### Change

**Agent Search: Renamed from Vertex AI Search**

The Vertex AI Search product has been renamed as Agent Search in the following
contexts:

* The documentation set. See [What is Agent
  Search?](https://docs.cloud.google.com/generative-ai-app-builder/docs/introduction)

What has not changed:

* The user interface in the Google Cloud console is still referred to as Vertex
  AI Search and AI Applications. See [Vertex AI
  Search](https://console.cloud.google.com/gen-app-builder).
* The APIs still use the Discovery Engine API endpoints. See [APIs and
  reference](https://docs.cloud.google.com/generative-ai-app-builder/docs/apis).

Despite the rebrand, the product functionality remains the same.

---
## 2026-03-26

### Feature

**Vertex AI Search: Gemini 3.1 Pro and Gemini 3 Flash for answer generation (Preview)**

You can generate answers with the Gemini 3.1 Pro (Preview) and Gemini 3 Flash (Preview)
models.

For more information, see [Answer generation model versions and
lifecycle](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models), [Gemini
3.1 Pro](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-1-pro), and [Gemini 3
Flash](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-flash).

### Announcement

**Vertex AI Search: Gemini 3 Pro (Preview) for answer generation discontinued**

The Gemini 3 Pro (Preview) model has been discontinued and is no longer
available for answer generation. If you have been using that model, upgrade to
the Gemini 3.1 Pro (Preview) model.

For information about available models, see [Answer generation model versions
and lifecycle](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models).

---
## 2026-02-24

### Feature

**Vertex AI Search: Change the pricing model for a project**

There are two pricing models for apps and data stores: the general model
(pay-as-you-go consumption-based) and the configurable subscription model (a
monthly subscription).

You can switch from configurable pricing to general pricing for a project if all
its data stores and apps use the general model. For more information, see
[Disable configurable pricing for
project](https://docs.cloud.google.com/generative-ai-app-builder/docs/enable-configurable-pricing#disable-configurable).

---
## 2026-02-17

### Feature

**Vertex AI Search: Gemini 3 Pro for answer generation (Preview)**

You can generate answers with the Gemini 3 Pro model.

For more information, see [Answer generation model versions and
lifecycle](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models) and [Gemini
3 Pro](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-pro).

---
## 2026-02-05

### Feature

**Vertex AI Search: MCP server (Public Preview)**

Vertex AI Search has a Model Context Protocol (MCP) server hosted at the
following endpoint: `https://discoveryengine.googleapis.com/mcp`

This feature is in Public Preview. For more information, see [MCP Reference:
discoveryengine.googleapis.com](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/mcp).

---
## 2026-01-26

### Feature

**Vertex AI Search: Change the pricing model for apps and data stores**

There are two pricing models for apps and data stores: the general model
(pay-as-you-go consumption-based) and the configurable subscription model (a
monthly subscription).

If you have enabled configurable pricing for your project, you can change the
pricing model for apps and data stores from configurable to general, as well as
from general to configurable. See [Disable configurable
pricing](https://docs.cloud.google.com/generative-ai-app-builder/docs/enable-configurable-pricing#disable-configurable-pricing).

---
## 2025-12-16

### Feature

**Vertex AI Search: Filter searches by document-level relevance (Public Preview)**

When searching in your Vertex AI Search app, you can specify
document-level relevance filters so that only the documents that meet the
filter threshold are returned as results.

You can specify either the relevance threshold or semantic-relevance threshold to
filter documents by relevance based on keyword and semantic search similarity.

This feature is in Public Preview. For more information, see
[Filter searches by document-level relevance](https://docs.cloud.google.com/generative-ai-app-builder/docs/filter-by-relevance).

---
## 2025-12-09

### Feature

**Vertex AI Search: Configurable pricing for custom search (GA)**

Configurable pricing is available for custom search apps and data stores.

Configurable pricing offers a flexible alternative to the default pay-as-you-go
model. Configurable pricing lets you to choose a subscription that fits your
needs. There are two subscriptions, one for storage and one for search queries,
plus add-ons that let you add more features according to your needs.

For storage, the minimum subscription is 50 GiB/month and the available
add-on is semantic embedding. For search queries, the minimum subscription is
1000 queries per minute per project, and the available add-ons are semantic
query, KPI & personalization, and AI overview.

After you set up configurable pricing for a project, apply configurable pricing
to apps and data stores as needed. In a project, you can have some apps and
data store using the general pricing and others using configurable pricing.

Configurable pricing is generally available (GA). For more information, see
[Enable configurable pricing for custom
search](https://docs.cloud.google.com/generative-ai-app-builder/docs/enable-configurable-pricing) and [Vertex
AI Search pricing](https://docs.cloud.google.com/generative-ai-app-builder/pricing).

---
## 2025-11-24

### Feature

**Vertex AI Search: Natural language query filters (GA)**

For queries on structured data stores, the natural language queries can be
reformulated as filters and a residual query. For example, "Find a coffee shop
serving banana bread" becomes `"query": "banana bread", "filter": "type":
ANY("cafe")`.

The natural-language query understanding feature only applies to custom search
apps attached to a single, structured, data store.

By default, a hard restriction filter is applied, but a softer, boost-like
filter can be used instead.

This feature is generally available (GA). For more information, see [Filter with
natural language
understanding](https://docs.cloud.google.com/generative-ai-app-builder/docs/natural-language-queries).

---
## 2025-11-21

### Feature

**Vertex AI Search: Allowlist fields for natural language query understanding**

You can specify an allowlist of fields to be used for filter extraction. If you
have some fields, perhaps for internal use, that you don't want to be used in
filters, then specify an allowlist to restrict the fields that can be used.

For more information, see [Specify fields for natural-language
queries](https://docs.cloud.google.com/generative-ai-app-builder/docs/natural-language-queries#search-nl-allowlist).

---
## 2025-11-20

### Feature

**Vertex AI Search: Updated file size restrictions for unstructured data**

The file size restrictions for unstructured data import have been unified. For
unstructured data, you can import files up to 200 MB regardless of the
parser type.

For more information, see [Unstructured
data](https://docs.cloud.google.com/generative-ai-app-builder/docs/prepare-data#unstructured).

---
## 2025-11-14

### Feature

**Vertex AI Search: Gemini layout parser (Public Preview)**

For data stores with unstructured documents, you can use Gemini to
get layout analysis and content extraction on PDF files. Layout parsing
with Gemini provides high quality table recognition, improved reading order and
more accurate text recognition.

This feature is in Public Preview. For more information, see [Parse and chunk
documents](https://docs.cloud.google.com/generative-ai-app-builder/docs/parse-chunk-documents).

---
## 2025-11-05

### Feature

**Vertex AI Search: Layout parser support for DOCX, PPTX, and XLSX (GA)**

With the layout parser, support for parsing DOCX, PPTX, and XLSX file formats is
Generally Available (GA). Both the layout and digital parsers can parse PDF,
HTML, DOCX, PPTX, and XLSX files.
For more information about the parsers, see [Parse and chunk
documents](https://docs.cloud.google.com/generative-ai-app-builder/docs/parse-chunk-documents).

**Important:** If you have been using the layout parser for these file formats,
you will now be billed when parsing new documents. For
information about layout parser pricing, see [Document AI feature
pricing](https://cloud.google.com/document-ai/pricing).

---
## 2025-10-02

### Changed

**Vertex AI Search: Renamed from AI Applications**

The AI Applications product has been renamed as Vertex AI Search in the following contexts:

* The documentation set. See [What is Vertex AI Search?](https://docs.cloud.google.com/generative-ai-app-builder/docs/introduction)
* The marketing collateral. See [Vertex AI Search](https://docs.cloud.google.com/enterprise-search).

What has not changed:

* The user interface in the Google Cloud console is still referred to as AI Applications. See [AI Applications](https://console.cloud.google.com/gen-app-builder).
* The APIs still use the DiscoveryEngine API endpoints. See [APIs and reference](https://docs.cloud.google.com/generative-ai-app-builder/docs/apis).

Despite the rebrand, the product functionality remains the same.

---
