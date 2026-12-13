---
title: "Get count of zones with Argo Smart Routing enabled for user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get count of zones with Argo Smart Routing enabled for user

Path: API Reference › Argo › Smart Routing

`GET /user/argo/count_zones_enabled`

URL: `https://api.cloudflare.com/client/v4/user/argo/count_zones_enabled`

Returns the number of zones that have Argo Smart Routing enabled for the authenticated user.

Accepted token permissions (at least one required): `Zone Security Insights Partner Assets Read`, `Zone Security Center Insights Write`, `Zone Security Center Insights Read`, `Trust and Safety Write`, `Trust and Safety Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### cf CLI

```cf
cf argo smart-routing count-zones-enabled-for-user
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/argo/count_zones_enabled \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Count of zones with Argo Smart Routing enabled.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": 3,
  "success": true
}
```

- `errors` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.errors.message`; string, required)
- `messages` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.messages.message`; string, required)
- `result` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.result`; integer, required) — The number of zones with Argo Smart Routing enabled.
  - minimum: `0` · example: `3`
- `success` (`argo-smart-routing-get-count-zones-enabled-for-user.response.200.success`; boolean, required) — Describes a successful API response.
  - one of `true` · example: `true`

### 4XX

Count zones enabled failure.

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

- `errors` (`argo-smart-routing-get-count-zones-enabled-for-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`argo-smart-routing-get-count-zones-enabled-for-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`argo-smart-routing-get-count-zones-enabled-for-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`argo-smart-routing-get-count-zones-enabled-for-user.response.4XX.success`; boolean, required) — Describes a failed API response.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/argo/smart-routing/methods/count-zones-enabled-for-user/index.md
