---
title: "Create an AI Search instance."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an AI Search instance.

Path: API Reference › AI Search

`POST /accounts/{account_id}/ai-search/namespaces/{namespace}/instances`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances`

Create a new AI Search instance with the given configuration. If type is omitted or null, a non-blank HTTP(S) source infers web-crawler and any other source infers r2; r2 sources must name an existing bucket. A missing or blank source without a type creates a managed upload-only instance.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-namespace-create-instance.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-create-instance.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Request body

- `id` (`ai-search-namespace-create-instance.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `ai_gateway_id` (`ai-search-namespace-create-instance.ai_gateway_id`; string, optional, nullable)
- `ai_search_model` (`ai-search-namespace-create-instance.ai_search_model`; string, optional, nullable) — A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.
- `cache` (`ai-search-namespace-create-instance.cache`; boolean, optional)
  - default: `true`
- `cache_threshold` (`ai-search-namespace-create-instance.cache_threshold`; string, optional)
  - one of `"super_strict_match"`, `"close_enough"`, `"flexible_friend"`, `"anything_goes"` · default: `"close_enough"`
- `cache_ttl` (`ai-search-namespace-create-instance.cache_ttl`; any of, optional) — Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).
  - default: `172800`
  - any of the following:
    - `number`: one of `600`
    - `number`: one of `1800`
    - `number`: one of `3600`
    - `number`: one of `7200`
    - `number`: one of `21600`
    - `number`: one of `43200`
    - `number`: one of `86400`
    - `number`: one of `172800`
    - `number`: one of `259200`
    - `number`: one of `518400`
- `chunk` (`ai-search-namespace-create-instance.chunk`; boolean, optional)
  - default: `true`
- `chunk_overlap` (`ai-search-namespace-create-instance.chunk_overlap`; integer, optional)
  - maximum: `30` · minimum: `0` · default: `10`
- `chunk_size` (`ai-search-namespace-create-instance.chunk_size`; integer, optional)
  - minimum: `64`
- `custom_metadata` (`ai-search-namespace-create-instance.custom_metadata`; array of object, optional)
  - `data_type` (`ai-search-namespace-create-instance.custom_metadata.data_type`; string, required)
    - one of `"text"`, `"number"`, `"boolean"`, `"datetime"`
  - `field_name` (`ai-search-namespace-create-instance.custom_metadata.field_name`; string, required)
    - maxLength: `64` · minLength: `1`
- `embedding_model` (`ai-search-namespace-create-instance.embedding_model`; string, optional, nullable)
- `fusion_method` (`ai-search-namespace-create-instance.fusion_method`; string, optional)
  - one of `"max"`, `"rrf"` · default: `"rrf"`
- `hybrid_search_enabled` (`ai-search-namespace-create-instance.hybrid_search_enabled`; boolean, optional, deprecated) — Deprecated — use index_method instead. Defaults to true for new instances; set false to create a vector-only instance.
- `index_method` (`ai-search-namespace-create-instance.index_method`; object, optional) — Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.
  - `keyword` (`ai-search-namespace-create-instance.index_method.keyword`; boolean, required) — Enable keyword (BM25) storage backend.
  - `vector` (`ai-search-namespace-create-instance.index_method.vector`; boolean, required) — Enable vector (embedding) storage backend.
- `indexing_options` (`ai-search-namespace-create-instance.indexing_options`; object, optional, nullable)
  - `file_summary` (`ai-search-namespace-create-instance.indexing_options.file_summary`; boolean, optional) — Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item's context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance's AI Gateway. Changing this triggers a full re-index. Defaults to false.
    - default: `false`
  - `keyword_tokenizer` (`ai-search-namespace-create-instance.indexing_options.keyword_tokenizer`; string, optional) — Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.
    - one of `"porter"`, `"trigram"` · default: `"porter"`
  - `use_ocr` (`ai-search-namespace-create-instance.indexing_options.use_ocr`; boolean, optional) — Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.
    - default: `false`
- `max_num_results` (`ai-search-namespace-create-instance.max_num_results`; integer, optional)
  - maximum: `50` · minimum: `1` · default: `10`
- `metadata` (`ai-search-namespace-create-instance.metadata`; object, optional)
  - `created_from_aisearch_wizard` (`ai-search-namespace-create-instance.metadata.created_from_aisearch_wizard`; boolean, optional)
  - `created_from_emdash_plugin` (`ai-search-namespace-create-instance.metadata.created_from_emdash_plugin`; object, optional)
    - `type` (`ai-search-namespace-create-instance.metadata.created_from_emdash_plugin.type`; string, required)
      - one of `"native"`, `"rest"`
    - `version` (`ai-search-namespace-create-instance.metadata.created_from_emdash_plugin.version`; string, required)
  - `worker_domain` (`ai-search-namespace-create-instance.metadata.worker_domain`; string, optional)
