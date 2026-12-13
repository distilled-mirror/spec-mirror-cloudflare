---
title: "List indicator relationships"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List indicator relationships

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Relationships

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships`

Lists the relationships that start at an indicator. Use `search` to filter them and `expand` to include the related entities in the response.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_IndicatorRelationshipsList.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_IndicatorRelationshipsList.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`
- `indicator_id` (`get_IndicatorRelationshipsList.path.indicator_id`; string, required) — Indicator UUID.

## Query parameters

- `search` (`get_IndicatorRelationshipsList.query.search`; array of object, optional) — JSON array of {field, op, value} filters, AND-combined. Fields: entityType (other-end type), type (relationship type), confidence (0–100), metadata.<key>. Example: [{"field":"type","op":"equals","value":"appears_in"},{"field":"confidence","op":"gte","value":50}]
  - `field` (`get_IndicatorRelationshipsList.query.search.field`; string, required) — entityType | type | confidence | metadata.<key>
  - `op` (`get_IndicatorRelationshipsList.query.search.op`; string, required) — Search operator. 'exists' only valid for metadata.<key> fields.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"`, `"exists"`
  - `value` (`get_IndicatorRelationshipsList.query.search.value`; any of, optional) — Value to compare against. Omit for 'exists' op.
    - any of the following:
      - `string`
      - `number`
      - `boolean`
      - `array<any of>`
        - any of the following:
          - `string`
          - `number`
- `expand` (`get_IndicatorRelationshipsList.query.expand`; array of string, optional) — Comma-separated entity types to hydrate (event, indicator, tag).
- `cursor` (`get_IndicatorRelationshipsList.query.cursor`; string, optional) — Keyset cursor from a previous page.
- `pageSize` (`get_IndicatorRelationshipsList.query.pageSize`; integer, optional) — Page size (1–100, default 25).
  - maximum: `100` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators relationships list \
    --dataset-id <dataset-id> \
    --indicator-id <indicator-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID/relationships \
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
    "hasMore": true,
    "hydrationErrors": {},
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

- `result` (`get_IndicatorRelationshipsList.response.200.result`; object, optional)
  - `counts` (`get_IndicatorRelationshipsList.response.200.result.counts`; object, optional)
  - `cursor` (`get_IndicatorRelationshipsList.response.200.result.cursor`; string, optional, nullable)
  - `entities` (`get_IndicatorRelationshipsList.response.200.result.entities`; array of object, optional)
  - `hasMore` (`get_IndicatorRelationshipsList.response.200.result.hasMore`; boolean, optional)
  - `hydrationErrors` (`get_IndicatorRelationshipsList.response.200.result.hydrationErrors`; object, optional)
  - `relationships` (`get_IndicatorRelationshipsList.response.200.result.relationships`; array of object, optional)
    - `confidence` (`get_IndicatorRelationshipsList.response.200.result.relationships.confidence`; integer, required, nullable) — Confidence score 0–100, or null.
      - maximum: `100` · minimum: `0`
    - `createdAt` (`get_IndicatorRelationshipsList.response.200.result.relationships.createdAt`; string, required) — ISO 8601 creation timestamp.
    - `datasetId` (`get_IndicatorRelationshipsList.response.200.result.relationships.datasetId`; string, required) — Dataset the relationship belongs to.
    - `entityId` (`get_IndicatorRelationshipsList.response.200.result.relationships.entityId`; string, required) — UUID of the related entity (other end).
    - `entityType` (`get_IndicatorRelationshipsList.response.200.result.relationships.entityType`; string, required) — Type of the related entity.
      - one of `"event"`, `"indicator"`, `"tag"`
    - `metadata` (`get_IndicatorRelationshipsList.response.200.result.relationships.metadata`; object, required, nullable) — Arbitrary JSON metadata, or null.
    - `relationshipUuid` (`get_IndicatorRelationshipsList.response.200.result.relationships.relationshipUuid`; string, required) — Relationship UUID (use for PATCH/DELETE).
      - format: `uuid`
    - `type` (`get_IndicatorRelationshipsList.response.200.result.relationships.type`; string, required) — Relationship type.
    - `updatedAt` (`get_IndicatorRelationshipsList.response.200.result.relationships.updatedAt`; string, required) — ISO 8601 last-update timestamp.
- `success` (`get_IndicatorRelationshipsList.response.200.success`; boolean, optional)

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

- `errors` (`get_IndicatorRelationshipsList.response.400.errors`; array of object, required)
  - `message` (`get_IndicatorRelationshipsList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorRelationshipsList.response.400.result`; object, required)
- `success` (`get_IndicatorRelationshipsList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/relationships/methods/list/index.md
