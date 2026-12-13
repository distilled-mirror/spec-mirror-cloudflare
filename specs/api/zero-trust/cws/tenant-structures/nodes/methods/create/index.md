---
title: "Add a node to a tenant structure"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a node to a tenant structure

Path: API Reference › Zero Trust › CWS › Tenant Structures › Nodes

`POST /accounts/{account_id}/cws/tenant-structures/{structure_id}/nodes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/tenant-structures/{structure_id}/nodes`

Adds a validated cloud-native node to the tenant hierarchy.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-tenant-node.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `structure_id` (`cws-create-tenant-node.path.structure_id`; string, required) — ID of the parent tenant structure
  - format: `uuid`

## Request body

_Required._

- `native_id` (`cws-create-tenant-node.native_id`; string, required) — Cloud-native identifier of this node, unique within the structure; the parent-reference target. Shape depends on the structure's application. Immutable after create.
  - maxLength: `255` · minLength: `1`
- `node_kind` (`cws-create-tenant-node.node_kind`; string, required) — Position in the tree. Legal values depend on the structure's application (aws: root/ou/account; cloudflare: org/account/zone). At most one root per structure. Immutable after create.
  - maxLength: `64` · minLength: `1`
- `name` (`cws-create-tenant-node.name`; string, optional) — Display name (e.g. an OU or account name), mutable. Optional; empty by default.
  - maxLength: `100`
- `parent` (`cws-create-tenant-node.parent`; string, optional) — Native ID of this node's parent. Required for non-root nodes and omitted for the root. The parent must be in the same structure and able to contain this node kind.
  - maxLength: `255`

## Example request

```json
{
  "name": "string",
  "native_id": "string",
  "node_kind": "string",
  "parent": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws tenant-structures nodes create <structure-id> \
    --native-id <native-id> \
    --node-kind <node-kind>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/tenant-structures/$STRUCTURE_ID/nodes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"native_id":"<native_id>","node_kind":"<node_kind>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tenantStructureNode = await client.zeroTrust.cws.tenantStructures.nodes.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    native_id: 'x',
    node_kind: 'x',
  },
);

console.log(tenantStructureNode.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tenant_structure_node = client.zero_trust.cws.tenant_structures.nodes.create(
    structure_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    native_id="x",
    node_kind="x",
)
print(tenant_structure_node.id)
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
  tenantStructureNode, err := client.ZeroTrust.CWS.TenantStructures.Nodes.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSTenantStructureNodeNewParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
      NativeID: cloudflare.F("x"),
      NodeKind: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tenantStructureNode.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_tenant_structure_node" "example_zero_trust_cws_tenant_structure_node" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  structure_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  native_id = "x"
  node_kind = "x"
  name = "name"
  parent = "parent"
}

# Import an existing cloudflare_zero_trust_cws_tenant_structure_node:
# terraform import cloudflare_zero_trust_cws_tenant_structure_node.example '<account_id>/<structure_id>/<node_id>'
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
    "native_id": "string",
    "node_kind": "string",
    "parent": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-create-tenant-node.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-tenant-node.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-node.response.201.errors.message`; string, required)
  - `details` (`cws-create-tenant-node.response.201.errors.details`; object, optional)
    - `references` (`cws-create-tenant-node.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-node.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-node.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-node.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-node.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-tenant-node.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-tenant-node.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-tenant-node.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-node.response.201.messages.message`; string, required)
  - `details` (`cws-create-tenant-node.response.201.messages.details`; object, optional)
    - `references` (`cws-create-tenant-node.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-node.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-node.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-node.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-node.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-tenant-node.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-tenant-node.response.201.result`; object, required)
  - `created_at` (`cws-create-tenant-node.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-create-tenant-node.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `native_id` (`cws-create-tenant-node.response.201.result.native_id`; string, required) — Cloud-native identifier of this node, unique within the structure; the parent-reference target. Shape depends on the structure's application. Immutable after create.
    - maxLength: `255` · minLength: `1`
  - `node_kind` (`cws-create-tenant-node.response.201.result.node_kind`; string, required) — Position in the tree. Legal values depend on the structure's application (aws: root/ou/account; cloudflare: org/account/zone). At most one root per structure. Immutable after create.
    - maxLength: `64` · minLength: `1`
  - `updated_at` (`cws-create-tenant-node.response.201.result.updated_at`; string, required)
    - format: `date-time`
  - `name` (`cws-create-tenant-node.response.201.result.name`; string, optional) — Display name (e.g. an OU or account name), mutable. Optional; empty by default.
    - maxLength: `100`
  - `parent` (`cws-create-tenant-node.response.201.result.parent`; string, optional) — Native ID of this node's parent. Required for non-root nodes and omitted for the root. The parent must be in the same structure and able to contain this node kind.
    - maxLength: `255`
- `success` (`cws-create-tenant-node.response.201.success`; boolean, required)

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

- `errors` (`cws-create-tenant-node.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-tenant-node.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-node.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-tenant-node.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-tenant-node.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-node.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-node.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-node.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-node.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-tenant-node.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-tenant-node.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-tenant-node.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-node.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-tenant-node.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-tenant-node.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-node.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-node.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-node.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-node.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-tenant-node.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-tenant-node.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-tenant-node.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-tenant-node.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-tenant-node.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-node.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-tenant-node.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-tenant-node.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-node.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-node.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-node.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-node.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-tenant-node.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-tenant-node.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-tenant-node.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-tenant-node.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-tenant-node.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-tenant-node.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-tenant-node.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-tenant-node.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-tenant-node.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-tenant-node.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-tenant-node.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-tenant-node.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-tenant-node.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/tenant-structures/nodes/methods/create/index.md
