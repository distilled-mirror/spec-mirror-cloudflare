---
title: "Update an indicator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an indicator

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`PATCH /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}`

Updates the given fields of an indicator and leaves the other fields unchanged.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_IndicatorUpdate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`patch_IndicatorUpdate.path.dataset_id`; string, required) — Dataset ID.
- `indicator_id` (`patch_IndicatorUpdate.path.indicator_id`; string, required) — Indicator UUID.

## Request body

- `indicatorType` (`patch_IndicatorUpdate.indicatorType`; string, optional)
  - example: `"domain"`
- `relatedEvents` (`patch_IndicatorUpdate.relatedEvents`; array of object, optional)
  - `datasetId` (`patch_IndicatorUpdate.relatedEvents.datasetId`; string, required)
    - example: `"dataset-uuid-123"`
  - `eventId` (`patch_IndicatorUpdate.relatedEvents.eventId`; string, required)
    - example: `"event-uuid-456"`
- `tags` (`patch_IndicatorUpdate.tags`; array\<any of\>, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_IndicatorUpdate.tags.2.value`; string, required)
      - `categoryName` (`patch_IndicatorUpdate.tags.2.categoryName`; string, optional)
- `tlp` (`patch_IndicatorUpdate.tlp`; string, optional) — Traffic Light Protocol designation. Case-insensitive on input, stored and returned as UPPERCASE. Allowed values: clear, green, amber, amber-strict, red, purple.
  - example: `"RED"`
- `value` (`patch_IndicatorUpdate.value`; string, optional)
  - example: `"updated-domain.com"`

## Example request

```json
{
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
  "tlp": "RED",
  "value": "updated-domain.com"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators edit <indicator-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"indicatorType":"domain","tlp":"RED","value":"updated-domain.com"}'
```

## Responses

### 200

Returns the updated indicator.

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

- `createdAt` (`patch_IndicatorUpdate.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `indicatorType` (`patch_IndicatorUpdate.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `updatedAt` (`patch_IndicatorUpdate.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`patch_IndicatorUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `value` (`patch_IndicatorUpdate.response.200.value`; string, required)
  - example: `"malicious-domain.com"`
- `datasetId` (`patch_IndicatorUpdate.response.200.datasetId`; string, optional) — The dataset ID this indicator belongs to. Included in list responses.
  - example: `"dataset-uuid-123"`
- `relatedEvents` (`patch_IndicatorUpdate.response.200.relatedEvents`; array of object, optional) — Related events, capped by `relatedEventsLimit` (default 2). Check `relatedEventsHasMore` to detect a capped list; pass `relatedEventsLimit=-1` to retrieve all of them.
  - `datasetId` (`patch_IndicatorUpdate.response.200.relatedEvents.datasetId`; string, required)
    - example: `"dataset-uuid-123"`
  - `eventId` (`patch_IndicatorUpdate.response.200.relatedEvents.eventId`; string, required)
    - example: `"event-uuid-456"`
  - `eventDate` (`patch_IndicatorUpdate.response.200.relatedEvents.eventDate`; string, optional, nullable) — ISO 8601 date of the related event. Null for legacy relationships created before event-date tracking was added.
    - example: `"2024-06-15T00:00:00Z"`
- `relatedEventsHasMore` (`patch_IndicatorUpdate.response.200.relatedEventsHasMore`; boolean, optional) — True when this indicator appears in more events than `relatedEvents` contains because `relatedEventsLimit` capped the list. Pass `relatedEventsLimit=-1` to retrieve every related event.
- `tags` (`patch_IndicatorUpdate.response.200.tags`; array of object, optional)
  - `categoryId` (`patch_IndicatorUpdate.response.200.tags.categoryId`; string, optional, nullable) — The UUID of the tag category, or null when the tag is uncategorized.
  - `categoryName` (`patch_IndicatorUpdate.response.200.tags.categoryName`; string, optional)
  - `uuid` (`patch_IndicatorUpdate.response.200.tags.uuid`; string, optional)
  - `value` (`patch_IndicatorUpdate.response.200.tags.value`; string, optional)
- `tlp` (`patch_IndicatorUpdate.response.200.tlp`; string, optional, nullable) — Traffic Light Protocol designation. UPPERCASE. Possible values: CLEAR, GREEN, AMBER, AMBER-STRICT, RED, PURPLE. Null when not set.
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

- `errors` (`patch_IndicatorUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_IndicatorUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_IndicatorUpdate.response.400.result`; object, required)
- `success` (`patch_IndicatorUpdate.response.400.success`; boolean, required)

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

- `errors` (`patch_IndicatorUpdate.response.404.errors`; array of object, required)
  - `message` (`patch_IndicatorUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_IndicatorUpdate.response.404.result`; object, required)
- `success` (`patch_IndicatorUpdate.response.404.success`; boolean, required)

### 409

The updated indicator would duplicate an existing indicator.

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

- `errors` (`patch_IndicatorUpdate.response.409.errors`; array of object, required)
  - `message` (`patch_IndicatorUpdate.response.409.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_IndicatorUpdate.response.409.result`; object, required)
- `success` (`patch_IndicatorUpdate.response.409.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/edit/index.md
