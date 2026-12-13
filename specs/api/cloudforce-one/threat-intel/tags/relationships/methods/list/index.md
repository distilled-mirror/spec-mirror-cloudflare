---
title: "List tag relationships"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tag relationships

Path: API Reference › Cloudforce One › Threat Intel › Tags › Relationships

`GET /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships`

Lists the relationships that start at a tag, across the intelligence datasets you can read. Use `datasets` to limit the datasets (`all` and `operational` are equivalent here) and `expand` to include the related entities. Analytics datasets don't store tag associations, so the `analytics` scope returns no results.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TagRelationshipsList.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`get_TagRelationshipsList.path.tag_uuid`; string, required) — Tag UUID.

## Query parameters

- `datasets` (`get_TagRelationshipsList.query.datasets`; array of string, optional) — Comma-separated dataset UUIDs to scope to, or one standalone scope value: 'all'/'*' or 'operational' for readable intelligence datasets (isAnalytics=false), or 'analytics' for readable analytics datasets (isAnalytics=true). Analytics datasets do not expose tag associations, so 'analytics' returns an empty result. Omit for 'all'.
- `search` (`get_TagRelationshipsList.query.search`; array of object, optional) — JSON array of {field, op, value} filters (same as indicator list search).
  - `field` (`get_TagRelationshipsList.query.search.field`; string, required) — entityType | type | confidence | metadata.<key>
  - `op` (`get_TagRelationshipsList.query.search.op`; string, required) — Search operator. 'exists' only valid for metadata.<key> fields.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"`, `"exists"`
  - `value` (`get_TagRelationshipsList.query.search.value`; any of, optional) — Value to compare against. Omit for 'exists' op.
    - any of the following:
      - `string`
      - `number`
      - `boolean`
      - `array<any of>`
        - any of the following:
          - `string`
          - `number`
- `expand` (`get_TagRelationshipsList.query.expand`; array of string, optional) — Comma-separated entity types to hydrate (event, indicator, tag).
- `cursor` (`get_TagRelationshipsList.query.cursor`; string, optional) — Opaque cursor from a previous page. Results are ordered by createdAt ascending. Cursors in an older format are rejected; restart without a cursor.
- `pageSize` (`get_TagRelationshipsList.query.pageSize`; integer, optional) — Page size (1–100, default 25).
  - maximum: `100` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags relationships list \
    --tag-uuid <tag-uuid>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID/relationships \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns edges, optional hydrated entities, counts, and pagination.

#### Example

```json
{
  "result": {
    "counts": {},
    "cursor": "string",
    "entities": [
      {}
    ],
    "failedShardCount": 0,
    "hasMore": true,
    "hydrationErrors": {},
    "partialResults": true,
    "relationships": [
      {
        "confidence": 100,
        "createdAt": "string",
        "datasetId": "string",
        "entityId": "string",
        "entityType": "event",
        "metadata": {},
        "relationshipUuid": "a41588fe-3357-413e-924b-fcea2b423d15",
        "type": "string",
        "updatedAt": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`get_TagRelationshipsList.response.200.result`; object, optional)
  - `counts` (`get_TagRelationshipsList.response.200.result.counts`; object, optional)
  - `cursor` (`get_TagRelationshipsList.response.200.result.cursor`; string, optional, nullable)
  - `entities` (`get_TagRelationshipsList.response.200.result.entities`; array of object, optional)
  - `failedShardCount` (`get_TagRelationshipsList.response.200.result.failedShardCount`; number, optional)
  - `hasMore` (`get_TagRelationshipsList.response.200.result.hasMore`; boolean, optional)
  - `hydrationErrors` (`get_TagRelationshipsList.response.200.result.hydrationErrors`; object, optional)
  - `partialResults` (`get_TagRelationshipsList.response.200.result.partialResults`; boolean, optional)
  - `relationships` (`get_TagRelationshipsList.response.200.result.relationships`; array of object, optional)
    - `confidence` (`get_TagRelationshipsList.response.200.result.relationships.confidence`; integer, required, nullable) — Confidence score 0–100, or null.
      - maximum: `100` · minimum: `0`
    - `createdAt` (`get_TagRelationshipsList.response.200.result.relationships.createdAt`; string, required) — ISO 8601 creation timestamp.
    - `datasetId` (`get_TagRelationshipsList.response.200.result.relationships.datasetId`; string, required) — Dataset the relationship belongs to.
    - `entityId` (`get_TagRelationshipsList.response.200.result.relationships.entityId`; string, required) — UUID of the related entity (other end).
    - `entityType` (`get_TagRelationshipsList.response.200.result.relationships.entityType`; string, required) — Type of the related entity.
      - one of `"event"`, `"indicator"`, `"tag"`
    - `metadata` (`get_TagRelationshipsList.response.200.result.relationships.metadata`; object, required, nullable) — Arbitrary JSON metadata, or null.
    - `relationshipUuid` (`get_TagRelationshipsList.response.200.result.relationships.relationshipUuid`; string, required) — Relationship UUID (use for PATCH/DELETE).
      - format: `uuid`
    - `type` (`get_TagRelationshipsList.response.200.result.relationships.type`; string, required) — Relationship type.
    - `updatedAt` (`get_TagRelationshipsList.response.200.result.relationships.updatedAt`; string, required) — ISO 8601 last-update timestamp.
- `success` (`get_TagRelationshipsList.response.200.success`; boolean, optional)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_TagRelationshipsList.response.400.errors`; array of object, required)
  - `message` (`get_TagRelationshipsList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagRelationshipsList.response.400.result`; object, required)
- `success` (`get_TagRelationshipsList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/relationships/methods/list/index.md
