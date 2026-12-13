---
title: "Delete a tenant structure"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a tenant structure

Path: API Reference › Zero Trust › CWS › Tenant Structures

`DELETE /accounts/{account_id}/cws/tenant-structures/{structure_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/tenant-structures/{structure_id}`

Deletes the tenant structure and all nodes in its hierarchy.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-delete-tenant-structure.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `structure_id` (`cws-delete-tenant-structure.path.structure_id`; string, required) — ID of the tenant structure to delete
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust cws tenant-structures delete <structure-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/tenant-structures/$STRUCTURE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tenantStructure = await client.zeroTrust.cws.tenantStructures.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx' },
);

console.log(tenantStructure.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tenant_structure = client.zero_trust.cws.tenant_structures.delete(
    structure_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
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
  tenantStructure, err := client.ZeroTrust.CWS.TenantStructures.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSTenantStructureDeleteParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    },
  )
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
  "result": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  },
  "success": true
}
```

- `errors` (`cws-delete-tenant-structure.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-delete-tenant-structure.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-tenant-structure.response.200.errors.message`; string, required)
  - `details` (`cws-delete-tenant-structure.response.200.errors.details`; object, optional)
    - `references` (`cws-delete-tenant-structure.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-tenant-structure.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-tenant-structure.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-delete-tenant-structure.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-tenant-structure.response.200.errors.source`; object, optional)
    - `pointer` (`cws-delete-tenant-structure.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-delete-tenant-structure.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-delete-tenant-structure.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-tenant-structure.response.200.messages.message`; string, required)
  - `details` (`cws-delete-tenant-structure.response.200.messages.details`; object, optional)
    - `references` (`cws-delete-tenant-structure.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-tenant-structure.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-tenant-structure.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-delete-tenant-structure.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-tenant-structure.response.200.messages.source`; object, optional)
    - `pointer` (`cws-delete-tenant-structure.response.200.messages.source.pointer`; string, required)
- `result` (`cws-delete-tenant-structure.response.200.result`; object, required)
  - `id` (`cws-delete-tenant-structure.response.200.result.id`; string, required)
    - format: `uuid`
- `success` (`cws-delete-tenant-structure.response.200.success`; boolean, required)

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

- `errors` (`cws-delete-tenant-structure.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-delete-tenant-structure.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-tenant-structure.response.4XX.errors.message`; string, required)
  - `details` (`cws-delete-tenant-structure.response.4XX.errors.details`; object, optional)
    - `references` (`cws-delete-tenant-structure.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-tenant-structure.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-tenant-structure.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-delete-tenant-structure.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-tenant-structure.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-delete-tenant-structure.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-delete-tenant-structure.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-delete-tenant-structure.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-tenant-structure.response.4XX.messages.message`; string, required)
  - `details` (`cws-delete-tenant-structure.response.4XX.messages.details`; object, optional)
    - `references` (`cws-delete-tenant-structure.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-tenant-structure.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-tenant-structure.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-delete-tenant-structure.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-tenant-structure.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-delete-tenant-structure.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-delete-tenant-structure.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-delete-tenant-structure.response.4XX.success`; boolean, required)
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

- `errors` (`cws-delete-tenant-structure.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-delete-tenant-structure.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-tenant-structure.response.5XX.errors.message`; string, required)
  - `details` (`cws-delete-tenant-structure.response.5XX.errors.details`; object, optional)
    - `references` (`cws-delete-tenant-structure.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-tenant-structure.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-tenant-structure.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-delete-tenant-structure.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-tenant-structure.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-delete-tenant-structure.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-delete-tenant-structure.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-delete-tenant-structure.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-tenant-structure.response.5XX.messages.message`; string, required)
  - `details` (`cws-delete-tenant-structure.response.5XX.messages.details`; object, optional)
    - `references` (`cws-delete-tenant-structure.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-tenant-structure.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-tenant-structure.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-delete-tenant-structure.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-tenant-structure.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-delete-tenant-structure.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-delete-tenant-structure.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-delete-tenant-structure.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/tenant-structures/methods/delete/index.md
