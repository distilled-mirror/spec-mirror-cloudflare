---
title: "Update raw event data by raw ID (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update raw event data by raw ID (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › Raw

`POST /accounts/{account_id}/cloudforce-one/events/{event_id}/raw/{raw_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/{event_id}/raw/{raw_id}`

Legacy. Updates raw data stored under a `raw_id`, which new events don't use. There is no direct replacement.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventRawUpdate.path.account_id`; string, required) — Account ID.
- `event_id` (`post_EventRawUpdate.path.event_id`; string, required) — Event UUID.
- `raw_id` (`post_EventRawUpdate.path.raw_id`; string, required) — Raw Event UUID.

## Request body

- `data` (`post_EventRawUpdate.data`; object, optional)
- `source` (`post_EventRawUpdate.source`; string, optional)
  - example: `"example.com"`
- `tlp` (`post_EventRawUpdate.tlp`; string, optional)
  - example: `"amber"`

## Example request

```json
{
  "data": {},
  "source": "example.com",
  "tlp": "amber"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/$EVENT_ID/raw/$RAW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"source":"example.com","tlp":"amber"}'
```

## Responses

### 200

Returns the uuid of the updated raw event and its data.

#### Example

```json
{
  "data": {},
  "id": "1234"
}
```

- `data` (`post_EventRawUpdate.response.200.data`; object, required)
- `id` (`post_EventRawUpdate.response.200.id`; string, required)
  - example: `"1234"`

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

- `errors` (`post_EventRawUpdate.response.400.errors`; array of object, required)
  - `message` (`post_EventRawUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventRawUpdate.response.400.result`; object, required)
- `success` (`post_EventRawUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/raw/methods/replace/index.md
