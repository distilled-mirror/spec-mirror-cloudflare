---
title: "List Custom Domains of Bucket (Deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Custom Domains of Bucket (Deprecated)

> **Deprecated.**

Path: API Reference › R2 › Buckets › Domains › Custom

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains`

Gets a list of all custom domains registered with an existing R2 bucket. Unlike the replacement endpoint, the response does not say whether each domain is enabled.

Deprecated: use [List Custom Domains of Bucket](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/domains/subresources/custom/methods/list/) (`GET /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom`) instead. This endpoint will be removed on June 30, 2027. Successful responses carry a `Deprecation` header, a `Sunset` header with the removal date, and a `Link` header with `rel="successor-version"` that points to the replacement.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-list-custom-domains-legacy.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-list-custom-domains-legacy.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-list-custom-domains-legacy.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/custom_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Custom Domains response.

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
    "domains": [
      {
        "domain": "prefix.example-domain.one.com",
        "status": {
          "ownership": "active",
          "ssl": "active"
        },
        "zoneId": "36ca64a6d92827b8a6b90be344bb1bfd",
        "zoneName": "example-domain.one.com"
      }
    ]
  },
  "success": true
}
```

- `errors` (`r2-list-custom-domains-legacy.response.200.errors`; array of object, required)
  - `code` (`r2-list-custom-domains-legacy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-custom-domains-legacy.response.200.errors.message`; string, required)
- `messages` (`r2-list-custom-domains-legacy.response.200.messages`; array of string, required)
- `result` (`r2-list-custom-domains-legacy.response.200.result`; object, required)
  - example: `{"domains":[{"domain":"prefix.example-domain.one.com","status":{"ownership":"active","ssl":"active"},"zoneId":"36ca64a6d92827b8a6b90be344bb1bfd","zoneName":"example-domain.one.com"}]}`
  - `domains` (`r2-list-custom-domains-legacy.response.200.result.domains`; array of object, required)
    - `domain` (`r2-list-custom-domains-legacy.response.200.result.domains.domain`; string, required) — Domain name of the custom domain.
    - `status` (`r2-list-custom-domains-legacy.response.200.result.domains.status`; object, required)
      - `ownership` (`r2-list-custom-domains-legacy.response.200.result.domains.status.ownership`; string, required) — Ownership status of the domain.
        - one of `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`, `"unknown"`
      - `ssl` (`r2-list-custom-domains-legacy.response.200.result.domains.status.ssl`; string, required) — SSL certificate status.
        - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"error"`, `"unknown"`
    - `ciphers` (`r2-list-custom-domains-legacy.response.200.result.domains.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
    - `minTLS` (`r2-list-custom-domains-legacy.response.200.result.domains.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to 1.0.
      - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`
    - `zoneId` (`r2-list-custom-domains-legacy.response.200.result.domains.zoneId`; string, optional) — Zone ID of the custom domain.
    - `zoneName` (`r2-list-custom-domains-legacy.response.200.result.domains.zoneName`; string, optional) — Zone that the custom domain resides in.
- `success` (`r2-list-custom-domains-legacy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

List Custom Domains response failure.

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

- `errors` (`r2-list-custom-domains-legacy.response.4XX.errors`; array of object, required)
  - `code` (`r2-list-custom-domains-legacy.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-custom-domains-legacy.response.4XX.errors.message`; string, required)
- `messages` (`r2-list-custom-domains-legacy.response.4XX.messages`; array of string, required)
- `result` (`r2-list-custom-domains-legacy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-list-custom-domains-legacy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/list-legacy/index.md
