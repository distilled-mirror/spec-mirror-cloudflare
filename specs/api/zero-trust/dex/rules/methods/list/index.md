---
title: "List DEX Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DEX Rules

Path: API Reference › Zero Trust › DEX › Rules

`GET /accounts/{account_id}/dex/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/rules`

List DEX Rules.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`list-dex-rules.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `page` (`list-dex-rules.query.page`; number, required) — Page number of paginated results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`list-dex-rules.query.per_page`; number, required) — Number of results per page.
  - maximum: `50` · minimum: `1` · example: `10`
- `sort_order` (`list-dex-rules.query.sort_order`; string, optional) — Sort direction for sort_by property.
  - one of `"ASC"`, `"DESC"` · default: `"ASC"`
- `sort_by` (`list-dex-rules.query.sort_by`; string, optional) — Which property to sort results by.
  - one of `"name"`, `"created_at"`, `"updated_at"` · default: `"name"`
- `name` (`list-dex-rules.query.name`; string, optional) — Filter results by rule name.

## Code samples

### cf CLI

```cf
cf zero-trust dex rules list \
    --page <page> \
    --per-page <per-page>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "page=$PAGE" \
    --url-query "per_page=$PER_PAGE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ruleListResponse of client.zeroTrust.dex.rules.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  page: 1,
  per_page: 10,
})) {
  console.log(ruleListResponse.rules);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.rules.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
    page=1,
    per_page=10,
)
page = page.result.items[0]
print(page.rules)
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
  page, err := client.ZeroTrust.DEX.Rules.List(context.TODO(), zero_trust.DEXRuleListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    Page: cloudflare.F(1.000000),
    PerPage: cloudflare.F(10.000000),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_dex_rules" "example_zero_trust_dex_rules" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
  name = "name"
}
```

## Responses

### 200

Success response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "rules": [
      {
        "created_at": "2023-07-16 15:00:00+00",
        "description": "string",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "match": "string",
        "name": "string",
        "targeted_tests": [
          {
            "data": {
              "host": "https://dash.cloudflare.com",
              "kind": "http",
              "method": "GET"
            },
            "enabled": true,
            "name": "string",
            "test_id": "string"
          }
        ],
        "updated_at": "2023-07-16 15:00:00+00"
      }
    ]
  }
}
```

- `errors` (`list-dex-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-dex-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-dex-rules.response.200.errors.message`; string, required)
  - `documentation_url` (`list-dex-rules.response.200.errors.documentation_url`; string, optional)
  - `source` (`list-dex-rules.response.200.errors.source`; object, optional)
    - `pointer` (`list-dex-rules.response.200.errors.source.pointer`; string, optional)
- `messages` (`list-dex-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-dex-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-dex-rules.response.200.messages.message`; string, required)
  - `documentation_url` (`list-dex-rules.response.200.messages.documentation_url`; string, optional)
  - `source` (`list-dex-rules.response.200.messages.source`; object, optional)
    - `pointer` (`list-dex-rules.response.200.messages.source.pointer`; string, optional)
- `success` (`list-dex-rules.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`list-dex-rules.response.200.result_info`; object, optional)
  - `count` (`list-dex-rules.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`list-dex-rules.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`list-dex-rules.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`list-dex-rules.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`list-dex-rules.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`list-dex-rules.response.200.result`; object, optional)
  - `rules` (`list-dex-rules.response.200.result.rules`; array of object, optional)
    - `created_at` (`list-dex-rules.response.200.result.rules.created_at`; string, required)
      - example: `"2023-07-16 15:00:00+00"`
    - `id` (`list-dex-rules.response.200.result.rules.id`; string, required) — API Resource UUID tag.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `match` (`list-dex-rules.response.200.result.rules.match`; string, required)
    - `name` (`list-dex-rules.response.200.result.rules.name`; string, required)
    - `description` (`list-dex-rules.response.200.result.rules.description`; string, optional)
    - `targeted_tests` (`list-dex-rules.response.200.result.rules.targeted_tests`; array of object, optional)
      - `data` (`list-dex-rules.response.200.result.rules.targeted_tests.data`; object, required) — The configuration object which contains the details for the WARP client to conduct the test.
        - example: `{"host":"https://dash.cloudflare.com","kind":"http","method":"GET"}`
        - `host` (`list-dex-rules.response.200.result.rules.targeted_tests.data.host`; string, required) — The desired endpoint to test.
          - example: `"https://dash.cloudflare.com"`
        - `kind` (`list-dex-rules.response.200.result.rules.targeted_tests.data.kind`; string, required) — The type of test.
          - one of `"http"`, `"traceroute"` · example: `"http"`
        - `method` (`list-dex-rules.response.200.result.rules.targeted_tests.data.method`; string, optional) — The HTTP request method type.
          - one of `"GET"` · example: `"GET"`
      - `enabled` (`list-dex-rules.response.200.result.rules.targeted_tests.enabled`; boolean, required)
      - `name` (`list-dex-rules.response.200.result.rules.targeted_tests.name`; string, required)
      - `test_id` (`list-dex-rules.response.200.result.rules.targeted_tests.test_id`; string, required)
    - `updated_at` (`list-dex-rules.response.200.result.rules.updated_at`; string, optional)
      - example: `"2023-07-16 15:00:00+00"`

### 4XX

List DEX Rules failure response.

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

- `errors` (`list-dex-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`list-dex-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`list-dex-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`list-dex-rules.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/rules/methods/list/index.md
