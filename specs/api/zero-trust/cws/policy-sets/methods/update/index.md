---
title: "Update a policy set"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a policy set

Path: API Reference › Zero Trust › CWS › Policy Sets

`PUT /accounts/{account_id}/cws/policy-sets/{policy_set_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/policy-sets/{policy_set_id}`

Replaces the policy set's configuration. Omit tags or use {} to clear them.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-update-policy-set.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `policy_set_id` (`cws-update-policy-set.path.policy_set_id`; string, required) — ID of the policy set to update
  - format: `uuid`

## Request body

_Required._

- `name` (`cws-update-policy-set.name`; string, required) — Name of the policy set
  - maxLength: `100` · minLength: `1`
- `policies` (`cws-update-policy-set.policies`; array of object, required, nullable) — Replacement set of policies with per-membership enforcement mode
  - `policy_id` (`cws-update-policy-set.policies.policy_id`; string, required) — ID of the member policy
    - format: `uuid`
  - `enforce` (`cws-update-policy-set.policies.enforce`; boolean, optional) — Whether this policy should enforce when it matches. Defaults to true; false keeps the policy attached for non-enforcing evaluation.
    - default: `true`
- `description` (`cws-update-policy-set.description`; string, optional) — Optional free-form description.
  - maxLength: `1024`
- `exclude_workload_ids` (`cws-update-policy-set.exclude_workload_ids`; array of string, optional, nullable) — Replacement set of excluded workload IDs. Exclusions take precedence.
  - format: `uuid` · default: `[]`
- `include_workload_ids` (`cws-update-policy-set.include_workload_ids`; array of string, optional, nullable) — Replacement set of included workload IDs. Empty or omitted includes all requests before exclusions.
  - format: `uuid` · default: `[]`
- `tags` (`cws-update-policy-set.tags`; map of string, optional) — Replacement tag set. Omit or use {} to clear. Keys are limited to 256 UTF-8 bytes and values to 1024 UTF-8 bytes.

## Example request

```json
{
  "description": "string",
  "exclude_workload_ids": [],
  "include_workload_ids": [],
  "name": "string",
  "policies": [
    {
      "enforce": true,
      "policy_id": "ee9b03e0-6495-427a-85a5-34444d24ae04"
    }
  ],
  "tags": {
    "property1": "string",
    "property2": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws policy-sets update <policy-set-id> \
    --name <name> \
    --policies <policies>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/policy-sets/$POLICY_SET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>","policies":[{"policy_id":"<policy_id>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policySet = await client.zeroTrust.cws.policySets.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    name: 'x',
    policies: [{ policy_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' }],
  },
);

console.log(policySet.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy_set = client.zero_trust.cws.policy_sets.update(
    policy_set_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    name="x",
    policies=[{
        "policy_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    }],
)
print(policy_set.id)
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
  policySet, err := client.ZeroTrust.CWS.PolicySets.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSPolicySetUpdateParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
      Name: cloudflare.F("x"),
      Policies: cloudflare.F([]zero_trust.CWSPolicySetUpdateParamsPolicy{zero_trust.CWSPolicySetUpdateParamsPolicy{
        PolicyID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policySet.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_policy_set" "example_zero_trust_cws_policy_set" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  name = "x"
  policies = [{
    policy_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    enforce = true
  }]
  description = "description"
  exclude_workload_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  include_workload_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  tags = {
    foo = "string"
  }
}

# Import an existing cloudflare_zero_trust_cws_policy_set:
# terraform import cloudflare_zero_trust_cws_policy_set.example '<account_id>/<policy_set_id>'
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
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "exclude_workload_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "include_workload_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "name": "string",
    "policies": [
      {
        "enforce": true,
        "policy_id": "ee9b03e0-6495-427a-85a5-34444d24ae04"
      }
    ],
    "tags": {
      "property1": "string",
      "property2": "string"
    },
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-update-policy-set.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-update-policy-set.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-policy-set.response.200.errors.message`; string, required)
  - `details` (`cws-update-policy-set.response.200.errors.details`; object, optional)
    - `references` (`cws-update-policy-set.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-policy-set.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-policy-set.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-policy-set.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-policy-set.response.200.errors.source`; object, optional)
    - `pointer` (`cws-update-policy-set.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-update-policy-set.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-update-policy-set.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-policy-set.response.200.messages.message`; string, required)
  - `details` (`cws-update-policy-set.response.200.messages.details`; object, optional)
    - `references` (`cws-update-policy-set.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-policy-set.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-policy-set.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-policy-set.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-policy-set.response.200.messages.source`; object, optional)
    - `pointer` (`cws-update-policy-set.response.200.messages.source.pointer`; string, required)
- `result` (`cws-update-policy-set.response.200.result`; object, required)
  - `created_at` (`cws-update-policy-set.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `exclude_workload_ids` (`cws-update-policy-set.response.200.result.exclude_workload_ids`; array of string, required, nullable) — IDs of workloads that exclude matching requests. Exclusions take precedence.
    - format: `uuid`
  - `id` (`cws-update-policy-set.response.200.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `include_workload_ids` (`cws-update-policy-set.response.200.result.include_workload_ids`; array of string, required, nullable) — IDs of workloads that include matching requests. Empty includes all requests before exclusions.
    - format: `uuid`
  - `name` (`cws-update-policy-set.response.200.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `policies` (`cws-update-policy-set.response.200.result.policies`; array of object, required, nullable) — Member policies and their per-membership enforcement mode
    - `enforce` (`cws-update-policy-set.response.200.result.policies.enforce`; boolean, required) — Whether this policy should enforce when it matches. False keeps the policy attached for non-enforcing evaluation.
    - `policy_id` (`cws-update-policy-set.response.200.result.policies.policy_id`; string, required) — ID of the member policy
      - format: `uuid`
  - `tags` (`cws-update-policy-set.response.200.result.tags`; map of string, required) — Tags attached to this policy set
  - `updated_at` (`cws-update-policy-set.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`cws-update-policy-set.response.200.result.description`; string, optional) — Optional free-form description.
    - maxLength: `1024`
- `success` (`cws-update-policy-set.response.200.success`; boolean, required)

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

- `errors` (`cws-update-policy-set.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-update-policy-set.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-policy-set.response.4XX.errors.message`; string, required)
  - `details` (`cws-update-policy-set.response.4XX.errors.details`; object, optional)
    - `references` (`cws-update-policy-set.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-policy-set.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-policy-set.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-policy-set.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-policy-set.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-update-policy-set.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-update-policy-set.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-update-policy-set.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-policy-set.response.4XX.messages.message`; string, required)
  - `details` (`cws-update-policy-set.response.4XX.messages.details`; object, optional)
    - `references` (`cws-update-policy-set.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-policy-set.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-policy-set.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-policy-set.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-policy-set.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-update-policy-set.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-update-policy-set.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-update-policy-set.response.4XX.success`; boolean, required)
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

- `errors` (`cws-update-policy-set.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-update-policy-set.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-policy-set.response.5XX.errors.message`; string, required)
  - `details` (`cws-update-policy-set.response.5XX.errors.details`; object, optional)
    - `references` (`cws-update-policy-set.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-policy-set.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-policy-set.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-policy-set.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-policy-set.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-update-policy-set.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-update-policy-set.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-update-policy-set.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-policy-set.response.5XX.messages.message`; string, required)
  - `details` (`cws-update-policy-set.response.5XX.messages.details`; object, optional)
    - `references` (`cws-update-policy-set.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-policy-set.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-policy-set.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-policy-set.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-policy-set.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-update-policy-set.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-update-policy-set.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-update-policy-set.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/policy-sets/methods/update/index.md
