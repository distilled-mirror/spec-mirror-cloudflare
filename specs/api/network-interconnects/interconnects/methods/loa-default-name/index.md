---
title: "Get the default customer name for LOA generation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the default customer name for LOA generation

Path: API Reference › Network Interconnects › Interconnects

`GET /accounts/{account_id}/cni/interconnects/{icon}/loa/default`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/interconnects/{icon}/loa/default`

Retrieves the default customer name that will be used in the LOA if no name is provided to the
`/accounts/{account_id}/cni/interconnects/{icon}/loa` endpoint.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `icon` (`get_interconnect_loa_default_name.path.icon`; string, required) — Interconnect name to retrieve information about
- `account_id` (`get_interconnect_loa_default_name.path.account_id`; string, required) — Customer account tag

## Code samples

### cf CLI

```cf
cf network-interconnects interconnects loa-default-name <icon>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/interconnects/$ICON/loa/default \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Default customer name

#### Example

```json
{
  "name": "string"
}
```

- `name` (`get_interconnect_loa_default_name.response.200.name`; string, required) — The default customer name for the interconnect

### 400

Bad request

### 404

Interconnect not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/interconnects/methods/loa-default-name/index.md
