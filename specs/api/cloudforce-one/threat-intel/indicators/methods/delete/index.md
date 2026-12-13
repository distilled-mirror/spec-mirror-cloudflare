---
title: "Delete an indicator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an indicator

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`DELETE /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}`

Deletes an indicator by its UUID.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_IndicatorDelete.path.account_id`; string, required) — Account ID.
- `dataset_id` (`delete_IndicatorDelete.path.dataset_id`; string, required) — Dataset ID.
- `indicator_id` (`delete_IndicatorDelete.path.indicator_id`; string, required) — Indicator UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators delete <indicator-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Indicator deleted successfully.

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_IndicatorDelete.response.200.message`; string, optional)
- `success` (`delete_IndicatorDelete.response.200.success`; boolean, optional)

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

- `errors` (`delete_IndicatorDelete.response.404.errors`; array of object, required)
  - `message` (`delete_IndicatorDelete.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_IndicatorDelete.response.404.result`; object, required)
- `success` (`delete_IndicatorDelete.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/delete/index.md
