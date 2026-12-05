---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Update an AI Search instance.
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Search](https://developers.cloudflare.com/api/resources/ai_search)

[Namespaces](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces)

[Instances](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Update an AI Search instance.

PUT/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}

Updates the configuration of an AI Search instance.

##### Security

<details>

<summary>API Token</summary>



The preferred authorization scheme for interacting with the Cloudflare API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/create-token/">Create a token</a>.

**Example:**<code>Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY</code>

</details>

<details>

<summary>API Email + API Key</summary>



The previous authorization scheme for interacting with the Cloudflare API, used in conjunction with a Global API key.

**Example:**<code>X-Auth-Email: user@example.com</code>

The previous authorization scheme for interacting with the Cloudflare API. When possible, use API tokens instead of Global API keys.

**Example:**<code>X-Auth-Key: 144c9defac04969c7bfad8efaa8ea194</code>

</details>

##### Accepted Permissions (at least one required)

`AI Search Write` `Auto Rag Write`

##### P ath ParametersExpand Collapse

account\_id: string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

namespace: string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%20default%20%3E%20(param)%20namespace%20%3E%20(schema)>)

id: string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%20default%20%3E%20(param)%20id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

ai\_gateway\_id: optional string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20ai_gateway_id%20%3E%20(schema)>)

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20ai_search_model%20%3E%20(schema)>)

cache: optional boolean

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20cache%20%3E%20(schema)>)

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20cache_threshold%20%3E%20(schema)>)

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20cache_ttl%20%3E%20(schema)>)

chunk: optional boolean

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20chunk%20%3E%20(schema)>)

chunk\_overlap: optional number

maximum30

minimum0

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20chunk_overlap%20%3E%20(schema)>)

chunk\_size: optional number

minimum64

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20chunk_size%20%3E%20(schema)>)

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20custom_metadata%20%3E%20(schema)>)

embedding\_model: optional string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20embedding_model%20%3E%20(schema)>)

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20fusion_method%20%3E%20(schema)>)

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20index_method%20%3E%20(schema)>)

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20indexing_options%20%3E%20(schema)>)

max\_num\_results: optional number

maximum50

minimum1

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20max_num_results%20%3E%20(schema)>)

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20metadata%20%3E%20(schema)>)

paused: optional boolean

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20paused%20%3E%20(schema)>)

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20public_endpoint_params%20%3E%20(schema)>)

reranking: optional boolean

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20reranking%20%3E%20(schema)>)

reranking\_model: optional string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20reranking_model%20%3E%20(schema)>)

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20retrieval_options%20%3E%20(schema)>)

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20rewrite_model%20%3E%20(schema)>)

rewrite\_query: optional boolean

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20rewrite_query%20%3E%20(schema)>)

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20score_threshold%20%3E%20(schema)>)

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20source%20%3E%20(schema)>)

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration of a d1 instance; ignored for other types. An omitted d1, query, or template keeps its stored value. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: optional string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored. Omit to keep the stored query.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object. Omit to keep the stored template.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20source_params%20%3E%20(schema)>)

Deprecatedsummarization: optional boolean

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing\_options.file\_summary instead.

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20summarization%20%3E%20(schema)>)

Deprecatedsummarization\_model: optional string

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing\_options.file\_summary instead.

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20summarization_model%20%3E%20(schema)>)

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20sync_interval%20%3E%20(schema)>)

system\_prompt\_ai\_search: optional string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20system_prompt_ai_search%20%3E%20(schema)>)

Deprecatedsystem\_prompt\_index\_summarization: optional string

Deprecated and has no effect. Use indexing\_options.file\_summary instead.

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20system_prompt_index_summarization%20%3E%20(schema)>)

system\_prompt\_rewrite\_query: optional string

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20system_prompt_rewrite_query%20%3E%20(schema)>)

token\_id: optional string

