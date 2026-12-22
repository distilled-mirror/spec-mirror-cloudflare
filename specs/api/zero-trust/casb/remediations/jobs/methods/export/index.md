---
title: "Create a remediation jobs export"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a remediation jobs export

Path: API Reference › Zero Trust › CASB › Remediations › Jobs

`POST /accounts/{account_id}/data-security/posture/remediations/jobs/export`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/remediations/jobs/export`

Creates a CSV export for remediation jobs and accepts optional filters in the payload.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateRemediationJobsExportCSV.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

- `integration_id` (`CreateRemediationJobsExportCSV.integration_id`; array of string, optional) — Filter by multiple integration IDs.
  - format: `uuid` · example: `["55d7337e-1d0a-49fc-9826-925ba40df035"]`
- `max_updated_at` (`CreateRemediationJobsExportCSV.max_updated_at`; string, optional) — Filter to view remediation jobs updated on or before this datetime. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
- `min_updated_at` (`CreateRemediationJobsExportCSV.min_updated_at`; string, optional) — Filter to view remediation jobs updated on or after this datetime. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
- `orders` (`CreateRemediationJobsExportCSV.orders`; array of object, optional) — Ordering specifications for the export.
  - default: `[]`
  - `direction` (`CreateRemediationJobsExportCSV.orders.direction`; string, required) — Sort direction.
    - one of `"asc"`, `"desc"` · example: `"asc"`
  - `name` (`CreateRemediationJobsExportCSV.orders.name`; string, required) — Which field to use when ordering the remediation jobs.
    - one of `"asset_name"`, `"finding_type_name"`, `"integration_name"`, `"status"`, `"last_updated_at"`, `"affliction_date"` · example: `"last_updated_at"`
- `search` (`CreateRemediationJobsExportCSV.search`; string, optional) — A search term.
  - example: `"public access"`
- `status` (`CreateRemediationJobsExportCSV.status`; array of string, optional) — Filter by remediation job status.
  - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `["pending","completed"]`

## Example request

```json
{
  "integration_id": [
    "55d7337e-1d0a-49fc-9826-925ba40df035"
  ],
  "max_updated_at": "2025-01-01T00:00:00Z",
  "min_updated_at": "2024-01-01T00:00:00Z",
  "orders": [],
  "search": "public access",
  "status": [
    "pending",
    "completed"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb remediations jobs export
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/remediations/jobs/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"integration_id":["55d7337e-1d0a-49fc-9826-925ba40df035"],"max_updated_at":"2025-01-01T00:00:00Z","min_updated_at":"2024-01-01T00:00:00Z","search":"public access","status":["pending","completed"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.casb.posture.remediations.jobs.export({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.casb.posture.remediations.jobs.export(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.ZeroTrust.Casb.Posture.Remediations.Jobs.Export(context.TODO(), zero_trust.CasbPostureRemediationJobExportParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

OK: Successful HTTP request

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "download_url": "https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4",
    "errors": null,
    "file_name": "findings_export_2024-02-27.csv",
    "id": "45ce02c2-e797-4a71-98cb-937244352fd4",
    "status": "Success",
    "type": "finding",
    "user_id": "e7712d506b1ee4c5ede0802815f55a75"
  }
}
```

- `errors` (`CreateRemediationJobsExportCSV.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobsExportCSV.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobsExportCSV.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobsExportCSV.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobsExportCSV.response.200.errors.source`; object, optional)
    - `pointer` (`CreateRemediationJobsExportCSV.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateRemediationJobsExportCSV.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobsExportCSV.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobsExportCSV.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobsExportCSV.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobsExportCSV.response.200.messages.source`; object, optional)
    - `pointer` (`CreateRemediationJobsExportCSV.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateRemediationJobsExportCSV.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`CreateRemediationJobsExportCSV.response.200.result`; object, optional) — Information about an export job.
  - example: `{"download_url":"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4","errors":null,"file_name":"findings_export_2024-02-27.csv","id":"45ce02c2-e797-4a71-98cb-937244352fd4","status":"Success","type":"finding","user_id":"e7712d506b1ee4c5ede0802815f55a75"}`
  - `id` (`CreateRemediationJobsExportCSV.response.200.result.id`; string, required) — Unique identifier for the export job.
    - format: `uuid` · example: `"45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `status` (`CreateRemediationJobsExportCSV.response.200.result.status`; string, required) — Status of an export job.
    - one of `"Pending"`, `"Success"`, `"Failure"`, `"Rescheduled"`, `"In-Progress"` · example: `"Success"`
  - `type` (`CreateRemediationJobsExportCSV.response.200.result.type`; string, required) — Type of export job.
    - one of `"finding"`, `"findingInstance"`, `"content"`, `"remediationJob"` · example: `"finding"`
  - `user_id` (`CreateRemediationJobsExportCSV.response.200.result.user_id`; string, required) — ID of the export-requesting user.
    - maxLength: `128` · example: `"e7712d506b1ee4c5ede0802815f55a75"`
  - `download_url` (`CreateRemediationJobsExportCSV.response.200.result.download_url`; string, optional, nullable) — The URL by which the successfully created export can be downloaded by the end users.
    - format: `uri` · maxLength: `1024` · example: `"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `errors` (`CreateRemediationJobsExportCSV.response.200.result.errors`; string, optional, nullable) — Contains information on errors which may have occurred during export creation.
  - `file_name` (`CreateRemediationJobsExportCSV.response.200.result.file_name`; string, optional, nullable) — The base name of the file that is/was generated by the export job.
    - maxLength: `256` · example: `"Finding_Instances_2024-02-27T04:05:26Z"`
  - `file_path` (`CreateRemediationJobsExportCSV.response.200.result.file_path`; string, optional, nullable) — The full path of the file that is stored within external storage (currently R2).
    - maxLength: `512` · example: `"/exports/finding-instances/2024/02/27/Finding_Instances_2024-02-27T04:05:26Z.csv"`

### 400

Bad Request: Invalid request parameters

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`CreateRemediationJobsExportCSV.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateRemediationJobsExportCSV.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobsExportCSV.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobsExportCSV.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobsExportCSV.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobsExportCSV.response.429.errors.source`; object, optional)
    - `pointer` (`CreateRemediationJobsExportCSV.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateRemediationJobsExportCSV.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobsExportCSV.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobsExportCSV.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobsExportCSV.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobsExportCSV.response.429.messages.source`; object, optional)
    - `pointer` (`CreateRemediationJobsExportCSV.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateRemediationJobsExportCSV.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/remediations/jobs/methods/export/index.md
