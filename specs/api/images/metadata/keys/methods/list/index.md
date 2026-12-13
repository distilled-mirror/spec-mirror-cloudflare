---
title: "List image metadata keys"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List image metadata keys

Path: API Reference › Images › Metadata › Keys

`GET /accounts/{account_id}/images/v2/metadata/keys`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/metadata/keys`

Lists filterable metadata keys used by images for an account.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-list-metadata-keys.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/metadata/keys \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Metadata key list response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "keys": [
      "string"
    ],
    "truncated": true
  },
  "success": true
}
```

- `errors` (`cloudflare-images-list-metadata-keys.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-list-metadata-keys.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-list-metadata-keys.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-list-metadata-keys.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-list-metadata-keys.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-list-metadata-keys.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-list-metadata-keys.response.200.result`; object, required)
  - `keys` (`cloudflare-images-list-metadata-keys.response.200.result.keys`; array of string, required)
    - maxLength: `100`
  - `truncated` (`cloudflare-images-list-metadata-keys.response.200.result.truncated`; boolean, required)
- `success` (`cloudflare-images-list-metadata-keys.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Metadata key list response failure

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

- `errors` (`cloudflare-images-list-metadata-keys.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-images-list-metadata-keys.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-images-list-metadata-keys.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-images-list-metadata-keys.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/metadata/keys/methods/list/index.md
