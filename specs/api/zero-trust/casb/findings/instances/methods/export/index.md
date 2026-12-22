---
title: "Create a finding instances export"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a finding instances export

Path: API Reference › Zero Trust › CASB › Findings › Instances

`POST /accounts/{account_id}/data-security/posture/findings/{storage_namespace_id}/instances/export`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/findings/{storage_namespace_id}/instances/export`

Creates a CSV export for Finding instances and accepts optional filters in the payload.

Identify the finding as `<integration_id>-<finding_type_id>`: join the `integration.id` and
`finding.id` of the finding (from the List posture findings response) with a hyphen.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateFindingInstancesExportCSV.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `storage_namespace_id` (`CreateFindingInstancesExportCSV.path.storage_namespace_id`; string, required) — Identifies the finding whose instances to export, in the form `<integration_id>-<finding_type_id>`. Take `integration.id` and `finding.id` from the finding in the List posture findings response and join them with a hyphen.
  - pattern: `^[\da-f]{8}-([\da-f]{4}-){3}[\da-f]{12}-[\da-f]{8}-([\da-f]{4}-){3}[\da-f]{12}$` · example: `"00000000-0000-0000-0000-000000000001-00000000-0000-0000-0000-000000000002"`

## Request body

- `archived` (`CreateFindingInstancesExportCSV.archived`; boolean, optional) — Filter for archived status.
  - example: `false`
- `max_affliction_date` (`CreateFindingInstancesExportCSV.max_affliction_date`; string, optional) — Filter to view findings that occurred on or before the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
- `min_affliction_date` (`CreateFindingInstancesExportCSV.min_affliction_date`; string, optional) — Filter to view findings that occurred on or after the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time` · example: `"2023-01-01T00:00:00Z"`
- `orders` (`CreateFindingInstancesExportCSV.orders`; array of object, optional) — Ordering specifications for the export.
  - default: `[]`
  - `direction` (`CreateFindingInstancesExportCSV.orders.direction`; string, required) — Sort direction.
    - one of `"asc"`, `"desc"` · example: `"asc"`
  - `name` (`CreateFindingInstancesExportCSV.orders.name`; string, required) — Which field to use when ordering the finding instances.
    - one of `"asset.name"`, `"affliction_date"` · example: `"asset.name"`
- `search` (`CreateFindingInstancesExportCSV.search`; string, optional) — A search term.
  - example: `"sensitive data"`

## Example request

```json
{
  "archived": false,
  "max_affliction_date": "2024-01-01T00:00:00Z",
  "min_affliction_date": "2023-01-01T00:00:00Z",
  "orders": [],
  "search": "sensitive data"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb findings instances export <finding-namespace-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/findings/$STORAGE_NAMESPACE_ID/instances/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"archived":false,"max_affliction_date":"2024-01-01T00:00:00Z","min_affliction_date":"2023-01-01T00:00:00Z","search":"sensitive data"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.casb.posture.findings.instances.export(
  '00000000-0000-0000-0000-000000000001-00000000-0000-0000-0000-000000000002',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.casb.posture.findings.instances.export(
    storage_namespace_id="00000000-0000-0000-0000-000000000001-00000000-0000-0000-0000-000000000002",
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
  response, err := client.ZeroTrust.Casb.Posture.Findings.Instances.Export(
    context.TODO(),
    "00000000-0000-0000-0000-000000000001-00000000-0000-0000-0000-000000000002",
    zero_trust.CasbPostureFindingInstanceExportParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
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

- `errors` (`CreateFindingInstancesExportCSV.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingInstancesExportCSV.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingInstancesExportCSV.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingInstancesExportCSV.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingInstancesExportCSV.response.200.errors.source`; object, optional)
    - `pointer` (`CreateFindingInstancesExportCSV.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingInstancesExportCSV.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingInstancesExportCSV.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingInstancesExportCSV.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingInstancesExportCSV.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingInstancesExportCSV.response.200.messages.source`; object, optional)
    - `pointer` (`CreateFindingInstancesExportCSV.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingInstancesExportCSV.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`CreateFindingInstancesExportCSV.response.200.result`; object, optional) — Information about an export job.
  - example: `{"download_url":"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4","errors":null,"file_name":"findings_export_2024-02-27.csv","id":"45ce02c2-e797-4a71-98cb-937244352fd4","status":"Success","type":"finding","user_id":"e7712d506b1ee4c5ede0802815f55a75"}`
  - `id` (`CreateFindingInstancesExportCSV.response.200.result.id`; string, required) — Unique identifier for the export job.
    - format: `uuid` · example: `"45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `status` (`CreateFindingInstancesExportCSV.response.200.result.status`; string, required) — Status of an export job.
    - one of `"Pending"`, `"Success"`, `"Failure"`, `"Rescheduled"`, `"In-Progress"` · example: `"Success"`
  - `type` (`CreateFindingInstancesExportCSV.response.200.result.type`; string, required) — Type of export job.
    - one of `"finding"`, `"findingInstance"`, `"content"`, `"remediationJob"` · example: `"finding"`
  - `user_id` (`CreateFindingInstancesExportCSV.response.200.result.user_id`; string, required) — ID of the export-requesting user.
    - maxLength: `128` · example: `"e7712d506b1ee4c5ede0802815f55a75"`
  - `download_url` (`CreateFindingInstancesExportCSV.response.200.result.download_url`; string, optional, nullable) — The URL by which the successfully created export can be downloaded by the end users.
    - format: `uri` · maxLength: `1024` · example: `"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `errors` (`CreateFindingInstancesExportCSV.response.200.result.errors`; string, optional, nullable) — Contains information on errors which may have occurred during export creation.
  - `file_name` (`CreateFindingInstancesExportCSV.response.200.result.file_name`; string, optional, nullable) — The base name of the file that is/was generated by the export job.
    - maxLength: `256` · example: `"Finding_Instances_2024-02-27T04:05:26Z"`
  - `file_path` (`CreateFindingInstancesExportCSV.response.200.result.file_path`; string, optional, nullable) — The full path of the file that is stored within external storage (currently R2).
    - maxLength: `512` · example: `"/exports/finding-instances/2024/02/27/Finding_Instances_2024-02-27T04:05:26Z.csv"`

### 400

Bad Request: Invalid request parameters

### 404

Not Found: Finding not found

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

- `Retry-After` (`CreateFindingInstancesExportCSV.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateFindingInstancesExportCSV.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingInstancesExportCSV.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingInstancesExportCSV.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingInstancesExportCSV.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingInstancesExportCSV.response.429.errors.source`; object, optional)
    - `pointer` (`CreateFindingInstancesExportCSV.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingInstancesExportCSV.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingInstancesExportCSV.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingInstancesExportCSV.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingInstancesExportCSV.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingInstancesExportCSV.response.429.messages.source`; object, optional)
    - `pointer` (`CreateFindingInstancesExportCSV.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingInstancesExportCSV.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/findings/instances/methods/export/index.md
