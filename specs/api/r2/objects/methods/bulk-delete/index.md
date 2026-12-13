---
title: "Delete Objects"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Objects

Path: API Reference › R2 › Objects

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/objects`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/objects`

Deletes the listed objects from an R2 bucket. Provide a JSON array of 1 to 1000 object
keys in the request body.

If any key cannot be deleted (for example, because it does not exist or is locked), the
remaining keys are still deleted, but the response is HTTP 200 with `success: false`,
`result: null` and one entry in `errors` per failed key. The entries in `errors` do not
identify which key failed.

To delete every object under a prefix, or to empty a bucket, create a `prefixDelete` job
with the Create Bucket Job endpoint instead. The `prefix` query parameter on this endpoint
is deprecated; it creates the same job, but responses to it carry a `Deprecation` header
and a message pointing to Create Bucket Job.

For most workloads, we recommend using R2's [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/) or a [Worker with an R2 binding](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) instead.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Bucket Item Write`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-delete-objects.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-delete-objects.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Query parameters

- `prefix` (`r2-delete-objects.query.prefix`; string, optional, deprecated) — Deprecated. Create a `prefixDelete` job with the Create Bucket Job endpoint instead. When present, the request body is ignored and a prefix-delete job is created for this prefix, exactly as Create Bucket Job does; an empty value empties the bucket. The response is the job descriptor, with a `Deprecation` header and a deprecation message in `messages`.

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-objects.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
- `cf-r2-data-catalog-check` (`r2-delete-objects.header.cf-r2-data-catalog-check`; string, optional) — Set this header to reject the operation when R2 Data Catalog is enabled for the bucket.

## Request body

A JSON array of 1 to 1000 object keys to delete. Required unless the deprecated `prefix` parameter is present.

Type: `array<string>`

- example: `["path/to/object-a.txt","path/to/object-b.txt"]`

## Example request

```json
[
  "path/to/object-a.txt",
  "path/to/object-b.txt"
]
```

## Code samples

### cf CLI

```cf
cf r2 objects bulk-delete \
    --bucket-name <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/objects \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["path/to/object-a.txt","path/to/object-b.txt"]'
```

## Responses

### 200

Delete Objects response. When every key is deleted, `result` contains a `{ key }` entry
for each deleted object. When any key fails, `success` is `false`, `result` is `null`
and `errors` has one entry per failed key; the other keys are still deleted. With the
deprecated `prefix` parameter, `result` is the created prefix-delete job.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "key": "path/to/object-a.txt"
    },
    {
      "key": "path/to/object-b.txt"
    }
  ],
  "success": true
}
```

Every option has:

- `errors` (`<option>.errors`; array of object, required)
  - `code` (`<option>.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`<option>.errors.message`; string, required)
- `messages` (`<option>.messages`; array of string, required)

One of the following, each adding:

- `All keys deleted` (`r2-delete-objects.response.200.1`)
  - `result` (`r2-delete-objects.response.200.1.result`; array of object, required) — The deleted objects.
    - `key` (`r2-delete-objects.response.200.1.result.key`; string, optional) — The key (name) of the deleted object.
      - example: `"path/to/my-object.txt"`
  - `success` (`r2-delete-objects.response.200.1.success`; boolean, required) — Whether the API call was successful.
    - one of `true`
- `r2_v4_response_failure`
  - `result` (`r2_v4_response_failure.result`; object, required, nullable)
    - one of `null`
  - `success` (`r2_v4_response_failure.success`; boolean, required) — Whether the API call was successful.
    - one of `false` · example: `false`
- `Prefix-delete job created (deprecated)` (`r2-delete-objects.response.200.3`)
  - `result` (`r2-delete-objects.response.200.3.result`; object, required) — Descriptor of a prefix-delete job. An empty prefix indicates a job that empties the whole bucket.
    - `id` (`r2-delete-objects.response.200.3.result.id`; string, required) — Unique identifier used to poll the job.
    - `jobType` (`r2-delete-objects.response.200.3.result.jobType`; string, required) — The job kind.
      - one of `"prefixDelete"`
    - `prefixDelete` (`r2-delete-objects.response.200.3.result.prefixDelete`; object, required) — Details specific to the prefix-delete job.
      - `deletedObjects` (`r2-delete-objects.response.200.3.result.prefixDelete.deletedObjects`; integer, required) — Number of objects deleted by the job so far.
        - example: `0`
      - `prefix` (`r2-delete-objects.response.200.3.result.prefixDelete.prefix`; string, required) — The prefix matched against object keys. An empty string means the entire bucket.
        - example: `"path/to/"`
      - `isBucketClear` (`r2-delete-objects.response.200.3.result.prefixDelete.isBucketClear`; boolean, optional) — True when the job was created to clear the entire bucket. This field can be absent on jobs created before Empty Bucket job tracking was introduced.
    - `startTime` (`r2-delete-objects.response.200.3.result.startTime`; string, required) — When the job was created.
      - format: `date-time`
    - `status` (`r2-delete-objects.response.200.3.result.status`; string, required) — Lifecycle status of a bucket background job.
      - one of `"ENQUEUED"`, `"RUNNING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`
    - `endTime` (`r2-delete-objects.response.200.3.result.endTime`; string, optional) — When the job finished. Absent while the job is still `ENQUEUED` or `RUNNING`.
      - format: `date-time`
  - `success` (`r2-delete-objects.response.200.3.success`; boolean, required) — Whether the API call was successful.
    - one of `true`

### 4XX

Delete Objects response failure. The bucket may not exist, the request may be invalid, or the caller may not be authorized.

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

- `errors` (`r2-delete-objects.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-objects.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-objects.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-objects.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-objects.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-objects.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/objects/methods/bulk-delete/index.md
