---
title: "Create a tenant structure"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a tenant structure

Path: API Reference › Zero Trust › CWS › Tenant Structures

`POST /accounts/{account_id}/cws/tenant-structures`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/tenant-structures`

Creates an empty tenant hierarchy for the selected cloud application.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-tenant-structure.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

- `application` (`cws-create-tenant-structure.application`; string, required) — Platform this structure models. Immutable after creation.
  - one of `"aws"`, `"cloudflare"`
- `name` (`cws-create-tenant-structure.name`; string, required) — Human-readable name; unique per account
  - maxLength: `100` · minLength: `1`
- `import_path` (`cws-create-tenant-structure.import_path`; string, optional) — Optional unique Rego mount path in the form tenant.<application>.<name>; application must match. Omit to leave unmounted.
  - maxLength: `255` · minLength: `1` · pattern: `^tenant\.(aws|cloudflare)\.[A-Za-z_][A-Za-z0-9_]*$`

## Example request

```json
{
  "application": "aws",
  "import_path": "string",
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws tenant-structures create \
    --application <application> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/tenant-structures \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"application":"aws","name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tenantStructure = await client.zeroTrust.cws.tenantStructures.create({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  application: 'aws',
  name: 'x',
});

console.log(tenantStructure.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tenant_structure = client.zero_trust.cws.tenant_structures.create(
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    application="aws",
    name="x",
)
print(tenant_structure.id)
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
  tenantStructure, err := client.ZeroTrust.CWS.TenantStructures.New(context.TODO(), zero_trust.CWSTenantStructureNewParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    Application: cloudflare.F(zero_trust.CWSTenantStructureNewParamsApplicationAws),
    Name: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tenantStructure.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_tenant_structure" "example_zero_trust_cws_tenant_structure" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  application = "aws"
  name = "x"
  import_path = "x"
}

# Import an existing cloudflare_zero_trust_cws_tenant_structure:
# terraform import cloudflare_zero_trust_cws_tenant_structure.example '<account_id>/<structure_id>'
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
    "application": "aws",
    "created_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "import_path": "string",
    "name": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-create-tenant-structure.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-tenant-structure.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-structure.response.201.errors.message`; string, required)
  - `details` (`cws-create-tenant-structure.response.201.errors.details`; object, optional)
    - `references` (`cws-create-tenant-structure.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-structure.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-structure.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-structure.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-structure.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-tenant-structure.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-tenant-structure.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-tenant-structure.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-structure.response.201.messages.message`; string, required)
  - `details` (`cws-create-tenant-structure.response.201.messages.details`; object, optional)
    - `references` (`cws-create-tenant-structure.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-structure.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-structure.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-structure.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-structure.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-tenant-structure.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-tenant-structure.response.201.result`; object, required)
  - `application` (`cws-create-tenant-structure.response.201.result.application`; string, required) — Platform this structure models. Immutable after creation; determines valid node kinds and identifier formats.
    - one of `"aws"`, `"cloudflare"`
  - `created_at` (`cws-create-tenant-structure.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-create-tenant-structure.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-create-tenant-structure.response.201.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `updated_at` (`cws-create-tenant-structure.response.201.result.updated_at`; string, required)
    - format: `date-time`
  - `import_path` (`cws-create-tenant-structure.response.201.result.import_path`; string, optional) — Optional unique Rego mount path in the form tenant.<application>.<name>. The application segment must match application; omitted when unmounted.
    - maxLength: `255` · minLength: `1` · pattern: `^tenant\.(aws|cloudflare)\.[A-Za-z_][A-Za-z0-9_]*$`
- `success` (`cws-create-tenant-structure.response.201.success`; boolean, required)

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

- `errors` (`cws-create-tenant-structure.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-tenant-structure.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-structure.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-tenant-structure.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-tenant-structure.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-structure.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-structure.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-structure.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-structure.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-tenant-structure.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-tenant-structure.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-tenant-structure.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-structure.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-tenant-structure.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-tenant-structure.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-structure.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-structure.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-structure.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-structure.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-tenant-structure.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-tenant-structure.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-tenant-structure.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-tenant-structure.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-tenant-structure.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-structure.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-tenant-structure.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-tenant-structure.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-structure.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-structure.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-structure.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-structure.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-tenant-structure.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-tenant-structure.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-tenant-structure.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-structure.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-tenant-structure.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-tenant-structure.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-structure.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-structure.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-structure.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-structure.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-tenant-structure.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-tenant-structure.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-tenant-structure.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/tenant-structures/methods/create/index.md
