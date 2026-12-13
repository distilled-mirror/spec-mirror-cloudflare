---
title: "Delete a policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a policy

Path: API Reference › Zero Trust › CWS › Policies

`DELETE /accounts/{account_id}/cws/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/policies/{policy_id}`

Deletes the policy when no policy set references it. If referenced, the request is rejected with the policy set IDs and names; detach the policy first.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-delete-policy.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `policy_id` (`cws-delete-policy.path.policy_id`; string, required) — ID of the policy to delete
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust cws policies delete <policy-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.zeroTrust.cws.policies.delete('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
});

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.zero_trust.cws.policies.delete(
    policy_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
)
print(policy.id)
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
  policy, err := client.ZeroTrust.CWS.Policies.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSPolicyDeleteParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_policy" "example_zero_trust_cws_policy" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  entrypoint = "entrypoint"
  filter = "x"
  name = "x"
  rego_source = "x"
  description = "description"
  tags = {
    foo = "string"
  }
}

# Import an existing cloudflare_zero_trust_cws_policy:
# terraform import cloudflare_zero_trust_cws_policy.example '<account_id>/<policy_id>'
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

- `errors` (`cws-delete-policy.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-delete-policy.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-policy.response.200.errors.message`; string, required)
  - `details` (`cws-delete-policy.response.200.errors.details`; object, optional)
    - `references` (`cws-delete-policy.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-policy.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-policy.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-delete-policy.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-policy.response.200.errors.source`; object, optional)
    - `pointer` (`cws-delete-policy.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-delete-policy.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-delete-policy.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-policy.response.200.messages.message`; string, required)
  - `details` (`cws-delete-policy.response.200.messages.details`; object, optional)
    - `references` (`cws-delete-policy.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-policy.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-policy.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-delete-policy.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-policy.response.200.messages.source`; object, optional)
    - `pointer` (`cws-delete-policy.response.200.messages.source.pointer`; string, required)
- `result` (`cws-delete-policy.response.200.result`; object, required)
  - `id` (`cws-delete-policy.response.200.result.id`; string, required)
    - format: `uuid`
- `success` (`cws-delete-policy.response.200.success`; boolean, required)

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

- `errors` (`cws-delete-policy.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-delete-policy.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-policy.response.4XX.errors.message`; string, required)
  - `details` (`cws-delete-policy.response.4XX.errors.details`; object, optional)
    - `references` (`cws-delete-policy.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-policy.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-policy.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-delete-policy.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-policy.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-delete-policy.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-delete-policy.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-delete-policy.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-policy.response.4XX.messages.message`; string, required)
  - `details` (`cws-delete-policy.response.4XX.messages.details`; object, optional)
    - `references` (`cws-delete-policy.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-policy.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-policy.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-delete-policy.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-policy.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-delete-policy.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-delete-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-delete-policy.response.4XX.success`; boolean, required)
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

- `errors` (`cws-delete-policy.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-delete-policy.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-policy.response.5XX.errors.message`; string, required)
  - `details` (`cws-delete-policy.response.5XX.errors.details`; object, optional)
    - `references` (`cws-delete-policy.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-policy.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-policy.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-delete-policy.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-policy.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-delete-policy.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-delete-policy.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-delete-policy.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-delete-policy.response.5XX.messages.message`; string, required)
  - `details` (`cws-delete-policy.response.5XX.messages.details`; object, optional)
    - `references` (`cws-delete-policy.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-delete-policy.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-delete-policy.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-delete-policy.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-delete-policy.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-delete-policy.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-delete-policy.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-delete-policy.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/policies/methods/delete/index.md
