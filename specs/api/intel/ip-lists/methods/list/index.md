---
title: "Get Available IP Lists"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Available IP Lists

Path: API Reference › Intel › IP Lists

`GET /accounts/{account_id}/intel/ip-lists`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/ip-lists`

Returns a list of available IP list categories (e.g., anonymizer, botnetcc, malware, tor, vpn, open_proxies). This endpoint provides metadata about which IP lists are available in the system.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-list-get-ip-lists.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf intel ip-lists list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/ip-lists \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get Available IP Lists response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "description": "string",
      "id": 0,
      "name": "Malware"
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

- `errors` (`ip-list-get-ip-lists.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-list-get-ip-lists.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-list-get-ip-lists.response.200.errors.message`; string, required)
- `messages` (`ip-list-get-ip-lists.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-list-get-ip-lists.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-list-get-ip-lists.response.200.messages.message`; string, required)
- `result` (`ip-list-get-ip-lists.response.200.result`; array of object, required)
  - `description` (`ip-list-get-ip-lists.response.200.result.description`; string, optional)
  - `id` (`ip-list-get-ip-lists.response.200.result.id`; integer, optional)
  - `name` (`ip-list-get-ip-lists.response.200.result.name`; string, optional)
    - example: `"Malware"`
- `success` (`ip-list-get-ip-lists.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`ip-list-get-ip-lists.response.200.result_info`; object, optional)
  - `count` (`ip-list-get-ip-lists.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-list-get-ip-lists.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-list-get-ip-lists.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-list-get-ip-lists.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Get Available IP Lists response failure.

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

- `errors` (`ip-list-get-ip-lists.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-list-get-ip-lists.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-list-get-ip-lists.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-list-get-ip-lists.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result_info` (`ip-list-get-ip-lists.response.4XX.result_info`; object, optional)
  - `count` (`ip-list-get-ip-lists.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-list-get-ip-lists.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-list-get-ip-lists.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-list-get-ip-lists.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/intel/ip-lists/methods/list/index.md
