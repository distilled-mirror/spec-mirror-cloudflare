---
title: "Delete Bucket Lock Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Bucket Lock Rules

Path: API Reference › R2 › Buckets › Locks

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/lock`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/lock`

Delete all lock rules for a bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-delete-bucket-lock-configuration.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-delete-bucket-lock-configuration.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-bucket-lock-configuration.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets locks delete <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/lock \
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
  "result": {},
  "success": true
}
```

- `errors` (`r2-delete-bucket-lock-configuration.response.200.errors`; array of object, required)
  - `code` (`r2-delete-bucket-lock-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket-lock-configuration.response.200.errors.message`; string, required)
- `messages` (`r2-delete-bucket-lock-configuration.response.200.messages`; array of string, required)
- `result` (`r2-delete-bucket-lock-configuration.response.200.result`; object, required)
- `success` (`r2-delete-bucket-lock-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`r2-delete-bucket-lock-configuration.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-bucket-lock-configuration.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket-lock-configuration.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-bucket-lock-configuration.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-bucket-lock-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-bucket-lock-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/locks/methods/delete/index.md
