---
title: "Delete Monitor"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Monitor

Path: API Reference › User › Load Balancers › Monitors

`DELETE /user/load_balancers/monitors/{monitor_id}`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/monitors/{monitor_id}`

Delete a configured monitor.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_id` (`load-balancer-monitors-delete-monitor.path.monitor_id`; string, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

## Code samples

### cf CLI

```cf
cf user load-balancers monitors delete <monitor-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/user/load_balancers/monitors/$MONITOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Monitor response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f1aba936b94213e5b8dca0c0dbf1f9cc"
  }
}
```

- `errors` (`load-balancer-monitors-delete-monitor.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-delete-monitor.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-delete-monitor.response.200.errors.message`; string, required)
- `messages` (`load-balancer-monitors-delete-monitor.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-delete-monitor.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-delete-monitor.response.200.messages.message`; string, required)
- `success` (`load-balancer-monitors-delete-monitor.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-monitors-delete-monitor.response.200.result`; object, required)
  - `id` (`load-balancer-monitors-delete-monitor.response.200.result.id`; string, optional)
    - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

### 4XX

Delete Monitor response failure.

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

- `errors` (`load-balancer-monitors-delete-monitor.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-monitors-delete-monitor.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-monitors-delete-monitor.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-monitors-delete-monitor.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/monitors/methods/delete/index.md
