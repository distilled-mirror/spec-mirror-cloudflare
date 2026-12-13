---
title: "Copy events to another dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Copy events to another dataset

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/copy`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/copy`

Copies events to the dataset given by `destDatasetId` and leaves the originals in place. Raw event data is copied only when `keepRawData` is true.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventCopyToNewDS.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_EventCopyToNewDS.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Query parameters

- `keepRawData` (`post_EventCopyToNewDS.query.keepRawData`; boolean, optional) — If true, copies raw data to the destination dataset. Default is false (raw data is stripped/not copied).

## Request body

- `destDatasetId` (`post_EventCopyToNewDS.destDatasetId`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `eventIds` (`post_EventCopyToNewDS.eventIds`; array of string, required)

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
cf cloudforce-one threat-intel events copy <dataset-id> \
    --dest-dataset-id <dest-dataset-id> \
    --event-ids <event-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/copy \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destDatasetId":"12345678-1234-1234-1234-1234567890ab","eventIds":["7632a037-fdef-4899-9b12-148470aae772"]}'
```

## Responses

### 200

Returns the number of copied events

#### Example

```json
{
  "copied": 2,
  "indicatorsCopied": 5,
  "insertFailures": [
    {
      "index": 0,
      "reason": "string"
    }
  ],
  "relationshipsCopied": 3
}
```

- `copied` (`post_EventCopyToNewDS.response.200.copied`; number, required) — Number of events successfully copied
  - example: `2`
- `indicatorsCopied` (`post_EventCopyToNewDS.response.200.indicatorsCopied`; number, required) — Number of indicators successfully copied
  - example: `5`
- `relationshipsCopied` (`post_EventCopyToNewDS.response.200.relationshipsCopied`; number, required) — Number of relationships successfully copied
  - example: `3`
- `insertFailures` (`post_EventCopyToNewDS.response.200.insertFailures`; array of object, optional) — Array of events that failed to insert into destination
  - `index` (`post_EventCopyToNewDS.response.200.insertFailures.index`; number, required) — Index of the event that failed to insert
  - `reason` (`post_EventCopyToNewDS.response.200.insertFailures.reason`; string, required) — Reason for the failure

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

- `errors` (`post_EventCopyToNewDS.response.400.errors`; array of object, required)
  - `message` (`post_EventCopyToNewDS.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventCopyToNewDS.response.400.result`; object, required)
- `success` (`post_EventCopyToNewDS.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/copy/index.md
