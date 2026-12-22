---
title: "List all finding types"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all finding types

Path: API Reference › Zero Trust › CASB › Finding Types

`GET /accounts/{account_id}/data-security/posture/finding_types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types`

List all available finding types with pagination support.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListFindingTypes.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `page` (`ListFindingTypes.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListFindingTypes.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`
- `vendors` (`ListFindingTypes.query.vendors`; array of string, optional) — Filter finding types by vendor. Supports multiple comma-separated values. Each value may be either the vendor enum (GOOGLE_WORKSPACE) or the friendly name returned by the read routes (Google Workspace).
- `types` (`ListFindingTypes.query.types`; array of string, optional) — Filter finding types by category type. Supports multiple comma-separated, case-insensitive values.
- `origins` (`ListFindingTypes.query.origins`; array of string, optional) — Filter finding types by origin. Supports multiple comma-separated, case-insensitive values.
- `severities` (`ListFindingTypes.query.severities`; array of string, optional) — Filter finding types by severity. Supports multiple comma-separated, case-insensitive values.
- `search` (`ListFindingTypes.query.search`; string, optional) — Filter finding types by name or ID (case-insensitive substring match).
- `quarantined` (`ListFindingTypes.query.quarantined`; boolean, optional) — When true, return only quarantined finding types; when false, return only non-quarantined finding types. Omit to return both.
- `min_updated_at` (`ListFindingTypes.query.min_updated_at`; string, optional) — Return only finding types updated at or after this RFC 3339 timestamp (inclusive).
  - format: `date-time`
- `max_updated_at` (`ListFindingTypes.query.max_updated_at`; string, optional) — Return only finding types updated at or before this RFC 3339 timestamp (inclusive).
  - format: `date-time`
- `order` (`ListFindingTypes.query.order`; string, optional) — Field to sort by (case-insensitive). Defaults to 'created'. Name and vendor sorting is case-insensitive; vendor uses friendly provider names. Ascending order: type Content then Posture; origin custom then system; severity Low, Medium, High, Critical.
  - one of `"created"`, `"updated"`, `"match_count"`, `"name"`, `"vendor"`, `"type"`, `"origin"`, `"severity"`
- `direction` (`ListFindingTypes.query.direction`; string, optional) — Sort direction for the primary field. Defaults to 'desc'. Ties are resolved by case-insensitive name, then ID, both ascending regardless of direction.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust casb finding-types list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const findingTypeListResponse of client.zeroTrust.casb.posture.findingTypes.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(findingTypeListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.finding_types.list(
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
  page, err := client.ZeroTrust.Casb.Posture.FindingTypes.List(context.TODO(), zero_trust.CasbPostureFindingTypeListParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_casb_finding_type" "example_zero_trust_casb_finding_type" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  finding_type_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_casb_finding_types" "example_zero_trust_casb_finding_types" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  direction = "asc"
  max_updated_at = "2019-12-27T18:11:19.117Z"
  min_updated_at = "2019-12-27T18:11:19.117Z"
  order = "created"
  origins = ["system"]
  quarantined = true
  search = "search"
  severities = ["high"]
  types = ["Content"]
  vendors = ["GOOGLE_WORKSPACE"]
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
      "applies_to_all_integrations": true,
      "asset_class": "GoogleWorkspaceFile",
      "asset_vendor": "string",
      "category": {
        "observation": "Issue",
        "product": "SaaS",
        "type": "Posture"
      },
      "created_at": "2024-01-15T10:30:00Z",
      "description": "This finding indicates that a file in your Slack workspace is publicly accessible.",
      "expression": "string",
      "id": "a20895dd-9c3b-43bd-a608-71c98c6c2d94",
      "integration_ids": [
        "550e8400-e29b-41d4-a716-446655440000"
      ],
      "match_count": 142,
      "name": "Slack File Publicly Accessible",
      "origin": "system",
      "quarantined": true,
      "severity": "string",
      "updated_at": "2024-01-15T10:30:00Z",
      "vendor": "Google Workspace",
      "version": 0
    }
  ]
}
```

- `errors` (`ListFindingTypes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingTypes.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingTypes.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingTypes.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingTypes.response.200.errors.source`; object, optional)
    - `pointer` (`ListFindingTypes.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindingTypes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingTypes.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingTypes.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingTypes.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingTypes.response.200.messages.source`; object, optional)
    - `pointer` (`ListFindingTypes.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`ListFindingTypes.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`ListFindingTypes.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`ListFindingTypes.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`ListFindingTypes.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`ListFindingTypes.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ListFindingTypes.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`ListFindingTypes.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`ListFindingTypes.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`ListFindingTypes.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListFindingTypes.response.200.result`; array of object, optional) — Array of finding type objects.
  - `category` (`ListFindingTypes.response.200.result.category`; object, required) — Category information for a finding.
    - example: `{"observation":"Issue","product":"SaaS","type":"Posture"}`
    - `observation` (`ListFindingTypes.response.200.result.category.observation`; string, required) — The type of the observation.
      - one of `"Issue"`, `"Insight"`, `"Activity"` · example: `"Issue"`
    - `product` (`ListFindingTypes.response.200.result.category.product`; string, required) — The product category.
      - one of `"SaaS"`, `"Cloud"` · example: `"SaaS"`
    - `type` (`ListFindingTypes.response.200.result.category.type`; string, required) — The type of the finding category.
      - one of `"Content"`, `"Posture"` · example: `"Content"`
  - `id` (`ListFindingTypes.response.200.result.id`; string, required) — The unique identifier of the finding.
    - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
  - `name` (`ListFindingTypes.response.200.result.name`; string, required) — The name of the finding.
    - example: `"Slack File Publicly Accessible"`
  - `severity` (`ListFindingTypes.response.200.result.severity`; string, required) — Default severity used when no integration-specific severity override exists.
    - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
  - `vendor` (`ListFindingTypes.response.200.result.vendor`; string, required) — The SaaS/Cloud vendor of the platform with which the finding is associated.
    - example: `"Google Workspace"`
  - `applies_to_all_integrations` (`ListFindingTypes.response.200.result.applies_to_all_integrations`; boolean, optional) — Whether this finding type applies to every current and future integration of the vendor.
  - `asset_class` (`ListFindingTypes.response.200.result.asset_class`; string, optional) — Asset class the finding type's policy evaluates.
    - example: `"GoogleWorkspaceFile"`
  - `asset_vendor` (`ListFindingTypes.response.200.result.asset_vendor`; string, optional) — Canonical vendor enum value.
    - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
  - `created_at` (`ListFindingTypes.response.200.result.created_at`; string, optional) — Timestamp when the finding type was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `description` (`ListFindingTypes.response.200.result.description`; string, optional, nullable) — Detailed description of the finding.
    - example: `"This finding indicates that a file in your Slack workspace is publicly accessible."`
  - `expression` (`ListFindingTypes.response.200.result.expression`; string, optional) — Rego expression backing this finding type. For custom finding types, generated package and import declarations are omitted. System expressions are returned unchanged.
  - `integration_ids` (`ListFindingTypes.response.200.result.integration_ids`; array of string, optional) — Integrations this finding type applies to when applies_to_all_integrations is false.
    - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
  - `match_count` (`ListFindingTypes.response.200.result.match_count`; integer, optional) — Number of currently active finding instances across the account's integrations. Zero when none have been detected.
    - format: `int64` · example: `142`
  - `origin` (`ListFindingTypes.response.200.result.origin`; string, optional) — Whether the finding type is system-managed or customer-created.
    - one of `"system"`, `"custom"`
  - `quarantined` (`ListFindingTypes.response.200.result.quarantined`; boolean, optional) — Whether evaluation of this finding type is suspended by an operator. Present only when true.
  - `updated_at` (`ListFindingTypes.response.200.result.updated_at`; string, optional) — Timestamp when the finding type was last updated.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `version` (`ListFindingTypes.response.200.result.version`; integer, optional) — Current version of the finding type. Incremented on each update.
    - format: `uint32`

### 400

Bad Request: Invalid request parameters

### 403

Forbidden: The min_updated_at and max_updated_at filters are not available in this deployment

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListFindingTypes.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingTypes.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingTypes.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingTypes.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingTypes.response.403.errors.source`; object, optional)
    - `pointer` (`ListFindingTypes.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindingTypes.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingTypes.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingTypes.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingTypes.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingTypes.response.403.messages.source`; object, optional)
    - `pointer` (`ListFindingTypes.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindingTypes.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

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

- `Retry-After` (`ListFindingTypes.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListFindingTypes.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingTypes.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingTypes.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingTypes.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingTypes.response.429.errors.source`; object, optional)
    - `pointer` (`ListFindingTypes.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindingTypes.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingTypes.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingTypes.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingTypes.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingTypes.response.429.messages.source`; object, optional)
    - `pointer` (`ListFindingTypes.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindingTypes.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/methods/list/index.md
