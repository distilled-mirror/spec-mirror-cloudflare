---
title: "Create an indicator relationship"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an indicator relationship

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Relationships

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships`

Creates a relationship from an indicator to an event or tag (`targetType`). Relationships between two indicators are not supported.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_IndicatorRelationshipCreate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_IndicatorRelationshipCreate.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`
- `indicator_id` (`post_IndicatorRelationshipCreate.path.indicator_id`; string, required) — Indicator UUID.

## Request body

- `targetId` (`post_IndicatorRelationshipCreate.targetId`; string, required) — UUID of the target entity.
  - minLength: `1`
- `targetType` (`post_IndicatorRelationshipCreate.targetType`; string, required) — Target type. "indicator" is not allowed (indicator↔indicator relationships are not supported).
  - one of `"event"`, `"tag"` · example: `"event"`
- `type` (`post_IndicatorRelationshipCreate.type`; string, required) — Relationship type.
  - minLength: `1` · example: `"related-to"`
- `confidence` (`post_IndicatorRelationshipCreate.confidence`; integer, optional) — Confidence score 0–100.
  - maximum: `100` · minimum: `0`
- `metadata` (`post_IndicatorRelationshipCreate.metadata`; object, optional) — Arbitrary JSON metadata.

## Example request

```json
{
  "confidence": 100,
  "metadata": {},
  "targetId": "string",
  "targetType": "event",
  "type": "related-to"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators relationships create <indicator-id> \
    --dataset-id <dataset-id> \
    --target-id <target-id> \
    --target-type <target-type> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID/relationships \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"targetId":"<targetId>","targetType":"event","type":"related-to"}'
```

## Responses

### 200

Returns the created relationship.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`post_IndicatorRelationshipCreate.response.200.result`; object, required)
- `success` (`post_IndicatorRelationshipCreate.response.200.success`; boolean, required)
  - example: `true`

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

- `errors` (`post_IndicatorRelationshipCreate.response.400.errors`; array of object, required)
  - `message` (`post_IndicatorRelationshipCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_IndicatorRelationshipCreate.response.400.result`; object, required)
- `success` (`post_IndicatorRelationshipCreate.response.400.success`; boolean, required)

### 409

Relationship already exists for this source, target, and type.

#### Example

```json
{
  "errors": [
    {
      "message": "Conflict"
    }
  ],
  "success": true
}
```

- `errors` (`post_IndicatorRelationshipCreate.response.409.errors`; array of object, required)
  - `message` (`post_IndicatorRelationshipCreate.response.409.errors.message`; string, required)
    - example: `"Conflict"`
- `success` (`post_IndicatorRelationshipCreate.response.409.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/relationships/methods/create/index.md
