---
title: "Delete indicators in bulk"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete indicators in bulk

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`DELETE /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators`

Deletes up to 200 indicators from a dataset. Pass the indicator UUIDs in `indicatorIds`; UUIDs that are not found are returned in `missingUUIDs`.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_IndicatorDeleteBulk.path.account_id`; string, required) — Account ID.
- `dataset_id` (`delete_IndicatorDeleteBulk.path.dataset_id`; string, required) — Dataset ID.

## Query parameters

- `indicatorIds` (`delete_IndicatorDeleteBulk.query.indicatorIds`; array of string, required) — Indicator UUIDs to delete, 1-200 per request.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators bulk-delete \
    --dataset-id <dataset-id> \
    --indicator-ids <indicator-ids>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "indicatorIds=$INDICATORIDS"
```

## Responses

### 200

Returns the number of deleted indicators.

#### Example

```json
{
  "deletedCount": 0,
  "missingUUIDs": [
    "string"
  ]
}
```

- `deletedCount` (`delete_IndicatorDeleteBulk.response.200.deletedCount`; integer, required) — Number of indicators deleted.
  - minimum: `0`
- `missingUUIDs` (`delete_IndicatorDeleteBulk.response.200.missingUUIDs`; array of string, optional) — Requested UUIDs that were not found in the dataset. Omitted when every UUID was deleted.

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

- `errors` (`delete_IndicatorDeleteBulk.response.400.errors`; array of object, required)
  - `message` (`delete_IndicatorDeleteBulk.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_IndicatorDeleteBulk.response.400.result`; object, required)
- `success` (`delete_IndicatorDeleteBulk.response.400.success`; boolean, required)

### 404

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

- `errors` (`delete_IndicatorDeleteBulk.response.404.errors`; array of object, required)
  - `message` (`delete_IndicatorDeleteBulk.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_IndicatorDeleteBulk.response.404.result`; object, required)
- `success` (`delete_IndicatorDeleteBulk.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/bulk-delete/index.md
