---
title: "Create indicators in bulk"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create indicators in bulk

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/bulk`

Creates multiple indicators in a dataset in one request. Set `autoCreateType` to create any indicator types that don't exist.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_IndicatorCreateBulk.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_IndicatorCreateBulk.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Request body

- `indicators` (`post_IndicatorCreateBulk.indicators`; array of object, required) — Indicators to create, at least 1. Accounts outside Cloudforce One may send up to 100 per request.
  - `indicatorType` (`post_IndicatorCreateBulk.indicators.indicatorType`; string, required)
    - example: `"domain"`
  - `value` (`post_IndicatorCreateBulk.indicators.value`; string, required)
    - example: `"malicious-domain.com"`
  - `autoCreateType` (`post_IndicatorCreateBulk.indicators.autoCreateType`; boolean, optional) — If true, automatically create the indicator type if it doesn't exist. If false (default), reject an indicator type the dataset has not registered, unless the type is pre-approved (the same list event create accepts, such as BITCOIN or ERC-20), in which case it is registered on first use. Direct create applies this check to analytics datasets too. Bulk create skips it for analytics datasets.
  - `relatedEvents` (`post_IndicatorCreateBulk.indicators.relatedEvents`; array of object, optional)
    - `datasetId` (`post_IndicatorCreateBulk.indicators.relatedEvents.datasetId`; string, required)
      - example: `"dataset-uuid-123"`
    - `eventId` (`post_IndicatorCreateBulk.indicators.relatedEvents.eventId`; string, required)
      - example: `"event-uuid-456"`
  - `tags` (`post_IndicatorCreateBulk.indicators.tags`; array\<any of\>, optional)
    - any of the following:
      - `string`
      - `object`
        - `value` (`post_IndicatorCreateBulk.indicators.tags.2.value`; string, required)
        - `categoryName` (`post_IndicatorCreateBulk.indicators.tags.2.categoryName`; string, optional)
  - `tlp` (`post_IndicatorCreateBulk.indicators.tlp`; string, optional) — Traffic Light Protocol designation. Case-insensitive on input, stored and returned as UPPERCASE. Allowed values: clear, green, amber, amber-strict, red, purple.
    - example: `"AMBER"`
- `autoCreateType` (`post_IndicatorCreateBulk.autoCreateType`; boolean, optional) — Global flag to automatically create indicator types if they don't exist. Individual indicators can override this with their own autoCreateType flag. When false, a non-analytics dataset still accepts pre-approved types (the same list event create accepts, such as BITCOIN or ERC-20) and registers them on first use. Analytics datasets do not check registered types.

## Example request

```json
{
  "autoCreateType": true,
  "indicators": [
    {
      "autoCreateType": true,
      "indicatorType": "domain",
      "relatedEvents": [
        {
          "datasetId": "dataset-uuid-123",
          "eventId": "event-uuid-456"
        }
      ],
      "tags": [
        "string"
      ],
      "tlp": "AMBER",
      "value": "malicious-domain.com"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators bulk-create \
    --dataset-id <dataset-id> \
    --indicators <indicators>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"indicators":[{"indicatorType":"domain","value":"malicious-domain.com"}]}'
```

## Responses

### 200

Returns the number of created indicators.

#### Example

```json
0
```

Type: `number`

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

- `errors` (`post_IndicatorCreateBulk.response.400.errors`; array of object, required)
  - `message` (`post_IndicatorCreateBulk.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_IndicatorCreateBulk.response.400.result`; object, required)
- `success` (`post_IndicatorCreateBulk.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/bulk-create/index.md
