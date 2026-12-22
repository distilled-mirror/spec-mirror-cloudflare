---
title: "Apply a batch of tenant node mutations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Apply a batch of tenant node mutations

Path: API Reference › Zero Trust › CWS › Tenant Structures › Nodes

`POST /accounts/{account_id}/cws/tenant-structures/{structure_id}/nodes/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/tenant-structures/{structure_id}/nodes/batch`

Atomically validates and applies 1 to 500 unordered node operations. Creates may reference new parents but cannot reuse a native_id deleted in the same batch. Maximum body size: 1 MiB.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-batch-tenant-nodes.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `structure_id` (`cws-batch-tenant-nodes.path.structure_id`; string, required) — ID of the parent tenant structure
  - format: `uuid`

## Request body

_Required._

- `creates` (`cws-batch-tenant-nodes.creates`; array of object, required) — Nodes to create; parents may be created elsewhere in this request
  - `native_id` (`cws-batch-tenant-nodes.creates.native_id`; string, required) — Cloud-native identifier of this node, unique within the structure; the parent-reference target. Shape depends on the structure's application. Immutable after create.
    - maxLength: `255` · minLength: `1`
  - `node_kind` (`cws-batch-tenant-nodes.creates.node_kind`; string, required) — Position in the tree. Legal values depend on the structure's application (aws: root/ou/account; cloudflare: org/account/zone). At most one root per structure. Immutable after create.
    - maxLength: `64` · minLength: `1`
  - `name` (`cws-batch-tenant-nodes.creates.name`; string, optional) — Display name (e.g. an OU or account name), mutable. Optional; empty by default.
    - maxLength: `100`
  - `parent` (`cws-batch-tenant-nodes.creates.parent`; string, optional) — Native ID of this node's parent. Required for non-root nodes and omitted for the root. The parent must be in the same structure and able to contain this node kind.
    - maxLength: `255`
- `deletes` (`cws-batch-tenant-nodes.deletes`; array of object, required) — Nodes to delete; every descendant that will not be reparented must also be deleted
  - `id` (`cws-batch-tenant-nodes.deletes.id`; string, required) — ID of the node to delete
    - format: `uuid`
- `updates` (`cws-batch-tenant-nodes.updates`; array of object, required) — Nodes whose mutable fields should be fully replaced
  - `id` (`cws-batch-tenant-nodes.updates.id`; string, required) — ID of the node to update
    - format: `uuid`
  - `name` (`cws-batch-tenant-nodes.updates.name`; string, optional) — Full replacement display name
    - maxLength: `100`
  - `parent` (`cws-batch-tenant-nodes.updates.parent`; string, optional) — Full replacement parent native ID; omit for the root
    - maxLength: `255`

## Example request

```json
{
  "creates": [
    {
      "name": "string",
      "native_id": "string",
      "node_kind": "string",
      "parent": "string"
    }
  ],
  "deletes": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    }
  ],
  "updates": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "name": "string",
      "parent": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws tenant-structures nodes bulk-apply \
    --structure-id <structure-id> \
    --creates <creates> \
    --deletes <deletes> \
    --updates <updates>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/tenant-structures/$STRUCTURE_ID/nodes/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"creates":[{"native_id":"<native_id>","node_kind":"<node_kind>"}],"deletes":[{"id":"<id>"}],"updates":[{"id":"<id>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.cws.tenantStructures.nodes.batch(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    creates: [{ native_id: 'x', node_kind: 'x' }],
    deletes: [{ id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' }],
    updates: [{ id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' }],
  },
);

console.log(response.created);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.cws.tenant_structures.nodes.batch(
    structure_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    creates=[{
        "native_id": "x",
        "node_kind": "x",
    }],
    deletes=[{
        "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    }],
    updates=[{
        "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    }],
)
print(response.created)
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
  response, err := client.ZeroTrust.CWS.TenantStructures.Nodes.Batch(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSTenantStructureNodeBatchParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
      Creates: cloudflare.F([]zero_trust.CWSTenantStructureNodeBatchParamsCreate{zero_trust.CWSTenantStructureNodeBatchParamsCreate{
        NativeID: cloudflare.F("x"),
        NodeKind: cloudflare.F("x"),
      }}),
      Deletes: cloudflare.F([]zero_trust.CWSTenantStructureNodeBatchParamsDelete{zero_trust.CWSTenantStructureNodeBatchParamsDelete{
        ID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      }}),
      Updates: cloudflare.F([]zero_trust.CWSTenantStructureNodeBatchParamsUpdate{zero_trust.CWSTenantStructureNodeBatchParamsUpdate{
        ID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Created)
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
  "result": {
    "created": [
      {
        "created_at": "2019-08-24T14:15:22Z",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "native_id": "string",
        "node_kind": "string",
        "parent": "string",
        "updated_at": "2019-08-24T14:15:22Z"
      }
    ],
    "deleted": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
      }
    ],
    "updated": [
      {
        "created_at": "2019-08-24T14:15:22Z",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "native_id": "string",
        "node_kind": "string",
        "parent": "string",
        "updated_at": "2019-08-24T14:15:22Z"
      }
    ]
  },
  "success": true
}
```

