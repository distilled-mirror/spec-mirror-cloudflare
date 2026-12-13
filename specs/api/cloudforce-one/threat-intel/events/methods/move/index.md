---
title: "Move events to another dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Move events to another dataset

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/move`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/move`

Moves events to the dataset given by `destDatasetId` and removes them from the source dataset. Raw event data is always removed from the source and is kept only when `keepRawData` is true.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventMoveToNewDS.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_EventMoveToNewDS.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Query parameters

- `keepRawData` (`post_EventMoveToNewDS.query.keepRawData`; boolean, optional) — If true, copies raw data to the destination dataset. Default is false (raw data is stripped/not copied). Raw data is always deleted from the source.

## Request body

- `destDatasetId` (`post_EventMoveToNewDS.destDatasetId`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `eventIds` (`post_EventMoveToNewDS.eventIds`; array of string, required)

## Example request

```json
{
  "destDatasetId": "12345678-1234-1234-1234-1234567890ab",
  "eventIds": [
    "7632a037-fdef-4899-9b12-148470aae772"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events move <dataset-id> \
    --dest-dataset-id <dest-dataset-id> \
    --event-ids <event-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/move \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destDatasetId":"12345678-1234-1234-1234-1234567890ab","eventIds":["7632a037-fdef-4899-9b12-148470aae772"]}'
```

## Responses

### 200

Returns the number of moved events 

#### Example

```json
{
  "deletionFailures": [
    {
      "datasetId": "string",
      "reason": "string"
    }
  ],
  "indicatorsCopied": 5,
  "insertFailures": [
    {
      "index": 0,
      "reason": "string"
    }
  ],
  "moved": 2,
  "relationshipsCopied": 3
}
```

- `indicatorsCopied` (`post_EventMoveToNewDS.response.200.indicatorsCopied`; number, required) — Number of indicators successfully copied
  - example: `5`
- `moved` (`post_EventMoveToNewDS.response.200.moved`; number, required) — Number of events successfully moved
  - example: `2`
- `relationshipsCopied` (`post_EventMoveToNewDS.response.200.relationshipsCopied`; number, required) — Number of relationships successfully copied
  - example: `3`
- `deletionFailures` (`post_EventMoveToNewDS.response.200.deletionFailures`; array of object, optional) — Array of source datasets where deletion failed
  - `datasetId` (`post_EventMoveToNewDS.response.200.deletionFailures.datasetId`; string, required) — Dataset ID where deletion failed
  - `reason` (`post_EventMoveToNewDS.response.200.deletionFailures.reason`; string, required) — Reason for the deletion failure
- `insertFailures` (`post_EventMoveToNewDS.response.200.insertFailures`; array of object, optional) — Array of events that failed to insert into destination
  - `index` (`post_EventMoveToNewDS.response.200.insertFailures.index`; number, required) — Index of the event that failed to insert
  - `reason` (`post_EventMoveToNewDS.response.200.insertFailures.reason`; string, required) — Reason for the failure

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

- `errors` (`post_EventMoveToNewDS.response.400.errors`; array of object, required)
  - `message` (`post_EventMoveToNewDS.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventMoveToNewDS.response.400.result`; object, required)
- `success` (`post_EventMoveToNewDS.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/move/index.md
