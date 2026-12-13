---
title: "List Monitor References"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Monitor References

Path: API Reference › User › Load Balancers › Monitors › References

`GET /user/load_balancers/monitors/{monitor_id}/references`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/monitors/{monitor_id}/references`

Get the list of resources that reference the provided monitor.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_id` (`load-balancer-monitors-list-monitor-references.path.monitor_id`; string, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

## Code samples

### cf CLI

```cf
cf user load-balancers monitors references list \
    --monitor-id <monitor-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancers/monitors/$MONITOR_ID/references \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Monitor References response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "reference_type": "referrer",
      "resource_id": "17b5962d775c646f3f9725cbc7a53df4",
      "resource_name": "primary-dc-1",
      "resource_type": "pool"
    }
  ]
}
```

- `errors` (`load-balancer-monitors-list-monitor-references.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-list-monitor-references.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-list-monitor-references.response.200.errors.message`; string, required)
- `messages` (`load-balancer-monitors-list-monitor-references.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-list-monitor-references.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-list-monitor-references.response.200.messages.message`; string, required)
- `success` (`load-balancer-monitors-list-monitor-references.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-monitors-list-monitor-references.response.200.result`; array of object, required) — List of resources that reference a given monitor.
  - example: `[{"reference_type":"referrer","resource_id":"17b5962d775c646f3f9725cbc7a53df4","resource_name":"primary-dc-1","resource_type":"pool"}]`
  - `reference_type` (`load-balancer-monitors-list-monitor-references.response.200.result.reference_type`; string, optional)
    - one of `"*"`, `"referral"`, `"referrer"`
  - `resource_id` (`load-balancer-monitors-list-monitor-references.response.200.result.resource_id`; string, optional)
  - `resource_name` (`load-balancer-monitors-list-monitor-references.response.200.result.resource_name`; string, optional)
  - `resource_type` (`load-balancer-monitors-list-monitor-references.response.200.result.resource_type`; string, optional)

### 4XX

List Monitor References response failure.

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

- `errors` (`load-balancer-monitors-list-monitor-references.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-monitors-list-monitor-references.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-monitors-list-monitor-references.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-monitors-list-monitor-references.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/monitors/references/methods/list/index.md
