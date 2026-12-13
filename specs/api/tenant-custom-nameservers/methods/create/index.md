---
title: "Add Tenant Custom Nameserver"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add Tenant Custom Nameserver

Path: API Reference › Tenant Custom Nameservers

`POST /tenants/{tenant_id}/custom_ns`

URL: `https://api.cloudflare.com/client/v4/tenants/{tenant_id}/custom_ns`

Adds a custom nameserver for a tenant.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `tenant_id` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.path.tenant_id`; string, required) — Tenant identifier tag.
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `ns_name` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.ns_name`; string, required) — The FQDN of the name server.
  - format: `hostname` · example: `"ns1.example.com"`
- `ns_set` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.ns_set`; number, optional) — The number of the set that this name server belongs to.
  - maximum: `5` · minimum: `1` · default: `1` · example: `1`

## Example request

```json
{
  "ns_name": "ns1.example.com",
  "ns_set": 1
}
```

## Code samples

### cf CLI

```cf
cf tenant-custom-nameservers create <tenant-id> \
    --ns-name <ns-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/tenants/$TENANT_ID/custom_ns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ns_name":"ns1.example.com"}'
```

## Responses

### 200

Add Tenant Custom Nameserver response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "dns_records": [
      {
        "type": "A",
        "value": "1.1.1.1"
      }
    ],
    "ns_name": "ns1.example.com",
    "ns_set": 1,
    "status": "verified",
    "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.errors.message`; string, required)
  - `documentation_url` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.errors.documentation_url`; string, optional)
  - `source` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.errors.source`; object, optional)
    - `pointer` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.errors.source.pointer`; string, optional)
- `messages` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.messages.message`; string, required)
  - `documentation_url` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.messages.documentation_url`; string, optional)
  - `source` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.messages.source`; object, optional)
    - `pointer` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.messages.source.pointer`; string, optional)
- `success` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result`; object, optional) — A single tenant custom nameserver.
  - `dns_records` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.dns_records`; array of object, required) — A and AAAA records associated with the nameserver.
    - `type` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.dns_records.type`; string, optional) — DNS record type.
      - one of `"A"`, `"AAAA"` · example: `"A"`
    - `value` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.dns_records.value`; string, optional) — DNS record contents (an IPv4 or IPv6 address).
      - example: `"1.1.1.1"`
  - `ns_name` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.ns_name`; string, required) — The FQDN of the name server.
    - format: `hostname` · example: `"ns1.example.com"`
  - `status` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.status`; string, required, deprecated) — Verification status of the nameserver.
    - one of `"moved"`, `"pending"`, `"verified"` · example: `"verified"`
  - `zone_tag` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.zone_tag`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `ns_set` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.200.result.ns_set`; number, optional) — The number of the set that this name server belongs to.
    - maximum: `5` · minimum: `1` · default: `1` · example: `1`

### 4XX

Add Tenant Custom Nameserver response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`tenant-level-custom-nameservers-add-tenant-custom-nameserver.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/tenant-custom-nameservers/methods/create/index.md
