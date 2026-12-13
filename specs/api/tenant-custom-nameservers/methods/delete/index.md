---
title: "Delete Tenant Custom Nameserver"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Tenant Custom Nameserver

Path: API Reference › Tenant Custom Nameservers

`DELETE /tenants/{tenant_id}/custom_ns/{custom_ns_id}`

URL: `https://api.cloudflare.com/client/v4/tenants/{tenant_id}/custom_ns/{custom_ns_id}`

Deletes a tenant's custom nameserver.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_ns_id` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.path.custom_ns_id`; string, required) — The FQDN of the name server.
  - format: `hostname` · example: `"ns1.example.com"`
- `tenant_id` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.path.tenant_id`; string, required) — Tenant identifier tag.
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf tenant-custom-nameservers delete <custom-ns-id> \
    --tenant-id <tenant-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/tenants/$TENANT_ID/custom_ns/$CUSTOM_NS_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Tenant Custom Nameserver response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": []
}
```

- `errors` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.errors.message`; string, required)
  - `documentation_url` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.errors.documentation_url`; string, optional)
  - `source` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.errors.source`; object, optional)
    - `pointer` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.errors.source.pointer`; string, optional)
- `messages` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.messages.message`; string, required)
  - `documentation_url` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.messages.documentation_url`; string, optional)
  - `source` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.messages.source`; object, optional)
    - `pointer` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.messages.source.pointer`; string, optional)
- `success` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result_info`; object, optional)
  - `count` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.200.result`; array of string, optional)

### 4XX

Delete Tenant Custom Nameserver response failure.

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
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result_info`; object, optional)
  - `count` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`tenant-level-custom-nameservers-delete-tenant-custom-nameserver.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/tenant-custom-nameservers/methods/delete/index.md
