---
title: "Delete Logpush job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Logpush job

Path: API Reference › Logpush › Account Jobs

`DELETE /{account_or_zone}/{account_or_zone_id}/logpush/jobs/{job_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logpush/jobs/{job_id}`

Deletes a Logpush job.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`delete-accounts-account_id-logpush-jobs-job_id.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `job_id` (`delete-accounts-account_id-logpush-jobs-job_id.path.job_id`; integer, required) — Unique id of the job.
  - minimum: `1`
- `account_or_zone_id` (`delete-accounts-account_id-logpush-jobs-job_id.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf logpush account-jobs delete <job-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logpush/jobs/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.logpush.jobs.delete(1, { account_id: 'account_id' });

console.log(job.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
job = client.logpush.jobs.delete(
    job_id=1,
    account_id="account_id",
)
print(job.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  job, err := client.Logpush.Jobs.Delete(
    context.TODO(),
    int64(1),
    logpush.JobDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job.ID)
}

```

### Terraform

```terraform
resource "cloudflare_logpush_job" "example_logpush_job" {
  destination_conf = "s3://mybucket/logs?region=us-west-2"
  zone_id = "zone_id"
  dataset = "http_requests"
  enabled = false
  filter = "{\"where\":{\"and\":[{\"key\":\"ClientRequestPath\",\"operator\":\"contains\",\"value\":\"/static\"},{\"key\":\"ClientRequestHost\",\"operator\":\"eq\",\"value\":\"example.com\"}]}}"
  filter_attack_traffic = true
  frequency = "high"
  kind = ""
  logpull_options = "fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"
  max_upload_bytes = 5000000
  max_upload_interval_seconds = 30
  max_upload_records = 1000
  name = "example.com"
  output_options = {
    batch_prefix = "batch_prefix"
    batch_suffix = "batch_suffix"
    cve_2021_44228 = true
    field_delimiter = "field_delimiter"
    field_names = ["ClientIP", "EdgeStartTimestamp", "RayID"]
    merge_subrequests = true
    output_type = "ndjson"
    record_delimiter = "record_delimiter"
    record_prefix = "record_prefix"
    record_suffix = "record_suffix"
    record_template = "record_template"
    sample_rate = 1
    timestamp_format = "unixnano"
  }
  ownership_challenge = "00000000000000000000"
}

# Import an existing cloudflare_logpush_job:
# terraform import cloudflare_logpush_job.example '<{accounts|zones}/{account_id|zone_id}>/<job_id>'
```

## Responses

### 200

Delete Logpush job response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": 1
  }
}
```

- `errors` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.errors.source`; object, optional)
    - `pointer` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.messages.source`; object, optional)
    - `pointer` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.result`; object, optional)
  - `id` (`delete-accounts-account_id-logpush-jobs-job_id.response.200.result.id`; integer, optional) — Unique id of the job.
    - minimum: `1`

### 4XX

Delete Logpush job response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`delete-accounts-account_id-logpush-jobs-job_id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`delete-accounts-account_id-logpush-jobs-job_id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`delete-accounts-account_id-logpush-jobs-job_id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`delete-accounts-account_id-logpush-jobs-job_id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/account-jobs/methods/delete/index.md
