---
title: "Attach Custom Domain To Bucket (Deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Attach Custom Domain To Bucket (Deprecated)

> **Deprecated.**

Path: API Reference › R2 › Buckets › Domains › Custom

`POST /accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains`

Registers a new custom domain for an existing R2 bucket. This endpoint does not enable the domain; enable it with [Configure Custom Domain Settings](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/domains/subresources/custom/methods/update/).

Deprecated: use [Attach Custom Domain To Bucket](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/domains/subresources/custom/methods/create/) (`POST /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom`) instead. This endpoint will be removed on June 30, 2027. Successful responses carry a `Deprecation` header, a `Sunset` header with the removal date, and a `Link` header with `rel="successor-version"` that points to the replacement.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-add-custom-domain-legacy.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-add-custom-domain-legacy.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-add-custom-domain-legacy.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `domain` (`r2-add-custom-domain-legacy.domain`; string, required) — Name of the custom domain to be added.
- `zoneId` (`r2-add-custom-domain-legacy.zoneId`; string, required) — Zone ID of the custom domain.

## Example request

```json
{
  "domain": "prefix.example-domain.com",
  "zoneId": "36ca64a6d92827b8a6b90be344bb1bfd"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/custom_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domain":"prefix.example-domain.com","zoneId":"36ca64a6d92827b8a6b90be344bb1bfd"}'
```

## Responses

### 200

Add Custom Domain response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {
    "domain": "prefix.example-domain.com"
  },
  "success": true
}
```

- `errors` (`r2-add-custom-domain-legacy.response.200.errors`; array of object, required)
  - `code` (`r2-add-custom-domain-legacy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-add-custom-domain-legacy.response.200.errors.message`; string, required)
- `messages` (`r2-add-custom-domain-legacy.response.200.messages`; array of string, required)
- `result` (`r2-add-custom-domain-legacy.response.200.result`; object, required)
  - example: `{"domain":"prefix.example-domain.com"}`
  - `domain` (`r2-add-custom-domain-legacy.response.200.result.domain`; string, required) — Name of the custom domain.
- `success` (`r2-add-custom-domain-legacy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Add Custom Domain response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-add-custom-domain-legacy.response.4XX.errors`; array of object, required)
  - `code` (`r2-add-custom-domain-legacy.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-add-custom-domain-legacy.response.4XX.errors.message`; string, required)
- `messages` (`r2-add-custom-domain-legacy.response.4XX.messages`; array of string, required)
- `result` (`r2-add-custom-domain-legacy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-add-custom-domain-legacy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/create-legacy/index.md