- `public_endpoint_params` (`ai-search-namespace-create-instance.public_endpoint_params`; object, optional)
  - `authorized_hosts` (`ai-search-namespace-create-instance.public_endpoint_params.authorized_hosts`; array of string, optional)
  - `chat_completions_endpoint` (`ai-search-namespace-create-instance.public_endpoint_params.chat_completions_endpoint`; object, optional)
    - `disabled` (`ai-search-namespace-create-instance.public_endpoint_params.chat_completions_endpoint.disabled`; boolean, optional) — Disable chat completions endpoint for this public endpoint.
      - default: `false`
  - `custom_domains` (`ai-search-namespace-create-instance.public_endpoint_params.custom_domains`; array of string, optional, nullable) — Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).
    - maxLength: `253` · minLength: `1`
  - `default_domain_enabled` (`ai-search-namespace-create-instance.public_endpoint_params.default_domain_enabled`; boolean, optional) — When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.
    - default: `true`
  - `enabled` (`ai-search-namespace-create-instance.public_endpoint_params.enabled`; boolean, optional)
    - default: `false`
  - `mcp` (`ai-search-namespace-create-instance.public_endpoint_params.mcp`; object, optional)
    - `description` (`ai-search-namespace-create-instance.public_endpoint_params.mcp.description`; string, optional)
      - default: `"Finds exactly what you're looking for"`
    - `disabled` (`ai-search-namespace-create-instance.public_endpoint_params.mcp.disabled`; boolean, optional) — Disable MCP endpoint for this public endpoint.
      - default: `false`
  - `rate_limit` (`ai-search-namespace-create-instance.public_endpoint_params.rate_limit`; object, optional)
    - `period_ms` (`ai-search-namespace-create-instance.public_endpoint_params.rate_limit.period_ms`; integer, optional)
      - maximum: `3600000` · minimum: `60000`
    - `requests` (`ai-search-namespace-create-instance.public_endpoint_params.rate_limit.requests`; integer, optional)
      - minimum: `1`
    - `technique` (`ai-search-namespace-create-instance.public_endpoint_params.rate_limit.technique`; string, optional)
      - one of `"fixed"`, `"sliding"`
  - `search_endpoint` (`ai-search-namespace-create-instance.public_endpoint_params.search_endpoint`; object, optional)
    - `disabled` (`ai-search-namespace-create-instance.public_endpoint_params.search_endpoint.disabled`; boolean, optional) — Disable search endpoint for this public endpoint.
      - default: `false`
- `reranking` (`ai-search-namespace-create-instance.reranking`; boolean, optional)
  - default: `false`
- `reranking_model` (`ai-search-namespace-create-instance.reranking_model`; string, optional, nullable)
- `retrieval_options` (`ai-search-namespace-create-instance.retrieval_options`; object, optional, nullable)
  - `boost_by` (`ai-search-namespace-create-instance.retrieval_options.boost_by`; array of object, optional) — Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to 'asc' for numeric/datetime fields and 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field.
    - example: `[{"direction":"desc","field":"timestamp"}]`
    - `field` (`ai-search-namespace-create-instance.retrieval_options.boost_by.field`; string, required) — Metadata field name to boost by. Use 'timestamp' for document freshness, or any custom_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not_exists); text/boolean fields only support exists/not_exists.
      - maxLength: `64` · minLength: `1` · example: `"timestamp"`
    - `direction` (`ai-search-namespace-create-instance.retrieval_options.boost_by.direction`; string, optional) — Boost direction. 'desc' = higher values rank higher (e.g. newer timestamps). 'asc' = lower values rank higher. 'exists' = boost chunks that have the field. 'not_exists' = boost chunks that lack the field. Optional — defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields.
      - one of `"asc"`, `"desc"`, `"exists"`, `"not_exists"`
  - `keyword_match_mode` (`ai-search-namespace-create-instance.retrieval_options.keyword_match_mode`; string, optional) — Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to 'and'.
    - one of `"and"`, `"or"`
- `rewrite_model` (`ai-search-namespace-create-instance.rewrite_model`; string, optional, nullable) — A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.
- `rewrite_query` (`ai-search-namespace-create-instance.rewrite_query`; boolean, optional)
  - default: `false`
- `score_threshold` (`ai-search-namespace-create-instance.score_threshold`; number, optional) — Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.
  - maximum: `1` · minimum: `0`
- `search_for_agents` (`ai-search-namespace-create-instance.search_for_agents`; object, optional, nullable) — Search for Agents configuration: the zone and hostname whose agent traffic this instance answers. A new or changed value needs a non-empty zone_id and hostname without colons, a non-empty zone_name, and a canonical DNS hostname (lowercase, no trailing dot) not used by another namespace of the account. Set to null to remove it; omitting it keeps the current value. A null returns error 7133 while the server's current view does not yet show a valid stored link: retry the unlink once the link is visible on read; on unrelated updates, omit search_for_agents. On update, changing it cannot include paused (even unchanged) or a tokenizer change that requires a keyword index reset (error 7134), nor be combined with a public endpoint change that restricts access or cannot be classified safely, or with any submitted custom_domains (error 7110): send those in a separate update. A concurrent update can return error 7133; retry after the Retry-After delay. A value that conflicts with another Search for Agents change in the same request returns error 7132.
  - `hostname` (`ai-search-namespace-create-instance.search_for_agents.hostname`; string, required) — Canonical DNS hostname served by Search for Agents.
  - `zone_id` (`ai-search-namespace-create-instance.search_for_agents.zone_id`; string, required) — Zone ID of the hostname.
  - `zone_name` (`ai-search-namespace-create-instance.search_for_agents.zone_name`; string, required) — Name of the zone that owns the hostname.
