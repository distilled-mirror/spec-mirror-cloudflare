---
title: "List all export jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all export jobs

Path: API Reference › Zero Trust › CASB › Exports

`GET /accounts/{account_id}/data-security/posture/exports`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/exports`

List all export jobs for a given requestor's organization

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListExportJobs.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `page` (`ListExportJobs.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListExportJobs.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`
- `status` (`ListExportJobs.query.status`; string, optional) — Filter on export job's status
  - one of `"Pending"`, `"Success"`, `"Failure"`, `"Rescheduled"`, `"In-Progress"` · example: `"Success"`

## Code samples

### cf CLI

```cf
cf zero-trust casb exports list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/exports \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const exportListResponse of client.zeroTrust.casb.posture.exports.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(exportListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.exports.list(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.Casb.Posture.Exports.List(context.TODO(), zero_trust.CasbPostureExportListParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result_info": {
    "count": 1,
    "cursor": "eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9",
    "next": "http://example.com",
    "page": 1,
    "per_page": 20,
    "previous": "http://example.com",
    "total_count": 2000
  },
  "success": true,
  "result": [
    {
      "download_url": "https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4",
      "errors": null,
      "file_name": "findings_export_2024-02-27.csv",
      "id": "45ce02c2-e797-4a71-98cb-937244352fd4",
      "status": "Success",
      "type": "finding",
      "user_id": "e7712d506b1ee4c5ede0802815f55a75"
    }
  ]
}
```

- `errors` (`ListExportJobs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListExportJobs.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListExportJobs.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListExportJobs.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListExportJobs.response.200.errors.source`; object, optional)
    - `pointer` (`ListExportJobs.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListExportJobs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListExportJobs.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListExportJobs.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListExportJobs.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListExportJobs.response.200.messages.source`; object, optional)
    - `pointer` (`ListExportJobs.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`ListExportJobs.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`ListExportJobs.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`ListExportJobs.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`ListExportJobs.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`ListExportJobs.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ListExportJobs.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`ListExportJobs.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`ListExportJobs.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`ListExportJobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListExportJobs.response.200.result`; array of object, optional) — Array of export job objects.
  - `id` (`ListExportJobs.response.200.result.id`; string, required) — Unique identifier for the export job.
    - format: `uuid` · example: `"45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `status` (`ListExportJobs.response.200.result.status`; string, required) — Status of an export job.
    - one of `"Pending"`, `"Success"`, `"Failure"`, `"Rescheduled"`, `"In-Progress"` · example: `"Success"`
  - `type` (`ListExportJobs.response.200.result.type`; string, required) — Type of export job.
    - one of `"finding"`, `"findingInstance"`, `"content"`, `"remediationJob"` · example: `"finding"`
  - `user_id` (`ListExportJobs.response.200.result.user_id`; string, required) — ID of the export-requesting user.
    - maxLength: `128` · example: `"e7712d506b1ee4c5ede0802815f55a75"`
  - `download_url` (`ListExportJobs.response.200.result.download_url`; string, optional, nullable) — The URL by which the successfully created export can be downloaded by the end users.
    - format: `uri` · maxLength: `1024` · example: `"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `errors` (`ListExportJobs.response.200.result.errors`; string, optional, nullable) — Contains information on errors which may have occurred during export creation.
  - `file_name` (`ListExportJobs.response.200.result.file_name`; string, optional, nullable) — The base name of the file that is/was generated by the export job.
    - maxLength: `256` · example: `"Finding_Instances_2024-02-27T04:05:26Z"`
  - `file_path` (`ListExportJobs.response.200.result.file_path`; string, optional, nullable) — The full path of the file that is stored within external storage (currently R2).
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

- `Retry-After` (`ListExportJobs.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListExportJobs.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListExportJobs.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListExportJobs.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListExportJobs.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListExportJobs.response.429.errors.source`; object, optional)
    - `pointer` (`ListExportJobs.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListExportJobs.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListExportJobs.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListExportJobs.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListExportJobs.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListExportJobs.response.429.messages.source`; object, optional)
    - `pointer` (`ListExportJobs.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListExportJobs.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/exports/methods/list/index.md
