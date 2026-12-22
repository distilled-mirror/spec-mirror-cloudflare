---
title: "Lists Hosts in a Partner-Discovered Shadow Zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Lists Hosts in a Partner-Discovered Shadow Zone

Path: API Reference › Security Insights › Partners › Shadow Zone Hosts

`GET /accounts/{account_id}/security-center/partners/{partner}/shadow-zones/{domain}/hosts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/security-center/partners/{partner}/shadow-zones/{domain}/hosts`

Lists hosts discovered beneath a shadow-zone domain. This endpoint is available only to premium accounts and supports JSON and CSV output.

Accepted token permissions (at least one required): `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-partner-shadow-zone-hosts.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `partner` (`get-security-center-partner-shadow-zone-hosts.path.partner`; string, required) — The partner integration identifier.
  - one of `"riskrecon"`
- `domain` (`get-security-center-partner-shadow-zone-hosts.path.domain`; string, required) — The shadow-zone domain.
  - example: `"example.com"`

## Query parameters

- `cursor` (`get-security-center-partner-shadow-zone-hosts.query.cursor`; string, optional) — Opaque cursor from the previous response's `result_info.cursor`. Omit for the first page.
- `per_page` (`get-security-center-partner-shadow-zone-hosts.query.per_page`; integer, optional) — Number of premium partner asset results per page. Values other than 1 must be a multiple of 5.
  - maximum: `1000` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf security-insights partners shadow-zone-hosts list \
    --partner <partner> \
    --domain <domain>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/partners/$PARTNER/shadow-zones/$DOMAIN/hosts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The request was successful. CSV output is returned when requested with `Accept: text/csv`.

Headers:

- `X-Collection-Total` (`get-security-center-partner-shadow-zone-hosts.response.200.header.X-Collection-Total`; integer, optional) — Total number of items in the collection. Returned with CSV responses.
  - format: `int64` · minimum: `0`
- `X-Collection-Truncated` (`get-security-center-partner-shadow-zone-hosts.response.200.header.X-Collection-Truncated`; boolean, optional) — Whether the partner reported that the relevant parent asset's child collection was truncated. Returned with CSV responses.
- `X-Next-Cursor` (`get-security-center-partner-shadow-zone-hosts.response.200.header.X-Next-Cursor`; string, optional) — Opaque cursor for the next CSV page. Absent when there are no more results.

#### Body (application/json)

- `errors` (`get-security-center-partner-shadow-zone-hosts.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-shadow-zone-hosts.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-shadow-zone-hosts.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-partner-shadow-zone-hosts.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-shadow-zone-hosts.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-partner-shadow-zone-hosts.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-partner-shadow-zone-hosts.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-shadow-zone-hosts.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-shadow-zone-hosts.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-partner-shadow-zone-hosts.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-shadow-zone-hosts.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-partner-shadow-zone-hosts.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-partner-shadow-zone-hosts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-partner-shadow-zone-hosts.response.200.result`; object, optional)
  - `collection_truncated` (`get-security-center-partner-shadow-zone-hosts.response.200.result.collection_truncated`; boolean, required) — Whether the partner reported that the parent domain's host collection was truncated.
    - example: `false`
  - `domain` (`get-security-center-partner-shadow-zone-hosts.response.200.result.domain`; string, required) — The parent domain for the returned hosts.
    - example: `"example.com"`
  - `entitlement` (`get-security-center-partner-shadow-zone-hosts.response.200.result.entitlement`; string, required) — The account's feature level for the partner integration.
    - one of `"baseline"`, `"premium"` · example: `"premium"`
  - `items` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items`; array of object, required) — Paginated shadow hosts. Empty for baseline accounts.
    - `criticality` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items.criticality`; string, required) — The partner-provided criticality, or `unknown` when unavailable or unrecognized.
      - one of `"unknown"`, `"idle"`, `"low"`, `"medium"`, `"high"` · example: `"high"`
    - `discovered_at` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items.discovered_at`; string, required) — When the partner first discovered the host.
      - format: `date-time` · example: `"2026-09-16T10:30:00.123Z"`
    - `hosting_provider` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items.hosting_provider`; string, required) — The observed hosting provider, or `unknown` when unavailable.
      - example: `"Example Hosting"`
    - `hostname` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items.hostname`; string, required)
      - example: `"vpn.example.com"`
    - `ip_address` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items.ip_address`; string, required) — The IP address observed for the host.
      - example: `"203.0.113.5"`
    - `issue_count` (`get-security-center-partner-shadow-zone-hosts.response.200.result.items.issue_count`; integer, optional) — Number of active Security Center insights associated with the host. Present only in zone-level shadow-host responses.
      - format: `int64` · minimum: `0` · example: `4`
  - `total_count` (`get-security-center-partner-shadow-zone-hosts.response.200.result.total_count`; integer, required) — Total number of shadow hosts discovered beneath the domain.
    - format: `int64` · minimum: `0` · example: `30`
- `result_info` (`get-security-center-partner-shadow-zone-hosts.response.200.result_info`; object, optional)
  - `count` (`get-security-center-partner-shadow-zone-hosts.response.200.result_info.count`; integer, required) — Number of items in the current page.
    - format: `int64` · minimum: `0` · example: `25`
  - `per_page` (`get-security-center-partner-shadow-zone-hosts.response.200.result_info.per_page`; integer, required) — Requested maximum number of items per page.
    - format: `int64` · maximum: `1000` · minimum: `1` · example: `25`
  - `cursor` (`get-security-center-partner-shadow-zone-hosts.response.200.result_info.cursor`; string, optional) — Opaque cursor for the next page. Absent when there are no more results.

##### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "collection_truncated": false,
    "domain": "example.com",
    "entitlement": "premium",
    "items": [
      {
        "criticality": "high",
        "discovered_at": "2026-09-16T10:30:00.123Z",
        "hosting_provider": "Example Hosting",
        "hostname": "vpn.example.com",
        "ip_address": "203.0.113.5",
        "issue_count": 4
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

A client error occurred, including when the integration is disabled, the account lacks premium entitlement, or the shadow zone does not exist.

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

- `errors` (`get-security-center-partner-shadow-zone-hosts.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-partner-shadow-zone-hosts.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-partner-shadow-zone-hosts.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-partner-shadow-zone-hosts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/partners/shadow-zone-hosts/methods/list/index.md
