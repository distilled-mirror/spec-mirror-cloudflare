---
title: "List Mesh node hostnames"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Mesh node hostnames

Path: API Reference › Mesh › Nodes › Hostnames

`GET /accounts/{account_id}/warp_connector/{tunnel_id}/hostnames`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/warp_connector/{tunnel_id}/hostnames`

Lists and filters the hostnames assigned to a Mesh node tunnel.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connectors Read`, `Cloudflare One Connector: WARP Write`, `Cloudflare One Connector: WARP Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-warp-connector-hostname-list.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-warp-connector-hostname-list.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `hostname` (`cloudflare-tunnel-warp-connector-hostname-list.query.hostname`; string, optional) — If set, only list tunnel hostnames that contain this value. The filter is case-insensitive.
- `canonical` (`cloudflare-tunnel-warp-connector-hostname-list.query.canonical`; boolean, optional) — If set, only list tunnel hostnames with the specified canonical status.
- `is_deleted` (`cloudflare-tunnel-warp-connector-hostname-list.query.is_deleted`; boolean, optional) — If `true`, only return deleted tunnel hostnames. If `false` or omitted, exclude deleted tunnel hostnames.
  - default: `false`
- `per_page` (`cloudflare-tunnel-warp-connector-hostname-list.query.per_page`; number, optional) — Number of results to display, up to 1000. The server caps larger values at 1000.
  - maximum: `1000` · minimum: `1`
- `page` (`cloudflare-tunnel-warp-connector-hostname-list.query.page`; number, optional) — Page number to return.
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf mesh nodes hostnames list \
    --tunnel-id <tunnel-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/warp_connector/$TUNNEL_ID/hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List tunnel hostnames response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "canonical": true,
      "created_at": "2021-01-25T18:22:34.317854Z",
      "hostname": "branch-office-1",
      "id": "6b9e2c54-7b1a-4d2d-91ac-53ec83f8b6c8",
      "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result`; array of object, required) — Tunnel hostnames on the requested page.
  - `canonical` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result.canonical`; boolean, required) — Whether this is the canonical hostname for the tunnel.
    - example: `true`
  - `created_at` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result.created_at`; string, required) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `hostname` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result.hostname`; string, required) — A single DNS label assigned to the tunnel. The value is normalized to lowercase and may contain only letters, digits, and internal hyphens.
    - maxLength: `63` · minLength: `1` · pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$` · example: `"branch-office-1"`
  - `id` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result.id`; string, required) — UUID of the tunnel hostname.
    - format: `uuid` · example: `"6b9e2c54-7b1a-4d2d-91ac-53ec83f8b6c8"`
  - `tunnel_id` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result.tunnel_id`; string, required) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `success` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result_info`; object, optional) — Pagination metadata for the requested page of tunnel hostnames.
  - `count` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`cloudflare-tunnel-warp-connector-hostname-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List tunnel hostnames response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.result_info`; object, optional) — Pagination metadata for the requested page of tunnel hostnames.
  - `count` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`cloudflare-tunnel-warp-connector-hostname-list.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/mesh/nodes/hostnames/methods/list/index.md
