---
title: "List Regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Regions

Path: API Reference › User › Load Balancers › Regions

`GET /user/load_balancers/regions`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/regions`

List all region mappings in the user context.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `subdivision_code` (`user-load-balancer-regions-list-regions.query.subdivision_code`; string, optional) — Two-letter subdivision code followed in ISO 3166-2.
  - example: `"CA"`
- `country_code` (`user-load-balancer-regions-list-regions.query.country_code`; string, optional) — Two-letter alpha-2 country code as defined in ISO 3166-1.
  - example: `"US"`

## Code samples

### cf CLI

```cf
cf user load-balancers regions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancers/regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Regions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`user-load-balancer-regions-list-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-load-balancer-regions-list-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-load-balancer-regions-list-regions.response.200.errors.message`; string, required)
- `messages` (`user-load-balancer-regions-list-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-load-balancer-regions-list-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-load-balancer-regions-list-regions.response.200.messages.message`; string, required)
- `success` (`user-load-balancer-regions-list-regions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user-load-balancer-regions-list-regions.response.200.result`; object, required)

### 4XX

List Regions response failure.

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

- `errors` (`user-load-balancer-regions-list-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-load-balancer-regions-list-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-load-balancer-regions-list-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-load-balancer-regions-list-regions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/regions/methods/list/index.md
