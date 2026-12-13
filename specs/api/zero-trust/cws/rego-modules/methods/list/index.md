---
title: "List Rego modules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Rego modules

Path: API Reference › Zero Trust › CWS › Rego Modules

`GET /accounts/{account_id}/cws/rego-modules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/rego-modules`

Returns a paginated list of library Rego modules in the account.

Accepted token permissions (at least one required): `Cloud Workload Security Write`, `Cloud Workload Security Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-list-rego-modules.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Query parameters

- `cursor` (`cws-list-rego-modules.query.cursor`; string, optional) — Pagination cursor from previous response
- `per_page` (`cws-list-rego-modules.query.per_page`; integer, optional) — Number of items per page (1-100, default 20)
  - format: `int64` · maximum: `100` · minimum: `1` · default: `20`
- `order` (`cws-list-rego-modules.query.order`; string, optional) — Field to order results by (default: created_at)
  - one of `"name"`, `"created_at"`, `"updated_at"` · default: `"created_at"`
- `direction` (`cws-list-rego-modules.query.direction`; string, optional) — Sort direction (default: asc)
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `name` (`cws-list-rego-modules.query.name`; string, optional) — Filter by Rego module name (case-insensitive substring match)
- `package_path` (`cws-list-rego-modules.query.package_path`; string, optional) — Filter by package path (case-sensitive literal substring match)

## Code samples

### cf CLI

```cf
cf zero-trust cws rego-modules list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/rego-modules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const regoModule of client.zeroTrust.cws.regoModules.list({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
})) {
  console.log(regoModule.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.cws.rego_modules.list(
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
  page, err := client.ZeroTrust.CWS.RegoModules.List(context.TODO(), zero_trust.CWSRegoModuleListParams{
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
data "cloudflare_zero_trust_cws_rego_module" "example_zero_trust_cws_rego_module" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  rego_module_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_cws_rego_modules" "example_zero_trust_cws_rego_modules" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  name = "name"
  package_path = "package_path"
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
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "name": "string",
      "package_path": "string",
      "rego_source": "string",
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

- `errors` (`cws-list-rego-modules.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-list-rego-modules.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-rego-modules.response.200.errors.message`; string, required)
  - `details` (`cws-list-rego-modules.response.200.errors.details`; object, optional)
    - `references` (`cws-list-rego-modules.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-rego-modules.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-rego-modules.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-rego-modules.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-rego-modules.response.200.errors.source`; object, optional)
    - `pointer` (`cws-list-rego-modules.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-list-rego-modules.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-list-rego-modules.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-rego-modules.response.200.messages.message`; string, required)
  - `details` (`cws-list-rego-modules.response.200.messages.details`; object, optional)
    - `references` (`cws-list-rego-modules.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-rego-modules.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-rego-modules.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-rego-modules.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-rego-modules.response.200.messages.source`; object, optional)
    - `pointer` (`cws-list-rego-modules.response.200.messages.source.pointer`; string, required)
- `result` (`cws-list-rego-modules.response.200.result`; array of object, required, nullable)
  - `created_at` (`cws-list-rego-modules.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-list-rego-modules.response.200.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-list-rego-modules.response.200.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `package_path` (`cws-list-rego-modules.response.200.result.package_path`; string, required) — Dotted path derived from rego_source. Begins with lib. and is unique per account.
    - maxLength: `1024`
  - `rego_source` (`cws-list-rego-modules.response.200.result.rego_source`; string, required) — Library Rego source with a package beginning with "lib." Maximum 16384 UTF-8 bytes.
    - maxLength: `16384` · minLength: `1`
  - `updated_at` (`cws-list-rego-modules.response.200.result.updated_at`; string, required)
    - format: `date-time`
- `result_info` (`cws-list-rego-modules.response.200.result_info`; object, required)
  - `count` (`cws-list-rego-modules.response.200.result_info.count`; integer, required)
    - format: `int64`
  - `per_page` (`cws-list-rego-modules.response.200.result_info.per_page`; integer, required)
    - format: `int64`
  - `total_count` (`cws-list-rego-modules.response.200.result_info.total_count`; integer, required)
    - format: `int64`
  - `cursor` (`cws-list-rego-modules.response.200.result_info.cursor`; string, optional)
- `success` (`cws-list-rego-modules.response.200.success`; boolean, required)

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

- `errors` (`cws-list-rego-modules.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-rego-modules.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-rego-modules.response.4XX.errors.message`; string, required)
  - `details` (`cws-list-rego-modules.response.4XX.errors.details`; object, optional)
    - `references` (`cws-list-rego-modules.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-rego-modules.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-rego-modules.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-rego-modules.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-rego-modules.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-list-rego-modules.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-rego-modules.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-rego-modules.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-rego-modules.response.4XX.messages.message`; string, required)
  - `details` (`cws-list-rego-modules.response.4XX.messages.details`; object, optional)
    - `references` (`cws-list-rego-modules.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-rego-modules.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-rego-modules.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-rego-modules.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-rego-modules.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-list-rego-modules.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-list-rego-modules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-rego-modules.response.4XX.success`; boolean, required)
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

- `errors` (`cws-list-rego-modules.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-rego-modules.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-rego-modules.response.5XX.errors.message`; string, required)
  - `details` (`cws-list-rego-modules.response.5XX.errors.details`; object, optional)
    - `references` (`cws-list-rego-modules.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-rego-modules.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-rego-modules.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-rego-modules.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-rego-modules.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-list-rego-modules.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-rego-modules.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-rego-modules.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-rego-modules.response.5XX.messages.message`; string, required)
  - `details` (`cws-list-rego-modules.response.5XX.messages.details`; object, optional)
    - `references` (`cws-list-rego-modules.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-rego-modules.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-rego-modules.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-rego-modules.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-rego-modules.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-list-rego-modules.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-list-rego-modules.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-rego-modules.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/rego-modules/methods/list/index.md
