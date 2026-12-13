---
title: "Create a preview token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a preview token

Path: API Reference › Custom Pages › Account Custom Pages › Preview Tokens

`POST /{account_or_zone}/{account_or_zone_id}/custom_pages/preview_tokens`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_pages/preview_tokens`

Creates a signed JWT for previewing an account or zone-level custom page before it is published.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-pages-for-an-account-create-preview-token.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`custom-pages-for-an-account-create-preview-token.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `act` (`custom-pages-for-an-account-create-preview-token.act`; string, required) — The preview action type. Required for request parsing but not used in token generation. Typically set to "preview".
  - example: `"preview"`
- `target` (`custom-pages-for-an-account-create-preview-token.target`; string, required) — The target custom page type to preview (e.g. "block:waf"). Encoded as the "endpoint" claim in the resulting JWT.
  - example: `"block:waf"`
- `url` (`custom-pages-for-an-account-create-preview-token.url`; string, required) — The URL of the custom page content to preview. Encoded as the "zone" claim in the resulting JWT.
  - format: `uri` · example: `"https://example.com/error.html"`

## Example request

```json
{
  "act": "preview",
  "target": "block:waf",
  "url": "https://example.com/error.html"
}
```

## Code samples

### cf CLI

```cf
cf custom-pages account-custom-pages preview-tokens create \
    --act <act> \
    --target <target> \
    --url <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_pages/preview_tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"act":"preview","target":"block:waf","url":"https://example.com/error.html"}'
```

## Responses

### 200

Create preview token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cep_jwt": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ6b25lIjoiaHR0cHM6Ly9leGFtcGxlLmNvbS9lcnJvci5odG1sIiwiZW5kcG9pbnQiOiJibG9jazp3YWYiLCJleHAiOjE3MTYyMzkwMjJ9.example"
  }
}
```

- `errors` (`custom-pages-for-an-account-create-preview-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-pages-for-an-account-create-preview-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-pages-for-an-account-create-preview-token.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-pages-for-an-account-create-preview-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-pages-for-an-account-create-preview-token.response.200.errors.source`; object, optional)
    - `pointer` (`custom-pages-for-an-account-create-preview-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-pages-for-an-account-create-preview-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-pages-for-an-account-create-preview-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-pages-for-an-account-create-preview-token.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-pages-for-an-account-create-preview-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-pages-for-an-account-create-preview-token.response.200.messages.source`; object, optional)
    - `pointer` (`custom-pages-for-an-account-create-preview-token.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-pages-for-an-account-create-preview-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-pages-for-an-account-create-preview-token.response.200.result`; object, optional)
  - `cep_jwt` (`custom-pages-for-an-account-create-preview-token.response.200.result.cep_jwt`; string, required) — A signed JWT token used to authenticate the preview request.
    - example: `"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ6b25lIjoiaHR0cHM6Ly9leGFtcGxlLmNvbS9lcnJvci5odG1sIiwiZW5kcG9pbnQiOiJibG9jazp3YWYiLCJleHAiOjE3MTYyMzkwMjJ9.example"`

### 4XX

Create preview token response failure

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

- `errors` (`custom-pages-for-an-account-create-preview-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-pages-for-an-account-create-preview-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-pages-for-an-account-create-preview-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-pages-for-an-account-create-preview-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-pages/account-custom-pages/preview-tokens/methods/create/index.md
