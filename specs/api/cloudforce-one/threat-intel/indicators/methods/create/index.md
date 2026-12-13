---
title: "Create an indicator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an indicator

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/create`

Creates an indicator in a dataset. Set `autoCreateType` to create the indicator type if it doesn't exist.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_IndicatorCreate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_IndicatorCreate.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Request body

- `indicatorType` (`post_IndicatorCreate.indicatorType`; string, required)
  - example: `"domain"`
- `value` (`post_IndicatorCreate.value`; string, required)
  - example: `"malicious-domain.com"`
- `autoCreateType` (`post_IndicatorCreate.autoCreateType`; boolean, optional) — If true, automatically create the indicator type if it doesn't exist. If false (default), reject an indicator type the dataset has not registered, unless the type is pre-approved (the same list event create accepts, such as BITCOIN or ERC-20), in which case it is registered on first use. Direct create applies this check to analytics datasets too. Bulk create skips it for analytics datasets.
- `relatedEvents` (`post_IndicatorCreate.relatedEvents`; array of object, optional)
  - `datasetId` (`post_IndicatorCreate.relatedEvents.datasetId`; string, required)
    - example: `"dataset-uuid-123"`
  - `eventId` (`post_IndicatorCreate.relatedEvents.eventId`; string, required)
    - example: `"event-uuid-456"`
- `tags` (`post_IndicatorCreate.tags`; array\<any of\>, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_IndicatorCreate.tags.2.value`; string, required)
      - `categoryName` (`post_IndicatorCreate.tags.2.categoryName`; string, optional)
- `tlp` (`post_IndicatorCreate.tlp`; string, optional) — Traffic Light Protocol designation. Case-insensitive on input, stored and returned as UPPERCASE. Allowed values: clear, green, amber, amber-strict, red, purple.
  - example: `"AMBER"`

## Example request

```json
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
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators create <dataset-id> \
    --indicator-type <indicator-type> \
    --value <value>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"indicatorType":"domain","value":"malicious-domain.com"}'
```

## Responses

### 200

Returns the created indicator.

#### Example

```json
{
  "createdAt": "2022-04-01T00:00:00Z",
  "datasetId": "dataset-uuid-123",
  "indicatorType": "domain",
  "relatedEvents": [
    {
      "datasetId": "dataset-uuid-123",
      "eventDate": "2024-06-15T00:00:00Z",
      "eventId": "event-uuid-456"
    }
  ],
  "relatedEventsHasMore": true,
  "tags": [
    {
      "categoryId": "string",
      "categoryName": "string",
      "uuid": "string",
      "value": "string"
    }
  ],
  "tlp": "AMBER",
  "updatedAt": "2022-04-01T00:00:00Z",
  "uuid": "12345678-1234-1234-1234-1234567890ab",
  "value": "malicious-domain.com"
}
```

- `createdAt` (`post_IndicatorCreate.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `indicatorType` (`post_IndicatorCreate.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `updatedAt` (`post_IndicatorCreate.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`post_IndicatorCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `value` (`post_IndicatorCreate.response.200.value`; string, required)
  - example: `"malicious-domain.com"`
- `datasetId` (`post_IndicatorCreate.response.200.datasetId`; string, optional) — The dataset ID this indicator belongs to. Included in list responses.
  - example: `"dataset-uuid-123"`
- `relatedEvents` (`post_IndicatorCreate.response.200.relatedEvents`; array of object, optional) — Related events, capped by `relatedEventsLimit` (default 2). Check `relatedEventsHasMore` to detect a capped list; pass `relatedEventsLimit=-1` to retrieve all of them.
  - `datasetId` (`post_IndicatorCreate.response.200.relatedEvents.datasetId`; string, required)
    - example: `"dataset-uuid-123"`
  - `eventId` (`post_IndicatorCreate.response.200.relatedEvents.eventId`; string, required)
    - example: `"event-uuid-456"`
  - `eventDate` (`post_IndicatorCreate.response.200.relatedEvents.eventDate`; string, optional, nullable) — ISO 8601 date of the related event. Null for legacy relationships created before event-date tracking was added.
    - example: `"2024-06-15T00:00:00Z"`
- `relatedEventsHasMore` (`post_IndicatorCreate.response.200.relatedEventsHasMore`; boolean, optional) — True when this indicator appears in more events than `relatedEvents` contains because `relatedEventsLimit` capped the list. Pass `relatedEventsLimit=-1` to retrieve every related event.
- `tags` (`post_IndicatorCreate.response.200.tags`; array of object, optional)
  - `categoryId` (`post_IndicatorCreate.response.200.tags.categoryId`; string, optional, nullable) — The UUID of the tag category, or null when the tag is uncategorized.
  - `categoryName` (`post_IndicatorCreate.response.200.tags.categoryName`; string, optional)
  - `uuid` (`post_IndicatorCreate.response.200.tags.uuid`; string, optional)
  - `value` (`post_IndicatorCreate.response.200.tags.value`; string, optional)
- `tlp` (`post_IndicatorCreate.response.200.tlp`; string, optional, nullable) — Traffic Light Protocol designation. UPPERCASE. Possible values: CLEAR, GREEN, AMBER, AMBER-STRICT, RED, PURPLE. Null when not set.
  - example: `"AMBER"`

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

- `errors` (`post_IndicatorCreate.response.400.errors`; array of object, required)
  - `message` (`post_IndicatorCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_IndicatorCreate.response.400.result`; object, required)
- `success` (`post_IndicatorCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/create/index.md
