---
title: "List Healthcheck Events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Healthcheck Events

Path: API Reference › User › Load Balancing Analytics › Events

`GET /user/load_balancing_analytics/events`

URL: `https://api.cloudflare.com/client/v4/user/load_balancing_analytics/events`

List origin health changes.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `page` (`load-balancer-healthcheck-events-list-healthcheck-events.query.page`; integer, optional) — Page number of health events, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`load-balancer-healthcheck-events-list-healthcheck-events.query.per_page`; integer, optional) — Number of health events per page.
  - maximum: `100` · minimum: `1` · default: `50`
- `until` (`load-balancer-healthcheck-events-list-healthcheck-events.query.until`; string, optional) — End date and time of requesting data period in the ISO8601 format.
  - format: `date-time` · example: `"2016-11-11T13:00:00Z"`
- `pool_name` (`load-balancer-healthcheck-events-list-healthcheck-events.query.pool_name`; string, optional) — The name for the pool to filter.
  - example: `"primary-dc"`
- `origin_healthy` (`load-balancer-healthcheck-events-list-healthcheck-events.query.origin_healthy`; boolean, optional) — If true, filter events where the origin status is healthy. If false, filter events where the origin status is unhealthy.
  - default: `true` · example: `true`
- `pool_id` (`load-balancer-healthcheck-events-list-healthcheck-events.query.pool_id`; string, optional)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`
- `since` (`load-balancer-healthcheck-events-list-healthcheck-events.query.since`; string, optional) — Start date and time of requesting data period in the ISO8601 format.
  - format: `date-time` · example: `"2016-11-11T12:00:00Z"`
- `origin_name` (`load-balancer-healthcheck-events-list-healthcheck-events.query.origin_name`; string, optional) — The name for the origin to filter.
  - example: `"primary-dc-1"`
- `pool_healthy` (`load-balancer-healthcheck-events-list-healthcheck-events.query.pool_healthy`; boolean, optional) — If true, filter events where the pool status is healthy. If false, filter events where the pool status is unhealthy.
  - default: `true` · example: `true`

## Code samples

### cf CLI

```cf
cf user load-balancing-analytics events list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancing_analytics/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Healthcheck Events response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 20,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "id": 1,
      "origins": [
        {
          "address": "198.51.100.4",
          "changed": true,
          "enabled": true,
          "failure_reason": "No failures",
          "healthy": true,
          "ip": "198.51.100.4",
          "name": "some-origin"
        }
      ],
      "pool": {
        "changed": true,
        "healthy": true,
        "id": "74bc6a8b9b0dda3d651707a2928bad0c",
        "minimum_origins": 1,
        "name": "some-pool"
      },
      "timestamp": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.errors.message`; string, required)
- `messages` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.messages.message`; string, required)
- `success` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result_info`; object, required)
  - `count` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result_info.count`; number, optional) — Total number of results on the current page.
    - example: `20`
  - `page` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result_info.per_page`; number, optional) — Number of results per page.
    - example: `20`
  - `total_count` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result_info.total_pages`; number, optional) — Total number of pages available.
    - example: `100`
- `result` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result`; array of object, required)
  - `id` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.id`; integer, optional)
    - default: `1`
  - `origins` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins`; array of object, optional)
    - example: `[{"address":"198.51.100.4","changed":true,"enabled":true,"failure_reason":"No failures","healthy":true,"ip":"198.51.100.4","name":"some-origin"}]`
    - `address` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.address`; string, optional) — The IP address (IPv4 or IPv6) of the origin, or its publicly addressable hostname. Hostnames entered here should resolve directly to the origin, and not be a hostname proxied by Cloudflare. To set an internal/reserved address, virtual_network_id must also be set.
      - example: `"0.0.0.0"`
    - `changed` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.changed`; boolean, optional) — Whether the origin has changed health status.
      - example: `true`
    - `enabled` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.enabled`; boolean, optional) — Whether to enable (the default) this origin within the pool. Disabled origins will not receive traffic and are excluded from health checks. The origin will only be disabled for the current pool.
      - default: `true` · example: `true`
    - `failure_reason` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.failure_reason`; string, optional) — Failure reason for un-healthy origin health check.
      - example: `"No failures"`
    - `healthy` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.healthy`; boolean, optional) — If true, filter events where the origin status is healthy. If false, filter events where the origin status is unhealthy.
      - default: `true` · example: `true`
    - `ip` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.ip`; string, optional) — The IP address (IPv4 or IPv6) of the origin.
      - example: `"198.51.100.4"`
    - `name` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.origins.name`; string, optional) — A human-identifiable name for the origin.
      - example: `"app-server-1"`
  - `pool` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.pool`; object, optional)
    - example: `{"changed":true,"healthy":true,"id":"74bc6a8b9b0dda3d651707a2928bad0c","minimum_origins":1,"name":"some-pool"}`
  - `timestamp` (`load-balancer-healthcheck-events-list-healthcheck-events.response.200.result.timestamp`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List Healthcheck Events response failure.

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

- `errors` (`load-balancer-healthcheck-events-list-healthcheck-events.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-healthcheck-events-list-healthcheck-events.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-healthcheck-events-list-healthcheck-events.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-healthcheck-events-list-healthcheck-events.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancing-analytics/events/methods/list/index.md
