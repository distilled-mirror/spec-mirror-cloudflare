---
title: "Get Recent account or zone Scans"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Recent account or zone Scans

Path: API Reference › Security Insights › Scans

`GET /{account_or_zone}/{account_or_zone_id}/security-center/insights/scans`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/scans`

Returns the most recent on-demand scans for the account or zone, up to a maximum of 5. Each scan includes its ID, start time, and current status. This includes both account or zone-wide and zone-scoped scans. Also returns quota information showing how many scans have been used and how many remain in the current 24-hour window.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`get-security-center-account-scans.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`get-security-center-account-scans.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf security-insights scans list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/scans \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "quota": {
      "available": 2,
      "used": 3
    },
    "scans": [
      {
        "scan_id": "d5e94e48-504f-4a7f-a8c4-e0dc2e05e5f2",
        "started_at": "2026-04-13T23:59:59Z",
        "status": "in_progress"
      }
    ]
  }
}
```

- `errors` (`get-security-center-account-scans.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-account-scans.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-account-scans.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-account-scans.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-account-scans.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-account-scans.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-account-scans.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-account-scans.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-account-scans.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-account-scans.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-account-scans.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-account-scans.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-account-scans.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-account-scans.response.200.result`; object, optional)
  - `quota` (`get-security-center-account-scans.response.200.result.quota`; object, required) — Quota information for on-demand scans. Scans are rate limited per account per 24-hour rolling window.
    - `available` (`get-security-center-account-scans.response.200.result.quota.available`; integer, required) — The number of on-demand scans remaining in the current 24-hour window.
      - example: `2`
    - `used` (`get-security-center-account-scans.response.200.result.quota.used`; integer, required) — The number of on-demand scans initiated in the current 24-hour window.
      - example: `3`
  - `scans` (`get-security-center-account-scans.response.200.result.scans`; array of object, required) — List of on-demand scans.
    - `scan_id` (`get-security-center-account-scans.response.200.result.scans.scan_id`; string, required) — An opaque identifier for the scan.
      - example: `"d5e94e48-504f-4a7f-a8c4-e0dc2e05e5f2"`
    - `started_at` (`get-security-center-account-scans.response.200.result.scans.started_at`; string, required) — The time at which the scan was started, in RFC 3339 format.
      - format: `date-time` · example: `"2026-04-13T23:59:59Z"`
    - `status` (`get-security-center-account-scans.response.200.result.scans.status`; string, required) — The current status of the scan.
      - one of `"in_progress"`, `"completed"`

### 4XX

A client error occurred.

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

- `errors` (`get-security-center-account-scans.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-account-scans.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-account-scans.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-account-scans.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/scans/methods/list/index.md
