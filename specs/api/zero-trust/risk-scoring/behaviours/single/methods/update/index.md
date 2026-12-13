---
title: "Update a risk behavior"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a risk behavior

Path: API Reference › Zero Trust › Risk Scoring › Behaviours › Single

`PUT /accounts/{account_id}/zt_risk_scoring/behaviors/{behavior_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/behaviors/{behavior_id}`

Updates one risk behavior that has no additional configuration. Returns 404 when the account
does not have the gates or entitlements for the behavior.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-behavior-put.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`
- `behavior_id` (`dlp-risk-score-behavior-put.path.behavior_id`; string, required) — ID of a risk behavior that has no additional configuration.
  - one of `"imp_travel"`, `"malware"`, `"sentinel_one"`, `"crowdstrike_low"`, `"crowdstrike_med"`, `"suspicious_domain_visited"`, `"high_risk_domain_visited"`, `"unusual_access_login"`, `"new_domain_rotating_ips"`, `"beaconing"`, `"novel_mcp_usage"`, `"cloud_storage_upload_anomaly"`, `"new_access_app"`, `"new_access_device"`, `"new_access_country"`, `"new_access_location"`, `"unusual_access_day"`, `"unusual_access_hour"` · example: `"imp_travel"`

## Request body

_Required._

- `enabled` (`dlp-risk-score-behavior-put.enabled`; boolean, required) — Whether the behavior counts toward the risk score.
  - example: `true`
- `points` (`dlp-risk-score-behavior-put.points`; integer, optional, nullable) — Risk score points of the behavior. A null value is the same as an omitted value.
  - maximum: `100` · minimum: `1` · example: `50`
- `risk_level` (`dlp-risk-score-behavior-put.risk_level`; string, optional) — Risk level of a behavior or an event.
  - one of `"info"`, `"low"`, `"medium"`, `"high"`

## Example request

```json
{
  "enabled": true,
  "points": 50,
  "risk_level": "info"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring behaviours single update <behavior-id> \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/behaviors/$BEHAVIOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

## Responses

### 200

The risk behavior after the update.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "description": "A user signed in from two locations that are too far apart for the time between them.",
    "enabled": true,
    "name": "Impossible travel",
    "points": 85,
    "risk_level": "info"
  }
}
```

- `errors` (`dlp-risk-score-behavior-put.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-behavior-put.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-behavior-put.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-behavior-put.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-behavior-put.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-behavior-put.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-behavior-put.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-behavior-put.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-behavior-put.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-behavior-put.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-behavior-put.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-behavior-put.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-behavior-put.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-behavior-put.response.200.result`; object, optional) — A risk behavior and its configuration.
  - `description` (`dlp-risk-score-behavior-put.response.200.result.description`; string, required) — Explains what the behavior detects.
    - example: `"A user signed in from two locations that are too far apart for the time between them."`
  - `enabled` (`dlp-risk-score-behavior-put.response.200.result.enabled`; boolean, required) — Whether the behavior counts toward the risk score.
    - example: `true`
  - `name` (`dlp-risk-score-behavior-put.response.200.result.name`; string, required) — Display name of the behavior.
    - example: `"Impossible travel"`
  - `points` (`dlp-risk-score-behavior-put.response.200.result.points`; integer, required) — Risk score points of a behavior.
    - maximum: `100` · minimum: `1` · example: `85`
  - `risk_level` (`dlp-risk-score-behavior-put.response.200.result.risk_level`; string, required) — Risk level of a behavior or an event.
    - one of `"info"`, `"low"`, `"medium"`, `"high"`

### 4XX

Failed to update the risk behavior.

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

- `errors` (`dlp-risk-score-behavior-put.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-behavior-put.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-behavior-put.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-behavior-put.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/behaviours/single/methods/update/index.md
