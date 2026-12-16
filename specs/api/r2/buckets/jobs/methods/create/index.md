---
title: "Create Bucket Job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Bucket Job

Path: API Reference › R2 › Buckets › Jobs

`POST /accounts/{account_id}/r2/buckets/{bucket_name}/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/jobs`

Creates a background job for an R2 bucket. The `jobType` field selects the job:

- **`prefixDelete`**: deletes every object whose key begins with `prefix`. A non-empty
  prefix must end in `/`. An empty prefix (`""`) empties the entire bucket.
- **`storageClassMigration`**: migrates every object in the bucket between storage
  classes. `sourceStorageClass` and `destinationStorageClass` must be provided together
  and must differ; omitting both migrates from `InfrequentAccess` to `Standard`.

Poll the returned `id` with the Get Bucket Job endpoint. Small prefix-delete jobs can
finish synchronously and return `COMPLETED`. Objects uploaded after a background job
starts are not affected by that job.

For prefix-delete jobs: abort active multipart uploads before submitting the request,
since a synchronously completed job does not abort them, and avoid writing objects or
starting multipart uploads while a bucket-emptying job is in progress. Each request
creates a distinct job, and the number of active prefix-delete jobs is limited per
bucket; wait for an existing job to finish before retrying a request rejected with
HTTP 429. A bucket cannot be emptied while event notifications are configured (HTTP 409
/ error code 10083). To protect a bucket with R2 Data Catalog enabled, send the
`cf-r2-data-catalog-check` header; a conflict is returned with HTTP 409 / error code
10081.

Prefix-delete jobs require permission to delete objects; storage-class migration jobs
require permission to write to the bucket.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-create-bucket-job.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-create-bucket-job.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-create-bucket-job.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
- `cf-r2-data-catalog-check` (`r2-create-bucket-job.header.cf-r2-data-catalog-check`; string, optional) — For prefix-delete jobs, set this header to reject the request when R2 Data Catalog is enabled for the bucket.

## Request body

_Required._

One of the following:

- `r2_create_prefix_delete_job_request` (`prefixDelete`)
  - `jobType` (`r2_create_prefix_delete_job_request.jobType`; string, required)
    - one of `"prefixDelete"`
  - `prefix` (`r2_create_prefix_delete_job_request.prefix`; string, required) — Prefix matched against object keys. A non-empty value must end in `/`. An empty string empties the entire bucket.
    - example: `"path/to/"`
- `r2_create_storage_class_migration_job_request` (`storageClassMigration`)
  - `jobType` (`r2_create_storage_class_migration_job_request.jobType`; string, required)
    - one of `"storageClassMigration"`
  - `destinationStorageClass` (`r2_create_storage_class_migration_job_request.destinationStorageClass`; string, optional)
    - one of `"Standard"`, `"InfrequentAccess"`
  - `sourceStorageClass` (`r2_create_storage_class_migration_job_request.sourceStorageClass`; string, optional)
    - one of `"Standard"`, `"InfrequentAccess"`

Discriminator: `jobType`

## Example requests

### Delete every object under a prefix

```json
{
  "jobType": "prefixDelete",
  "prefix": "logs/2026/"
}
```

### Empty the entire bucket

```json
{
  "jobType": "prefixDelete",
  "prefix": ""
}
```

### Migrate every object to Infrequent Access

```json
{
  "destinationStorageClass": "InfrequentAccess",
  "jobType": "storageClassMigration",
  "sourceStorageClass": "Standard"
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets jobs create <bucket-name> \
    --job-type <job-type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"jobType":"prefixDelete","prefix":"logs/2026/"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.r2.buckets.jobs.create('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  jobType: 'prefixDelete',
  prefix: 'logs/2026/',
});

console.log(job);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
job = client.r2.buckets.jobs.create(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    job_type="prefixDelete",
    prefix="logs/2026/",
)
print(job)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  job, err := client.R2.Buckets.Jobs.New(
    context.TODO(),
    "example-bucket",
    r2.BucketJobNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: r2.BucketJobNewParamsBodyR2CreatePrefixDeleteJobRequest{
        JobType: cloudflare.F(r2.BucketJobNewParamsBodyR2CreatePrefixDeleteJobRequestJobTypePrefixDelete),
        Prefix: cloudflare.F("logs/2026/"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job)
}

```

## Responses

### 200

