---
title: "List Bucket Jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Bucket Jobs

Path: API Reference › R2 › Buckets › Jobs

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/jobs`

Lists background jobs for an R2 bucket, including prefix-delete (and bucket-emptying)
jobs and storage-class migration jobs. Jobs of every type are returned unless `jobType`
is provided.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-list-bucket-jobs.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-list-bucket-jobs.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Query parameters

- `jobType` (`r2-list-bucket-jobs.query.jobType`; string, optional) — Restricts results to jobs of the specified type.
  - one of `"prefixDelete"`, `"storageClassMigration"`
- `status` (`r2-list-bucket-jobs.query.status`; string, optional) — Restricts results to jobs with the specified status. `jobType` is required when this parameter is provided.
  - one of `"ENQUEUED"`, `"RUNNING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`
- `maxKeys` (`r2-list-bucket-jobs.query.maxKeys`; integer, optional) — Maximum number of jobs to return.
  - maximum: `1000` · minimum: `0`
- `continuationToken` (`r2-list-bucket-jobs.query.continuationToken`; string, optional) — Pagination token received as `nextContinuationToken` in the previous response.

## Header parameters

- `cf-r2-jurisdiction` (`r2-list-bucket-jobs.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets jobs list \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const jobs = await client.r2.buckets.jobs.list('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(jobs.jobs);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
jobs = client.r2.buckets.jobs.list(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(jobs.jobs)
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
  jobs, err := client.R2.Buckets.Jobs.List(
    context.TODO(),
    "example-bucket",
    r2.BucketJobListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", jobs.Jobs)
}

```

## Responses

### 200

List Bucket Jobs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "jobs": [
      {
        "id": "7f24658b-31d7-4b91-9a12-cb5a2c99b294",
        "jobType": "prefixDelete",
        "prefixDelete": {
          "deletedObjects": 1350,
          "isBucketClear": true,
          "prefix": ""
        },
        "startTime": "2026-07-20T12:00:00.000Z",
        "status": "RUNNING"
      }
    ],
    "nextContinuationToken": "eyJ2IjoxLCJzdGFydEFmdGVyIjoiLi4uIn0="
  },
  "success": true
}
```

- `errors` (`r2-list-bucket-jobs.response.200.errors`; array of object, required)
  - `code` (`r2-list-bucket-jobs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-bucket-jobs.response.200.errors.message`; string, required)
- `messages` (`r2-list-bucket-jobs.response.200.messages`; array of string, required)
- `result` (`r2-list-bucket-jobs.response.200.result`; object, required)
  - `jobs` (`r2-list-bucket-jobs.response.200.result.jobs`; array of r2\_r2\_bucket\_job, required) — Bucket jobs in the current page.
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
  - `nextContinuationToken` (`r2-list-bucket-jobs.response.200.result.nextContinuationToken`; string, optional) — Token to pass as `continuationToken` to retrieve the next page.
- `success` (`r2-list-bucket-jobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

List Bucket Jobs response failure.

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

- `errors` (`r2-list-bucket-jobs.response.4XX.errors`; array of object, required)
  - `code` (`r2-list-bucket-jobs.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-bucket-jobs.response.4XX.errors.message`; string, required)
- `messages` (`r2-list-bucket-jobs.response.4XX.messages`; array of string, required)
- `result` (`r2-list-bucket-jobs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-list-bucket-jobs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/jobs/methods/list/index.md
