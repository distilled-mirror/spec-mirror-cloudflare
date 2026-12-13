---
title: "Create a Mesh node hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Mesh node hostname

Path: API Reference › Mesh › Nodes › Hostnames

`POST /accounts/{account_id}/warp_connector/{tunnel_id}/hostnames`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/warp_connector/{tunnel_id}/hostnames`

Assigns a hostname to a Mesh node tunnel. If the tunnel has no active hostnames, the new hostname is always canonical.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: WARP Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-warp-connector-hostname-create.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-warp-connector-hostname-create.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `hostname` (`cloudflare-tunnel-warp-connector-hostname-create.hostname`; string, required) — A single DNS label assigned to the tunnel. The value is normalized to lowercase and may contain only letters, digits, and internal hyphens.
  - maxLength: `63` · minLength: `1` · pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$` · example: `"branch-office-1"`
- `canonical` (`cloudflare-tunnel-warp-connector-hostname-create.canonical`; boolean, optional) — Set to `true` to make the new hostname canonical, replacing any existing canonical hostname. If `false` or omitted, the new hostname is canonical only if the tunnel has no active hostnames.

## Example request

```json
{
  "canonical": true,
  "hostname": "branch-office-1"
}
```

## Code samples

### cf CLI

```cf
cf mesh nodes hostnames create <tunnel-id> \
    --hostname <hostname>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/warp_connector/$TUNNEL_ID/hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hostname":"branch-office-1"}'
```

## Responses

### 200

Create tunnel hostname response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "canonical": true,
    "created_at": "2021-01-25T18:22:34.317854Z",
    "hostname": "branch-office-1",
    "id": "6b9e2c54-7b1a-4d2d-91ac-53ec83f8b6c8",
    "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  },
  "success": true
}
```

- `errors` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.result`; object, required) — The tunnel hostname created, retrieved, updated, or deleted by the operation.
  - `canonical` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.result.canonical`; boolean, required) — Whether this is the canonical hostname for the tunnel.
    - example: `true`
  - `created_at` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.result.created_at`; string, required) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `hostname` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.result.hostname`; string, required) — A single DNS label assigned to the tunnel. The value is normalized to lowercase and may contain only letters, digits, and internal hyphens.
    - maxLength: `63` · minLength: `1` · pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$` · example: `"branch-office-1"`
  - `id` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.result.id`; string, required) — UUID of the tunnel hostname.
    - format: `uuid` · example: `"6b9e2c54-7b1a-4d2d-91ac-53ec83f8b6c8"`
  - `tunnel_id` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.result.tunnel_id`; string, required) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `success` (`cloudflare-tunnel-warp-connector-hostname-create.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create tunnel hostname response failure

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

- `errors` (`cloudflare-tunnel-warp-connector-hostname-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-warp-connector-hostname-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-warp-connector-hostname-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-warp-connector-hostname-create.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/mesh/nodes/hostnames/methods/create/index.md
