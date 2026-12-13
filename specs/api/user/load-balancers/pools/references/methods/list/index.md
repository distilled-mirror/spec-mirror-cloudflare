---
title: "List Pool References"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Pool References

Path: API Reference › User › Load Balancers › Pools › References

`GET /user/load_balancers/pools/{pool_id}/references`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/pools/{pool_id}/references`

Get the list of resources that reference the provided pool.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pool_id` (`load-balancer-pools-list-pool-references.path.pool_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`

## Code samples

### cf CLI

```cf
cf user load-balancers pools references list \
    --pool-id <pool-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancers/pools/$POOL_ID/references \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Pool References response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "reference_type": "referrer",
      "resource_id": "699d98642c564d2e855e9661899b7252",
      "resource_name": "www.example.com",
      "resource_type": "load_balancer"
    },
    {
      "reference_type": "referral",
      "resource_id": "f1aba936b94213e5b8dca0c0dbf1f9cc",
      "resource_name": "Login page monitor",
      "resource_type": "monitor"
    }
  ]
}
```

- `errors` (`load-balancer-pools-list-pool-references.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-pools-list-pool-references.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-pools-list-pool-references.response.200.errors.message`; string, required)
- `messages` (`load-balancer-pools-list-pool-references.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-pools-list-pool-references.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-pools-list-pool-references.response.200.messages.message`; string, required)
- `success` (`load-balancer-pools-list-pool-references.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-pools-list-pool-references.response.200.result`; array of object, required) — List of resources that reference a given pool.
  - example: `[{"reference_type":"referrer","resource_id":"699d98642c564d2e855e9661899b7252","resource_name":"www.example.com","resource_type":"load_balancer"},{"reference_type":"referral","resource_id":"f1aba936b94213e5b8dca0c0dbf1f9cc","resource_name":"Login page monitor","resource_type":"monitor"}]`
  - `reference_type` (`load-balancer-pools-list-pool-references.response.200.result.reference_type`; string, optional)
    - one of `"*"`, `"referral"`, `"referrer"`
  - `resource_id` (`load-balancer-pools-list-pool-references.response.200.result.resource_id`; string, optional)
  - `resource_name` (`load-balancer-pools-list-pool-references.response.200.result.resource_name`; string, optional)
  - `resource_type` (`load-balancer-pools-list-pool-references.response.200.result.resource_type`; string, optional)

### 4XX

List Pool References response failure.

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

- `errors` (`load-balancer-pools-list-pool-references.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-pools-list-pool-references.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-pools-list-pool-references.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-pools-list-pool-references.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/pools/references/methods/list/index.md