- `source` (`ai-search-namespace-create-instance.source`; string, optional, nullable) — The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.
- `source_params` (`ai-search-namespace-create-instance.source_params`; object, optional, nullable)
  - `d1` (`ai-search-namespace-create-instance.source_params.d1`; object, optional) — D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include_items and exclude_items match each row's item key, `<id>.md`; a submitted source_params replaces both lists (an omitted list is cleared), so omit source_params to keep them.
    - `query` (`ai-search-namespace-create-instance.source_params.d1.query`; string, required) — Read-only SELECT query run against the D1 database. It must return an `id` column that uniquely identifies each row. Columns named `title` and `content` set the document title and body, and up to 5 `meta_*` columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance's token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.
      - maxLength: `10000` · minLength: `1`
    - `template` (`ai-search-namespace-create-instance.source_params.d1.template`; string, optional) — How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content_only renders the title and content (labelled fields only when there is no content); key_value renders every column as name: value; json renders every column as a JSON object.
      - one of `"labelled"`, `"content_only"`, `"key_value"`, `"json"` · default: `"labelled"`
  - `exclude_items` (`ai-search-namespace-create-instance.source_params.exclude_items`; array of string, optional) — List of path patterns to exclude. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /admin/** matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.
    - maxLength: `500` · pattern: `^[*/\\]?[\w\-/.\\?*:=&%]+$` · example: `["/admin/**","/private/**","**\\temp\\**"]`
  - `include_items` (`ai-search-namespace-create-instance.source_params.include_items`; array of string, optional) — List of path patterns to include. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /blog/** matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.
    - maxLength: `500` · pattern: `^[*/\\]?[\w\-/.\\?*:=&%]+$` · example: `["/blog/**","/docs/**/*.html","**\\blog\\**.html"]`
  - `prefix` (`ai-search-namespace-create-instance.source_params.prefix`; string, optional)
  - `r2_jurisdiction` (`ai-search-namespace-create-instance.source_params.r2_jurisdiction`; string, optional)
    - default: `"default"`
  - `web_crawler` (`ai-search-namespace-create-instance.source_params.web_crawler`; object, optional)
    - default: `{"parse_type":"sitemap"}`
    - `discover_options` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options`; object, optional) — Options for parse_type 'discover', where Browser Run discovers URLs through link following and sitemaps. Ignored for 'sitemap'.
      - `depth` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options.depth`; number, optional) — Maximum link-follow depth from the seed URL.
        - maximum: `100000` · minimum: `1` · default: `5` · example: `5`
      - `include_external_links` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options.include_external_links`; boolean, optional) — Follow links that point outside the source domain. Must stay `false` because discover crawls only cover the zone you own.
        - default: `false` · example: `false`
      - `include_subdomains` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options.include_subdomains`; boolean, optional) — Follow links to subdomains of the source host.
        - default: `false` · example: `false`
      - `limit` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options.limit`; number, optional) — Maximum number of pages to crawl (1-100000).
        - maximum: `100000` · minimum: `1` · default: `100000` · example: `10000`
      - `max_age` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options.max_age`; number, optional) — Maximum content age in seconds to accept (0–604800).
        - maximum: `604800` · minimum: `0` · default: `86400` · example: `86400`
      - `source` (`ai-search-namespace-create-instance.source_params.web_crawler.discover_options.source`; string, optional) — Where the crawler looks for URLs: 'sitemaps' reads sitemap XML only, 'links' follows page links only, 'all' does both.
        - one of `"all"`, `"sitemaps"`, `"links"` · default: `"all"` · example: `"all"`
    - `parse_options` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options`; object, optional)
      - `browser_rendering_wait_until` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.browser_rendering_wait_until`; string, optional) — Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with `parse_options` default to `networkidle0` when this is omitted. When unset, per-page rendering uses `networkidle2` and discover-mode `/crawl` uses Browser Rendering's default. An update that omits `source_params` keeps the stored value, while one that replaces `source_params` without it clears it. Use `load` or `domcontentloaded` for pages that keep network connections open and never reach network idle. Ignored when `use_browser_rendering` is false.
        - one of `"load"`, `"domcontentloaded"`, `"networkidle0"`, `"networkidle2"` · example: `"load"`
      - `content_selector` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.content_selector`; array of object, optional) — List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.
        - example: `[{"path":"**/blog/**","selector":"article div.post-body"},{"path":"**/docs/**","selector":"main"}]`
        - `path` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.content_selector.path`; string, required) — Glob pattern to match against the page URL path. Uses standard glob syntax: * matches within a segment, ** crosses directories.
          - maxLength: `200` · minLength: `1` · example: `"**/article/**"`
        - `selector` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.content_selector.selector`; string, required) — CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, `, $, {, }, \. Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.
          - maxLength: `200` · minLength: `1` · example: `"article div.post-body"`
      - `include_headers` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.include_headers`; map of string, optional) — Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.
        - example: `{"cache-control":"no-cache, no-store"}`
      - `include_images` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.include_images`; boolean, optional)
        - default: `false`
      - `specific_sitemaps` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.specific_sitemaps`; array of string, optional) — List of specific sitemap URLs to use for crawling. Only valid when parse_type is 'sitemap'.
        - format: `uri` · example: `["https://example.com/sitemap.xml","https://example.com/blog-sitemap.xml"]`
      - `use_browser_rendering` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_options.use_browser_rendering`; boolean, optional)
        - default: `true`
    - `parse_type` (`ai-search-namespace-create-instance.source_params.web_crawler.parse_type`; string, optional) — How the crawler finds URLs. 'sitemap' reads XML sitemaps; 'discover' follows links recursively and requires the source to belong to a Verified zone on this account.
      - one of `"sitemap"`, `"discover"` · default: `"sitemap"` · example: `"sitemap"`
- `sync_interval` (`ai-search-namespace-create-instance.sync_interval`; any of, optional) — Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).
  - any of the following:
    - `number`: one of `900`
    - `number`: one of `1800`
    - `number`: one of `3600`
    - `number`: one of `7200`
    - `number`: one of `14400`
    - `number`: one of `21600`
    - `number`: one of `43200`
    - `number`: one of `86400`
- `token_id` (`ai-search-namespace-create-instance.token_id`; string, optional)
  - format: `uuid`
- `type` (`ai-search-namespace-create-instance.type`; string, optional, nullable) — Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source_params.d1.query.
  - one of `"r2"`, `"web-crawler"`, `"d1"`, `null`

## Example request

```json
{
  "ai_gateway_id": "string",
  "ai_search_model": "string",
  "cache": true,
  "cache_threshold": "super_strict_match",
  "cache_ttl": 172800,
  "chunk": true,
  "chunk_overlap": 10,
  "chunk_size": 64,
  "custom_metadata": [
    {
      "data_type": "text",
      "field_name": "string"
    }
  ],
  "embedding_model": "string",
  "fusion_method": "max",
  "hybrid_search_enabled": true,
  "id": "my-ai-search",
  "index_method": {
    "keyword": true,
    "vector": true
  },
  "indexing_options": {
    "file_summary": false,
    "keyword_tokenizer": "porter",
    "use_ocr": false
  },
  "max_num_results": 10,
  "metadata": {
    "created_from_aisearch_wizard": true,
    "created_from_emdash_plugin": {
      "type": "native",
      "version": "string"
    },
    "worker_domain": "string"
  },
  "public_endpoint_params": {
    "authorized_hosts": [
      "string"
    ],
    "chat_completions_endpoint": {
      "disabled": false
    },
    "custom_domains": [
      "search.example.com"
    ],
    "default_domain_enabled": true,
    "enabled": false,
    "mcp": {
      "description": "Finds exactly what you're looking for",
      "disabled": false
    },
    "rate_limit": {
      "period_ms": 60000,
      "requests": 1,
      "technique": "fixed"
    },
    "search_endpoint": {
      "disabled": false
    }
  },
  "reranking": false,
  "reranking_model": "string",
  "retrieval_options": {
    "boost_by": [
      {
        "direction": "desc",
        "field": "timestamp"
      }
    ],
    "keyword_match_mode": "and"
  },
  "rewrite_model": "string",
  "rewrite_query": false,
  "score_threshold": 1,
  "search_for_agents": {
    "hostname": "string",
    "zone_id": "string",
    "zone_name": "string"
  },
  "source": "string",
  "source_params": {
    "d1": {
      "query": "string",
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
    "prefix": "string",
    "r2_jurisdiction": "default",
    "web_crawler": {
      "parse_type": "sitemap"
    }
  },
  "sync_interval": 900,
  "token_id": "dcfe3e92-730b-4db5-9f1c-9e10c2f62d39",
  "type": "r2"
}
```

## Code samples

### cf CLI

```cf
cf ai-search create <id> \
    --namespace <namespace>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"my-ai-search"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const instance = await client.aiSearch.namespaces.instances.create('my-namespace', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  id: 'my-ai-search',
});

