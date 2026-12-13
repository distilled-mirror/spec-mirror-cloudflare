---
title: "Remove Custom Domain From Bucket (Deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove Custom Domain From Bucket (Deprecated)

> **Deprecated.**

Path: API Reference › R2 › Buckets › Domains › Custom

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains/{domain}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains/{domain}`

Disconnects a custom domain from an R2 bucket, removes its configuration and disables it. It succeeds when the account has no such domain, fails with 404 when the bucket does not exist, and fails with 409 when the domain is attached to a different bucket.

Deprecated: use [Remove Custom Domain From Bucket](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/domains/subresources/custom/methods/delete/) (`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom/{domain}`) instead. This endpoint will be removed on June 30, 2027. Successful responses carry a `Deprecation` header, a `Sunset` header with the removal date, and a `Link` header with `rel="successor-version"` that points to the replacement.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-delete-custom-domain-legacy.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-delete-custom-domain-legacy.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `domain` (`r2-delete-custom-domain-legacy.path.domain`; string, required) — Name of the custom domain.
  - example: `"example-domain/custom-domain.com"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-custom-domain-legacy.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/custom_domains/$DOMAIN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Custom Domain response.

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

- `errors` (`r2-delete-custom-domain-legacy.response.200.errors`; array of object, required)
  - `code` (`r2-delete-custom-domain-legacy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-custom-domain-legacy.response.200.errors.message`; string, required)
- `messages` (`r2-delete-custom-domain-legacy.response.200.messages`; array of string, required)
- `result` (`r2-delete-custom-domain-legacy.response.200.result`; object, required)
  - example: `{"domain":"prefix.example-domain.com"}`
  - `domain` (`r2-delete-custom-domain-legacy.response.200.result.domain`; string, required) — Name of the custom domain.
- `success` (`r2-delete-custom-domain-legacy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Delete Custom Domain response failure.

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

- `errors` (`r2-delete-custom-domain-legacy.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-custom-domain-legacy.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-custom-domain-legacy.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-custom-domain-legacy.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-custom-domain-legacy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-custom-domain-legacy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/delete-legacy/index.md
