---
title: "Search rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search rules

Path: API Reference › Cloudforce One › Rules

`GET /accounts/{account_id}/cloudforce-one/rules/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/search`

Search rules using hybrid, vector, keyword, or exact retrieval, backed by AI Search with a SQL fallback.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-search-rules.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `query` (`cloudforce-one-search-rules.query.query`; string, required) — Natural-language or keyword search query.
  - maxLength: `500` · minLength: `1` · example: `"obfuscated proxy worker"`
- `namespace` (`cloudforce-one-search-rules.query.namespace`; any of, optional) — Selects namespaces. Repeat the parameter to select multiple namespaces (for example, namespace=foo&namespace=bar).
  - example: `["yara/workers","yara/dns_record"]`
  - any of the following: `string`, `array<string>`
- `path` (`cloudforce-one-search-rules.query.path`; any of, optional) — Selects paths with exact-match semantics. Omit the parameter to return rules from all paths. Pass an empty string (path=) to return only rules with an empty or uncategorized path. Pass a value (for example, path=yara) to match that exact path. Repeat the parameter (for example, path=yara&path=expr) to OR-match multiple paths with SQL `IN (...)` semantics. The `recursive` flag affects only customer-account namespace selection.
  - example: `["yara/workers"]`
  - any of the following: `string`, `array<string>`
- `recursive` (`cloudforce-one-search-rules.query.recursive`; string, optional) — For customer accounts, true enables descendant matching for namespaces. Paths always use exact matching.
  - one of `"true"`, `"false"` · example: `"true"`
- `search` (`cloudforce-one-search-rules.query.search`; string, optional)
  - example: `"malicious"`
- `is_public` (`cloudforce-one-search-rules.query.is_public`; string, optional) — Limits rules to the specified public visibility.
  - one of `"true"`, `"false"` · example: `"true"`
- `limit` (`cloudforce-one-search-rules.query.limit`; number, optional)
  - maximum: `100` · minimum: `1` · default: `50` · example: `50`
- `offset` (`cloudforce-one-search-rules.query.offset`; number, optional)
  - minimum: `0` · default: `0` · example: `0`
- `mode` (`cloudforce-one-search-rules.query.mode`; string, optional) — Retrieval strategy used for the query.
  - one of `"exact"`, `"hybrid"`, `"vector"`, `"keyword"` · default: `"hybrid"` · example: `"hybrid"`
- `language` (`cloudforce-one-search-rules.query.language`; string, optional) — Limits results to the specified rule language.
  - one of `"yara"`, `"js"` · example: `"yara"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules search \
    --query <query>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "query=$QUERY"
```

## Responses

### 200

Hybrid and semantic rule search results.

#### Example

```json
{
  "fallback": false,
  "interpreted": {
    "filters": {
      "property1": {},
      "property2": {}
    },
    "retrieval_type": "string"
  },
  "mode": "hybrid",
  "results": [
    {
      "content": "rule example { condition: true }",
      "created_at": 1679529600000,
      "created_by": "user@example.com",
      "description": "Detects malicious proxy workers",
      "enabled": true,
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "is_public": false,
      "meta": [
        {
          "key": "string",
          "type": "string",
          "value": "string"
        }
      ],
      "name": "block-malicious-workers",
      "namespaces": [
        "yara/workers"
      ],
      "path": "yara/workers",
      "pending_approval_id": 0,
      "pending_change": {
        "approval_id": 12345,
        "requested_at": 1679529600000,
        "requested_by": "user@example.com",
        "type": "update"
      },
      "structured_source": "string",
      "updated_at": 1679529600000,
      "updated_by": "user@example.com",
      "score": 0.87,
      "scoring_details": {
        "fusion_method": "string",
        "keyword_rank": 0,
        "keyword_score": 0,
        "reranking_score": 0,
        "vector_rank": 0,
        "vector_score": 0
      }
    }
  ],
  "total": 12
}
```

- `mode` (`cloudforce-one-search-rules.response.200.mode`; string, required) — Retrieval strategy actually used to produce results.
  - example: `"hybrid"`