- `errors` (`cws-batch-tenant-nodes.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.200.errors.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.200.errors.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.200.errors.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-batch-tenant-nodes.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.200.messages.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.200.messages.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.200.messages.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.200.messages.source.pointer`; string, required)
- `result` (`cws-batch-tenant-nodes.response.200.result`; object, required)
  - `created` (`cws-batch-tenant-nodes.response.200.result.created`; array of object, required)
    - `created_at` (`cws-batch-tenant-nodes.response.200.result.created.created_at`; string, required)
      - format: `date-time`
    - `id` (`cws-batch-tenant-nodes.response.200.result.created.id`; string, required) — Server-assigned UUID
      - format: `uuid`
    - `native_id` (`cws-batch-tenant-nodes.response.200.result.created.native_id`; string, required) — Cloud-native identifier of this node, unique within the structure; the parent-reference target. Shape depends on the structure's application. Immutable after create.
      - maxLength: `255` · minLength: `1`
    - `node_kind` (`cws-batch-tenant-nodes.response.200.result.created.node_kind`; string, required) — Position in the tree. Legal values depend on the structure's application (aws: root/ou/account; cloudflare: org/account/zone). At most one root per structure. Immutable after create.
      - maxLength: `64` · minLength: `1`
    - `updated_at` (`cws-batch-tenant-nodes.response.200.result.created.updated_at`; string, required)
      - format: `date-time`
    - `name` (`cws-batch-tenant-nodes.response.200.result.created.name`; string, optional) — Display name (e.g. an OU or account name), mutable. Optional; empty by default.
      - maxLength: `100`
    - `parent` (`cws-batch-tenant-nodes.response.200.result.created.parent`; string, optional) — Native ID of this node's parent. Required for non-root nodes and omitted for the root. The parent must be in the same structure and able to contain this node kind.
      - maxLength: `255`
  - `deleted` (`cws-batch-tenant-nodes.response.200.result.deleted`; array of object, required)
    - `id` (`cws-batch-tenant-nodes.response.200.result.deleted.id`; string, required)
      - format: `uuid`
  - `updated` (`cws-batch-tenant-nodes.response.200.result.updated`; array of object, required)
    - `created_at` (`cws-batch-tenant-nodes.response.200.result.updated.created_at`; string, required)
      - format: `date-time`
    - `id` (`cws-batch-tenant-nodes.response.200.result.updated.id`; string, required) — Server-assigned UUID
      - format: `uuid`
    - `native_id` (`cws-batch-tenant-nodes.response.200.result.updated.native_id`; string, required) — Cloud-native identifier of this node, unique within the structure; the parent-reference target. Shape depends on the structure's application. Immutable after create.
      - maxLength: `255` · minLength: `1`
    - `node_kind` (`cws-batch-tenant-nodes.response.200.result.updated.node_kind`; string, required) — Position in the tree. Legal values depend on the structure's application (aws: root/ou/account; cloudflare: org/account/zone). At most one root per structure. Immutable after create.
      - maxLength: `64` · minLength: `1`
    - `updated_at` (`cws-batch-tenant-nodes.response.200.result.updated.updated_at`; string, required)
      - format: `date-time`
    - `name` (`cws-batch-tenant-nodes.response.200.result.updated.name`; string, optional) — Display name (e.g. an OU or account name), mutable. Optional; empty by default.
      - maxLength: `100`
    - `parent` (`cws-batch-tenant-nodes.response.200.result.updated.parent`; string, optional) — Native ID of this node's parent. Required for non-root nodes and omitted for the root. The parent must be in the same structure and able to contain this node kind.
      - maxLength: `255`
- `success` (`cws-batch-tenant-nodes.response.200.success`; boolean, required)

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

- `Retry-After` (`cws-batch-tenant-nodes.response.503.header.Retry-After`; string, optional) — Suggested delay in seconds before retrying.

Body:

- `errors` (`cws-batch-tenant-nodes.response.503.errors`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.503.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.503.errors.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.503.errors.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.503.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.503.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.503.errors.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.503.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.503.errors.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.503.errors.source.pointer`; string, required)
- `messages` (`cws-batch-tenant-nodes.response.503.messages`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.503.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.503.messages.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.503.messages.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.503.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.503.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.503.messages.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.503.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.503.messages.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.503.messages.source.pointer`; string, required)
- `result` (`cws-batch-tenant-nodes.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-batch-tenant-nodes.response.503.success`; boolean, required)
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

- `errors` (`cws-batch-tenant-nodes.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.4XX.errors.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.4XX.errors.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-batch-tenant-nodes.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.4XX.messages.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.4XX.messages.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-batch-tenant-nodes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-batch-tenant-nodes.response.4XX.success`; boolean, required)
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

- `errors` (`cws-batch-tenant-nodes.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.5XX.errors.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.5XX.errors.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-batch-tenant-nodes.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-batch-tenant-nodes.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-batch-tenant-nodes.response.5XX.messages.message`; string, required)
  - `details` (`cws-batch-tenant-nodes.response.5XX.messages.details`; object, optional)
    - `references` (`cws-batch-tenant-nodes.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-batch-tenant-nodes.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-batch-tenant-nodes.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-batch-tenant-nodes.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-batch-tenant-nodes.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-batch-tenant-nodes.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-batch-tenant-nodes.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-batch-tenant-nodes.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/tenant-structures/nodes/methods/bulk-apply/index.md
