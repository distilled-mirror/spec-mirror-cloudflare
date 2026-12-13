---
title: "Pool Health Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Pool Health Details

Path: API Reference › User › Load Balancers › Pools › Health

`GET /user/load_balancers/pools/{pool_id}/health`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/pools/{pool_id}/health`

Fetch the latest pool health status for a single pool.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pool_id` (`load-balancer-pools-pool-health-details.path.pool_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`

## Code samples

### cf CLI

```cf
cf user load-balancers pools health get <pool-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancers/pools/$POOL_ID/health \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Pool Health Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "pool_id": "17b5962d775c646f3f9725cbc7a53df4",
    "pop_health": {
      "Amsterdam, NL": {
        "healthy": true,
        "origins": [
          {
            "2001:DB8::5": {
              "failure_reason": "No failures",
              "healthy": true,
              "response_code": 401,
              "rtt": "12.1ms"
            }
          }
        ]
      }
    }
  }
}
```

- `errors` (`load-balancer-pools-pool-health-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-pools-pool-health-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-pools-pool-health-details.response.200.errors.message`; string, required)
- `messages` (`load-balancer-pools-pool-health-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-pools-pool-health-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-pools-pool-health-details.response.200.messages.message`; string, required)
- `success` (`load-balancer-pools-pool-health-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-pools-pool-health-details.response.200.result`; object, required) — A list of regions from which to run health checks. Null means every Cloudflare data center.
  - example: `{"pool_id":"17b5962d775c646f3f9725cbc7a53df4","pop_health":{"Amsterdam, NL":{"healthy":true,"origins":[{"2001:DB8::5":{"failure_reason":"No failures","healthy":true,"response_code":401,"rtt":"12.1ms"}}]}}}`
  - `pool_id` (`load-balancer-pools-pool-health-details.response.200.result.pool_id`; string, optional) — Pool ID.
    - example: `"17b5962d775c646f3f9725cbc7a53df4"`
  - `pop_health` (`load-balancer-pools-pool-health-details.response.200.result.pop_health`; object, optional) — List of regions and associated health status.
    - `healthy` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.healthy`; boolean, optional) — Whether health check in region is healthy.
      - example: `true`
    - `origins` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.origins`; array of object, optional)
      - `ip` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip`; object, optional)
        - `failure_reason` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.failure_reason`; string, optional) — Failure reason.
          - example: `"No failure reasons"`
        - `healthy` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.healthy`; boolean, optional) — Origin health status.
          - example: `true`
        - `response_code` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.response_code`; number, optional) — Response code from origin health check.
          - example: `200`
        - `rtt` (`load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.rtt`; string, optional) — Origin RTT (Round Trip Time) response.
          - example: `"201.5ms"`

### 4XX

Pool Health Details response failure.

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

- `errors` (`load-balancer-pools-pool-health-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-pools-pool-health-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-pools-pool-health-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-pools-pool-health-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/pools/health/methods/get/index.md
