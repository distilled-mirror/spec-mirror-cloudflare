---
title: "Delete events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete events

Path: API Reference › Cloudforce One › Threat Intel › Events

`DELETE /accounts/{account_id}/cloudforce-one/events/datasets/{dataset_id}/events`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/datasets/{dataset_id}/events`

Deletes one or more events from a dataset. Pass the event UUIDs in `eventIds`.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_EventDelete.path.account_id`; string, required) — Account ID.
- `dataset_id` (`delete_EventDelete.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Query parameters

- `eventIds` (`delete_EventDelete.query.eventIds`; array of string, required) — Array of Event IDs to delete.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events bulk-delete \
    --dataset-id <dataset-id> \
    --event-ids <event-ids>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/datasets/$DATASET_ID/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "eventIds=$EVENTIDS"
```

## Responses

### 200

Returns the number of deleted events.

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

- `errors` (`delete_EventDelete.response.400.errors`; array of object, required)
  - `message` (`delete_EventDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_EventDelete.response.400.result`; object, required)
- `success` (`delete_EventDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/bulk-delete/index.md
