---
title: "Per-portal MCP tool-call timeseries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Per-portal MCP tool-call timeseries

Path: API Reference › MCP › Portals

`GET /accounts/{account_id}/access/ai-controls/mcp/analytics/portals/{portal_id}/tool-calls/timeseries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/ai-controls/mcp/analytics/portals/{portal_id}/tool-calls/timeseries`

Returns daily or monthly tool-call counts for a portal.

Accepted token permissions (at least one required): `MCP Portals Write`, `MCP Portals Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`mcp-portals-api-portal-tool-call-timeseries.path.account_id`; string, required)
  - example: `"a86a8f5c339544d7bdc89926de14fb8c"`
- `portal_id` (`mcp-portals-api-portal-tool-call-timeseries.path.portal_id`; string, required)

## Query parameters

- `granularity` (`mcp-portals-api-portal-tool-call-timeseries.query.granularity`; string, optional)
  - one of `"daily"`, `"monthly"` · default: `"daily"`
- `aggregate` (`mcp-portals-api-portal-tool-call-timeseries.query.aggregate`; string, optional)
  - one of `"true"`, `"false"` · default: `"false"`
- `tz` (`mcp-portals-api-portal-tool-call-timeseries.query.tz`; string, optional)
  - pattern: `^(utc|Z|\+(?:(?:0\d|1[0-3]):[0-5]\d|14:00)|-(?:(?:0\d|1[01]):[0-5]\d|12:00))$` · default: `"utc"`
- `days` (`mcp-portals-api-portal-tool-call-timeseries.query.days`; integer, optional) — Daily trailing-window size; defaults to 7 and is ignored for monthly
  - maximum: `179` · minimum: `1`
- `response_status` (`mcp-portals-api-portal-tool-call-timeseries.query.response_status`; string, optional) — Response status to count; 'all' counts every status
  - one of `"success"`, `"error"`, `"cached"`, `"all"` · default: `"success"`

## Code samples

### cf CLI

```cf
cf mcp portals tool-call-analytics <portal-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/ai-controls/mcp/analytics/portals/$PORTAL_ID/tool-calls/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Per-day tool/call counts across all servers in a portal over the selected window

#### Example

```json
{
  "result": {
    "aggregate": true,
    "end": 0,
    "granularity": "daily",
    "response_status": "success",
    "series": [
      {
        "count": 0,
        "day": "string"
      }
    ],
    "start": 0,
    "total": 0,
    "tz": "string"
  },
  "success": true
}
```

- `result` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result`; object, required)
  - `aggregate` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.aggregate`; boolean, required)
  - `end` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.end`; integer, required)
  - `granularity` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.granularity`; string, required)
    - one of `"daily"`, `"monthly"`
  - `response_status` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.response_status`; string, required)
    - one of `"success"`, `"error"`, `"cached"`, `"all"`
  - `series` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.series`; array of object, required)
    - `count` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.series.count`; integer, required)
    - `day` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.series.day`; string, required)
  - `start` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.start`; integer, required)
  - `total` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.total`; integer, required)
  - `tz` (`mcp-portals-api-portal-tool-call-timeseries.response.200.result.tz`; string, required)
    - pattern: `^(utc|Z|\+(?:(?:0\d|1[0-3]):[0-5]\d|14:00)|-(?:(?:0\d|1[01]):[0-5]\d|12:00))$`
- `success` (`mcp-portals-api-portal-tool-call-timeseries.response.200.success`; boolean, required)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`mcp-portals-api-portal-tool-call-timeseries.response.400.errors`; array of object, required)
  - `message` (`mcp-portals-api-portal-tool-call-timeseries.response.400.errors.message`; string, required)
- `result` (`mcp-portals-api-portal-tool-call-timeseries.response.400.result`; object, required)
- `success` (`mcp-portals-api-portal-tool-call-timeseries.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/mcp/portals/methods/tool-call-analytics/index.md
