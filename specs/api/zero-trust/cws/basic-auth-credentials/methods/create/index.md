---
title: "Create a basic-auth credential"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a basic-auth credential

Path: API Reference › Zero Trust › CWS › Basic Auth Credentials

`POST /accounts/{account_id}/cws/basic-auth-credentials`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/basic-auth-credentials`

Creates a basic-auth credential with the specified username.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-basic-auth-credential.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

- `username` (`cws-create-basic-auth-credential.username`; string, required) — Login presented by the client. Printable ASCII only, excluding space and colon.
  - maxLength: `100` · minLength: `1`

## Example request

```json
{
  "username": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws basic-auth-credentials create \
    --username <username>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/basic-auth-credentials \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"username":"<username>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const basicAuthCredential = await client.zeroTrust.cws.basicAuthCredentials.create({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  username: 'x',
});

console.log(basicAuthCredential.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
basic_auth_credential = client.zero_trust.cws.basic_auth_credentials.create(
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    username="x",
)
print(basic_auth_credential.id)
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
  basicAuthCredential, err := client.ZeroTrust.CWS.BasicAuthCredentials.New(context.TODO(), zero_trust.CWSBasicAuthCredentialNewParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    Username: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", basicAuthCredential.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_basic_auth_credential" "example_zero_trust_cws_basic_auth_credential" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  username = "x"
}

# Import an existing cloudflare_zero_trust_cws_basic_auth_credential:
# terraform import cloudflare_zero_trust_cws_basic_auth_credential.example '<account_id>/<credential_id>'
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
    "updated_at": "2019-08-24T14:15:22Z",
    "username": "string"
  },
  "success": true
}
```

- `errors` (`cws-create-basic-auth-credential.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-credential.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-credential.response.201.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-credential.response.201.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-credential.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-credential.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-credential.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-credential.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-credential.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-credential.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-credential.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-credential.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-credential.response.201.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-credential.response.201.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-credential.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-credential.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-credential.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-credential.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-credential.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-credential.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-credential.response.201.result`; object, required)
  - `created_at` (`cws-create-basic-auth-credential.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-create-basic-auth-credential.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `updated_at` (`cws-create-basic-auth-credential.response.201.result.updated_at`; string, required)
    - format: `date-time`
  - `username` (`cws-create-basic-auth-credential.response.201.result.username`; string, required) — Login presented by the client. Printable ASCII only, excluding space and colon (RFC 7617 forbids a colon in the user-id).
    - maxLength: `100` · minLength: `1`
- `success` (`cws-create-basic-auth-credential.response.201.success`; boolean, required)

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

- `errors` (`cws-create-basic-auth-credential.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-credential.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-credential.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-credential.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-credential.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-credential.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-credential.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-credential.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-credential.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-credential.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-credential.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-credential.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-credential.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-credential.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-credential.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-credential.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-credential.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-credential.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-credential.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-credential.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-credential.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-basic-auth-credential.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-basic-auth-credential.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-credential.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-credential.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-credential.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-credential.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-credential.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-credential.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-credential.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-credential.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-credential.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-credential.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-credential.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-credential.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-credential.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-credential.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-credential.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-credential.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-credential.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-credential.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-credential.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-credential.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-basic-auth-credential.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/basic-auth-credentials/methods/create/index.md
