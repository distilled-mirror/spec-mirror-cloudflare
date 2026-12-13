---
title: "Get D1 Insights Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get D1 Insights Settings

Path: API Reference › D1 › Insights › Settings

`GET /accounts/{account_id}/d1/insights/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/insights/settings`

Get whether D1 Insights uses AI on this account's query data.

While `ai_enabled` is true, D1 sends the account's query statements, query usage and database
schemas to Workers AI to generate index recommendations, and
`GET /accounts/{account_id}/d1/insights/recommendations` returns them.

Until the account changes the setting with `PUT`, the default depends on the account's plan.

Requires the Account Settings Read permission.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-get-insights-settings.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf d1 insights settings get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/insights/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get D1 Insights settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "ai_enabled": true
  }
}
```

- `errors` (`d1-get-insights-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-get-insights-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-get-insights-settings.response.200.errors.message`; string, required)
- `messages` (`d1-get-insights-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-get-insights-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-get-insights-settings.response.200.messages.message`; string, required)
- `success` (`d1-get-insights-settings.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-get-insights-settings.response.200.result`; object, required) — The account's D1 Insights settings.
  - `ai_enabled` (`d1-get-insights-settings.response.200.result.ai_enabled`; boolean, required) — Whether D1 Insights uses AI on this account's query data.
    - example: `true`

### 4XX

Get D1 Insights settings response failure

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

- `errors` (`d1-get-insights-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-get-insights-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-get-insights-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-get-insights-settings.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/insights/settings/methods/get/index.md
