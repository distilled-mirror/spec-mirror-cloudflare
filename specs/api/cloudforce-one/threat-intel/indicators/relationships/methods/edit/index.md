---
title: "Update an indicator relationship"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an indicator relationship

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Relationships

`PATCH /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships/{rel_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships/{rel_uuid}`

Updates the given fields of an indicator relationship and leaves the other fields unchanged.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_IndicatorRelationshipUpdate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`patch_IndicatorRelationshipUpdate.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`
- `indicator_id` (`patch_IndicatorRelationshipUpdate.path.indicator_id`; string, required) — Indicator UUID.
- `rel_uuid` (`patch_IndicatorRelationshipUpdate.path.rel_uuid`; string, required) — Relationship UUID.
  - format: `uuid`

## Request body

- `confidence` (`patch_IndicatorRelationshipUpdate.confidence`; integer, optional, nullable) — Updated confidence. null clears it.
  - maximum: `100` · minimum: `0`
- `metadata` (`patch_IndicatorRelationshipUpdate.metadata`; object, optional, nullable) — Updated metadata. null clears it.
- `type` (`patch_IndicatorRelationshipUpdate.type`; string, optional) — Updated relationship type.
  - minLength: `1`

## Example request

```json
{
  "confidence": 100,
  "metadata": {},
  "type": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators relationships edit <rel-uuid> \
    --dataset-id <dataset-id> \
    --indicator-id <indicator-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID/relationships/$REL_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Returns the updated relationship.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`patch_IndicatorRelationshipUpdate.response.200.result`; object, required)
- `success` (`patch_IndicatorRelationshipUpdate.response.200.success`; boolean, required)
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

- `errors` (`patch_IndicatorRelationshipUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_IndicatorRelationshipUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_IndicatorRelationshipUpdate.response.400.result`; object, required)
- `success` (`patch_IndicatorRelationshipUpdate.response.400.success`; boolean, required)

### 404

Not Found.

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

- `errors` (`patch_IndicatorRelationshipUpdate.response.404.errors`; array of object, required)
  - `message` (`patch_IndicatorRelationshipUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_IndicatorRelationshipUpdate.response.404.result`; object, required)
- `success` (`patch_IndicatorRelationshipUpdate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/relationships/methods/edit/index.md
