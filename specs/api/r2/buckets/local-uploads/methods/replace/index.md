---
title: "Set Local Uploads Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Local Uploads Configuration

Path: API Reference › R2 › Buckets › Local Uploads

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}/local-uploads`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/local-uploads`

Enables or disables Local Uploads for an R2 bucket in the default jurisdiction. When enabled, object data is written near the client before being asynchronously copied to the bucket's primary region. Disabling Local Uploads allows existing replication to finish.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-put-bucket-local-uploads-configuration.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-put-bucket-local-uploads-configuration.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`r2-put-bucket-local-uploads-configuration.enabled`; boolean, required) — Whether to enable local uploads for this bucket.

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets local-uploads replace <bucket-name> \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/local-uploads \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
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
  "result": {},
  "success": true
}
```

- `errors` (`r2-put-bucket-local-uploads-configuration.response.200.errors`; array of object, required)
  - `code` (`r2-put-bucket-local-uploads-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-local-uploads-configuration.response.200.errors.message`; string, required)
- `messages` (`r2-put-bucket-local-uploads-configuration.response.200.messages`; array of string, required)
- `result` (`r2-put-bucket-local-uploads-configuration.response.200.result`; object, required)
- `success` (`r2-put-bucket-local-uploads-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`r2-put-bucket-local-uploads-configuration.response.4XX.errors`; array of object, required)
  - `code` (`r2-put-bucket-local-uploads-configuration.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-local-uploads-configuration.response.4XX.errors.message`; string, required)
- `messages` (`r2-put-bucket-local-uploads-configuration.response.4XX.messages`; array of string, required)
- `result` (`r2-put-bucket-local-uploads-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-put-bucket-local-uploads-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/local-uploads/methods/replace/index.md
