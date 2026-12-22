---
title: "Lists Partner-Discovered Shadow Zones"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Lists Partner-Discovered Shadow Zones

Path: API Reference › Security Insights › Partners › Shadow Zones

`GET /accounts/{account_id}/security-center/partners/{partner}/shadow-zones`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/security-center/partners/{partner}/shadow-zones`

Lists domains discovered by the selected partner that are not in the account. Baseline accounts receive the total count only; premium accounts receive paginated items and may request CSV output.

Accepted token permissions (at least one required): `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-partner-shadow-zones.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `partner` (`get-security-center-partner-shadow-zones.path.partner`; string, required) — The partner integration identifier.
  - one of `"riskrecon"`

## Query parameters

- `cursor` (`get-security-center-partner-shadow-zones.query.cursor`; string, optional) — Opaque cursor from the previous response's `result_info.cursor`. Omit for the first page.
- `per_page` (`get-security-center-partner-shadow-zones.query.per_page`; integer, optional) — Number of premium partner asset results per page. Values other than 1 must be a multiple of 5.
  - maximum: `1000` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf security-insights partners shadow-zones list \
    --partner <partner>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/partners/$PARTNER/shadow-zones \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The request was successful. CSV output is available to premium accounts when requested with `Accept: text/csv`.

Headers:

- `X-Collection-Total` (`get-security-center-partner-shadow-zones.response.200.header.X-Collection-Total`; integer, optional) — Total number of items in the collection. Returned with CSV responses.
  - format: `int64` · minimum: `0`
- `X-Collection-Truncated` (`get-security-center-partner-shadow-zones.response.200.header.X-Collection-Truncated`; boolean, optional) — Whether the partner reported that the relevant parent asset's child collection was truncated. Returned with CSV responses.
- `X-Next-Cursor` (`get-security-center-partner-shadow-zones.response.200.header.X-Next-Cursor`; string, optional) — Opaque cursor for the next CSV page. Absent when there are no more results.

#### Body (application/json)

- `errors` (`get-security-center-partner-shadow-zones.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-shadow-zones.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-shadow-zones.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-partner-shadow-zones.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-shadow-zones.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-partner-shadow-zones.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-partner-shadow-zones.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-shadow-zones.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-shadow-zones.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-partner-shadow-zones.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-shadow-zones.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-partner-shadow-zones.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-partner-shadow-zones.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-partner-shadow-zones.response.200.result`; object, optional)
  - `collection_truncated` (`get-security-center-partner-shadow-zones.response.200.result.collection_truncated`; boolean, required) — Whether the partner reported that the parent organization's domain collection was truncated.
    - example: `false`
  - `entitlement` (`get-security-center-partner-shadow-zones.response.200.result.entitlement`; string, required) — The account's feature level for the partner integration.
    - one of `"baseline"`, `"premium"` · example: `"premium"`
  - `items` (`get-security-center-partner-shadow-zones.response.200.result.items`; array of object, required) — Paginated shadow zones. Empty for baseline accounts.
    - `discovered_at` (`get-security-center-partner-shadow-zones.response.200.result.items.discovered_at`; string, required) — When the partner first discovered the domain.
      - format: `date-time` · example: `"2026-09-16T10:30:00.123Z"`
    - `domain` (`get-security-center-partner-shadow-zones.response.200.result.items.domain`; string, required) — A partner-discovered domain that is not in the account.
      - example: `"example.com"`
    - `shadow_host_count` (`get-security-center-partner-shadow-zones.response.200.result.items.shadow_host_count`; integer, required) — Number of partner-discovered hosts beneath the domain that are not in the account.
      - format: `int64` · minimum: `0` · example: `4`
  - `total_count` (`get-security-center-partner-shadow-zones.response.200.result.total_count`; integer, required) — Total number of shadow zones discovered for the account.
    - format: `int64` · minimum: `0` · example: `30`
- `result_info` (`get-security-center-partner-shadow-zones.response.200.result_info`; object, optional)
  - `count` (`get-security-center-partner-shadow-zones.response.200.result_info.count`; integer, required) — Number of items in the current page.
    - format: `int64` · minimum: `0` · example: `25`
  - `per_page` (`get-security-center-partner-shadow-zones.response.200.result_info.per_page`; integer, required) — Requested maximum number of items per page.
    - format: `int64` · maximum: `1000` · minimum: `1` · example: `25`
  - `cursor` (`get-security-center-partner-shadow-zones.response.200.result_info.cursor`; string, optional) — Opaque cursor for the next page. Absent when there are no more results.

##### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "collection_truncated": false,
    "entitlement": "premium",
    "items": [
      {
        "discovered_at": "2026-09-16T10:30:00.123Z",
        "domain": "example.com",
        "shadow_host_count": 4
      }
    ],
    "total_count": 30
  },
  "result_info": {
    "count": 25,
    "cursor": "string",
    "per_page": 25
  }
}
```

#### Body (text/csv)

Type: `string`

##### Example

```text
string
```

### 4XX

A client error occurred, including when the integration is disabled or CSV output is unavailable for the account entitlement.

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

- `errors` (`get-security-center-partner-shadow-zones.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-partner-shadow-zones.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-partner-shadow-zones.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-partner-shadow-zones.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/partners/shadow-zones/methods/list/index.md
