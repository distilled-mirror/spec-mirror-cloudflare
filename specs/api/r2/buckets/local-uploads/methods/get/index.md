---
title: "Get Local Uploads Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Local Uploads Configuration

Path: API Reference › R2 › Buckets › Local Uploads

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/local-uploads`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/local-uploads`

Gets the Local Uploads configuration for an R2 bucket. When enabled, object data is written near the client before being asynchronously copied to the bucket's primary region. Local Uploads is only supported in the default jurisdiction.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-get-bucket-local-uploads-configuration.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-get-bucket-local-uploads-configuration.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf r2 buckets local-uploads get <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/local-uploads \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Success Response.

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
    "enabled": true
  },
  "success": true
}
```

- `errors` (`r2-get-bucket-local-uploads-configuration.response.200.errors`; array of object, required)
  - `code` (`r2-get-bucket-local-uploads-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-local-uploads-configuration.response.200.errors.message`; string, required)
- `messages` (`r2-get-bucket-local-uploads-configuration.response.200.messages`; array of string, required)
- `result` (`r2-get-bucket-local-uploads-configuration.response.200.result`; object, required) — Configuration for local uploads on a bucket.
  - `enabled` (`r2-get-bucket-local-uploads-configuration.response.200.result.enabled`; boolean, optional) — Whether local uploads is enabled for this bucket. When enabled, object's data is written to the nearest region first, then asynchronously replicated to the bucket's primary region.
- `success` (`r2-get-bucket-local-uploads-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Error Response.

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

- `errors` (`r2-get-bucket-local-uploads-configuration.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-bucket-local-uploads-configuration.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-local-uploads-configuration.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-bucket-local-uploads-configuration.response.4XX.messages`; array of string, required)
- `result` (`r2-get-bucket-local-uploads-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-bucket-local-uploads-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/local-uploads/methods/get/index.md
