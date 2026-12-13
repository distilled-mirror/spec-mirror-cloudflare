---
title: "AI Search"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# AI Search

Path: API Reference › Autorag

`POST /accounts/{account_id}/autorag/rags/{id}/ai-search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/autorag/rags/{id}/ai-search`

Runs an AI Search query against an AutoRAG.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`autorag-config-ai-search.path.id`; string, required) — rag id
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-rag"`
- `account_id` (`autorag-config-ai-search.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Request body

- `query` (`autorag-config-ai-search.query`; string, required)
- `filters` (`autorag-config-ai-search.filters`; any of, optional)
  - any of the following:
    - `object`
      - `key` (`autorag-config-ai-search.filters.1.key`; string, required)
      - `type` (`autorag-config-ai-search.filters.1.type`; string, required)
        - one of `"eq"`, `"ne"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`autorag-config-ai-search.filters.1.value`; any of, required)
        - any of the following: `string`, `number`, `boolean`
    - `object`
      - `filters` (`autorag-config-ai-search.filters.2.filters`; array of object, required)
        - `key` (`autorag-config-ai-search.filters.2.filters.key`; string, required)
        - `type` (`autorag-config-ai-search.filters.2.filters.type`; string, required)
          - one of `"eq"`, `"ne"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
        - `value` (`autorag-config-ai-search.filters.2.filters.value`; any of, required)
          - any of the following: `string`, `number`, `boolean`
      - `type` (`autorag-config-ai-search.filters.2.type`; string, required)
        - one of `"and"`, `"or"`
- `max_num_results` (`autorag-config-ai-search.max_num_results`; integer, optional)
  - maximum: `50` · minimum: `1` · default: `10`
- `model` (`autorag-config-ai-search.model`; any of, optional)
  - any of the following:
    - `string`: one of `"@cf/meta/llama-3.3-70b-instruct-fp8-fast"`, `"@cf/meta/llama-3.1-8b-instruct-fast"`, `"@cf/meta/llama-3.1-8b-instruct-fp8"`, `"@cf/meta/llama-4-scout-17b-16e-instruct"`, `"@cf/qwen/qwen3-30b-a3b-fp8"`, `"@cf/deepseek-ai/deepseek-r1-distill-qwen-32b"`, `"@cf/moonshotai/kimi-k2-instruct"`, `"anthropic/claude-3-7-sonnet"`, `"anthropic/claude-sonnet-4"`, `"anthropic/claude-opus-4"`, `"anthropic/claude-3-5-haiku"`, `"cerebras/qwen-3-235b-a22b-instruct"`, `"cerebras/qwen-3-235b-a22b-thinking"`, `"cerebras/llama-3.3-70b"`, `"cerebras/llama-4-maverick-17b-128e-instruct"`, `"cerebras/llama-4-scout-17b-16e-instruct"`, `"cerebras/gpt-oss-120b"`, `"google-ai-studio/gemini-2.5-flash"`, `"google-ai-studio/gemini-2.5-pro"`, `"grok/grok-4"`, `"groq/llama-3.3-70b-versatile"`, `"groq/llama-3.1-8b-instant"`, `"openai/gpt-5"`, `"openai/gpt-5-mini"`, `"openai/gpt-5-nano"`
    - `string`: one of `""`
- `ranking_options` (`autorag-config-ai-search.ranking_options`; object, optional)
  - default: `{}`
  - `ranker` (`autorag-config-ai-search.ranking_options.ranker`; string, optional)
  - `score_threshold` (`autorag-config-ai-search.ranking_options.score_threshold`; number, optional)
    - maximum: `1` · minimum: `0` · default: `0.4`
- `reranking` (`autorag-config-ai-search.reranking`; object, optional)
  - `enabled` (`autorag-config-ai-search.reranking.enabled`; boolean, optional)
    - default: `false`
  - `model` (`autorag-config-ai-search.reranking.model`; any of, optional)
    - any of the following:
      - `string`: one of `"@cf/baai/bge-reranker-base"`
      - `string`: one of `""`
- `rewrite_query` (`autorag-config-ai-search.rewrite_query`; boolean, optional)
  - default: `false`
- `stream` (`autorag-config-ai-search.stream`; boolean, optional)
  - default: `false`
- `system_prompt` (`autorag-config-ai-search.system_prompt`; string, optional)

## Example request

```json
{
  "filters": {
    "key": "string",
    "type": "eq",
    "value": "string"
  },
  "max_num_results": 10,
  "model": "@cf/meta/llama-3.3-70b-instruct-fp8-fast",
  "query": "string",
  "ranking_options": {},
  "reranking": {
    "enabled": false,
    "model": "@cf/baai/bge-reranker-base"
  },
  "rewrite_query": false,
  "stream": false,
  "system_prompt": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/autorag/rags/$ID/ai-search \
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
    "response": "string",
    "search_query": "string"
  },
  "success": true
}
```

- `result` (`autorag-config-ai-search.response.200.result`; object, required)
  - `response` (`autorag-config-ai-search.response.200.result.response`; string, required)
  - `search_query` (`autorag-config-ai-search.response.200.result.search_query`; string, required)
  - `data` (`autorag-config-ai-search.response.200.result.data`; array of object, optional)
    - `score` (`autorag-config-ai-search.response.200.result.data.score`; number, required)
    - `attributes` (`autorag-config-ai-search.response.200.result.data.attributes`; object, optional)
    - `content` (`autorag-config-ai-search.response.200.result.data.content`; array of object, optional)
      - `text` (`autorag-config-ai-search.response.200.result.data.content.text`; string, optional)
      - `type` (`autorag-config-ai-search.response.200.result.data.content.type`; string, optional)
    - `file_id` (`autorag-config-ai-search.response.200.result.data.file_id`; string, optional)
    - `filename` (`autorag-config-ai-search.response.200.result.data.filename`; string, optional)
  - `has_more` (`autorag-config-ai-search.response.200.result.has_more`; boolean, optional)
    - default: `false`
  - `next_page` (`autorag-config-ai-search.response.200.result.next_page`; string, optional, nullable)
  - `object` (`autorag-config-ai-search.response.200.result.object`; string, optional)
- `success` (`autorag-config-ai-search.response.200.success`; boolean, required)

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

- `errors` (`autorag-config-ai-search.response.404.errors`; array of object, required)
  - `code` (`autorag-config-ai-search.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`autorag-config-ai-search.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`autorag-config-ai-search.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/autorag/methods/ai-search/index.md
