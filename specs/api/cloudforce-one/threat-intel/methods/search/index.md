---
title: "Search threat intelligence"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search threat intelligence

Path: API Reference › Cloudforce One › Threat Intel

`POST /accounts/{account_id}/cloudforce-one/v2/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/search`

Searches the articles, actors, tags, events, and indicators you can read and returns one list of typed results, most relevant first. Use `entity_types` to limit the types searched.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`searchThreatIntelligence.path.account_id`; string, required) — Account ID.
  - minLength: `1`

## Request body

- `query` (`searchThreatIntelligence.query`; string, required) — Search text, from 1 to 1000 characters after trimming.
  - maxLength: `1000` · minLength: `1`
- `entity_types` (`searchThreatIntelligence.entity_types`; array of string, optional) — Entity types to search. Omit to search articles, actors, tags, events, and indicators.
  - one of `"article"`, `"actor"`, `"tag"`, `"event"`, `"indicator"` · default: `["article","actor","tag","event","indicator"]`
- `include_analytics_datasets` (`searchThreatIntelligence.include_analytics_datasets`; boolean, optional) — Whether to include Event and Indicator matches from analytics datasets. Defaults to false because these datasets can take longer to search. When omitted or false, those matches are intentionally excluded and source completeness covers only the backends that were queried.
  - default: `false`
- `limit` (`searchThreatIntelligence.limit`; integer, optional) — Maximum number of results to return. Defaults to 20.
  - maximum: `20` · minimum: `1` · default: `20`

## Example request

```json
{
  "entity_types": [
    "article",
    "actor",
    "tag",
    "event",
    "indicator"
  ],
  "include_analytics_datasets": false,
  "limit": 20,
  "query": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel search \
    --query <query>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"query":"<query>"}'
```

## Responses

### 200

Threat intelligence search results.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {
    "count": 0,
    "items": [
      {
        "article_id": "e4aad634-3311-4e79-b165-3911549b3b29",
        "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
        "published_at": "2019-08-24T14:15:22Z",
        "title": "string",
        "type": "article"
      }
    ],
    "partial": true,
    "sources": [
      {
        "source": "article",
        "status": "complete"
      }
    ]
  },
  "success": true
}
```

- `errors` (`searchThreatIntelligence.response.200.errors`; array of object, required)
  - `message` (`searchThreatIntelligence.response.200.errors.message`; string, required)
  - `code` (`searchThreatIntelligence.response.200.errors.code`; number, optional)
  - `expected` (`searchThreatIntelligence.response.200.errors.expected`; string, optional)
  - `path` (`searchThreatIntelligence.response.200.errors.path`; array of string, optional)
- `messages` (`searchThreatIntelligence.response.200.messages`; array of object, required)
  - `message` (`searchThreatIntelligence.response.200.messages.message`; string, required)
  - `code` (`searchThreatIntelligence.response.200.messages.code`; number, optional)
  - `expected` (`searchThreatIntelligence.response.200.messages.expected`; string, optional)
  - `path` (`searchThreatIntelligence.response.200.messages.path`; array of string, optional)
- `result` (`searchThreatIntelligence.response.200.result`; object, required)
  - `count` (`searchThreatIntelligence.response.200.result.count`; integer, required)
    - minimum: `0`
  - `items` (`searchThreatIntelligence.response.200.result.items`; array\<one of\>, required)
    - one of the following:
      - `object`
        - `article_id` (`searchThreatIntelligence.response.200.result.items.1.article_id`; string, required)
          - format: `uuid`
        - `feed_id` (`searchThreatIntelligence.response.200.result.items.1.feed_id`; string, required)
          - format: `uuid`
        - `published_at` (`searchThreatIntelligence.response.200.result.items.1.published_at`; string, required, nullable)
          - format: `date-time`
        - `title` (`searchThreatIntelligence.response.200.result.items.1.title`; string, required, nullable)
        - `type` (`searchThreatIntelligence.response.200.result.items.1.type`; string, required)
          - one of `"article"`
      - `object`
        - `actor_id` (`searchThreatIntelligence.response.200.result.items.2.actor_id`; string, required)
          - format: `uuid`
        - `description` (`searchThreatIntelligence.response.200.result.items.2.description`; string, required, nullable)
        - `name` (`searchThreatIntelligence.response.200.result.items.2.name`; string, required)
        - `type` (`searchThreatIntelligence.response.200.result.items.2.type`; string, required)
          - one of `"actor"`
        - `retrieval_score` (`searchThreatIntelligence.response.200.result.items.2.retrieval_score`; number, optional) — Raw hybrid retrieval relevance score. Higher values indicate stronger relevance within the same query; scores are provider- and model-dependent and should not be compared across queries. Omitted for catalog lexical-only matches.
      - `object`
        - `description` (`searchThreatIntelligence.response.200.result.items.3.description`; string, required, nullable)
        - `tag_id` (`searchThreatIntelligence.response.200.result.items.3.tag_id`; string, required)
          - format: `uuid`
        - `type` (`searchThreatIntelligence.response.200.result.items.3.type`; string, required)
          - one of `"tag"`
        - `value` (`searchThreatIntelligence.response.200.result.items.3.value`; string, required)
      - `object`
        - `dataset_id` (`searchThreatIntelligence.response.200.result.items.4.dataset_id`; string, required)
          - format: `uuid`
        - `event_id` (`searchThreatIntelligence.response.200.result.items.4.event_id`; string, required)
          - format: `uuid`
        - `title` (`searchThreatIntelligence.response.200.result.items.4.title`; string, required)
        - `type` (`searchThreatIntelligence.response.200.result.items.4.type`; string, required)
          - one of `"event"`
      - `object`
        - `dataset_id` (`searchThreatIntelligence.response.200.result.items.5.dataset_id`; string, required)
          - format: `uuid`
        - `indicator_id` (`searchThreatIntelligence.response.200.result.items.5.indicator_id`; string, required)
          - format: `uuid`
        - `indicator_type` (`searchThreatIntelligence.response.200.result.items.5.indicator_type`; string, required)
        - `tags` (`searchThreatIntelligence.response.200.result.items.5.tags`; array of object, required)
          - `uuid` (`searchThreatIntelligence.response.200.result.items.5.tags.uuid`; string, required)
            - format: `uuid`
          - `value` (`searchThreatIntelligence.response.200.result.items.5.tags.value`; string, required)
          - `category_name` (`searchThreatIntelligence.response.200.result.items.5.tags.category_name`; string, optional)
        - `type` (`searchThreatIntelligence.response.200.result.items.5.type`; string, required)
          - one of `"indicator"`
        - `value` (`searchThreatIntelligence.response.200.result.items.5.value`; string, required)
  - `partial` (`searchThreatIntelligence.response.200.result.partial`; boolean, required)
  - `sources` (`searchThreatIntelligence.response.200.result.sources`; array of object, required)
    - `source` (`searchThreatIntelligence.response.200.result.sources.source`; string, required)
      - one of `"article"`, `"actor"`, `"tag"`, `"event"`, `"indicator"`
    - `status` (`searchThreatIntelligence.response.200.result.sources.status`; string, required) — Completeness of the enabled backends for this entity type. Intentionally excluded analytics datasets do not make the source degraded or the response partial.
      - one of `"complete"`, `"degraded"`, `"unavailable"`
- `success` (`searchThreatIntelligence.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid search request.

### 401

Account is not authorized to search threat intelligence.

### 429

Threat intelligence search rate limit exceeded.

### 503

Threat intelligence search is temporarily unavailable.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/methods/search/index.md
