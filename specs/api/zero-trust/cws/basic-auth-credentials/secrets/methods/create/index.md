---
title: "Add a secret to a basic-auth credential"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a secret to a basic-auth credential

Path: API Reference › Zero Trust › CWS › Basic Auth Credentials › Secrets

`POST /accounts/{account_id}/cws/basic-auth-credentials/{credential_id}/secrets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/basic-auth-credentials/{credential_id}/secrets`

Adds a password secret to the credential.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-basic-auth-secret.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `credential_id` (`cws-create-basic-auth-secret.path.credential_id`; string, required) — ID of the parent credential
  - format: `uuid`

## Request body

_Required._

- `password` (`cws-create-basic-auth-secret.password`; string, required) — Password stored only as a one-way hash and never returned. Maximum 72 UTF-8 bytes.
  - minLength: `1`
- `expires_at` (`cws-create-basic-auth-secret.expires_at`; string, optional, nullable) — Optional deactivation deadline (RFC 3339). Omit or null for no expiry.
  - format: `date-time`

## Example request

```json
{
  "expires_at": "2019-08-24T14:15:22Z",
  "password": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws basic-auth-credentials secrets create <credential-id> \
    --password <password>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/basic-auth-credentials/$CREDENTIAL_ID/secrets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"password":"<password>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const basicAuthSecret = await client.zeroTrust.cws.basicAuthCredentials.secrets.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx', password: 'x' },
);

console.log(basicAuthSecret.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
basic_auth_secret = client.zero_trust.cws.basic_auth_credentials.secrets.create(
    credential_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    password="x",
)
print(basic_auth_secret.id)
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
  basicAuthSecret, err := client.ZeroTrust.CWS.BasicAuthCredentials.Secrets.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSBasicAuthCredentialSecretNewParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
      Password: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", basicAuthSecret.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_basic_auth_secret" "example_zero_trust_cws_basic_auth_secret" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  credential_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  password = "x"
  expires_at = "2019-12-27T18:11:19.117Z"
}

# Import an existing cloudflare_zero_trust_cws_basic_auth_secret:
# terraform import cloudflare_zero_trust_cws_basic_auth_secret.example '<account_id>/<credential_id>/<secret_id>'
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
    "expires_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  },
  "success": true
}
```

- `errors` (`cws-create-basic-auth-secret.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.201.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.201.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-secret.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.201.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.201.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-secret.response.201.result`; object, required)
  - `created_at` (`cws-create-basic-auth-secret.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`cws-create-basic-auth-secret.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `expires_at` (`cws-create-basic-auth-secret.response.201.result.expires_at`; string, optional) — Optional RFC 3339 expiration time. Omit for no expiration.
    - format: `date-time`
- `success` (`cws-create-basic-auth-secret.response.201.success`; boolean, required)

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

- `Retry-After` (`cws-create-basic-auth-secret.response.503.header.Retry-After`; string, optional) — Suggested delay in seconds before retrying.

Body:

- `errors` (`cws-create-basic-auth-secret.response.503.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.503.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.503.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.503.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.503.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.503.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.503.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.503.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.503.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.503.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-secret.response.503.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.503.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.503.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.503.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.503.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.503.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.503.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.503.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.503.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.503.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-secret.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-basic-auth-secret.response.503.success`; boolean, required)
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

- `errors` (`cws-create-basic-auth-secret.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-secret.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-secret.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-basic-auth-secret.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-basic-auth-secret.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-basic-auth-secret.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-basic-auth-secret.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-basic-auth-secret.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-basic-auth-secret.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-basic-auth-secret.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-basic-auth-secret.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-basic-auth-secret.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-basic-auth-secret.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-basic-auth-secret.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-basic-auth-secret.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-basic-auth-secret.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-basic-auth-secret.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/basic-auth-credentials/secrets/methods/create/index.md