- `results` (`cloudforce-one-search-rules.response.200.results`; array of unknown, required)
  - `created_at` (`cloudforce-one-search-rules.response.200.results.created_at`; number, required)
    - example: `1679529600000`
  - `created_by` (`cloudforce-one-search-rules.response.200.results.created_by`; string, required)
    - example: `"user@example.com"`
  - `description` (`cloudforce-one-search-rules.response.200.results.description`; string, required)
    - example: `"Detects malicious proxy workers"`
  - `enabled` (`cloudforce-one-search-rules.response.200.results.enabled`; boolean, required) — Whether this rule is active for dice consumers.
    - example: `true`
  - `id` (`cloudforce-one-search-rules.response.200.results.id`; string, required)
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `is_public` (`cloudforce-one-search-rules.response.200.results.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
    - example: `false`
  - `name` (`cloudforce-one-search-rules.response.200.results.name`; string, required)
    - example: `"block-malicious-workers"`
  - `namespaces` (`cloudforce-one-search-rules.response.200.results.namespaces`; array of string, required)
    - example: `["yara/workers"]`
  - `path` (`cloudforce-one-search-rules.response.200.results.path`; string, required)
    - example: `"yara/workers"`
  - `pending_approval_id` (`cloudforce-one-search-rules.response.200.results.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
  - `pending_change` (`cloudforce-one-search-rules.response.200.results.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
    - `approval_id` (`cloudforce-one-search-rules.response.200.results.pending_change.approval_id`; number, required)
      - example: `12345`
    - `requested_at` (`cloudforce-one-search-rules.response.200.results.pending_change.requested_at`; number, required)
      - example: `1679529600000`
    - `requested_by` (`cloudforce-one-search-rules.response.200.results.pending_change.requested_by`; string, required)
      - example: `"user@example.com"`
    - `type` (`cloudforce-one-search-rules.response.200.results.pending_change.type`; string, required)
      - one of `"update"`, `"delete"` · example: `"update"`
  - `updated_at` (`cloudforce-one-search-rules.response.200.results.updated_at`; number, required)
    - example: `1679529600000`
  - `updated_by` (`cloudforce-one-search-rules.response.200.results.updated_by`; string, required)
    - example: `"user@example.com"`
  - `content` (`cloudforce-one-search-rules.response.200.results.content`; string, optional)
    - example: `"rule example { condition: true }"`
  - `meta` (`cloudforce-one-search-rules.response.200.results.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
    - `key` (`cloudforce-one-search-rules.response.200.results.meta.key`; string, required)
    - `type` (`cloudforce-one-search-rules.response.200.results.meta.type`; string, required)
      - one of `"string"`, `"bool"`, `"int"`
    - `value` (`cloudforce-one-search-rules.response.200.results.meta.value`; any of, required)
      - any of the following: `string`, `boolean`, `number`
  - `structured_source` (`cloudforce-one-search-rules.response.200.results.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.
  - `score` (`cloudforce-one-search-rules.response.200.results.score`; number, optional) — Relevance score in [0,1]. Present only when AI Search powers the query.
    - maximum: `1` · minimum: `0` · example: `0.87`
  - `scoring_details` (`cloudforce-one-search-rules.response.200.results.scoring_details`; object, optional) — AI Search hybrid retrieval returns this per-component scoring breakdown.
    - `fusion_method` (`cloudforce-one-search-rules.response.200.results.scoring_details.fusion_method`; string, optional)
    - `keyword_rank` (`cloudforce-one-search-rules.response.200.results.scoring_details.keyword_rank`; number, optional)
    - `keyword_score` (`cloudforce-one-search-rules.response.200.results.scoring_details.keyword_score`; number, optional)
    - `reranking_score` (`cloudforce-one-search-rules.response.200.results.scoring_details.reranking_score`; number, optional)
    - `vector_rank` (`cloudforce-one-search-rules.response.200.results.scoring_details.vector_rank`; number, optional)
    - `vector_score` (`cloudforce-one-search-rules.response.200.results.scoring_details.vector_score`; number, optional)
- `total` (`cloudforce-one-search-rules.response.200.total`; integer, required)
  - minimum: `0` · example: `12`
- `fallback` (`cloudforce-one-search-rules.response.200.fallback`; boolean, optional) — True when AI Search was unavailable and the response is from a fallback path.
  - example: `false`
- `interpreted` (`cloudforce-one-search-rules.response.200.interpreted`; object, optional) — Parsed natural-language interpretation of the query, when available.
  - `retrieval_type` (`cloudforce-one-search-rules.response.200.interpreted.retrieval_type`; string, required)
  - `filters` (`cloudforce-one-search-rules.response.200.interpreted.filters`; map of object, optional) — Filters applied during retrieval (account ACL plus user-supplied facets).

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-search-rules.response.401.error`; string, required)
  - example: `"Not found"`

### 503

AI Search unavailable.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-search-rules.response.503.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/methods/search/index.md
