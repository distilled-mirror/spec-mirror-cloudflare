---
title: "Create a content export"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a content export

Path: API Reference › Zero Trust › CASB › Content

`POST /accounts/{account_id}/data-security/posture/content/export`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/content/export`

Creates a CSV export for content and accepts optional filters in the payload.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateContentExport.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

- `dlp_profile_information` (`CreateContentExport.dlp_profile_information`; array of object, required) — DLP profile metadata for the export.
  - `entries` (`CreateContentExport.dlp_profile_information.entries`; array of object, required) — Entries contained within this DLP profile.
    - `id` (`CreateContentExport.dlp_profile_information.entries.id`; string, required) — Unique identifier for the DLP profile entry.
      - format: `uuid` · example: `"55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1"`
    - `name` (`CreateContentExport.dlp_profile_information.entries.name`; string, required) — Name of the DLP profile entry.
      - example: `"Credit Card Numbers"`
    - `profile_id` (`CreateContentExport.dlp_profile_information.entries.profile_id`; string, required) — ID of the parent DLP profile.
      - format: `uuid` · example: `"e91a2360-da51-4fdf-9711-bcdecd462614"`
  - `id` (`CreateContentExport.dlp_profile_information.id`; string, required) — Unique identifier for the DLP profile.
    - format: `uuid` · example: `"e91a2360-da51-4fdf-9711-bcdecd462614"`
  - `name` (`CreateContentExport.dlp_profile_information.name`; string, required) — Name of the DLP profile.
    - example: `"Financial Information"`
- `dlp_profile_id` (`CreateContentExport.dlp_profile_id`; array of string, optional) — Filter by DLP profile IDs.
  - format: `uuid` · example: `["e91a2360-da51-4fdf-9711-bcdecd462614"]`
- `integration_id` (`CreateContentExport.integration_id`; array of string, optional) — Filter by integration IDs.
  - format: `uuid` · example: `["c416bc38-75dc-425f-ae25-c37b5df5c37f"]`
- `max_affliction_date` (`CreateContentExport.max_affliction_date`; string, optional) — Filter to view content flagged on or before this date.
  - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
- `min_affliction_date` (`CreateContentExport.min_affliction_date`; string, optional) — Filter to view content flagged on or after this date.
  - format: `date-time` · example: `"2023-01-01T00:00:00Z"`
- `orders` (`CreateContentExport.orders`; array of object, optional) — Ordering specifications for the export.
  - `direction` (`CreateContentExport.orders.direction`; string, required) — Sort direction.
    - one of `"asc"`, `"desc"` · example: `"asc"`
  - `name` (`CreateContentExport.orders.name`; string, required) — Content-specific field names for ordering.
    - one of `"asset_name"`, `"dlp_profile_count"`, `"integration_name"`, `"latest_affliction_date"` · example: `"asset_name"`
- `search` (`CreateContentExport.search`; string, optional) — Search term to filter content.
  - example: `"sensitive"`
- `vendors` (`CreateContentExport.vendors`; array of string, optional) — Filter by vendor types.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `["GOOGLE_WORKSPACE"]`

## Example request

```json
{
  "dlp_profile_id": [
    "e91a2360-da51-4fdf-9711-bcdecd462614"
  ],
  "dlp_profile_information": [
    {
      "entries": [
        {
          "id": "55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1",
          "name": "Credit Card Numbers",
          "profile_id": "e91a2360-da51-4fdf-9711-bcdecd462614"
        }
      ],
      "id": "e91a2360-da51-4fdf-9711-bcdecd462614",
      "name": "Financial Information"
    }
  ],
  "integration_id": [
    "c416bc38-75dc-425f-ae25-c37b5df5c37f"
  ],
  "max_affliction_date": "2024-01-01T00:00:00Z",
  "min_affliction_date": "2023-01-01T00:00:00Z",
  "orders": [
    {
      "direction": "asc",
      "name": "asset_name"
    }
  ],
  "search": "sensitive",
  "vendors": [
    "GOOGLE_WORKSPACE"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb content export \
    --dlp-profile-information <dlp-profile-information>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/content/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"dlp_profile_information":[{"entries":[{"id":"55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1","name":"Credit Card Numbers","profile_id":"e91a2360-da51-4fdf-9711-bcdecd462614"}],"id":"e91a2360-da51-4fdf-9711-bcdecd462614","name":"Financial Information"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.casb.posture.content.export({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
  dlp_profile_information: [
    {
      id: 'e91a2360-da51-4fdf-9711-bcdecd462614',
      entries: [
        {
          id: '55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1',
          name: 'Credit Card Numbers',
          profile_id: 'e91a2360-da51-4fdf-9711-bcdecd462614',
        },
      ],
      name: 'Financial Information',
    },
  ],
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
response = client.zero_trust.casb.posture.content.export(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    dlp_profile_information=[{
        "id": "e91a2360-da51-4fdf-9711-bcdecd462614",
        "entries": [{
            "id": "55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1",
            "name": "Credit Card Numbers",
            "profile_id": "e91a2360-da51-4fdf-9711-bcdecd462614",
        }],
        "name": "Financial Information",
    }],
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
  response, err := client.ZeroTrust.Casb.Posture.Content.Export(context.TODO(), zero_trust.CasbPostureContentExportParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    DLPProfileInformation: cloudflare.F([]zero_trust.CasbPostureContentExportParamsDLPProfileInformation{zero_trust.CasbPostureContentExportParamsDLPProfileInformation{
      ID: cloudflare.F("e91a2360-da51-4fdf-9711-bcdecd462614"),
      Entries: cloudflare.F([]zero_trust.CasbPostureContentExportParamsDLPProfileInformationEntry{zero_trust.CasbPostureContentExportParamsDLPProfileInformationEntry{
        ID: cloudflare.F("55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1"),
        Name: cloudflare.F("Credit Card Numbers"),
        ProfileID: cloudflare.F("e91a2360-da51-4fdf-9711-bcdecd462614"),
      }}),
      Name: cloudflare.F("Financial Information"),
    }}),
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

- `errors` (`CreateContentExport.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateContentExport.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateContentExport.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateContentExport.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateContentExport.response.200.errors.source`; object, optional)
    - `pointer` (`CreateContentExport.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateContentExport.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateContentExport.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateContentExport.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateContentExport.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateContentExport.response.200.messages.source`; object, optional)
    - `pointer` (`CreateContentExport.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateContentExport.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`CreateContentExport.response.200.result`; object, optional) — Information about an export job.
  - example: `{"download_url":"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4","errors":null,"file_name":"findings_export_2024-02-27.csv","id":"45ce02c2-e797-4a71-98cb-937244352fd4","status":"Success","type":"finding","user_id":"e7712d506b1ee4c5ede0802815f55a75"}`
  - `id` (`CreateContentExport.response.200.result.id`; string, required) — Unique identifier for the export job.
    - format: `uuid` · example: `"45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `status` (`CreateContentExport.response.200.result.status`; string, required) — Status of an export job.
    - one of `"Pending"`, `"Success"`, `"Failure"`, `"Rescheduled"`, `"In-Progress"` · example: `"Success"`
  - `type` (`CreateContentExport.response.200.result.type`; string, required) — Type of export job.
    - one of `"finding"`, `"findingInstance"`, `"content"`, `"remediationJob"` · example: `"finding"`
  - `user_id` (`CreateContentExport.response.200.result.user_id`; string, required) — ID of the export-requesting user.
    - maxLength: `128` · example: `"e7712d506b1ee4c5ede0802815f55a75"`
  - `download_url` (`CreateContentExport.response.200.result.download_url`; string, optional, nullable) — The URL by which the successfully created export can be downloaded by the end users.
    - format: `uri` · maxLength: `1024` · example: `"https://example.com/45ce02c2-e797-4a71-98cb-937244352fd4"`
  - `errors` (`CreateContentExport.response.200.result.errors`; string, optional, nullable) — Contains information on errors which may have occurred during export creation.
  - `file_name` (`CreateContentExport.response.200.result.file_name`; string, optional, nullable) — The base name of the file that is/was generated by the export job.
    - maxLength: `256` · example: `"Finding_Instances_2024-02-27T04:05:26Z"`
  - `file_path` (`CreateContentExport.response.200.result.file_path`; string, optional, nullable) — The full path of the file that is stored within external storage (currently R2).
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

- `Retry-After` (`CreateContentExport.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateContentExport.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateContentExport.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateContentExport.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateContentExport.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateContentExport.response.429.errors.source`; object, optional)
    - `pointer` (`CreateContentExport.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateContentExport.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateContentExport.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateContentExport.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateContentExport.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateContentExport.response.429.messages.source`; object, optional)
    - `pointer` (`CreateContentExport.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateContentExport.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/content/methods/export/index.md
