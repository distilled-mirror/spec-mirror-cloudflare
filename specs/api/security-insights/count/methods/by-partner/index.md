---
title: "Retrieves a Partner Security Center Insight Count"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves a Partner Security Center Insight Count

Path: API Reference › Security Insights › Count

`GET /{account_or_zone}/{account_or_zone_id}/security-center/insights/partner-count`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/partner-count`

Retrieves the uncapped count of active, non-dismissed, unclassified RiskRecon insights for the account or zone.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`get-security-center-partner-insight-count.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`get-security-center-partner-insight-count.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `source` (`get-security-center-partner-insight-count.query.source`; string, required)
  - one of `"riskrecon"`

## Code samples

### cf CLI

```cf
cf security-insights count by-partner \
    --source <source>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/partner-count \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "source=$SOURCE"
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
    "count": 1
  }
}
```

- `errors` (`get-security-center-partner-insight-count.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-insight-count.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-insight-count.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-partner-insight-count.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-insight-count.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-partner-insight-count.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-partner-insight-count.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-insight-count.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-insight-count.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-partner-insight-count.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-insight-count.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-partner-insight-count.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-partner-insight-count.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-partner-insight-count.response.200.result`; object, optional)
  - `count` (`get-security-center-partner-insight-count.response.200.result.count`; integer, required)
    - example: `1`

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

- `errors` (`get-security-center-partner-insight-count.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-partner-insight-count.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-partner-insight-count.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-partner-insight-count.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/count/methods/by-partner/index.md
