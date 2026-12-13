---
title: "List Load Balancer Usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Load Balancer Usage

Path: API Reference › Load Balancers › Account › Usage

`GET /accounts/{account_id}/load_balancers/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/usage`

Get current load balancer resource usage counts for an account.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-load-balancers-list-load-balancer-usage.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf load-balancers account usage list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Load Balancer Usage response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "load_balancers": 5,
    "max_origins_per_pool": 5,
    "minimum_monitor_interval": 60,
    "monitors": 3,
    "origins": 12,
    "pools": 4
  }
}
```

- `errors` (`account-load-balancers-list-load-balancer-usage.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancers-list-load-balancer-usage.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancers-list-load-balancer-usage.response.200.errors.message`; string, required)
- `messages` (`account-load-balancers-list-load-balancer-usage.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancers-list-load-balancer-usage.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancers-list-load-balancer-usage.response.200.messages.message`; string, required)
- `success` (`account-load-balancers-list-load-balancer-usage.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancers-list-load-balancer-usage.response.200.result`; object, required) — Load balancer usage counts for an account.
  - `load_balancers` (`account-load-balancers-list-load-balancer-usage.response.200.result.load_balancers`; integer, required) — The number of configured load balancers.
    - format: `int64` · example: `5`
  - `max_origins_per_pool` (`account-load-balancers-list-load-balancer-usage.response.200.result.max_origins_per_pool`; integer, required) — The largest number of origins in any single pool.
    - format: `int64` · example: `5`
  - `minimum_monitor_interval` (`account-load-balancers-list-load-balancer-usage.response.200.result.minimum_monitor_interval`; integer, required) — The smallest monitor interval (in seconds) configured across all monitors.
    - format: `int64` · example: `60`
  - `monitors` (`account-load-balancers-list-load-balancer-usage.response.200.result.monitors`; integer, required) — The number of configured monitors.
    - format: `int64` · example: `3`
  - `origins` (`account-load-balancers-list-load-balancer-usage.response.200.result.origins`; integer, required) — The number of configured origins across all pools.
    - format: `int64` · example: `12`
  - `pools` (`account-load-balancers-list-load-balancer-usage.response.200.result.pools`; integer, required) — The number of configured pools.
    - format: `int64` · example: `4`

### 4XX

Load Balancer Usage response failure.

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

- `errors` (`account-load-balancers-list-load-balancer-usage.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancers-list-load-balancer-usage.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancers-list-load-balancer-usage.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancers-list-load-balancer-usage.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/account/usage/methods/list/index.md
