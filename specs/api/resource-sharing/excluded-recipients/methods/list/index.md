---
title: "List share excluded recipients by share ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List share excluded recipients by share ID

Path: API Reference › Resource Sharing › Excluded Recipients

`GET /accounts/{account_id}/shares/{share_id}/excluded-recipients`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/excluded-recipients`

Lists the accounts excluded from an organization-targeted share. Returns an empty list for account-targeted shares.

Accepted token permissions (at least one required): `Resource Sharing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-excluded-recipients-list.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-excluded-recipients-list.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Query parameters

- `page` (`share-excluded-recipients-list.query.page`; integer, optional) — Page number. Defaults to `1` when omitted.
  - minimum: `1` · default: `1` · example: `2`
- `per_page` (`share-excluded-recipients-list.query.per_page`; integer, optional) — Number of objects to return per page. Defaults to `20` when omitted.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf resource-sharing excluded-recipients list \
    --share-id <share-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/excluded-recipients \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List share excluded recipients response.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 50
  },
  "result": [
    {
      "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "created": "2023-09-21T18:56:32.624632Z",
      "id": "4ae96b85c43850f2c0a7b9101a0eeb18",
      "modified": "2023-09-21T18:56:32.624632Z"
    }
  ]
}
```

- `errors` (`share-excluded-recipients-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-excluded-recipients-list.response.200.errors.code`; integer, required)
  - `message` (`share-excluded-recipients-list.response.200.errors.message`; string, required)
- `success` (`share-excluded-recipients-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result_info` (`share-excluded-recipients-list.response.200.result_info`; object, optional)
  - `count` (`share-excluded-recipients-list.response.200.result_info.count`; integer, optional) — Number of results on the current page.
    - example: `1`
  - `page` (`share-excluded-recipients-list.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`share-excluded-recipients-list.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`share-excluded-recipients-list.response.200.result_info.total_count`; integer, optional) — Total number of results matching the current filters before pagination.
    - example: `2000`
  - `total_pages` (`share-excluded-recipients-list.response.200.result_info.total_pages`; integer, optional) — Total number of pages using the given per page.
    - example: `50`
- `result` (`share-excluded-recipients-list.response.200.result`; array of object, optional)
  - `account_id` (`share-excluded-recipients-list.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `created` (`share-excluded-recipients-list.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-excluded-recipients-list.response.200.result.id`; string, required) — Share Excluded Recipient identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"4ae96b85c43850f2c0a7b9101a0eeb18"`
  - `modified` (`share-excluded-recipients-list.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`

### 4XX

List share excluded recipients response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`share-excluded-recipients-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipients-list.response.4XX.result`; object, required, nullable)
- `success` (`share-excluded-recipients-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

List share excluded recipients response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`share-excluded-recipients-list.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipients-list.response.5XX.result`; object, required, nullable)
- `success` (`share-excluded-recipients-list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/excluded-recipients/methods/list/index.md
