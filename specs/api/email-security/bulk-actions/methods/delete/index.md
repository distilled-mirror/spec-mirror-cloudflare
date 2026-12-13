---
title: "Delete a bulk action job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a bulk action job

Path: API Reference › Email Security › Bulk Actions

`DELETE /accounts/{account_id}/email-security/investigate/bulk/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/bulk/{job_id}`

Deletes the job, removing it from all list and detail endpoints. Only jobs in a terminal state (`COMPLETED`, `CANCELLED`, or `FAILED`) can be deleted. To stop an in-progress job without removing it, use the cancel endpoint instead.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_delete_bulk_job.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `job_id` (`email_security_delete_bulk_job.path.job_id`; string, required) — Identifier of the bulk action job.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security bulk-actions delete <job-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/bulk/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bulk = await client.emailSecurity.investigate.bulk.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(bulk.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bulk = client.email_security.investigate.bulk.delete(
    job_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bulk.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bulk, err := client.EmailSecurity.Investigate.Bulk.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.InvestigateBulkDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bulk.ID)
}

```

## Responses

### 200

Job deleted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  }
}
```

- `errors` (`email_security_delete_bulk_job.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_bulk_job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_bulk_job.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_delete_bulk_job.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_delete_bulk_job.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_delete_bulk_job.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_delete_bulk_job.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_bulk_job.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_bulk_job.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_delete_bulk_job.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_delete_bulk_job.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_delete_bulk_job.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_delete_bulk_job.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_delete_bulk_job.response.200.result`; object, required)
  - `id` (`email_security_delete_bulk_job.response.200.result.id`; string, required)
    - format: `uuid`

### 4XX

Client error.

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

- `errors` (`email_security_delete_bulk_job.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_delete_bulk_job.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_delete_bulk_job.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_delete_bulk_job.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/bulk-actions/methods/delete/index.md
