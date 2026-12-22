---
title: "List remediation types for a finding type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List remediation types for a finding type

Path: API Reference › Zero Trust › CASB › Finding Types › Remediation Types

`GET /accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}/remediation_types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}/remediation_types`

List all remediation types for a given finding type.
This endpoint supports both cursor and offset pagination.
Note that `cursor` and `page` are mutually exclusive.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetRemediationTypesForFindingType.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_type_id` (`GetRemediationTypesForFindingType.path.finding_type_id`; string, required) — A UUID string identifying the finding type.
  - format: `uuid`

## Query parameters

- `integration_id` (`GetRemediationTypesForFindingType.query.integration_id`; string, optional) — Filter by an integration ID
  - format: `uuid`
- `cursor` (`GetRemediationTypesForFindingType.query.cursor`; string, optional) — A cursor for pagination.
- `page` (`GetRemediationTypesForFindingType.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`GetRemediationTypesForFindingType.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`

## Code samples

### cf CLI

```cf
cf zero-trust casb finding-types remediation-types list \
    --finding-type-id <finding-type-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types/$FINDING_TYPE_ID/remediation_types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const remediationTypeListResponse of client.zeroTrust.casb.posture.findingTypes.remediationTypes.list(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
)) {
  console.log(remediationTypeListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.finding_types.remediation_types.list(
    finding_type_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  page, err := client.ZeroTrust.Casb.Posture.FindingTypes.RemediationTypes.List(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureFindingTypeRemediationTypeListParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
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
      "description": "Remove publicly accessible URL granting edit access",
      "display_name": "Remove Publicly Accessible URL - Edit Access",
      "finding_type_id": "6a790513-bbb5-4933-8971-76a744ec5448",
      "id": "7d736ac5-ed3b-46d5-9375-7025175ba1d9",
      "remediation_type": "Microsoft: Remove Publicly Accessible URL - Edit Access"
    }
  ]
}
```

- `errors` (`GetRemediationTypesForFindingType.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetRemediationTypesForFindingType.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetRemediationTypesForFindingType.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetRemediationTypesForFindingType.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetRemediationTypesForFindingType.response.200.errors.source`; object, optional)
    - `pointer` (`GetRemediationTypesForFindingType.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetRemediationTypesForFindingType.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetRemediationTypesForFindingType.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetRemediationTypesForFindingType.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetRemediationTypesForFindingType.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetRemediationTypesForFindingType.response.200.messages.source`; object, optional)
    - `pointer` (`GetRemediationTypesForFindingType.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`GetRemediationTypesForFindingType.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`GetRemediationTypesForFindingType.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`GetRemediationTypesForFindingType.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`GetRemediationTypesForFindingType.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`GetRemediationTypesForFindingType.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`GetRemediationTypesForFindingType.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`GetRemediationTypesForFindingType.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`GetRemediationTypesForFindingType.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`GetRemediationTypesForFindingType.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`GetRemediationTypesForFindingType.response.200.result`; array of object, optional) — Array of remediation type objects.
  - `description` (`GetRemediationTypesForFindingType.response.200.result.description`; string, required) — A description of the action(s) taken by the remediation type.
    - example: `"Remove publicly accessible URL granting edit access"`
  - `display_name` (`GetRemediationTypesForFindingType.response.200.result.display_name`; string, required) — The name of the remediation type as displayed in the cloudflare dashboard.
    - example: `"Remove Publicly Accessible URL - Edit Access"`
  - `finding_type_id` (`GetRemediationTypesForFindingType.response.200.result.finding_type_id`; string, required) — The identifier of the finding_type which this remediation type should remediate.
    - format: `uuid` · example: `"6a790513-bbb5-4933-8971-76a744ec5448"`
  - `id` (`GetRemediationTypesForFindingType.response.200.result.id`; string, required) — The identifier for the remediation type.
    - format: `uuid` · example: `"7d736ac5-ed3b-46d5-9375-7025175ba1d9"`
  - `remediation_type` (`GetRemediationTypesForFindingType.response.200.result.remediation_type`; string, required) — The name of the remediation type.
    - example: `"Microsoft: Remove Publicly Accessible URL - Edit Access"`

### 400

Bad Request: Invalid request parameters

### 404

Not Found: Finding type not found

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

- `Retry-After` (`GetRemediationTypesForFindingType.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`GetRemediationTypesForFindingType.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetRemediationTypesForFindingType.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetRemediationTypesForFindingType.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetRemediationTypesForFindingType.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetRemediationTypesForFindingType.response.429.errors.source`; object, optional)
    - `pointer` (`GetRemediationTypesForFindingType.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetRemediationTypesForFindingType.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetRemediationTypesForFindingType.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetRemediationTypesForFindingType.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetRemediationTypesForFindingType.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetRemediationTypesForFindingType.response.429.messages.source`; object, optional)
    - `pointer` (`GetRemediationTypesForFindingType.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetRemediationTypesForFindingType.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/remediation-types/methods/list/index.md
