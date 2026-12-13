---
title: "Start On-Demand account or zone Scan"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Start On-Demand account or zone Scan

Path: API Reference › Security Insights › Scans

`POST /{account_or_zone}/{account_or_zone_id}/security-center/insights/scans`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/scans`

Initiates an on-demand security scan for the entire account or zone, scanning all zones associated with the account or zone. Rate limited to 5 scans per account or zone per 24-hour window.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`start-security-center-account-scan.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`start-security-center-account-scan.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

One of the following:

- `object`
  - `issue_type` (`start-security-center-account-scan.1.issue_type`; string, required)
    - one of `"compliance_violation"`, `"email_security"`, `"exposed_infrastructure"`, `"insecure_configuration"`, `"weak_authentication"`, `"configuration_suggestion"`
- `object`
  - `issue_class` (`start-security-center-account-scan.2.issue_class`; string, required)
    - example: `"always_use_https_not_enabled"`
- `object`

## Example request

```json
{
  "issue_type": "compliance_violation"
}
```

## Code samples

### cf CLI

```cf
cf security-insights scans start
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/scans \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"issue_type":"compliance_violation"}'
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
    "scan_id": "d5e94e48-504f-4a7f-a8c4-e0dc2e05e5f2"
  }
}
```

- `errors` (`start-security-center-account-scan.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`start-security-center-account-scan.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`start-security-center-account-scan.response.200.errors.message`; string, required)
  - `documentation_url` (`start-security-center-account-scan.response.200.errors.documentation_url`; string, optional)
  - `source` (`start-security-center-account-scan.response.200.errors.source`; object, optional)
    - `pointer` (`start-security-center-account-scan.response.200.errors.source.pointer`; string, optional)
- `messages` (`start-security-center-account-scan.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`start-security-center-account-scan.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`start-security-center-account-scan.response.200.messages.message`; string, required)
  - `documentation_url` (`start-security-center-account-scan.response.200.messages.documentation_url`; string, optional)
  - `source` (`start-security-center-account-scan.response.200.messages.source`; object, optional)
    - `pointer` (`start-security-center-account-scan.response.200.messages.source.pointer`; string, optional)
- `success` (`start-security-center-account-scan.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`start-security-center-account-scan.response.200.result`; object, optional)
  - `scan_id` (`start-security-center-account-scan.response.200.result.scan_id`; string, optional) — An opaque identifier for the initiated scan.
    - example: `"d5e94e48-504f-4a7f-a8c4-e0dc2e05e5f2"`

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

- `errors` (`start-security-center-account-scan.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`start-security-center-account-scan.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`start-security-center-account-scan.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`start-security-center-account-scan.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/scans/methods/start/index.md
