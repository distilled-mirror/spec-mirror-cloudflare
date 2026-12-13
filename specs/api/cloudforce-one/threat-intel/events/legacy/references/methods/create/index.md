---
title: "Add event references (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add event references (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › References

`POST /accounts/{account_id}/cloudforce-one/events/relate/{event_id}/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/relate/{event_id}/create`

Legacy. Use `threat-intel events relationships create` (`POST /events/relationships/create`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventReferenceCreate.path.account_id`; string, required) — Account ID.
- `event_id` (`post_EventReferenceCreate.path.event_id`; string, required) — Event UUID.

## Request body

- `events` (`post_EventReferenceCreate.events`; array of string, required)

## Example request

```json
{
  "events": [
    "88888888-4444-4444-4444-121212121212"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy references create <event-id> \
    --events <events>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/relate/$EVENT_ID/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"events":["88888888-4444-4444-4444-121212121212"]}'
```

## Responses

### 200

Returns success if operation succeeded.

#### Example

```json
{
  "result": {
    "success": true
  },
  "success": true
}
```

- `result` (`post_EventReferenceCreate.response.200.result`; object, required)
  - `success` (`post_EventReferenceCreate.response.200.result.success`; boolean, required)
    - example: `true`
- `success` (`post_EventReferenceCreate.response.200.success`; boolean, required)
  - example: `true`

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

- `errors` (`post_EventReferenceCreate.response.400.errors`; array of object, required)
  - `message` (`post_EventReferenceCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventReferenceCreate.response.400.result`; object, required)
- `success` (`post_EventReferenceCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/references/methods/create/index.md
