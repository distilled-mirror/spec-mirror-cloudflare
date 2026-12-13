---
title: "List Web Analytics site tags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Web Analytics site tags

Path: API Reference › RUM › Site Info

`GET /accounts/{account_id}/rum/site_info/site_tag/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/site_info/site_tag/list`

Returns all site tags for an account as an array of site tag strings. This endpoint returns all results without pagination.

Accepted token permissions (at least one required): `Account Settings Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-list-site-tags.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `all` (`web-analytics-list-site-tags.query.all`; boolean, optional) — When true, includes sites that are disabled or paused.
  - example: `false`

## Code samples

### cf CLI

```cf
cf rum site-info list-site-tags
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/site_info/site_tag/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of Web Analytics site tags.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    "023e105f4ecef8ad9ca31a8372d0c353"
  ]
}
```

- `errors` (`web-analytics-list-site-tags.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-list-site-tags.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-list-site-tags.response.200.errors.message`; string, required)
- `messages` (`web-analytics-list-site-tags.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-list-site-tags.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-list-site-tags.response.200.messages.message`; string, required)
- `success` (`web-analytics-list-site-tags.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-list-site-tags.response.200.result`; array of string, optional) — List of Web Analytics site tag identifiers.

### 4XX

Failure response.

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

- `errors` (`web-analytics-list-site-tags.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-list-site-tags.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-list-site-tags.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-list-site-tags.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/site-info/methods/list-site-tags/index.md
