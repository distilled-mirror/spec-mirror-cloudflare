---
title: "List Leases"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Leases

Path: API Reference › Addressing › Leases

`GET /accounts/{account_id}/addressing/leases`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/leases`

List all leases owned by the account.

Accepted token permissions (at least one required): `Magic Transit Read`, `Magic Transit Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-list-leases.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing leases list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/leases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Leases response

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
  "result": [
    {
      "active_from": "2020-01-01T00:00:00Z",
      "cidrs": [
        "192.0.2.100/32",
        "192.0.2.101/32"
      ],
      "created_at": "2019-08-24T14:15:22Z",
      "id": "8fee4b6fd361283a72381ccfda355471",
      "modified_at": "2019-08-24T14:15:22Z",
      "owner_id": "3a7d3de1d0682240cf046c7f50866cc5",
      "purpose": "Spectrum Static IPs"
    }
  ]
}
```

- `errors` (`ip-address-management-list-leases.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-list-leases.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-list-leases.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-list-leases.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-list-leases.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-list-leases.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-list-leases.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-list-leases.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-list-leases.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-list-leases.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-list-leases.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-list-leases.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-list-leases.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`ip-address-management-list-leases.response.200.result_info`; object, optional)
  - `count` (`ip-address-management-list-leases.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-list-leases.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-list-leases.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-list-leases.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-list-leases.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`ip-address-management-list-leases.response.200.result`; array of object, optional)
  - `active_from` (`ip-address-management-list-leases.response.200.result.active_from`; string, optional) — Timestamp of the moment the lease was created.
    - format: `date-time` · example: `"2020-01-01T00:00:00Z"`
  - `cidrs` (`ip-address-management-list-leases.response.200.result.cidrs`; array of string, optional) — CIDRs attached to the lease
    - example: `["192.0.2.100/32","192.0.2.101/32"]`
  - `created_at` (`ip-address-management-list-leases.response.200.result.created_at`; string, optional) — Timestamp of the moment the object was created.
    - format: `date-time`
  - `id` (`ip-address-management-list-leases.response.200.result.id`; string, optional) — Identifier for the lease
    - example: `"8fee4b6fd361283a72381ccfda355471"`
  - `modified_at` (`ip-address-management-list-leases.response.200.result.modified_at`; string, optional) — Timestamp of the moment the object was modified.
    - format: `date-time`
  - `owner_id` (`ip-address-management-list-leases.response.200.result.owner_id`; string, optional) — Cloudflare account ID of the account owning the lease.
    - example: `"3a7d3de1d0682240cf046c7f50866cc5"`
  - `purpose` (`ip-address-management-list-leases.response.200.result.purpose`; string, optional) — Describes the purpose of the addresses.
    - example: `"Spectrum Static IPs"`

### 4XX

List Leases response failure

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

- `errors` (`ip-address-management-list-leases.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-list-leases.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-list-leases.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-list-leases.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`ip-address-management-list-leases.response.4XX.result_info`; object, optional)
  - `count` (`ip-address-management-list-leases.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-list-leases.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-list-leases.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-list-leases.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-list-leases.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/leases/methods/list/index.md
