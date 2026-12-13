---
title: "Delete an indicator relationship"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an indicator relationship

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Relationships

`DELETE /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships/{rel_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}/relationships/{rel_uuid}`

Deletes an indicator relationship by its UUID. Returns `deleted: false` if the relationship doesn't exist.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_IndicatorRelationshipDelete.path.account_id`; string, required) — Account ID.
- `dataset_id` (`delete_IndicatorRelationshipDelete.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`
- `indicator_id` (`delete_IndicatorRelationshipDelete.path.indicator_id`; string, required) — Indicator UUID.
- `rel_uuid` (`delete_IndicatorRelationshipDelete.path.rel_uuid`; string, required) — Relationship UUID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators relationships delete <rel-uuid> \
    --dataset-id <dataset-id> \
    --indicator-id <indicator-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID/relationships/$REL_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns whether the relationship was deleted.

#### Example

```json
{
  "result": {
    "deleted": true
  },
  "success": true
}
```

- `result` (`delete_IndicatorRelationshipDelete.response.200.result`; object, optional)
  - `deleted` (`delete_IndicatorRelationshipDelete.response.200.result.deleted`; boolean, optional)
- `success` (`delete_IndicatorRelationshipDelete.response.200.success`; boolean, optional)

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

- `errors` (`delete_IndicatorRelationshipDelete.response.400.errors`; array of object, required)
  - `message` (`delete_IndicatorRelationshipDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_IndicatorRelationshipDelete.response.400.result`; object, required)
- `success` (`delete_IndicatorRelationshipDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/relationships/methods/delete/index.md
