---
title: "List notification outcomes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List notification outcomes

Path: API Reference › Zero Trust › DEX › Notifications › Outcomes

`GET /accounts/{account_id}/dex/notifications/{notification_id}/outcomes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/notifications/{notification_id}/outcomes`

Lists observed device outcomes for a notification sendout.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`list-dex-notification-outcomes.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `notification_id` (`list-dex-notification-outcomes.path.notification_id`; string, required) — Unique identifier for the notification sendout.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `per_page` (`list-dex-notification-outcomes.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `50` · minimum: `1` · default: `50`
- `cursor` (`list-dex-notification-outcomes.query.cursor`; string, optional) — Cursor for the next page of results.
- `outcome` (`list-dex-notification-outcomes.query.outcome`; string, optional) — Filters results by outcome.
  - one of `"delivered"`, `"failed"`, `"expired"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/notifications/$NOTIFICATION_ID/outcomes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Notification outcomes response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "outcomes": [
      {
        "duration_ms": 0,
        "registration_id": "string",
        "status": "delivered",
        "timestamp": "2023-10-11T00:00:00Z"
      }
    ]
  }
}
```

- `errors` (`list-dex-notification-outcomes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-dex-notification-outcomes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-dex-notification-outcomes.response.200.errors.message`; string, required)
  - `documentation_url` (`list-dex-notification-outcomes.response.200.errors.documentation_url`; string, optional)
  - `source` (`list-dex-notification-outcomes.response.200.errors.source`; object, optional)
    - `pointer` (`list-dex-notification-outcomes.response.200.errors.source.pointer`; string, optional)
- `messages` (`list-dex-notification-outcomes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-dex-notification-outcomes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-dex-notification-outcomes.response.200.messages.message`; string, required)
  - `documentation_url` (`list-dex-notification-outcomes.response.200.messages.documentation_url`; string, optional)
  - `source` (`list-dex-notification-outcomes.response.200.messages.source`; object, optional)
    - `pointer` (`list-dex-notification-outcomes.response.200.messages.source.pointer`; string, optional)
- `success` (`list-dex-notification-outcomes.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`list-dex-notification-outcomes.response.200.result_info`; object, optional)
  - `count` (`list-dex-notification-outcomes.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`list-dex-notification-outcomes.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`list-dex-notification-outcomes.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`list-dex-notification-outcomes.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`list-dex-notification-outcomes.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`list-dex-notification-outcomes.response.200.result`; object, optional)
  - `outcomes` (`list-dex-notification-outcomes.response.200.result.outcomes`; array of object, required) — Observed notification outcomes ordered from newest to oldest.
    - `duration_ms` (`list-dex-notification-outcomes.response.200.result.outcomes.duration_ms`; integer, required) — Active notification duration in milliseconds. Expired outcomes report zero.
      - format: `int64` · minimum: `0`
    - `registration_id` (`list-dex-notification-outcomes.response.200.result.outcomes.registration_id`; string, required) — Registration ID of the device that produced the outcome.
    - `status` (`list-dex-notification-outcomes.response.200.result.outcomes.status`; string, required) — Observed notification delivery status.
      - one of `"delivered"`, `"failed"`, `"expired"`
    - `timestamp` (`list-dex-notification-outcomes.response.200.result.outcomes.timestamp`; string, required) — Time when the outcome was observed.
      - format: `date-time` · example: `"2023-10-11T00:00:00Z"`

### 4XX

Notification outcomes failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`list-dex-notification-outcomes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`list-dex-notification-outcomes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`list-dex-notification-outcomes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`list-dex-notification-outcomes.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/notifications/outcomes/methods/list/index.md
