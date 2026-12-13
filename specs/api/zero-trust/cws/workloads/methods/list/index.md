---
title: "List workloads"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List workloads

Path: API Reference › Zero Trust › CWS › Workloads

`GET /accounts/{account_id}/cws/workloads`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/workloads`

Returns a paginated list of workloads in the account.

Accepted token permissions (at least one required): `Cloud Workload Security Write`, `Cloud Workload Security Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-list-workloads.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Query parameters

- `cursor` (`cws-list-workloads.query.cursor`; string, optional) — Pagination cursor from previous response
- `per_page` (`cws-list-workloads.query.per_page`; integer, optional) — Number of items per page (1-100, default 20)
  - format: `int64` · maximum: `100` · minimum: `1` · default: `20`
- `order` (`cws-list-workloads.query.order`; string, optional) — Field to order results by (default: created_at)
  - one of `"name"`, `"created_at"`, `"updated_at"` · default: `"created_at"`
- `direction` (`cws-list-workloads.query.direction`; string, optional) — Sort direction (default: asc)
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `name` (`cws-list-workloads.query.name`; string, optional) — Filter by workload name (case-insensitive substring match)
- `policy_set_id` (`cws-list-workloads.query.policy_set_id`; string, optional) — Filter to workloads attached to this policy set
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust cws workloads list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/workloads \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const workload of client.zeroTrust.cws.workloads.list({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
})) {
  console.log(workload.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.cws.workloads.list(
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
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
  page, err := client.ZeroTrust.CWS.Workloads.List(context.TODO(), zero_trust.CWSWorkloadListParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_cws_workload" "example_zero_trust_cws_workload" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  workload_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_cws_workloads" "example_zero_trust_cws_workloads" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  name = "name"
  policy_set_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "description": "string",
      "filter": "string",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "name": "string",
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string",
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`cws-list-workloads.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-list-workloads.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-workloads.response.200.errors.message`; string, required)
  - `details` (`cws-list-workloads.response.200.errors.details`; object, optional)
    - `references` (`cws-list-workloads.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-workloads.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-workloads.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-workloads.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-workloads.response.200.errors.source`; object, optional)
    - `pointer` (`cws-list-workloads.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-list-workloads.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-list-workloads.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-workloads.response.200.messages.message`; string, required)
  - `details` (`cws-list-workloads.response.200.messages.details`; object, optional)
    - `references` (`cws-list-workloads.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-workloads.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-workloads.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-workloads.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-workloads.response.200.messages.source`; object, optional)
    - `pointer` (`cws-list-workloads.response.200.messages.source.pointer`; string, required)
- `result` (`cws-list-workloads.response.200.result`; array of object, required, nullable)
  - `created_at` (`cws-list-workloads.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `filter` (`cws-list-workloads.response.200.result.filter`; string, required) — Filter expression selecting the requests this workload matches. Maximum 4096 UTF-8 bytes.
    - maxLength: `4096` · minLength: `1`
  - `id` (`cws-list-workloads.response.200.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-list-workloads.response.200.result.name`; string, required) — Human-readable handle; unique per account.
    - maxLength: `100` · minLength: `1`
  - `tags` (`cws-list-workloads.response.200.result.tags`; map of string, required) — Tags attached to this workload
  - `updated_at` (`cws-list-workloads.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`cws-list-workloads.response.200.result.description`; string, optional) — Optional free-form description.
    - maxLength: `1024`
- `result_info` (`cws-list-workloads.response.200.result_info`; object, required)
  - `count` (`cws-list-workloads.response.200.result_info.count`; integer, required)
    - format: `int64`
  - `per_page` (`cws-list-workloads.response.200.result_info.per_page`; integer, required)
    - format: `int64`
  - `total_count` (`cws-list-workloads.response.200.result_info.total_count`; integer, required)
    - format: `int64`
  - `cursor` (`cws-list-workloads.response.200.result_info.cursor`; string, optional)
- `success` (`cws-list-workloads.response.200.success`; boolean, required)

### 4XX

Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`cws-list-workloads.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-workloads.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-workloads.response.4XX.errors.message`; string, required)
  - `details` (`cws-list-workloads.response.4XX.errors.details`; object, optional)
    - `references` (`cws-list-workloads.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-workloads.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-workloads.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-workloads.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-workloads.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-list-workloads.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-workloads.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-workloads.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-workloads.response.4XX.messages.message`; string, required)
  - `details` (`cws-list-workloads.response.4XX.messages.details`; object, optional)
    - `references` (`cws-list-workloads.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-workloads.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-workloads.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-workloads.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-workloads.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-list-workloads.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-list-workloads.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-workloads.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`cws-list-workloads.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-workloads.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-workloads.response.5XX.errors.message`; string, required)
  - `details` (`cws-list-workloads.response.5XX.errors.details`; object, optional)
    - `references` (`cws-list-workloads.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-workloads.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-workloads.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-workloads.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-workloads.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-list-workloads.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-workloads.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-workloads.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-workloads.response.5XX.messages.message`; string, required)
  - `details` (`cws-list-workloads.response.5XX.messages.details`; object, optional)
    - `references` (`cws-list-workloads.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-workloads.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-workloads.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-workloads.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-workloads.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-list-workloads.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-list-workloads.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-workloads.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/workloads/methods/list/index.md
