---
title: "Create a new Rego module"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new Rego module

Path: API Reference › Zero Trust › CWS › Rego Modules

`POST /accounts/{account_id}/cws/rego-modules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/rego-modules`

Creates a library Rego module and derives its package path from the source.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-rego-module.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

- `name` (`cws-create-rego-module.name`; string, required) — Name of the Rego module (unique per account)
  - maxLength: `100` · minLength: `1`
- `rego_source` (`cws-create-rego-module.rego_source`; string, required) — Library Rego source with a package beginning with "lib." Maximum 16384 UTF-8 bytes.
  - maxLength: `16384` · minLength: `1`

## Example request

```json
{
  "name": "string",
  "rego_source": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws rego-modules create \
    --name <name> \
    --rego-source <rego-source>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/rego-modules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>","rego_source":"<rego_source>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const regoModule = await client.zeroTrust.cws.regoModules.create({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  name: 'x',
  rego_source: 'x',
});

console.log(regoModule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rego_module = client.zero_trust.cws.rego_modules.create(
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    name="x",
    rego_source="x",
)
print(rego_module.id)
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
  regoModule, err := client.ZeroTrust.CWS.RegoModules.New(context.TODO(), zero_trust.CWSRegoModuleNewParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    Name: cloudflare.F("x"),
    RegoSource: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", regoModule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_rego_module" "example_zero_trust_cws_rego_module" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  name = "x"
  rego_source = "x"
}

# Import an existing cloudflare_zero_trust_cws_rego_module:
# terraform import cloudflare_zero_trust_cws_rego_module.example '<account_id>/<rego_module_id>'
```

## Responses

### 201

Created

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
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "package_path": "string",
    "rego_source": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-create-rego-module.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.201.errors.message`; string, required)
  - `details` (`cws-create-rego-module.response.201.errors.details`; object, optional)
    - `references` (`cws-create-rego-module.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-module.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.201.messages.message`; string, required)
  - `details` (`cws-create-rego-module.response.201.messages.details`; object, optional)
    - `references` (`cws-create-rego-module.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-module.response.201.result`; object, required)
  - `created_at` (`cws-create-rego-module.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-create-rego-module.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-create-rego-module.response.201.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `package_path` (`cws-create-rego-module.response.201.result.package_path`; string, required) — Dotted path derived from rego_source. Begins with lib. and is unique per account.
    - maxLength: `1024`
  - `rego_source` (`cws-create-rego-module.response.201.result.rego_source`; string, required) — Library Rego source with a package beginning with "lib." Maximum 16384 UTF-8 bytes.
    - maxLength: `16384` · minLength: `1`
  - `updated_at` (`cws-create-rego-module.response.201.result.updated_at`; string, required)
    - format: `date-time`
- `success` (`cws-create-rego-module.response.201.success`; boolean, required)

### 503

Service Unavailable — retry the request after the indicated delay.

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

Headers:

- `Retry-After` (`cws-create-rego-module.response.503.header.Retry-After`; string, optional) — Suggested delay in seconds before retrying.

Body:

- `errors` (`cws-create-rego-module.response.503.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.503.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.503.errors.message`; string, required)
  - `details` (`cws-create-rego-module.response.503.errors.details`; object, optional)
    - `references` (`cws-create-rego-module.response.503.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.503.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.503.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.503.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.503.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.503.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-module.response.503.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.503.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.503.messages.message`; string, required)
  - `details` (`cws-create-rego-module.response.503.messages.details`; object, optional)
    - `references` (`cws-create-rego-module.response.503.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.503.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.503.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.503.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.503.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.503.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-module.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-rego-module.response.503.success`; boolean, required)
  - one of `false`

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

- `errors` (`cws-create-rego-module.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-rego-module.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-rego-module.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-module.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-rego-module.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-rego-module.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-module.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-rego-module.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-rego-module.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-rego-module.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-rego-module.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-module.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-module.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-module.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-rego-module.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-rego-module.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-module.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-module.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-module.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-module.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-module.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-module.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-rego-module.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/rego-modules/methods/create/index.md
