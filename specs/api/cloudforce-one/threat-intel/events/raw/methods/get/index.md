---
title: "Get raw data for an event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get raw data for an event

Path: API Reference › Cloudforce One › Threat Intel › Events › Raw

`GET /accounts/{account_id}/cloudforce-one/events/datasets/{dataset_id}/events/{event_id}/raw`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/datasets/{dataset_id}/events/{event_id}/raw`

Returns the raw source data stored with an event.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventRawReadDS.path.account_id`; string, required) — Account ID.
- `event_id` (`get_EventRawReadDS.path.event_id`; string, required) — Event ID.
- `dataset_id` (`get_EventRawReadDS.path.dataset_id`; string, required) — Dataset ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events raw get <event-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/datasets/$DATASET_ID/events/$EVENT_ID/raw \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the raw event data.

#### Example

```json
{
  "accountId": 1234,
  "created": "1970-01-01T00:00:00.000Z",
  "data": "{\"foo\": \"bar\"}",
  "id": 1,
  "source": "https://example.com",
  "tlp": "amber"
}
```

- `accountId` (`get_EventRawReadDS.response.200.accountId`; number, required)
  - example: `1234`
- `created` (`get_EventRawReadDS.response.200.created`; string, required)
  - example: `"1970-01-01T00:00:00.000Z"`
- `data` (`get_EventRawReadDS.response.200.data`; string, required)
  - example: `"{\"foo\": \"bar\"}"`
- `id` (`get_EventRawReadDS.response.200.id`; number, required)
  - example: `1`
- `source` (`get_EventRawReadDS.response.200.source`; string, required)
  - example: `"https://example.com"`
- `tlp` (`get_EventRawReadDS.response.200.tlp`; string, required)
  - example: `"amber"`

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

- `errors` (`get_EventRawReadDS.response.404.errors`; array of object, required)
  - `message` (`get_EventRawReadDS.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventRawReadDS.response.404.result`; object, required)
- `success` (`get_EventRawReadDS.response.404.success`; boolean, required)

### 500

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

- `errors` (`get_EventRawReadDS.response.500.errors`; array of object, required)
  - `message` (`get_EventRawReadDS.response.500.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventRawReadDS.response.500.result`; object, required)
- `success` (`get_EventRawReadDS.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/raw/methods/get/index.md