formatuuid

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20token_id%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: boolean

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(method)%20update%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Update an AI Search instance.

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID \
    -X PUT \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "id": "my-ai-search",
    "created_at": "2019-12-27T18:11:19.117Z",
    "modified_at": "2019-12-27T18:11:19.117Z",
    "ai_gateway_id": "ai_gateway_id",
    "ai_search_model": "ai_search_model",
    "cache": true,
    "cache_threshold": "super_strict_match",
    "cache_ttl": 600,
    "chunk_overlap": 0,
    "chunk_size": 64,
    "created_by": "created_by",
    "custom_metadata": [
      {
        "data_type": "text",
        "field_name": "x"
      }
    ],
    "embedding_model": "embedding_model",
    "enable": true,
    "engine_version": 0,
    "fusion_method": "max",
    "hybrid_search_enabled": true,
    "index_method": {
      "keyword": true,
      "vector": true
    },
    "indexing_options": {
      "file_summary": true,
      "keyword_tokenizer": "porter",
      "use_ocr": true
    },
    "last_activity": "2019-12-27T18:11:19.117Z",
    "max_num_results": 1,
    "metadata": {
      "created_from_aisearch_wizard": true,
      "created_from_emdash_plugin": {
        "type": "native",
        "version": "version"
      },
      "worker_domain": "worker_domain"
    },
    "modified_by": "modified_by",
    "namespace": "namespace",
    "paused": true,
    "public_endpoint_id": "public_endpoint_id",
    "public_endpoint_params": {
      "authorized_hosts": [
        "string"
      ],
      "chat_completions_endpoint": {
        "disabled": true
      },
      "custom_domains": [
        "search.example.com"
      ],
      "default_domain_enabled": true,
      "enabled": true,
      "mcp": {
        "description": "description",
        "disabled": true
      },
      "rate_limit": {
        "period_ms": 60000,
        "requests": 1,
        "technique": "fixed"
      },
      "search_endpoint": {
        "disabled": true
      }
    },
    "reranking": true,
    "reranking_model": "reranking_model",
    "retrieval_options": {
      "boost_by": [
        {
          "field": "timestamp",
          "direction": "desc"
        }
      ],
      "keyword_match_mode": "and"
    },
    "rewrite_model": "rewrite_model",
    "rewrite_query": true,
    "score_threshold": 0,
    "source": "source",
    "source_params": {
      "d1": {
        "query": "x",
        "template": "labelled"
      },
      "exclude_items": [
        "/admin/**",
        "/private/**",
        "**\\temp\\**"
      ],
      "include_items": [
        "/blog/**",
        "/docs/**/*.html",
        "**\\blog\\**.html"
      ],
      "prefix": "prefix",
      "r2_jurisdiction": "r2_jurisdiction",
      "web_crawler": {
        "discover_options": {
          "depth": 5,
          "include_external_links": false,
          "include_subdomains": false,
          "limit": 10000,
          "max_age": 86400,
          "source": "all"
        },
        "parse_options": {
          "browser_rendering_wait_until": "load",
          "content_selector": [
            {
              "path": "**/blog/**",
              "selector": "article div.post-body"
            },
            {
              "path": "**/docs/**",
              "selector": "main"
            }
          ],
          "include_headers": {
            "cache-control": "no-cache, no-store"
          },
          "include_images": true,
          "specific_sitemaps": [
            "https://example.com/sitemap.xml",
            "https://example.com/blog-sitemap.xml"
          ],
          "use_browser_rendering": true
        },
        "parse_type": "sitemap"
      }
    },
    "status": "status",
    "sync_interval": 900,
    "token_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "type": "r2"
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "result": {
    "id": "my-ai-search",
    "created_at": "2019-12-27T18:11:19.117Z",
    "modified_at": "2019-12-27T18:11:19.117Z",
    "ai_gateway_id": "ai_gateway_id",
    "ai_search_model": "ai_search_model",
    "cache": true,
    "cache_threshold": "super_strict_match",
    "cache_ttl": 600,
    "chunk_overlap": 0,
    "chunk_size": 64,
    "created_by": "created_by",
    "custom_metadata": [
      {
        "data_type": "text",
        "field_name": "x"
      }
    ],
    "embedding_model": "embedding_model",
    "enable": true,
    "engine_version": 0,
    "fusion_method": "max",
    "hybrid_search_enabled": true,
    "index_method": {
      "keyword": true,
      "vector": true
    },
    "indexing_options": {
      "file_summary": true,
      "keyword_tokenizer": "porter",
      "use_ocr": true
    },
    "last_activity": "2019-12-27T18:11:19.117Z",
    "max_num_results": 1,
    "metadata": {
      "created_from_aisearch_wizard": true,
      "created_from_emdash_plugin": {
        "type": "native",
        "version": "version"
      },
      "worker_domain": "worker_domain"
    },
    "modified_by": "modified_by",
    "namespace": "namespace",
    "paused": true,
    "public_endpoint_id": "public_endpoint_id",
    "public_endpoint_params": {
      "authorized_hosts": [
        "string"
      ],
      "chat_completions_endpoint": {
        "disabled": true
      },
      "custom_domains": [
        "search.example.com"
      ],
      "default_domain_enabled": true,
      "enabled": true,
      "mcp": {
        "description": "description",
        "disabled": true
      },
      "rate_limit": {
        "period_ms": 60000,
        "requests": 1,
        "technique": "fixed"
      },
      "search_endpoint": {
        "disabled": true
      }
    },
    "reranking": true,
    "reranking_model": "reranking_model",
    "retrieval_options": {
      "boost_by": [
        {
          "field": "timestamp",
          "direction": "desc"
        }
      ],
      "keyword_match_mode": "and"
    },
    "rewrite_model": "rewrite_model",
    "rewrite_query": true,
    "score_threshold": 0,
    "source": "source",
    "source_params": {
      "d1": {
        "query": "x",
        "template": "labelled"
      },
      "exclude_items": [
        "/admin/**",
        "/private/**",
        "**\\temp\\**"
      ],
      "include_items": [
        "/blog/**",
        "/docs/**/*.html",
        "**\\blog\\**.html"
      ],
      "prefix": "prefix",
      "r2_jurisdiction": "r2_jurisdiction",
      "web_crawler": {
        "discover_options": {
          "depth": 5,
          "include_external_links": false,
          "include_subdomains": false,
          "limit": 10000,
          "max_age": 86400,
          "source": "all"
        },
        "parse_options": {
          "browser_rendering_wait_until": "load",
          "content_selector": [
            {
              "path": "**/blog/**",
              "selector": "article div.post-body"
            },
            {
              "path": "**/docs/**",
              "selector": "main"
            }
          ],
          "include_headers": {
            "cache-control": "no-cache, no-store"
          },
          "include_images": true,
          "specific_sitemaps": [
            "https://example.com/sitemap.xml",
            "https://example.com/blog-sitemap.xml"
          ],
          "use_browser_rendering": true
        },
        "parse_type": "sitemap"
      }
    },
    "status": "status",
    "sync_interval": 900,
    "token_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "type": "r2"
  },
  "success": true
}
```