---
title: "List nodes for a tenant structure"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List nodes for a tenant structure

Path: API Reference › Zero Trust › CWS › Tenant Structures › Nodes

`GET /accounts/{account_id}/cws/tenant-structures/{structure_id}/nodes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/tenant-structures/{structure_id}/nodes`

Returns a paginated list of nodes in the tenant structure.

Accepted token permissions (at least one required): `Cloud Workload Security Write`, `Cloud Workload Security Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-list-tenant-nodes.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `structure_id` (`cws-list-tenant-nodes.path.structure_id`; string, required) — ID of the parent tenant structure
  - format: `uuid`

## Query parameters

- `cursor` (`cws-list-tenant-nodes.query.cursor`; string, optional) — Pagination cursor from previous response
- `per_page` (`cws-list-tenant-nodes.query.per_page`; integer, optional) — Number of items per page (1-100, default 20)
  - format: `int64` · maximum: `100` · minimum: `1` · default: `20`
- `order` (`cws-list-tenant-nodes.query.order`; string, optional) — Field to order results by (default: created_at)
  - one of `"name"`, `"created_at"`, `"updated_at"` · default: `"created_at"`
- `direction` (`cws-list-tenant-nodes.query.direction`; string, optional) — Sort direction (default: asc)
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `node_kind` (`cws-list-tenant-nodes.query.node_kind`; string, optional) — Filter by exact node kind
- `native_id` (`cws-list-tenant-nodes.query.native_id`; string, optional) — Filter by exact cloud-native identifier
- `name` (`cws-list-tenant-nodes.query.name`; string, optional) — Filter by node name (case-insensitive substring match)
- `parent` (`cws-list-tenant-nodes.query.parent`; string, optional) — Filter by exact parent native ID

## Code samples

### cf CLI

```cf
cf zero-trust cws tenant-structures nodes list \
    --structure-id <structure-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/tenant-structures/$STRUCTURE_ID/nodes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tenantStructureNode of client.zeroTrust.cws.tenantStructures.nodes.list(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx' },
)) {
  console.log(tenantStructureNode.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.cws.tenant_structures.nodes.list(
    structure_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  page, err := client.ZeroTrust.CWS.TenantStructures.Nodes.List(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSTenantStructureNodeListParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_cws_tenant_structure_node" "example_zero_trust_cws_tenant_structure_node" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  structure_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  node_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_cws_tenant_structure_nodes" "example_zero_trust_cws_tenant_structure_nodes" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  structure_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  name = "name"
  native_id = "native_id"
  node_kind = "node_kind"
  parent = "parent"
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
      "native_id": "string",
      "node_kind": "string",
      "parent": "string",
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

- `errors` (`cws-list-tenant-nodes.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-list-tenant-nodes.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-tenant-nodes.response.200.errors.message`; string, required)
  - `details` (`cws-list-tenant-nodes.response.200.errors.details`; object, optional)
    - `references` (`cws-list-tenant-nodes.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-tenant-nodes.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-tenant-nodes.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-tenant-nodes.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-tenant-nodes.response.200.errors.source`; object, optional)
    - `pointer` (`cws-list-tenant-nodes.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-list-tenant-nodes.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-list-tenant-nodes.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-tenant-nodes.response.200.messages.message`; string, required)
  - `details` (`cws-list-tenant-nodes.response.200.messages.details`; object, optional)
    - `references` (`cws-list-tenant-nodes.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-tenant-nodes.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-tenant-nodes.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-tenant-nodes.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-tenant-nodes.response.200.messages.source`; object, optional)
    - `pointer` (`cws-list-tenant-nodes.response.200.messages.source.pointer`; string, required)
- `result` (`cws-list-tenant-nodes.response.200.result`; array of object, required, nullable)
  - `created_at` (`cws-list-tenant-nodes.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-list-tenant-nodes.response.200.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `native_id` (`cws-list-tenant-nodes.response.200.result.native_id`; string, required) — Cloud-native identifier of this node, unique within the structure; the parent-reference target. Shape depends on the structure's application. Immutable after create.
    - maxLength: `255` · minLength: `1`
  - `node_kind` (`cws-list-tenant-nodes.response.200.result.node_kind`; string, required) — Position in the tree. Legal values depend on the structure's application (aws: root/ou/account; cloudflare: org/account/zone). At most one root per structure. Immutable after create.
    - maxLength: `64` · minLength: `1`
  - `updated_at` (`cws-list-tenant-nodes.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `name` (`cws-list-tenant-nodes.response.200.result.name`; string, optional) — Display name (e.g. an OU or account name), mutable. Optional; empty by default.
    - maxLength: `100`
  - `parent` (`cws-list-tenant-nodes.response.200.result.parent`; string, optional) — Native ID of this node's parent. Required for non-root nodes and omitted for the root. The parent must be in the same structure and able to contain this node kind.
    - maxLength: `255`
- `result_info` (`cws-list-tenant-nodes.response.200.result_info`; object, required)
  - `count` (`cws-list-tenant-nodes.response.200.result_info.count`; integer, required)
    - format: `int64`
  - `per_page` (`cws-list-tenant-nodes.response.200.result_info.per_page`; integer, required)
    - format: `int64`
  - `total_count` (`cws-list-tenant-nodes.response.200.result_info.total_count`; integer, required)
    - format: `int64`
  - `cursor` (`cws-list-tenant-nodes.response.200.result_info.cursor`; string, optional)
- `success` (`cws-list-tenant-nodes.response.200.success`; boolean, required)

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

- `errors` (`cws-list-tenant-nodes.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-tenant-nodes.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-tenant-nodes.response.4XX.errors.message`; string, required)
  - `details` (`cws-list-tenant-nodes.response.4XX.errors.details`; object, optional)
    - `references` (`cws-list-tenant-nodes.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-tenant-nodes.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-tenant-nodes.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-tenant-nodes.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-tenant-nodes.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-list-tenant-nodes.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-tenant-nodes.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-tenant-nodes.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-tenant-nodes.response.4XX.messages.message`; string, required)
  - `details` (`cws-list-tenant-nodes.response.4XX.messages.details`; object, optional)
    - `references` (`cws-list-tenant-nodes.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-tenant-nodes.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-tenant-nodes.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-tenant-nodes.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-tenant-nodes.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-list-tenant-nodes.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-list-tenant-nodes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-tenant-nodes.response.4XX.success`; boolean, required)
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

- `errors` (`cws-list-tenant-nodes.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-tenant-nodes.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-tenant-nodes.response.5XX.errors.message`; string, required)
  - `details` (`cws-list-tenant-nodes.response.5XX.errors.details`; object, optional)
    - `references` (`cws-list-tenant-nodes.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-tenant-nodes.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-tenant-nodes.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-tenant-nodes.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-tenant-nodes.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-list-tenant-nodes.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-tenant-nodes.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-tenant-nodes.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-tenant-nodes.response.5XX.messages.message`; string, required)
  - `details` (`cws-list-tenant-nodes.response.5XX.messages.details`; object, optional)
    - `references` (`cws-list-tenant-nodes.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-tenant-nodes.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-tenant-nodes.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-tenant-nodes.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-tenant-nodes.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-list-tenant-nodes.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-list-tenant-nodes.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-tenant-nodes.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/tenant-structures/nodes/methods/list/index.md