console.log(instance.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
instance = client.aisearch.namespaces.instances.create(
    namespace="my-namespace",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    id="my-ai-search",
)
print(instance.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  instance, err := client.AISearch.Namespaces.Instances.New(
    context.TODO(),
    "my-namespace",
    ai_search.NamespaceInstanceNewParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
      ID: cloudflare.F("my-ai-search"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", instance.ID)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_instance.

# Import an existing cloudflare_ai_search_instance:
# terraform import cloudflare_ai_search_instance.example '<account_id>/<id>'
```

## Responses

### 201

Returns the new instance.

#### Example

```json
{
  "result": {
    "ai_gateway_id": "string",
    "ai_search_model": "string",
    "cache": true,
    "cache_threshold": "super_strict_match",
    "cache_ttl": 172800,
    "chunk_overlap": 10,
    "chunk_size": 64,
    "created_at": "2019-08-24T14:15:22Z",
    "created_by": "string",
    "custom_metadata": [
      {
        "data_type": "text",
        "field_name": "string"
      }
    ],
    "embedding_model": "string",
    "enable": true,
    "engine_version": 0,
    "fusion_method": "max",
    "hybrid_search_enabled": true,
    "id": "my-ai-search",
    "index_method": {
      "keyword": true,
      "vector": true
    },
    "indexing_options": {
      "file_summary": false,
      "keyword_tokenizer": "porter",
      "use_ocr": false
    },
    "last_activity": "2019-08-24T14:15:22Z",
    "max_num_results": 10,
    "metadata": {
      "created_from_aisearch_wizard": true,
      "created_from_emdash_plugin": {
        "type": "native",
        "version": "string"
      },
      "worker_domain": "string"
    },
    "modified_at": "2019-08-24T14:15:22Z",
    "modified_by": "string",
    "namespace": "string",
    "paused": true,
    "public_endpoint_id": "string",
    "public_endpoint_params": {
      "authorized_hosts": [
        "string"
      ],
      "chat_completions_endpoint": {
        "disabled": false
      },
      "custom_domains": [
        "search.example.com"
      ],
      "default_domain_enabled": true,
      "enabled": false,
      "mcp": {
        "description": "Finds exactly what you're looking for",
        "disabled": false
      },
      "rate_limit": {
        "period_ms": 60000,
        "requests": 1,
        "technique": "fixed"
      },
      "search_endpoint": {
        "disabled": false
      }
    },
    "reranking": false,
    "reranking_model": "string",
    "retrieval_options": {
      "boost_by": [
        {
          "direction": "desc",
          "field": "timestamp"
        }
      ],
      "keyword_match_mode": "and"
    },
    "rewrite_model": "string",
    "rewrite_query": false,
    "score_threshold": 1,
    "search_for_agents": {
      "hostname": "string",
      "zone_id": "string",
      "zone_name": "string"
    },
    "source": "string",
    "source_params": {
      "d1": {
        "query": "string",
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
      "prefix": "string",
      "r2_jurisdiction": "default",
      "web_crawler": {
        "parse_type": "sitemap"
      }
    },
    "status": "string",
    "sync_interval": 900,
    "token_id": "dcfe3e92-730b-4db5-9f1c-9e10c2f62d39",
    "type": "r2"
  },
  "success": true
}
```

- `result` (`ai-search-namespace-create-instance.response.201.result`; object, required)
  - `created_at` (`ai-search-namespace-create-instance.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`ai-search-namespace-create-instance.response.201.result.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
  - `modified_at` (`ai-search-namespace-create-instance.response.201.result.modified_at`; string, required)
    - format: `date-time`
  - `search_for_agents` (`ai-search-namespace-create-instance.response.201.result.search_for_agents`; object, required, nullable) — Search for Agents configuration: the zone and hostname whose agent traffic this instance answers. A new or changed value needs a non-empty zone_id and hostname without colons, a non-empty zone_name, and a canonical DNS hostname (lowercase, no trailing dot) not used by another namespace of the account. Set to null to remove it; omitting it keeps the current value. A null returns error 7133 while the server's current view does not yet show a valid stored link: retry the unlink once the link is visible on read; on unrelated updates, omit search_for_agents. On update, changing it cannot include paused (even unchanged) or a tokenizer change that requires a keyword index reset (error 7134), nor be combined with a public endpoint change that restricts access or cannot be classified safely, or with any submitted custom_domains (error 7110): send those in a separate update. A concurrent update can return error 7133; retry after the Retry-After delay. A value that conflicts with another Search for Agents change in the same request returns error 7132.
    - `hostname` (`ai-search-namespace-create-instance.response.201.result.search_for_agents.hostname`; string, required) — Hostname served by Search for Agents.
    - `zone_id` (`ai-search-namespace-create-instance.response.201.result.search_for_agents.zone_id`; string, required) — Zone ID of the hostname.
    - `zone_name` (`ai-search-namespace-create-instance.response.201.result.search_for_agents.zone_name`; string, required) — Name of the zone that owns the hostname.
  - `ai_gateway_id` (`ai-search-namespace-create-instance.response.201.result.ai_gateway_id`; string, optional, nullable)
  - `ai_search_model` (`ai-search-namespace-create-instance.response.201.result.ai_search_model`; string, optional, nullable) — A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.
  - `cache` (`ai-search-namespace-create-instance.response.201.result.cache`; boolean, optional)
    - default: `true`
  - `cache_threshold` (`ai-search-namespace-create-instance.response.201.result.cache_threshold`; string, optional)
    - one of `"super_strict_match"`, `"close_enough"`, `"flexible_friend"`, `"anything_goes"` · default: `"close_enough"`
  - `cache_ttl` (`ai-search-namespace-create-instance.response.201.result.cache_ttl`; any of, optional) — Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).
    - default: `172800`
    - any of the following:
      - `number`: one of `600`
      - `number`: one of `1800`
      - `number`: one of `3600`
      - `number`: one of `7200`
      - `number`: one of `21600`
      - `number`: one of `43200`
      - `number`: one of `86400`
      - `number`: one of `172800`
      - `number`: one of `259200`
      - `number`: one of `518400`
  - `chunk_overlap` (`ai-search-namespace-create-instance.response.201.result.chunk_overlap`; integer, optional)
    - maximum: `30` · minimum: `0` · default: `10`
  - `chunk_size` (`ai-search-namespace-create-instance.response.201.result.chunk_size`; integer, optional)
    - minimum: `64`
  - `created_by` (`ai-search-namespace-create-instance.response.201.result.created_by`; string, optional, nullable)
  - `custom_metadata` (`ai-search-namespace-create-instance.response.201.result.custom_metadata`; array of object, optional)
    - `data_type` (`ai-search-namespace-create-instance.response.201.result.custom_metadata.data_type`; string, required)
      - one of `"text"`, `"number"`, `"boolean"`, `"datetime"`
    - `field_name` (`ai-search-namespace-create-instance.response.201.result.custom_metadata.field_name`; string, required)
      - maxLength: `64` · minLength: `1`
  - `embedding_model` (`ai-search-namespace-create-instance.response.201.result.embedding_model`; string, optional, nullable)
  - `enable` (`ai-search-namespace-create-instance.response.201.result.enable`; boolean, optional)
  - `engine_version` (`ai-search-namespace-create-instance.response.201.result.engine_version`; number, optional)
  - `fusion_method` (`ai-search-namespace-create-instance.response.201.result.fusion_method`; string, optional)
    - one of `"max"`, `"rrf"` · default: `"rrf"`
  - `hybrid_search_enabled` (`ai-search-namespace-create-instance.response.201.result.hybrid_search_enabled`; boolean, optional, deprecated) — Deprecated — use index_method instead. Defaults to true for new instances; set false to create a vector-only instance.
  - `index_method` (`ai-search-namespace-create-instance.response.201.result.index_method`; object, optional) — Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.
    - `keyword` (`ai-search-namespace-create-instance.response.201.result.index_method.keyword`; boolean, required) — Enable keyword (BM25) storage backend.
    - `vector` (`ai-search-namespace-create-instance.response.201.result.index_method.vector`; boolean, required) — Enable vector (embedding) storage backend.
  - `indexing_options` (`ai-search-namespace-create-instance.response.201.result.indexing_options`; object, optional, nullable)
    - `file_summary` (`ai-search-namespace-create-instance.response.201.result.indexing_options.file_summary`; boolean, optional) — Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item's context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance's AI Gateway. Changing this triggers a full re-index. Defaults to false.
      - default: `false`
    - `keyword_tokenizer` (`ai-search-namespace-create-instance.response.201.result.indexing_options.keyword_tokenizer`; string, optional) — Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.
      - one of `"porter"`, `"trigram"` · default: `"porter"`
    - `use_ocr` (`ai-search-namespace-create-instance.response.201.result.indexing_options.use_ocr`; boolean, optional) — Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.
      - default: `false`
  - `last_activity` (`ai-search-namespace-create-instance.response.201.result.last_activity`; string, optional, nullable)
    - format: `date-time`
  - `max_num_results` (`ai-search-namespace-create-instance.response.201.result.max_num_results`; integer, optional)
    - maximum: `50` · minimum: `1` · default: `10`
  - `metadata` (`ai-search-namespace-create-instance.response.201.result.metadata`; object, optional)
    - `created_from_aisearch_wizard` (`ai-search-namespace-create-instance.response.201.result.metadata.created_from_aisearch_wizard`; boolean, optional)
    - `created_from_emdash_plugin` (`ai-search-namespace-create-instance.response.201.result.metadata.created_from_emdash_plugin`; object, optional)
      - `type` (`ai-search-namespace-create-instance.response.201.result.metadata.created_from_emdash_plugin.type`; string, required)
        - one of `"native"`, `"rest"`
      - `version` (`ai-search-namespace-create-instance.response.201.result.metadata.created_from_emdash_plugin.version`; string, required)
    - `worker_domain` (`ai-search-namespace-create-instance.response.201.result.metadata.worker_domain`; string, optional)
  - `modified_by` (`ai-search-namespace-create-instance.response.201.result.modified_by`; string, optional, nullable)
  - `namespace` (`ai-search-namespace-create-instance.response.201.result.namespace`; string, optional, nullable)
    - pattern: `^[a-z0-9]([a-z0-9-]{0,26}[a-z0-9])?$`
  - `paused` (`ai-search-namespace-create-instance.response.201.result.paused`; boolean, optional)
  - `public_endpoint_id` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_id`; string, optional, nullable)
  - `public_endpoint_params` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params`; object, optional)
    - `authorized_hosts` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.authorized_hosts`; array of string, optional)
    - `chat_completions_endpoint` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.chat_completions_endpoint`; object, optional)
      - `disabled` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.chat_completions_endpoint.disabled`; boolean, optional) — Disable chat completions endpoint for this public endpoint.
        - default: `false`
    - `custom_domains` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.custom_domains`; array of string, optional, nullable) — Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).
      - maxLength: `253` · minLength: `1`
    - `default_domain_enabled` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.default_domain_enabled`; boolean, optional) — When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.
      - default: `true`
    - `enabled` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.enabled`; boolean, optional)
      - default: `false`
    - `mcp` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.mcp`; object, optional)
      - `description` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.mcp.description`; string, optional)
        - default: `"Finds exactly what you're looking for"`
      - `disabled` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.mcp.disabled`; boolean, optional) — Disable MCP endpoint for this public endpoint.
        - default: `false`
    - `rate_limit` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.rate_limit`; object, optional)
      - `period_ms` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.rate_limit.period_ms`; integer, optional)
        - maximum: `3600000` · minimum: `60000`
      - `requests` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.rate_limit.requests`; integer, optional)
        - minimum: `1`
      - `technique` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.rate_limit.technique`; string, optional)
        - one of `"fixed"`, `"sliding"`
    - `search_endpoint` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.search_endpoint`; object, optional)
      - `disabled` (`ai-search-namespace-create-instance.response.201.result.public_endpoint_params.search_endpoint.disabled`; boolean, optional) — Disable search endpoint for this public endpoint.
        - default: `false`
  - `reranking` (`ai-search-namespace-create-instance.response.201.result.reranking`; boolean, optional)
    - default: `false`
  - `reranking_model` (`ai-search-namespace-create-instance.response.201.result.reranking_model`; string, optional, nullable)
  - `retrieval_options` (`ai-search-namespace-create-instance.response.201.result.retrieval_options`; object, optional, nullable)
    - `boost_by` (`ai-search-namespace-create-instance.response.201.result.retrieval_options.boost_by`; array of object, optional) — Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to 'asc' for numeric/datetime fields and 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field.
      - example: `[{"direction":"desc","field":"timestamp"}]`
      - `field` (`ai-search-namespace-create-instance.response.201.result.retrieval_options.boost_by.field`; string, required) — Metadata field name to boost by. Use 'timestamp' for document freshness, or any custom_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not_exists); text/boolean fields only support exists/not_exists.
        - maxLength: `64` · minLength: `1` · example: `"timestamp"`
      - `direction` (`ai-search-namespace-create-instance.response.201.result.retrieval_options.boost_by.direction`; string, optional) — Boost direction. 'desc' = higher values rank higher (e.g. newer timestamps). 'asc' = lower values rank higher. 'exists' = boost chunks that have the field. 'not_exists' = boost chunks that lack the field. Optional — defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields.
        - one of `"asc"`, `"desc"`, `"exists"`, `"not_exists"`
    - `keyword_match_mode` (`ai-search-namespace-create-instance.response.201.result.retrieval_options.keyword_match_mode`; string, optional) — Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to 'and'.
      - one of `"and"`, `"or"`
  - `rewrite_model` (`ai-search-namespace-create-instance.response.201.result.rewrite_model`; string, optional, nullable) — A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.
  - `rewrite_query` (`ai-search-namespace-create-instance.response.201.result.rewrite_query`; boolean, optional)
    - default: `false`
  - `score_threshold` (`ai-search-namespace-create-instance.response.201.result.score_threshold`; number, optional) — Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.
    - maximum: `1` · minimum: `0`
  - `source` (`ai-search-namespace-create-instance.response.201.result.source`; string, optional, nullable) — The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.
  - `source_params` (`ai-search-namespace-create-instance.response.201.result.source_params`; object, optional, nullable)
    - `d1` (`ai-search-namespace-create-instance.response.201.result.source_params.d1`; object, optional) — D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include_items and exclude_items match each row's item key, `<id>.md`; a submitted source_params replaces both lists (an omitted list is cleared), so omit source_params to keep them.
      - `query` (`ai-search-namespace-create-instance.response.201.result.source_params.d1.query`; string, required) — Read-only SELECT query run against the D1 database. It must return an `id` column that uniquely identifies each row. Columns named `title` and `content` set the document title and body, and up to 5 `meta_*` columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance's token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.
        - maxLength: `10000` · minLength: `1`
      - `template` (`ai-search-namespace-create-instance.response.201.result.source_params.d1.template`; string, optional) — How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content_only renders the title and content (labelled fields only when there is no content); key_value renders every column as name: value; json renders every column as a JSON object.
        - one of `"labelled"`, `"content_only"`, `"key_value"`, `"json"` · default: `"labelled"`
    - `exclude_items` (`ai-search-namespace-create-instance.response.201.result.source_params.exclude_items`; array of string, optional) — List of path patterns to exclude. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /admin/** matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.
      - maxLength: `500` · pattern: `^[*/\\]?[\w\-/.\\?*:=&%]+$` · example: `["/admin/**","/private/**","**\\temp\\**"]`
    - `include_items` (`ai-search-namespace-create-instance.response.201.result.source_params.include_items`; array of string, optional) — List of path patterns to include. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /blog/** matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.
      - maxLength: `500` · pattern: `^[*/\\]?[\w\-/.\\?*:=&%]+$` · example: `["/blog/**","/docs/**/*.html","**\\blog\\**.html"]`
    - `prefix` (`ai-search-namespace-create-instance.response.201.result.source_params.prefix`; string, optional)
    - `r2_jurisdiction` (`ai-search-namespace-create-instance.response.201.result.source_params.r2_jurisdiction`; string, optional)
      - default: `"default"`
    - `web_crawler` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler`; object, optional)
      - default: `{"parse_type":"sitemap"}`
      - `discover_options` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options`; object, optional) — Options for parse_type 'discover', where Browser Run discovers URLs through link following and sitemaps. Ignored for 'sitemap'.
        - `depth` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options.depth`; number, optional) — Maximum link-follow depth from the seed URL.
          - maximum: `100000` · minimum: `1` · default: `5` · example: `5`
        - `include_external_links` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options.include_external_links`; boolean, optional) — Follow links that point outside the source domain. Must stay `false` because discover crawls only cover the zone you own.
          - default: `false` · example: `false`
        - `include_subdomains` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options.include_subdomains`; boolean, optional) — Follow links to subdomains of the source host.
          - default: `false` · example: `false`
        - `limit` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options.limit`; number, optional) — Maximum number of pages to crawl (1-100000).
          - maximum: `100000` · minimum: `1` · default: `100000` · example: `10000`
        - `max_age` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options.max_age`; number, optional) — Maximum content age in seconds to accept (0–604800).
          - maximum: `604800` · minimum: `0` · default: `86400` · example: `86400`
        - `source` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.discover_options.source`; string, optional) — Where the crawler looks for URLs: 'sitemaps' reads sitemap XML only, 'links' follows page links only, 'all' does both.
          - one of `"all"`, `"sitemaps"`, `"links"` · default: `"all"` · example: `"all"`
      - `parse_options` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options`; object, optional)
        - `browser_rendering_wait_until` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.browser_rendering_wait_until`; string, optional) — Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with `parse_options` default to `networkidle0` when this is omitted. When unset, per-page rendering uses `networkidle2` and discover-mode `/crawl` uses Browser Rendering's default. An update that omits `source_params` keeps the stored value, while one that replaces `source_params` without it clears it. Use `load` or `domcontentloaded` for pages that keep network connections open and never reach network idle. Ignored when `use_browser_rendering` is false.
          - one of `"load"`, `"domcontentloaded"`, `"networkidle0"`, `"networkidle2"` · example: `"load"`
        - `content_selector` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.content_selector`; array of object, optional) — List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.
          - example: `[{"path":"**/blog/**","selector":"article div.post-body"},{"path":"**/docs/**","selector":"main"}]`
          - `path` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.content_selector.path`; string, required) — Glob pattern to match against the page URL path. Uses standard glob syntax: * matches within a segment, ** crosses directories.
            - maxLength: `200` · minLength: `1` · example: `"**/article/**"`
          - `selector` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.content_selector.selector`; string, required) — CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, `, $, {, }, \. Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.
            - maxLength: `200` · minLength: `1` · example: `"article div.post-body"`
        - `include_headers` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.include_headers`; map of string, optional) — Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.
          - example: `{"cache-control":"no-cache, no-store"}`
        - `include_images` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.include_images`; boolean, optional)
          - default: `false`
        - `specific_sitemaps` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.specific_sitemaps`; array of string, optional) — List of specific sitemap URLs to use for crawling. Only valid when parse_type is 'sitemap'.
          - format: `uri` · example: `["https://example.com/sitemap.xml","https://example.com/blog-sitemap.xml"]`
        - `use_browser_rendering` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_options.use_browser_rendering`; boolean, optional)
          - default: `true`
      - `parse_type` (`ai-search-namespace-create-instance.response.201.result.source_params.web_crawler.parse_type`; string, optional) — How the crawler finds URLs. 'sitemap' reads XML sitemaps; 'discover' follows links recursively and requires the source to belong to a Verified zone on this account.
        - one of `"sitemap"`, `"discover"` · default: `"sitemap"` · example: `"sitemap"`
  - `status` (`ai-search-namespace-create-instance.response.201.result.status`; string, optional)
  - `sync_interval` (`ai-search-namespace-create-instance.response.201.result.sync_interval`; any of, optional) — Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).
    - any of the following:
      - `number`: one of `900`
      - `number`: one of `1800`
      - `number`: one of `3600`
      - `number`: one of `7200`
      - `number`: one of `14400`
      - `number`: one of `21600`
      - `number`: one of `43200`
      - `number`: one of `86400`
  - `token_id` (`ai-search-namespace-create-instance.response.201.result.token_id`; string, optional)
    - format: `uuid`
  - `type` (`ai-search-namespace-create-instance.response.201.result.type`; string, optional, nullable) — Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source_params.d1.query.
    - one of `"r2"`, `"web-crawler"`, `"d1"`, `null`
- `success` (`ai-search-namespace-create-instance.response.201.success`; boolean, required)

### 400

Ai search instance invalid token.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-create-instance.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-create-instance.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-create-instance.response.400.errors.message`; string, required)
- `success` (`ai-search-namespace-create-instance.response.400.success`; boolean, required)
  - one of `false`

