---
title: "Search"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search

Path: API Reference › Autorag

`POST /accounts/{account_id}/autorag/rags/{id}/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/autorag/rags/{id}/search`

Searches an AutoRAG.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`autorag-config-search.path.id`; string, required) — rag id
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-rag"`
- `account_id` (`autorag-config-search.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Request body

- `query` (`autorag-config-search.query`; string, required)
- `filters` (`autorag-config-search.filters`; any of, optional)
  - any of the following:
    - `object`
      - `key` (`autorag-config-search.filters.1.key`; string, required)
      - `type` (`autorag-config-search.filters.1.type`; string, required)
        - one of `"eq"`, `"ne"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`autorag-config-search.filters.1.value`; any of, required)
        - any of the following: `string`, `number`, `boolean`
    - `object`
      - `filters` (`autorag-config-search.filters.2.filters`; array of object, required)
        - `key` (`autorag-config-search.filters.2.filters.key`; string, required)
        - `type` (`autorag-config-search.filters.2.filters.type`; string, required)
          - one of `"eq"`, `"ne"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
        - `value` (`autorag-config-search.filters.2.filters.value`; any of, required)
          - any of the following: `string`, `number`, `boolean`
      - `type` (`autorag-config-search.filters.2.type`; string, required)
        - one of `"and"`, `"or"`
- `max_num_results` (`autorag-config-search.max_num_results`; integer, optional)
  - maximum: `50` · minimum: `1` · default: `10`
- `ranking_options` (`autorag-config-search.ranking_options`; object, optional)
  - default: `{}`
  - `ranker` (`autorag-config-search.ranking_options.ranker`; string, optional)
  - `score_threshold` (`autorag-config-search.ranking_options.score_threshold`; number, optional)
    - maximum: `1` · minimum: `0` · default: `0.4`
- `reranking` (`autorag-config-search.reranking`; object, optional)
  - `enabled` (`autorag-config-search.reranking.enabled`; boolean, optional)
    - default: `false`
  - `model` (`autorag-config-search.reranking.model`; any of, optional)
    - any of the following:
      - `string`: one of `"@cf/baai/bge-reranker-base"`
      - `string`: one of `""`
- `rewrite_query` (`autorag-config-search.rewrite_query`; boolean, optional)
  - default: `false`

## Example request

```json
{
  "filters": {
    "key": "string",
    "type": "eq",
    "value": "string"
  },
  "max_num_results": 10,
  "query": "string",
  "ranking_options": {},
  "reranking": {
    "enabled": false,
    "model": "@cf/baai/bge-reranker-base"
  },
  "rewrite_query": false
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/autorag/rags/$ID/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"query":"<query>"}'
```

## Responses

### 200

Returns the log details

#### Example

```json
{
  "result": {
    "data": [
      {
        "attributes": {},
        "content": [
          {
            "text": "string",
            "type": "string"
          }
        ],
        "file_id": "string",
        "filename": "string",
        "score": 0
      }
    ],
    "has_more": false,
    "next_page": "string",
    "object": "string",
    "search_query": "string"
  },
  "success": true
}
```

- `result` (`autorag-config-search.response.200.result`; object, required)
  - `search_query` (`autorag-config-search.response.200.result.search_query`; string, required)
  - `data` (`autorag-config-search.response.200.result.data`; array of object, optional)
    - `score` (`autorag-config-search.response.200.result.data.score`; number, required)
    - `attributes` (`autorag-config-search.response.200.result.data.attributes`; object, optional)
    - `content` (`autorag-config-search.response.200.result.data.content`; array of object, optional)
      - `text` (`autorag-config-search.response.200.result.data.content.text`; string, optional)
      - `type` (`autorag-config-search.response.200.result.data.content.type`; string, optional)
    - `file_id` (`autorag-config-search.response.200.result.data.file_id`; string, optional)
    - `filename` (`autorag-config-search.response.200.result.data.filename`; string, optional)
  - `has_more` (`autorag-config-search.response.200.result.has_more`; boolean, optional)
    - default: `false`
  - `next_page` (`autorag-config-search.response.200.result.next_page`; string, optional, nullable)
  - `object` (`autorag-config-search.response.200.result.object`; string, optional)
- `success` (`autorag-config-search.response.200.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-search.response.404.errors`; array of object, required)
  - `code` (`autorag-config-search.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`autorag-config-search.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`autorag-config-search.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/autorag/methods/search/index.md
