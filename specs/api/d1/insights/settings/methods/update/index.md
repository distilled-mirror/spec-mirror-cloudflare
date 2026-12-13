---
title: "Update D1 Insights Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update D1 Insights Settings

Path: API Reference › D1 › Insights › Settings

`PUT /accounts/{account_id}/d1/insights/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/insights/settings`

Turn AI use for D1 Insights on or off for every database in this account.

When you turn it off, D1 stops generating index recommendations for the account and
`GET /accounts/{account_id}/d1/insights/recommendations` returns an empty list. Existing
recommendations are not deleted. They expire 7 days after they were generated, so any that
have not expired are returned again if you turn it back on.

Requires the Account Settings Write permission.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-update-insights-settings.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `ai_enabled` (`d1-update-insights-settings.ai_enabled`; boolean, required) — Whether D1 Insights uses AI on this account's query data.

## Example request

```json
{
  "ai_enabled": true
}
```

## Code samples

### cf CLI

```cf
cf d1 insights settings update \
    --ai-enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/insights/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ai_enabled":true}'
```

## Responses

### 200

Update D1 Insights settings response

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

- `errors` (`d1-update-insights-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-update-insights-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-update-insights-settings.response.200.errors.message`; string, required)
- `messages` (`d1-update-insights-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-update-insights-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-update-insights-settings.response.200.messages.message`; string, required)
- `success` (`d1-update-insights-settings.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-update-insights-settings.response.200.result`; object, required) — The account's D1 Insights settings.
  - `ai_enabled` (`d1-update-insights-settings.response.200.result.ai_enabled`; boolean, required) — Whether D1 Insights uses AI on this account's query data.
    - example: `true`

### 4XX

Update D1 Insights settings response failure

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

- `errors` (`d1-update-insights-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-update-insights-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-update-insights-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-update-insights-settings.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/insights/settings/methods/update/index.md