### 403

Max instances reached.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-create-instance.response.403.errors`; array of object, required)
  - `code` (`ai-search-namespace-create-instance.response.403.errors.code`; number, required)
  - `message` (`ai-search-namespace-create-instance.response.403.errors.message`; string, required)
- `success` (`ai-search-namespace-create-instance.response.403.success`; boolean, required)
  - one of `false`

### 409

Search for agents hostname used by another namespace; Search for agents requires default namespace; Ai search instance deletion in progress.

#### Example

```json
{
  "errors": [
    {
      "code": 7106,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-create-instance.response.409.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-namespace-create-instance.response.409.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-create-instance.response.409.errors.1`)
      - `code` (`ai-search-namespace-create-instance.response.409.errors.1.code`; number, required)
        - one of `7106`
    - `object` (`ai-search-namespace-create-instance.response.409.errors.2`)
      - `code` (`ai-search-namespace-create-instance.response.409.errors.2.code`; number, required)
        - one of `7109`
    - `object` (`ai-search-namespace-create-instance.response.409.errors.3`)
      - `code` (`ai-search-namespace-create-instance.response.409.errors.3.code`; number, required)
        - one of `7124`
- `success` (`ai-search-namespace-create-instance.response.409.success`; boolean, required)
  - one of `false`

### 503

Unable to connect to ai search; Ai search temporarily unavailable.

#### Example

```json
{
  "errors": [
    {
      "code": 7017,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-create-instance.response.503.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-namespace-create-instance.response.503.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-create-instance.response.503.errors.1`)
      - `code` (`ai-search-namespace-create-instance.response.503.errors.1.code`; number, required)
        - one of `7017`
    - `object` (`ai-search-namespace-create-instance.response.503.errors.2`)
      - `code` (`ai-search-namespace-create-instance.response.503.errors.2.code`; number, required)
        - one of `7125`
- `success` (`ai-search-namespace-create-instance.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/methods/create/index.md
