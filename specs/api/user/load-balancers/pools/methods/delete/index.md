---
title: "Delete Pool"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Pool

Path: API Reference › User › Load Balancers › Pools

`DELETE /user/load_balancers/pools/{pool_id}`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/pools/{pool_id}`

Delete a configured pool.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pool_id` (`load-balancer-pools-delete-pool.path.pool_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`

## Code samples

### cf CLI

```cf
cf user load-balancers pools delete <pool-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/user/load_balancers/pools/$POOL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Pool response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "17b5962d775c646f3f9725cbc7a53df4"
  }
}
```

- `errors` (`load-balancer-pools-delete-pool.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-pools-delete-pool.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-pools-delete-pool.response.200.errors.message`; string, required)
- `messages` (`load-balancer-pools-delete-pool.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-pools-delete-pool.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-pools-delete-pool.response.200.messages.message`; string, required)
- `success` (`load-balancer-pools-delete-pool.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-pools-delete-pool.response.200.result`; object, required)
  - `id` (`load-balancer-pools-delete-pool.response.200.result.id`; string, optional)
    - example: `"17b5962d775c646f3f9725cbc7a53df4"`

### 4XX

Delete Pool response failure.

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

- `errors` (`load-balancer-pools-delete-pool.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-pools-delete-pool.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-pools-delete-pool.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-pools-delete-pool.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/pools/methods/delete/index.md
