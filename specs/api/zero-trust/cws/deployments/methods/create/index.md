---
title: "Create a new deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new deployment

Path: API Reference › Zero Trust › CWS › Deployments

`POST /accounts/{account_id}/cws/deployments`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/deployments`

Creates a deployment with the specified policy sets, domain ACL, and basic-auth credentials.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-deployment.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

- `basic_auth_credential_ids` (`cws-create-deployment.basic_auth_credential_ids`; array of string, required, nullable) — IDs of basic-auth credentials to attach
  - format: `uuid`
- `default_mode` (`cws-create-deployment.default_mode`; string, required) — Default traffic mode: ALLOW or BLOCK
  - one of `"ALLOW"`, `"BLOCK"`
- `name` (`cws-create-deployment.name`; string, required) — Name of the deployment
  - maxLength: `100` · minLength: `1`
- `policy_set_ids` (`cws-create-deployment.policy_set_ids`; array of string, required, nullable) — IDs of policy sets to attach
  - format: `uuid`
- `description` (`cws-create-deployment.description`; string, optional) — Optional free-form description.
  - maxLength: `1024`
- `domain_acl_id` (`cws-create-deployment.domain_acl_id`; string, optional, nullable) — ID of the domain ACL to attach (omit or null for none)
  - format: `uuid`
- `on_error_action` (`cws-create-deployment.on_error_action`; string, optional) — Action for runtime Rego errors. Omit to use BLOCK.
  - one of `"BLOCK"`, `"SKIP"` · default: `"BLOCK"`
- `rego_raise_error` (`cws-create-deployment.rego_raise_error`; boolean, optional) — Whether OPA builtin failures are raised as runtime evaluation errors. Omit to use the default true value.
  - default: `true`
- `tags` (`cws-create-deployment.tags`; map of string, optional) — Tags to attach. Keys are limited to 256 UTF-8 bytes and values to 1024 UTF-8 bytes.

## Example request

```json
{
  "basic_auth_credential_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "default_mode": "ALLOW",
  "description": "string",
  "domain_acl_id": "29c0d15d-ebc6-4250-852a-e896440602ae",
  "name": "string",
  "on_error_action": "BLOCK",
  "policy_set_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "rego_raise_error": true,
  "tags": {
    "property1": "string",
    "property2": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws deployments create \
    --basic-auth-credential-ids <basic-auth-credential-ids> \
    --default-mode <default-mode> \
    --name <name> \
    --policy-set-ids <policy-set-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/deployments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"basic_auth_credential_ids":["<value>"],"default_mode":"ALLOW","name":"<name>","policy_set_ids":["<value>"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deployment = await client.zeroTrust.cws.deployments.create({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  basic_auth_credential_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
  default_mode: 'ALLOW',
  name: 'x',
  policy_set_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
});

console.log(deployment.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
deployment = client.zero_trust.cws.deployments.create(
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    basic_auth_credential_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
    default_mode="ALLOW",
    name="x",
    policy_set_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
)
print(deployment.id)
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
  deployment, err := client.ZeroTrust.CWS.Deployments.New(context.TODO(), zero_trust.CWSDeploymentNewParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    BasicAuthCredentialIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
    DefaultMode: cloudflare.F(zero_trust.CWSDeploymentNewParamsDefaultModeAllow),
    Name: cloudflare.F("x"),
    PolicySetIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deployment.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_deployment" "example_zero_trust_cws_deployment" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  basic_auth_credential_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  default_mode = "ALLOW"
  name = "x"
  policy_set_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  description = "description"
  domain_acl_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  on_error_action = "BLOCK"
  rego_raise_error = true
  tags = {
    foo = "string"
  }
}

# Import an existing cloudflare_zero_trust_cws_deployment:
# terraform import cloudflare_zero_trust_cws_deployment.example '<account_id>/<deployment_id>'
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
    "basic_auth_credential_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "created_at": "2019-08-24T14:15:22Z",
    "default_mode": "ALLOW",
    "description": "string",
    "domain_acl_id": "29c0d15d-ebc6-4250-852a-e896440602ae",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "on_error_action": "BLOCK",
    "policy_set_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "rego_raise_error": true,
    "tags": {
      "property1": "string",
      "property2": "string"
    },
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-create-deployment.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-deployment.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-deployment.response.201.errors.message`; string, required)
  - `details` (`cws-create-deployment.response.201.errors.details`; object, optional)
    - `references` (`cws-create-deployment.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-deployment.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-deployment.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-deployment.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-deployment.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-deployment.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-deployment.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-deployment.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-deployment.response.201.messages.message`; string, required)
  - `details` (`cws-create-deployment.response.201.messages.details`; object, optional)
    - `references` (`cws-create-deployment.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-deployment.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-deployment.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-deployment.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-deployment.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-deployment.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-deployment.response.201.result`; object, required)
  - `basic_auth_credential_ids` (`cws-create-deployment.response.201.result.basic_auth_credential_ids`; array of string, required, nullable) — IDs of basic-auth credentials attached to this deployment
    - format: `uuid`
  - `created_at` (`cws-create-deployment.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `default_mode` (`cws-create-deployment.response.201.result.default_mode`; string, required) — Default traffic decision when no policy set matches
    - one of `"ALLOW"`, `"BLOCK"`
  - `id` (`cws-create-deployment.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-create-deployment.response.201.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `on_error_action` (`cws-create-deployment.response.201.result.on_error_action`; string, required) — Action applied when an enforcing policy has a runtime Rego error
    - one of `"BLOCK"`, `"SKIP"`
  - `policy_set_ids` (`cws-create-deployment.response.201.result.policy_set_ids`; array of string, required, nullable) — IDs of policy sets attached to this deployment
    - format: `uuid`
  - `rego_raise_error` (`cws-create-deployment.response.201.result.rego_raise_error`; boolean, required) — Whether OPA builtin failures are raised as runtime evaluation errors
  - `tags` (`cws-create-deployment.response.201.result.tags`; map of string, required) — Tags attached to this deployment
  - `updated_at` (`cws-create-deployment.response.201.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`cws-create-deployment.response.201.result.description`; string, optional) — Optional free-form description.
    - maxLength: `1024`
  - `domain_acl_id` (`cws-create-deployment.response.201.result.domain_acl_id`; string, optional) — ID of the attached domain ACL. Omitted when none.
    - format: `uuid`
- `success` (`cws-create-deployment.response.201.success`; boolean, required)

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

- `errors` (`cws-create-deployment.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-deployment.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-deployment.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-deployment.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-deployment.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-deployment.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-deployment.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-deployment.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-deployment.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-deployment.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-deployment.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-deployment.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-deployment.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-deployment.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-deployment.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-deployment.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-deployment.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-deployment.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-deployment.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-deployment.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-deployment.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-deployment.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-deployment.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-deployment.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-deployment.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-deployment.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-deployment.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-deployment.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-deployment.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-deployment.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-deployment.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-deployment.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-deployment.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-deployment.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-deployment.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-deployment.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-deployment.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-deployment.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-deployment.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-deployment.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-deployment.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-deployment.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-deployment.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-deployment.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/deployments/methods/create/index.md
