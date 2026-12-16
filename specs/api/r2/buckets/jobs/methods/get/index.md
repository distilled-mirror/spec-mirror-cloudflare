---
title: "Get Bucket Job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Bucket Job

Path: API Reference › R2 › Buckets › Jobs

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/jobs/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/jobs/{job_id}`

Gets the current status of a background job of any type for an R2 bucket. Poll this
endpoint with the job identifier returned by Create Bucket Job until the status is
`COMPLETED`, `FAILED`, or `CANCELLED`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-get-bucket-job.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-get-bucket-job.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `job_id` (`r2-get-bucket-job.path.job_id`; string, required) — Identifier returned when the background job was submitted.

## Header parameters

- `cf-r2-jurisdiction` (`r2-get-bucket-job.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets jobs get <job-id> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/jobs/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.r2.buckets.jobs.get('job_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket_name: 'example-bucket',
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
job = client.r2.buckets.jobs.get(
    job_id="job_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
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
  job, err := client.R2.Buckets.Jobs.Get(
    context.TODO(),
    "example-bucket",
    "job_id",
    r2.BucketJobGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Get Bucket Job response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "endTime": "2026-07-20T12:14:31.000Z",
    "id": "7f24658b-31d7-4b91-9a12-cb5a2c99b294",
    "jobType": "prefixDelete",
    "prefixDelete": {
      "deletedObjects": 2481,
      "isBucketClear": true,
      "prefix": ""
    },
    "startTime": "2026-07-20T12:00:00.000Z",
    "status": "COMPLETED"
  },
  "success": true
}
```

- `errors` (`r2-get-bucket-job.response.200.errors`; array of object, required)
  - `code` (`r2-get-bucket-job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-job.response.200.errors.message`; string, required)
- `messages` (`r2-get-bucket-job.response.200.messages`; array of string, required)
- `result` (`r2-get-bucket-job.response.200.result`; r2\_r2\_bucket\_job, required) — Descriptor of a bucket background job, discriminated by `jobType`. Returned by the Create Bucket Job, Get Bucket Job and List Bucket Jobs endpoints. A small operation can already be `COMPLETED` when it is returned.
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
- `success` (`r2-get-bucket-job.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Get Bucket Job response failure. The bucket or job may not exist, or the caller may not be authorized to access it.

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

- `errors` (`r2-get-bucket-job.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-bucket-job.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-job.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-bucket-job.response.4XX.messages`; array of string, required)
- `result` (`r2-get-bucket-job.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-bucket-job.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/jobs/methods/get/index.md
