---
title: "List LOA Documents"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List LOA Documents

Path: API Reference › Addressing › LOA Documents

`GET /accounts/{account_id}/addressing/loa_documents`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/loa_documents`

List all LOA documents uploaded under the account.

Accepted token permissions (at least one required): `Magic Transit Read`, `Magic Transit Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-prefixes-list-loa-documents.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing loa-documents list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/loa_documents \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List LOA Documents response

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
      "account_id": "258def64c72dae45f3e4c8516e2111f2",
      "auto_generated": true,
      "created": "2014-01-01T05:20:00.12345Z",
      "filename": "site_loa_doc.pdf",
      "id": "d933b1530bc56c9953cf8ce166da8004",
      "size_bytes": 444,
      "verified": true,
      "verified_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

- `errors` (`ip-address-management-prefixes-list-loa-documents.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-list-loa-documents.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-list-loa-documents.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-list-loa-documents.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-list-loa-documents.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-list-loa-documents.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefixes-list-loa-documents.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-list-loa-documents.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-list-loa-documents.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-list-loa-documents.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-list-loa-documents.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-list-loa-documents.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefixes-list-loa-documents.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`ip-address-management-prefixes-list-loa-documents.response.200.result_info`; object, optional)
  - `count` (`ip-address-management-prefixes-list-loa-documents.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-prefixes-list-loa-documents.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-prefixes-list-loa-documents.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-prefixes-list-loa-documents.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-prefixes-list-loa-documents.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`ip-address-management-prefixes-list-loa-documents.response.200.result`; array of object, optional)
  - `account_id` (`ip-address-management-prefixes-list-loa-documents.response.200.result.account_id`; string, optional) — Identifier of a Cloudflare account.
    - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
  - `auto_generated` (`ip-address-management-prefixes-list-loa-documents.response.200.result.auto_generated`; boolean, optional) — Whether the LOA has been auto-generated for the prefix owner by Cloudflare.
    - example: `true`
  - `created` (`ip-address-management-prefixes-list-loa-documents.response.200.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `filename` (`ip-address-management-prefixes-list-loa-documents.response.200.result.filename`; string, optional) — Name of LOA document. Max file size 10MB, and supported filetype is pdf.
    - example: `"site_loa_doc.pdf"`
  - `id` (`ip-address-management-prefixes-list-loa-documents.response.200.result.id`; string, optional, nullable) — Identifier for the uploaded LOA document.
    - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
  - `size_bytes` (`ip-address-management-prefixes-list-loa-documents.response.200.result.size_bytes`; integer, optional) — File size of the uploaded LOA document.
    - example: `444`
  - `verified` (`ip-address-management-prefixes-list-loa-documents.response.200.result.verified`; boolean, optional) — Whether the LOA has been verified by Cloudflare staff.
    - example: `true`
  - `verified_at` (`ip-address-management-prefixes-list-loa-documents.response.200.result.verified_at`; string, optional, nullable) — Timestamp of the moment the LOA was marked as validated.
    - format: `date-time`

### 4XX

List LOA Documents response failure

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

- `errors` (`ip-address-management-prefixes-list-loa-documents.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefixes-list-loa-documents.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-prefixes-list-loa-documents.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result_info`; object, optional)
  - `count` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-prefixes-list-loa-documents.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/loa-documents/methods/list/index.md