The created job.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "endTime": "2026-07-20T12:00:00.000Z",
    "id": "69f94626-a3fe-47bc-9615-e791b4d53c53",
    "jobType": "prefixDelete",
    "prefixDelete": {
      "deletedObjects": 0,
      "isBucketClear": true,
      "prefix": ""
    },
    "startTime": "2026-07-20T12:00:00.000Z",
    "status": "COMPLETED"
  },
  "success": true
}
```

- `errors` (`r2-create-bucket-job.response.200.errors`; array of object, required)
  - `code` (`r2-create-bucket-job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-bucket-job.response.200.errors.message`; string, required)
- `messages` (`r2-create-bucket-job.response.200.messages`; array of string, required)
- `result` (`r2-create-bucket-job.response.200.result`; r2\_r2\_bucket\_job, required) — Descriptor of a bucket background job, discriminated by `jobType`. Returned by the Create Bucket Job, Get Bucket Job and List Bucket Jobs endpoints. A small operation can already be `COMPLETED` when it is returned.
  - every option has:
    - `id` (`<option>.id`; string, required) — Unique identifier used to poll the job.
    - `startTime` (`<option>.startTime`; string, required) — When the job was created.
      - format: `date-time`
    - `status` (`<option>.status`; string, required) — Lifecycle status of a bucket background job.
      - one of `"ENQUEUED"`, `"RUNNING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`
    - `endTime` (`<option>.endTime`; string, optional) — When the job finished. Absent while the job is still `ENQUEUED` or `RUNNING`.
      - format: `date-time`
  - one of the following, each adding:
    - `r2_prefix_delete_job` (`prefixDelete`)
      - `jobType` (`r2_prefix_delete_job.jobType`; string, required) — The job kind.
        - one of `"prefixDelete"`
      - `prefixDelete` (`r2_prefix_delete_job.prefixDelete`; object, required) — Details specific to the prefix-delete job.
        - `deletedObjects` (`r2_prefix_delete_job.prefixDelete.deletedObjects`; integer, required) — Number of objects deleted by the job so far.
          - example: `0`
        - `prefix` (`r2_prefix_delete_job.prefixDelete.prefix`; string, required) — The prefix matched against object keys. An empty string means the entire bucket.
          - example: `"path/to/"`
        - `isBucketClear` (`r2_prefix_delete_job.prefixDelete.isBucketClear`; boolean, optional) — True when the job was created to clear the entire bucket. This field can be absent on jobs created before Empty Bucket job tracking was introduced.
    - `r2_storage_class_migration_job` (`storageClassMigration`)
      - `jobType` (`r2_storage_class_migration_job.jobType`; string, required) — The job kind.
        - one of `"storageClassMigration"`
      - `storageClassMigration` (`r2_storage_class_migration_job.storageClassMigration`; object, required)
        - `destinationStorageClass` (`r2_storage_class_migration_job.storageClassMigration.destinationStorageClass`; string, required) — The storage class objects are migrated to. The source and destination storage classes always differ.
          - one of `"Standard"`, `"InfrequentAccess"`
        - `migratedObjects` (`r2_storage_class_migration_job.storageClassMigration.migratedObjects`; integer, required) — Number of object versions migrated successfully.
          - minimum: `0`
        - `sourceStorageClass` (`r2_storage_class_migration_job.storageClassMigration.sourceStorageClass`; string, required) — The storage class objects are migrated from.
          - one of `"Standard"`, `"InfrequentAccess"`
        - `failedBytes` (`r2_storage_class_migration_job.storageClassMigration.failedBytes`; integer, optional) — Payload bytes belonging to failed object versions.
          - minimum: `0`
        - `failedObjects` (`r2_storage_class_migration_job.storageClassMigration.failedObjects`; integer, optional) — Number of object versions that failed migration.
          - minimum: `0`
        - `migratedBytes` (`r2_storage_class_migration_job.storageClassMigration.migratedBytes`; integer, optional) — Object payload bytes migrated successfully. Present for Metadata Worker jobs.
          - minimum: `0`
        - `migratedMetadataBytes` (`r2_storage_class_migration_job.storageClassMigration.migratedMetadataBytes`; integer, optional) — Object metadata bytes migrated successfully. Present for Metadata Worker jobs.
          - minimum: `0`
        - `skippedBytes` (`r2_storage_class_migration_job.storageClassMigration.skippedBytes`; integer, optional) — Payload bytes belonging to skipped object versions.
          - minimum: `0`
        - `skippedObjects` (`r2_storage_class_migration_job.storageClassMigration.skippedObjects`; integer, optional) — Number of object versions skipped.
          - minimum: `0`
  - discriminator: `jobType`
- `success` (`r2-create-bucket-job.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 409

Prefix-delete conflict. Event notification rules are still configured (error code
10083), or the Data Catalog check was requested and R2 Data Catalog is enabled for
the bucket (error code 10081). Remove the conflicting configuration before retrying.

#### Example

```json
{
  "errors": [
    {
      "code": 10083,
      "message": "Remove all event notification rules from bucket (example-bucket) before emptying it (account 023e105f4ecef8ad9ca31a8372d0c353)."
    }
  ],
  "messages": [
    "Request failed."
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-create-bucket-job.response.409.errors`; array of object, required)
  - `code` (`r2-create-bucket-job.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-bucket-job.response.409.errors.message`; string, required)
- `messages` (`r2-create-bucket-job.response.409.messages`; array of string, required)
- `result` (`r2-create-bucket-job.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-create-bucket-job.response.409.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 429

Too many active prefix-delete or bucket-emptying jobs. Wait for an existing job to finish, then retry.

#### Example

```json
{
  "errors": [
    {
      "code": 10058,
      "message": "Too many concurrent prefix delete jobs for this bucket. Please wait for existing jobs to complete."
    }
  ],
  "messages": [
    "Request failed."
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-create-bucket-job.response.429.errors`; array of object, required)
  - `code` (`r2-create-bucket-job.response.429.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-bucket-job.response.429.errors.message`; string, required)
- `messages` (`r2-create-bucket-job.response.429.messages`; array of string, required)
- `result` (`r2-create-bucket-job.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-create-bucket-job.response.429.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Create Bucket Job response failure. The request body may be invalid, the bucket may not exist, or the caller may not be authorized.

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

- `errors` (`r2-create-bucket-job.response.4XX.errors`; array of object, required)
  - `code` (`r2-create-bucket-job.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-bucket-job.response.4XX.errors.message`; string, required)
- `messages` (`r2-create-bucket-job.response.4XX.messages`; array of string, required)
- `result` (`r2-create-bucket-job.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-create-bucket-job.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/jobs/methods/create/index.md
