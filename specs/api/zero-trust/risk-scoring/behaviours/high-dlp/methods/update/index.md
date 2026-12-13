---
title: "Update the high_dlp risk behavior"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the high_dlp risk behavior

Path: API Reference › Zero Trust › Risk Scoring › Behaviours › High DLP

`PUT /accounts/{account_id}/zt_risk_scoring/behaviors/high_dlp`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/behaviors/high_dlp`

Updates the high_dlp risk behavior and its DLP configuration. Returns 404 when the account does
not have the gates or entitlements for the behavior.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-behaviors-high-dlp-put.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`

## Request body

_Required._

- `enabled` (`dlp-risk-score-behaviors-high-dlp-put.enabled`; boolean, required) — Whether the behavior counts toward the risk score.
- `config` (`dlp-risk-score-behaviors-high-dlp-put.config`; object, optional, nullable) — DLP configuration of the behavior. A null value is the same as an omitted value.
  - `duration_secs` (`dlp-risk-score-behaviors-high-dlp-put.config.duration_secs`; integer, required) — Rolling window in seconds, from 60 to 172800.
    - format: `int64` · maximum: `172800` · minimum: `60` · example: `3600`
  - `hits` (`dlp-risk-score-behaviors-high-dlp-put.config.hits`; integer, required) — Number of DLP policy matches that triggers the behavior.
    - format: `int64` · minimum: `1` · example: `15`
- `points` (`dlp-risk-score-behaviors-high-dlp-put.points`; integer, optional, nullable) — Risk score points of the behavior. A null value is the same as an omitted value.
  - maximum: `100` · minimum: `1`
- `risk_level` (`dlp-risk-score-behaviors-high-dlp-put.risk_level`; string, optional) — Risk level of a behavior or an event.
  - one of `"info"`, `"low"`, `"medium"`, `"high"`

## Example request

```json
{
  "config": {
    "duration_secs": 3600,
    "hits": 15
  },
  "enabled": true,
  "points": 1,
  "risk_level": "info"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring behaviours high-dlp update \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/behaviors/high_dlp \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

## Responses

### 200

The high_dlp risk behavior after the update.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "config": {
      "duration_secs": 3600,
      "hits": 15
    },
    "description": "string",
    "enabled": true,
    "name": "High number of DLP policies triggered",
    "points": 85,
    "risk_level": "info"
  }
}
```

- `errors` (`dlp-risk-score-behaviors-high-dlp-put.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-behaviors-high-dlp-put.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-behaviors-high-dlp-put.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-behaviors-high-dlp-put.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-behaviors-high-dlp-put.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-behaviors-high-dlp-put.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-behaviors-high-dlp-put.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-behaviors-high-dlp-put.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-behaviors-high-dlp-put.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-behaviors-high-dlp-put.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-behaviors-high-dlp-put.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-behaviors-high-dlp-put.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-behaviors-high-dlp-put.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result`; object, optional) — The high_dlp risk behavior and its DLP configuration.
  - `config` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.config`; object, required) — DLP configuration of the high_dlp behavior.
    - `duration_secs` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.config.duration_secs`; integer, required) — Rolling window in seconds, from 60 to 172800.
      - format: `int64` · maximum: `172800` · minimum: `60` · example: `3600`
    - `hits` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.config.hits`; integer, required) — Number of DLP policy matches that triggers the behavior.
      - format: `int64` · minimum: `1` · example: `15`
  - `description` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.description`; string, required) — Explains what the behavior detects.
  - `enabled` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.enabled`; boolean, required) — Whether the behavior counts toward the risk score.
  - `name` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.name`; string, required) — Display name of the behavior.
    - example: `"High number of DLP policies triggered"`
  - `points` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.points`; integer, required) — Risk score points of a behavior.
    - maximum: `100` · minimum: `1` · example: `85`
  - `risk_level` (`dlp-risk-score-behaviors-high-dlp-put.response.200.result.risk_level`; string, required) — Risk level of a behavior or an event.
    - one of `"info"`, `"low"`, `"medium"`, `"high"`

### 4XX

Failed to update the high_dlp risk behavior.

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

- `errors` (`dlp-risk-score-behaviors-high-dlp-put.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-behaviors-high-dlp-put.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-behaviors-high-dlp-put.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-behaviors-high-dlp-put.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/behaviours/high-dlp/methods/update/index.md
