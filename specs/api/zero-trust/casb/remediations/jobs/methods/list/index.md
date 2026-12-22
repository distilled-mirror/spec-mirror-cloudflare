---
title: "List remediation jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List remediation jobs

Path: API Reference › Zero Trust › CASB › Remediations › Jobs

`GET /accounts/{account_id}/data-security/posture/remediations/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/remediations/jobs`

List all remediation jobs tied to a specific Cloudflare Account. Note that `cursor` and `page` are mutually exclusive.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListRemediationJobs.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `cursor` (`ListRemediationJobs.query.cursor`; string, optional) — A cursor for pagination.
- `page` (`ListRemediationJobs.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListRemediationJobs.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`
- `search` (`ListRemediationJobs.query.search`; string, optional) — A search term.
- `min_updated_at` (`ListRemediationJobs.query.min_updated_at`; string, optional) — Filter to view remediations updated on or after the min updated datetime. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `max_updated_at` (`ListRemediationJobs.query.max_updated_at`; string, optional) — Filter to view remediations updated on or before the max updated datetime. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `status` (`ListRemediationJobs.query.status`; string, optional) — Filter to view remediations with the given status.
  - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
- `triggered_by_actor` (`ListRemediationJobs.query.triggered_by_actor`; array of string, optional) — Filter remediations by what kind of actor triggered them. Supports multiple comma-separated values.
  - example: `["user","account_token"]`
- `integration_id` (`ListRemediationJobs.query.integration_id`; string, optional) — Filter by an integration ID
  - format: `uuid`
- `order` (`ListRemediationJobs.query.order`; string, optional) — An optional param to sort the results by the given field.
  - one of `"created_at"`, `"affliction_date"`, `"integration_name"`, `"status"`, `"last_updated_at"`, `"asset_name"`, `"finding_type_name"`
- `direction` (`ListRemediationJobs.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust casb remediations jobs list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/remediations/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const jobListResponse of client.zeroTrust.casb.posture.remediations.jobs.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(jobListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.remediations.jobs.list(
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
  page, err := client.ZeroTrust.Casb.Posture.Remediations.Jobs.List(context.TODO(), zero_trust.CasbPostureRemediationJobListParams{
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
  "result": [
    {
      "asset": {
        "category": {
          "service": "OneDrive",
          "type": "SaaS",
          "vendor": "Google Workspace"
        },
        "external_id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
        "fields": [
          {
            "link": "https://dashboard.microsoft.com/files/details",
            "name": "File Name",
            "value": "sensitive-document.xlsx"
          }
        ],
        "id": "a1b2c3d4-5678-9abc-def0-123456789abc",
        "link": "https://dashboard.microsoft.com/files/details",
        "name": "Microsoft File Publicly Accessible"
      },
      "created_at": "2025-07-07T18:39:13.123456Z",
      "finding_id": "MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo=",
      "finding_instance_id": "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e",
      "finding_type_id": "775c5f38-efcf-4b2b-93db-8428979eb6a2",
      "finding_type_name": "Microsoft: File publicly accessible with edit access",
      "id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
      "integration_name": "Microsoft",
      "last_updated": "2025-07-07T18:39:13.123456Z",
      "remediation_type": "Remove publicly accessible edit url",
      "status": "pending",
      "triggered_by_actor": "user",
      "triggered_by_id": "0123456789abcdef0123456789abcdef",
      "triggered_by_user": "user@example.com"
    }
  ],
  "result_info": {
    "count": 2,
    "cursor": "next_cursor_value",
    "page": 1,
    "per_page": 10,
    "total_count": 2
  },
  "success": true
}
```

- `errors` (`ListRemediationJobs.response.200.errors`; array of object, required) — Array of error messages.
  - example: `[]`
- `messages` (`ListRemediationJobs.response.200.messages`; array of object, required) — Array of informational messages.
  - example: `[]`
- `result` (`ListRemediationJobs.response.200.result`; array of object, required) — Array of remediation job objects.
  - `asset` (`ListRemediationJobs.response.200.result.asset`; object, required) — Asset information for a remediation job.
    - `category` (`ListRemediationJobs.response.200.result.asset.category`; object, required) — Category information for a remediation job asset.
      - `service` (`ListRemediationJobs.response.200.result.asset.category.service`; string, required) — Specific service within the vendor.
        - example: `"OneDrive"`
      - `type` (`ListRemediationJobs.response.200.result.asset.category.type`; string, required) — Asset type.
        - example: `"SaaS"`
      - `vendor` (`ListRemediationJobs.response.200.result.asset.category.vendor`; string, required) — Display names for vendor types.
        - one of `"AWS"`, `"Anthropic"`, `"Bitbucket"`, `"Box"`, `"Confluence"`, `"Dropbox"`, `"GitHub"`, `"Google Cloud Platform"`, `"Google Workspace"`, `"Jira"`, `"Microsoft"`, `"Microsoft Internal"`, `"OpenAI"`, `"Slack"`, `"Salesforce"`, `"ServiceNow"`, `"Zoom"` · example: `"Google Workspace"`
    - `external_id` (`ListRemediationJobs.response.200.result.asset.external_id`; string, required) — External identifier from the source system.
      - example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
    - `fields` (`ListRemediationJobs.response.200.result.asset.fields`; array of object, required) — Additional fields associated with the asset.
      - `name` (`ListRemediationJobs.response.200.result.asset.fields.name`; string, required) — Field name.
        - example: `"File Name"`
      - `value` (`ListRemediationJobs.response.200.result.asset.fields.value`; one of, required) — Field value (can be string, number, or boolean).
        - example: `"sensitive-document.xlsx"`
        - one of the following: `string`, `number`, `boolean`
      - `link` (`ListRemediationJobs.response.200.result.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
        - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
    - `id` (`ListRemediationJobs.response.200.result.asset.id`; string, required) — Unique identifier for the asset.
      - format: `uuid` · example: `"a1b2c3d4-5678-9abc-def0-123456789abc"`
    - `name` (`ListRemediationJobs.response.200.result.asset.name`; string, required) — Human-readable name of the asset.
      - example: `"Microsoft File Publicly Accessible"`
    - `link` (`ListRemediationJobs.response.200.result.asset.link`; string, optional, nullable) — Direct link to the asset.
      - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
  - `created_at` (`ListRemediationJobs.response.200.result.created_at`; string, required) — When the remediation job was created.
    - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
  - `finding_id` (`ListRemediationJobs.response.200.result.finding_id`; string, required) — Encoded finding ID.
    - example: `"MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo="`
  - `finding_instance_id` (`ListRemediationJobs.response.200.result.finding_instance_id`; string, required) — ID of the finding instance being remediated.
    - format: `uuid` · example: `"3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"`
  - `finding_type_id` (`ListRemediationJobs.response.200.result.finding_type_id`; string, required) — ID of the finding type.
    - format: `uuid` · example: `"775c5f38-efcf-4b2b-93db-8428979eb6a2"`
  - `finding_type_name` (`ListRemediationJobs.response.200.result.finding_type_name`; string, required) — Name of the finding type.
    - example: `"Microsoft: File publicly accessible with edit access"`
  - `id` (`ListRemediationJobs.response.200.result.id`; string, required) — Unique identifier for the remediation job.
    - format: `uuid` · example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
  - `integration_name` (`ListRemediationJobs.response.200.result.integration_name`; string, required) — Name of the integration.
    - example: `"Microsoft"`
  - `last_updated` (`ListRemediationJobs.response.200.result.last_updated`; string, required) — When the remediation job was last updated.
    - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
  - `remediation_type` (`ListRemediationJobs.response.200.result.remediation_type`; string, required) — Type of remediation being performed.
    - example: `"Remove publicly accessible edit url"`
  - `status` (`ListRemediationJobs.response.200.result.status`; string, required) — Status of a remediation job.
    - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
  - `triggered_by_user` (`ListRemediationJobs.response.200.result.triggered_by_user`; string, required) — Email of the user who triggered the remediation. For account-token actors this is the literal "Account API Token"; for policy actors this is empty.
    - example: `"user@example.com"`
  - `triggered_by_actor` (`ListRemediationJobs.response.200.result.triggered_by_actor`; string, optional, nullable) — Type of actor that triggered the remediation job. Null on legacy rows created before this column was populated.
    - one of `"user"`, `"account_token"`, `null` · example: `"user"`
  - `triggered_by_id` (`ListRemediationJobs.response.200.result.triggered_by_id`; string, optional, nullable) — ID of the actor that triggered the job. Meaning depends on triggered_by_actor. Null on legacy rows.
    - example: `"0123456789abcdef0123456789abcdef"`
- `result_info` (`ListRemediationJobs.response.200.result_info`; object, required)
  - `count` (`ListRemediationJobs.response.200.result_info.count`; integer, optional) — Number of results on current page.
    - example: `2`
  - `cursor` (`ListRemediationJobs.response.200.result_info.cursor`; string, optional, nullable) — Cursor for pagination.
    - example: `"next_cursor_value"`
  - `page` (`ListRemediationJobs.response.200.result_info.page`; integer, optional) — Current page number.
    - example: `1`
  - `per_page` (`ListRemediationJobs.response.200.result_info.per_page`; integer, optional) — Number of results per page.
    - example: `10`
  - `total_count` (`ListRemediationJobs.response.200.result_info.total_count`; integer, optional) — Total number of results.
    - example: `2`
- `success` (`ListRemediationJobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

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

- `Retry-After` (`ListRemediationJobs.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListRemediationJobs.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListRemediationJobs.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListRemediationJobs.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListRemediationJobs.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListRemediationJobs.response.429.errors.source`; object, optional)
    - `pointer` (`ListRemediationJobs.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListRemediationJobs.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListRemediationJobs.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListRemediationJobs.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListRemediationJobs.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListRemediationJobs.response.429.messages.source`; object, optional)
    - `pointer` (`ListRemediationJobs.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListRemediationJobs.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/remediations/jobs/methods/list/index.md
