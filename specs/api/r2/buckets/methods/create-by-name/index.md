---
title: "Create Bucket (by name)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Bucket (by name)

Path: API Reference › R2 › Buckets

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}`

Creates a new R2 bucket using the name from the URL path. Similar to `r2-create-bucket` (POST), but the bucket name comes from the path and the optional storage class is supplied via the `cf-r2-storage-class` header. There is no request body. Unlike the POST variant, this endpoint does not accept a location hint — the bucket is placed in the R2 region for the caller's edge colo. Use the POST variant if you need to set a `locationHint`.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-create-bucket-by-name.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-create-bucket-by-name.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-create-bucket-by-name.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
- `cf-r2-storage-class` (`r2-create-bucket-by-name.header.cf-r2-storage-class`; string, optional) — Storage class for newly uploaded objects, unless specified otherwise.
  - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Create Bucket response.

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
    "creation_date": "string",
    "jurisdiction": "default",
    "location": "apac",
    "name": "example-bucket",
    "storage_class": "Standard"
  },
  "success": true
}
```

- `errors` (`r2-create-bucket-by-name.response.200.errors`; array of object, required)
  - `code` (`r2-create-bucket-by-name.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-bucket-by-name.response.200.errors.message`; string, required)
- `messages` (`r2-create-bucket-by-name.response.200.messages`; array of string, required)
- `result` (`r2-create-bucket-by-name.response.200.result`; object, required) — A single R2 bucket.
  - `creation_date` (`r2-create-bucket-by-name.response.200.result.creation_date`; string, optional) — Creation timestamp.
  - `jurisdiction` (`r2-create-bucket-by-name.response.200.result.jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
    - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
  - `location` (`r2-create-bucket-by-name.response.200.result.location`; string, optional) — Location of the bucket.
    - one of `"apac"`, `"eeur"`, `"enam"`, `"weur"`, `"wnam"`, `"oc"`
  - `name` (`r2-create-bucket-by-name.response.200.result.name`; string, optional) — Name of the bucket.
    - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
  - `storage_class` (`r2-create-bucket-by-name.response.200.result.storage_class`; string, optional) — Storage class for newly uploaded objects, unless specified otherwise.
    - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`
- `success` (`r2-create-bucket-by-name.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Create Bucket response failure.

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

- `errors` (`r2-create-bucket-by-name.response.4XX.errors`; array of object, required)
  - `code` (`r2-create-bucket-by-name.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-bucket-by-name.response.4XX.errors.message`; string, required)
- `messages` (`r2-create-bucket-by-name.response.4XX.messages`; array of string, required)
- `result` (`r2-create-bucket-by-name.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-create-bucket-by-name.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/methods/create-by-name/index.md
