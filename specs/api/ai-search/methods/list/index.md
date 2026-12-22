---
title: "List AI Search instances."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List AI Search instances.

Path: API Reference › AI Search

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances`

Lists all AI Search instances in the account.

Accepted token permissions (at least one required): `AI Search Metadata Read`, `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-namespace-list-instances.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-list-instances.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Query parameters

- `page` (`ai-search-namespace-list-instances.query.page`; integer, optional) — Page number (1-indexed).
  - maximum: `10000` · minimum: `1` · default: `1` · example: `1`
- `per_page` (`ai-search-namespace-list-instances.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`
- `search` (`ai-search-namespace-list-instances.query.search`; string, optional) — Filter instances whose id contains this string (case-insensitive).
  - maxLength: `64`
- `hostname` (`ai-search-namespace-list-instances.query.hostname`; string, optional) — Return only instances with this exact Search for Agents hostname (case-insensitive).
  - maxLength: `253` · minLength: `1`
- `order_by` (`ai-search-namespace-list-instances.query.order_by`; string, optional) — Field to order results by.
  - one of `"created_at"` · default: `"created_at"`
- `order_by_direction` (`ai-search-namespace-list-instances.query.order_by_direction`; string, optional) — Order direction.
  - one of `"asc"`, `"desc"` · default: `"desc"`

## Code samples

### cf CLI

```cf
cf ai-search list \
    --namespace <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const instanceListResponse of client.aiSearch.namespaces.instances.list('my-namespace', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
})) {
  console.log(instanceListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.aisearch.namespaces.instances.list(
    namespace="my-namespace",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
)
page = page.result[0]
print(page.id)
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
  page, err := client.AISearch.Namespaces.Instances.List(
    context.TODO(),
    "my-namespace",
    ai_search.NamespaceInstanceListParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_instance.

# No HCL example is available for cloudflare_ai_search_instances.
```

## Responses

### 200

List of instances.

#### Example

```json
{
  "result": [
    {
      "ai_gateway_id": "string",
      "ai_search_model": "string",
      "cache": true,
      "cache_threshold": "super_strict_match",
      "cache_ttl": 600,
      "chunk": true,
      "chunk_overlap": 0,
      "chunk_size": 0,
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
      "id": "string",
      "index_method": {
        "keyword": true,
        "vector": true
      },
      "indexing_options": {
        "file_summary": true,
        "keyword_tokenizer": "porter",
        "use_ocr": true
      },
      "last_activity": "2019-08-24T14:15:22Z",
      "max_num_results": 0,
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
          "disabled": true
        },
        "custom_domains": [
          "string"
        ],
        "default_domain_enabled": true,
        "enabled": true,
        "mcp": {
          "description": "string",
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
      "reranking_model": "string",
      "retrieval_options": {
        "boost_by": [
          {
            "dataType": "number",
            "direction": "asc",
            "field": "string"
          }
        ],
        "keyword_match_mode": "and"
      },
      "rewrite_model": "string",
      "rewrite_query": true,
      "score_threshold": 0,
      "search_for_agents": {
        "hostname": "string",
        "zone_id": "string",
        "zone_name": "string"
      },
      "source": "string",
      "source_params": {
        "d1": {
          "query": "string",
          "template": "string"
        },
        "exclude_items": [
          "string"
        ],
        "include_items": [
          "string"
        ],
        "prefix": "string",
        "r2_jurisdiction": "string",
        "web_crawler": {
          "discover_options": {
            "depth": 1,
            "include_external_links": true,
            "include_subdomains": true,
            "limit": 1,
            "max_age": 604800,
            "source": "all"
          },
          "parse_options": {
            "browser_rendering_wait_until": "load",
            "content_selector": [
              {}
            ],
            "include_headers": {
              "property1": "string",
              "property2": "string"
            },
            "include_images": true,
            "specific_sitemaps": [
              "http://example.com"
            ],
            "use_browser_rendering": true
          },
          "parse_type": "sitemap"
        }
      },
      "status": "string",
      "summarization": true,
      "summarization_model": "string",
      "sync_interval": 900,
      "system_prompt_ai_search": "string",
      "system_prompt_index_summarization": "string",
      "system_prompt_rewrite_query": "string",
      "token_id": "string",
      "type": "r2"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`ai-search-namespace-list-instances.response.200.result`; array of object, required)
  - `ai_gateway_id` (`ai-search-namespace-list-instances.response.200.result.ai_gateway_id`; string, required, nullable)
  - `ai_search_model` (`ai-search-namespace-list-instances.response.200.result.ai_search_model`; string, required, nullable)
  - `cache` (`ai-search-namespace-list-instances.response.200.result.cache`; boolean, required)
  - `cache_threshold` (`ai-search-namespace-list-instances.response.200.result.cache_threshold`; string, required, nullable)
    - one of `"super_strict_match"`, `"close_enough"`, `"flexible_friend"`, `"anything_goes"`, `null`
  - `cache_ttl` (`ai-search-namespace-list-instances.response.200.result.cache_ttl`; any of, required)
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
  - `chunk` (`ai-search-namespace-list-instances.response.200.result.chunk`; boolean, required)
  - `chunk_overlap` (`ai-search-namespace-list-instances.response.200.result.chunk_overlap`; number, required, nullable)
  - `chunk_size` (`ai-search-namespace-list-instances.response.200.result.chunk_size`; number, required, nullable)
  - `created_at` (`ai-search-namespace-list-instances.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `created_by` (`ai-search-namespace-list-instances.response.200.result.created_by`; string, required, nullable)
  - `custom_metadata` (`ai-search-namespace-list-instances.response.200.result.custom_metadata`; array of object, required, nullable)
    - `data_type` (`ai-search-namespace-list-instances.response.200.result.custom_metadata.data_type`; string, required)
      - one of `"text"`, `"number"`, `"boolean"`, `"datetime"`
    - `field_name` (`ai-search-namespace-list-instances.response.200.result.custom_metadata.field_name`; string, required)
  - `embedding_model` (`ai-search-namespace-list-instances.response.200.result.embedding_model`; string, required, nullable)
  - `enable` (`ai-search-namespace-list-instances.response.200.result.enable`; boolean, required)
  - `engine_version` (`ai-search-namespace-list-instances.response.200.result.engine_version`; number, required)
  - `fusion_method` (`ai-search-namespace-list-instances.response.200.result.fusion_method`; string, required)
    - one of `"max"`, `"rrf"`
  - `hybrid_search_enabled` (`ai-search-namespace-list-instances.response.200.result.hybrid_search_enabled`; boolean, required)
  - `id` (`ai-search-namespace-list-instances.response.200.result.id`; string, required)
  - `index_method` (`ai-search-namespace-list-instances.response.200.result.index_method`; object, required)
    - `keyword` (`ai-search-namespace-list-instances.response.200.result.index_method.keyword`; boolean, required)
    - `vector` (`ai-search-namespace-list-instances.response.200.result.index_method.vector`; boolean, required)
  - `indexing_options` (`ai-search-namespace-list-instances.response.200.result.indexing_options`; object, required, nullable)
    - `file_summary` (`ai-search-namespace-list-instances.response.200.result.indexing_options.file_summary`; boolean, optional) — Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item's context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance's AI Gateway. Changing this triggers a full re-index. Defaults to false.
    - `keyword_tokenizer` (`ai-search-namespace-list-instances.response.200.result.indexing_options.keyword_tokenizer`; string, optional)
      - one of `"porter"`, `"trigram"`
    - `use_ocr` (`ai-search-namespace-list-instances.response.200.result.indexing_options.use_ocr`; boolean, optional)
  - `last_activity` (`ai-search-namespace-list-instances.response.200.result.last_activity`; string, required, nullable)
    - format: `date-time`
  - `max_num_results` (`ai-search-namespace-list-instances.response.200.result.max_num_results`; number, required, nullable)
  - `metadata` (`ai-search-namespace-list-instances.response.200.result.metadata`; object, required, nullable)
    - `created_from_aisearch_wizard` (`ai-search-namespace-list-instances.response.200.result.metadata.created_from_aisearch_wizard`; boolean, optional)
    - `created_from_emdash_plugin` (`ai-search-namespace-list-instances.response.200.result.metadata.created_from_emdash_plugin`; object, optional)
      - `type` (`ai-search-namespace-list-instances.response.200.result.metadata.created_from_emdash_plugin.type`; string, required)
        - one of `"native"`, `"rest"`
      - `version` (`ai-search-namespace-list-instances.response.200.result.metadata.created_from_emdash_plugin.version`; string, required)
    - `worker_domain` (`ai-search-namespace-list-instances.response.200.result.metadata.worker_domain`; string, optional)
  - `modified_at` (`ai-search-namespace-list-instances.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `modified_by` (`ai-search-namespace-list-instances.response.200.result.modified_by`; string, required, nullable)
  - `namespace` (`ai-search-namespace-list-instances.response.200.result.namespace`; string, required)
    - pattern: `^[a-z0-9]([a-z0-9-]{0,26}[a-z0-9])?$`
  - `paused` (`ai-search-namespace-list-instances.response.200.result.paused`; boolean, required)
  - `public_endpoint_id` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_id`; string, required, nullable)
  - `public_endpoint_params` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params`; object, required, nullable)
    - `authorized_hosts` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.authorized_hosts`; array of string, optional)
    - `chat_completions_endpoint` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.chat_completions_endpoint`; object, optional)
      - `disabled` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.chat_completions_endpoint.disabled`; boolean, optional)
    - `custom_domains` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.custom_domains`; array of string, optional, nullable)
      - maxLength: `253` · minLength: `1` · pattern: `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,}$`
    - `default_domain_enabled` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.default_domain_enabled`; boolean, optional)
    - `enabled` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.enabled`; boolean, optional)
    - `mcp` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.mcp`; object, optional)
      - `description` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.mcp.description`; string, optional)
      - `disabled` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.mcp.disabled`; boolean, optional)
    - `rate_limit` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.rate_limit`; object, optional)
      - `period_ms` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.rate_limit.period_ms`; integer, optional)
        - maximum: `3600000` · minimum: `60000`
      - `requests` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.rate_limit.requests`; integer, optional)
        - minimum: `1`
      - `technique` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.rate_limit.technique`; string, optional)
        - one of `"fixed"`, `"sliding"`
    - `search_endpoint` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.search_endpoint`; object, optional)
      - `disabled` (`ai-search-namespace-list-instances.response.200.result.public_endpoint_params.search_endpoint.disabled`; boolean, optional)
  - `reranking` (`ai-search-namespace-list-instances.response.200.result.reranking`; boolean, required)
  - `reranking_model` (`ai-search-namespace-list-instances.response.200.result.reranking_model`; string, required, nullable)
  - `retrieval_options` (`ai-search-namespace-list-instances.response.200.result.retrieval_options`; object, required, nullable)
    - `boost_by` (`ai-search-namespace-list-instances.response.200.result.retrieval_options.boost_by`; array of object, optional)
      - `field` (`ai-search-namespace-list-instances.response.200.result.retrieval_options.boost_by.field`; string, required)
        - maxLength: `64` · minLength: `1`
      - `dataType` (`ai-search-namespace-list-instances.response.200.result.retrieval_options.boost_by.dataType`; string, optional)
        - one of `"number"`, `"datetime"`, `"text"`, `"boolean"`
      - `direction` (`ai-search-namespace-list-instances.response.200.result.retrieval_options.boost_by.direction`; string, optional)
        - one of `"asc"`, `"desc"`, `"exists"`, `"not_exists"`
    - `keyword_match_mode` (`ai-search-namespace-list-instances.response.200.result.retrieval_options.keyword_match_mode`; string, optional)
      - one of `"and"`, `"or"`
  - `rewrite_model` (`ai-search-namespace-list-instances.response.200.result.rewrite_model`; string, required, nullable)
  - `rewrite_query` (`ai-search-namespace-list-instances.response.200.result.rewrite_query`; boolean, required)
  - `score_threshold` (`ai-search-namespace-list-instances.response.200.result.score_threshold`; number, required, nullable)
  - `search_for_agents` (`ai-search-namespace-list-instances.response.200.result.search_for_agents`; object, required, nullable) — Search for Agents configuration: the zone and hostname whose agent traffic this instance answers, or null when it has none.
    - `hostname` (`ai-search-namespace-list-instances.response.200.result.search_for_agents.hostname`; string, required) — Hostname served by Search for Agents.
    - `zone_id` (`ai-search-namespace-list-instances.response.200.result.search_for_agents.zone_id`; string, required) — Zone ID of the hostname.
    - `zone_name` (`ai-search-namespace-list-instances.response.200.result.search_for_agents.zone_name`; string, required) — Name of the zone that owns the hostname.
  - `source` (`ai-search-namespace-list-instances.response.200.result.source`; string, required, nullable)
  - `source_params` (`ai-search-namespace-list-instances.response.200.result.source_params`; object, required, nullable)
    - `d1` (`ai-search-namespace-list-instances.response.200.result.source_params.d1`; object, optional) — D1 source configuration of a d1 instance.
      - `query` (`ai-search-namespace-list-instances.response.200.result.source_params.d1.query`; string, optional) — Read-only SELECT query run against the D1 database. It must return an `id` column that uniquely identifies each row. Columns named `title` and `content` set the document title and body, and up to 5 `meta_*` columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance's token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.
      - `template` (`ai-search-namespace-list-instances.response.200.result.source_params.d1.template`; string, optional) — How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content_only renders the title and content (labelled fields only when there is no content); key_value renders every column as name: value; json renders every column as a JSON object.
    - `exclude_items` (`ai-search-namespace-list-instances.response.200.result.source_params.exclude_items`; array of string, optional)
    - `include_items` (`ai-search-namespace-list-instances.response.200.result.source_params.include_items`; array of string, optional)
    - `prefix` (`ai-search-namespace-list-instances.response.200.result.source_params.prefix`; string, optional)
    - `r2_jurisdiction` (`ai-search-namespace-list-instances.response.200.result.source_params.r2_jurisdiction`; string, optional)
    - `web_crawler` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler`; object, optional)
      - `discover_options` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options`; object, optional)
        - `depth` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options.depth`; number, optional)
          - maximum: `100000` · minimum: `1`
        - `include_external_links` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options.include_external_links`; boolean, optional)
        - `include_subdomains` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options.include_subdomains`; boolean, optional)
        - `limit` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options.limit`; number, optional) — Maximum number of pages to crawl. New values have a maximum of 100000; instances configured before that cap may report a higher stored value, which the crawler clamps at run time.
          - maximum: `100000` · minimum: `1`
        - `max_age` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options.max_age`; number, optional)
          - maximum: `604800` · minimum: `0`
        - `source` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.discover_options.source`; string, optional)
          - one of `"all"`, `"sitemaps"`, `"links"`
      - `parse_options` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options`; object, optional)
        - `browser_rendering_wait_until` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.browser_rendering_wait_until`; string, optional)
          - one of `"load"`, `"domcontentloaded"`, `"networkidle0"`, `"networkidle2"`
        - `content_selector` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.content_selector`; array of object, optional)
          - `path` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.content_selector.path`; string, required)
            - maxLength: `200` · minLength: `1`
          - `selector` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.content_selector.selector`; string, required)
            - maxLength: `200` · minLength: `1`
        - `include_headers` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.include_headers`; map of string, optional)
        - `include_images` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.include_images`; boolean, optional)
        - `specific_sitemaps` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.specific_sitemaps`; array of string, optional)
          - format: `uri`
        - `use_browser_rendering` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_options.use_browser_rendering`; boolean, optional)
      - `parse_type` (`ai-search-namespace-list-instances.response.200.result.source_params.web_crawler.parse_type`; string, optional)
        - one of `"sitemap"`, `"discover"`
  - `status` (`ai-search-namespace-list-instances.response.200.result.status`; string, required)
  - `summarization` (`ai-search-namespace-list-instances.response.200.result.summarization`; boolean, required, deprecated) — Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing_options.file_summary instead.
  - `summarization_model` (`ai-search-namespace-list-instances.response.200.result.summarization_model`; string, required, nullable, deprecated) — Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing_options.file_summary instead.
  - `sync_interval` (`ai-search-namespace-list-instances.response.200.result.sync_interval`; any of, required)
    - any of the following:
      - `number`: one of `900`
      - `number`: one of `1800`
      - `number`: one of `3600`
      - `number`: one of `7200`
      - `number`: one of `14400`
      - `number`: one of `21600`
      - `number`: one of `43200`
      - `number`: one of `86400`
  - `system_prompt_ai_search` (`ai-search-namespace-list-instances.response.200.result.system_prompt_ai_search`; string, required, nullable)
  - `system_prompt_index_summarization` (`ai-search-namespace-list-instances.response.200.result.system_prompt_index_summarization`; string, required, nullable, deprecated) — Deprecated and has no effect. Use indexing_options.file_summary instead.
  - `system_prompt_rewrite_query` (`ai-search-namespace-list-instances.response.200.result.system_prompt_rewrite_query`; string, required, nullable)
  - `token_id` (`ai-search-namespace-list-instances.response.200.result.token_id`; string, required, nullable)
  - `type` (`ai-search-namespace-list-instances.response.200.result.type`; string, required, nullable)
    - one of `"r2"`, `"web-crawler"`, `"d1"`, `null`
- `result_info` (`ai-search-namespace-list-instances.response.200.result_info`; object, required)
  - `count` (`ai-search-namespace-list-instances.response.200.result_info.count`; number, required)
  - `page` (`ai-search-namespace-list-instances.response.200.result_info.page`; number, required)
  - `per_page` (`ai-search-namespace-list-instances.response.200.result_info.per_page`; number, required)
  - `total_count` (`ai-search-namespace-list-instances.response.200.result_info.total_count`; number, required)
- `success` (`ai-search-namespace-list-instances.response.200.success`; boolean, required)
  - one of `true`

### 400

Input Validation Error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-list-instances.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-list-instances.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-list-instances.response.400.errors.message`; string, required)
  - `path` (`ai-search-namespace-list-instances.response.400.errors.path`; array of string, required)
- `success` (`ai-search-namespace-list-instances.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/methods/list/index.md
