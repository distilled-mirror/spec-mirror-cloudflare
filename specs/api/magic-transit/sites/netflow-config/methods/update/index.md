---
title: "Update NetFlow Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update NetFlow Configuration

Path: API Reference › Magic Transit › Sites › Netflow Config

`PUT /accounts/{account_id}/magic/sites/{site_id}/netflow_config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}/netflow_config`

Updates NetFlow configuration for a site (partial update).

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-site-netflow-config-update-netflow-config.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `site_id` (`magic-site-netflow-config-update-netflow-config.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `active_timeout` (`magic-site-netflow-config-update-netflow-config.active_timeout`; integer, optional) — Timeout in seconds for active flows.
  - maximum: `5400` · minimum: `1` · example: `30`
- `collector_ip` (`magic-site-netflow-config-update-netflow-config.collector_ip`; string, optional) — IPv4 address of the NetFlow collector.
  - example: `"162.159.65.1"`
- `collector_port` (`magic-site-netflow-config-update-netflow-config.collector_port`; integer, optional) — UDP port of the NetFlow collector.
  - maximum: `65535` · minimum: `1` · example: `2055`
- `inactive_timeout` (`magic-site-netflow-config-update-netflow-config.inactive_timeout`; integer, optional) — Timeout in seconds for inactive flows.
  - maximum: `5400` · minimum: `1` · example: `15`
- `sampling_rate` (`magic-site-netflow-config-update-netflow-config.sampling_rate`; integer, optional) — Sampling rate for NetFlow records (1 = every packet).
  - maximum: `10000` · minimum: `1` · example: `100`

## Example request

```json
{
  "active_timeout": 30,
  "collector_ip": "162.159.65.1",
  "collector_port": 2055,
  "inactive_timeout": 15,
  "sampling_rate": 100
}
```

## Code samples

### cf CLI

```cf
cf magic-transit sites netflow-config update <site-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID/netflow_config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"active_timeout":30,"collector_ip":"162.159.65.1","collector_port":2055,"inactive_timeout":15,"sampling_rate":100}'
```

## Responses

### 200

Update NetFlow Configuration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "active_timeout": 30,
    "collector_ip": "162.159.65.1",
    "collector_port": 2055,
    "inactive_timeout": 15,
    "sampling_rate": 100
  },
  "success": true
}
```

- `errors` (`magic-site-netflow-config-update-netflow-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-netflow-config-update-netflow-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-netflow-config-update-netflow-config.response.200.errors.message`; string, required)
- `messages` (`magic-site-netflow-config-update-netflow-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-netflow-config-update-netflow-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-netflow-config-update-netflow-config.response.200.messages.message`; string, required)
- `result` (`magic-site-netflow-config-update-netflow-config.response.200.result`; object, required) — NetFlow configuration for a site.
  - `collector_ip` (`magic-site-netflow-config-update-netflow-config.response.200.result.collector_ip`; string, required) — IPv4 address of the NetFlow collector.
    - example: `"162.159.65.1"`
  - `active_timeout` (`magic-site-netflow-config-update-netflow-config.response.200.result.active_timeout`; integer, optional) — Timeout in seconds for active flows (defaults to 30).
    - maximum: `5400` · minimum: `1` · example: `30`
  - `collector_port` (`magic-site-netflow-config-update-netflow-config.response.200.result.collector_port`; integer, optional) — UDP port of the NetFlow collector (defaults to 2055).
    - maximum: `65535` · minimum: `1` · example: `2055`
  - `inactive_timeout` (`magic-site-netflow-config-update-netflow-config.response.200.result.inactive_timeout`; integer, optional) — Timeout in seconds for inactive flows (defaults to 15).
    - maximum: `5400` · minimum: `1` · example: `15`
  - `sampling_rate` (`magic-site-netflow-config-update-netflow-config.response.200.result.sampling_rate`; integer, optional) — Sampling rate for NetFlow records (1 = every packet, 1000 = 1 in 1000 packets). Defaults to 1.
    - maximum: `10000` · minimum: `1` · example: `100`
- `success` (`magic-site-netflow-config-update-netflow-config.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update NetFlow Configuration response failure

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

- `errors` (`magic-site-netflow-config-update-netflow-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-site-netflow-config-update-netflow-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-site-netflow-config-update-netflow-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-site-netflow-config-update-netflow-config.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/netflow-config/methods/update/index.md
