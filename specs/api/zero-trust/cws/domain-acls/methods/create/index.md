---
title: "Create a new domain ACL"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new domain ACL

Path: API Reference › Zero Trust › CWS › Domain ACLs

`POST /accounts/{account_id}/cws/domain-acls`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/domain-acls`

Creates a domain access control list with its default action and entries.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-domain-acl.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

- `default_action` (`cws-create-domain-acl.default_action`; string, required) — Default action when no entry matches
  - one of `"ALLOW"`, `"BLOCK"`
- `entries` (`cws-create-domain-acl.entries`; array of object, required, nullable) — Domain entries for this ACL. Each domain must appear at most once.
  - `action` (`cws-create-domain-acl.entries.action`; string, required) — Per-domain decision overriding the parent ACL's default_action
    - one of `"ALLOW"`, `"BLOCK"`
  - `domain` (`cws-create-domain-acl.entries.domain`; string, required) — Hostname or domain pattern, capped at 255 UTF-8 bytes
    - maxLength: `255` · minLength: `1`
- `name` (`cws-create-domain-acl.name`; string, required) — Name of the domain ACL
  - maxLength: `100` · minLength: `1`

## Example request

```json
{
  "default_action": "ALLOW",
  "entries": [
    {
      "action": "ALLOW",
      "domain": "string"
    }
  ],
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws domain-acls create \
    --default-action <default-action> \
    --entries <entries> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/domain-acls \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"default_action":"ALLOW","entries":[{"action":"ALLOW","domain":"<domain>"}],"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domainACL = await client.zeroTrust.cws.domainACLs.create({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  default_action: 'ALLOW',
  entries: [{ action: 'ALLOW', domain: 'x' }],
  name: 'x',
});

console.log(domainACL.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain_acl = client.zero_trust.cws.domain_acls.create(
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    default_action="ALLOW",
    entries=[{
        "action": "ALLOW",
        "domain": "x",
    }],
    name="x",
)
print(domain_acl.id)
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
  domainACL, err := client.ZeroTrust.CWS.DomainACLs.New(context.TODO(), zero_trust.CWSDomainACLNewParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    DefaultAction: cloudflare.F(zero_trust.CWSDomainACLNewParamsDefaultActionAllow),
    Entries: cloudflare.F([]zero_trust.CWSDomainACLNewParamsEntry{zero_trust.CWSDomainACLNewParamsEntry{
      Action: cloudflare.F(zero_trust.CWSDomainACLNewParamsEntriesActionAllow),
      Domain: cloudflare.F("x"),
    }}),
    Name: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domainACL.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_domain_acl" "example_zero_trust_cws_domain_acl" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  default_action = "ALLOW"
  entries = [{
    action = "ALLOW"
    domain = "x"
  }]
  name = "x"
}

# Import an existing cloudflare_zero_trust_cws_domain_acl:
# terraform import cloudflare_zero_trust_cws_domain_acl.example '<account_id>/<domain_acl_id>'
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
    "default_action": "ALLOW",
    "entries": [
      {
        "action": "ALLOW",
        "domain": "string"
      }
    ],
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-create-domain-acl.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-domain-acl.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-domain-acl.response.201.errors.message`; string, required)
  - `details` (`cws-create-domain-acl.response.201.errors.details`; object, optional)
    - `references` (`cws-create-domain-acl.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-domain-acl.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-domain-acl.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-domain-acl.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-domain-acl.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-domain-acl.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-domain-acl.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-domain-acl.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-domain-acl.response.201.messages.message`; string, required)
  - `details` (`cws-create-domain-acl.response.201.messages.details`; object, optional)
    - `references` (`cws-create-domain-acl.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-domain-acl.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-domain-acl.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-domain-acl.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-domain-acl.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-domain-acl.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-domain-acl.response.201.result`; object, required)
  - `created_at` (`cws-create-domain-acl.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `default_action` (`cws-create-domain-acl.response.201.result.default_action`; string, required) — Action applied when no entry matches the request domain
    - one of `"ALLOW"`, `"BLOCK"`
  - `entries` (`cws-create-domain-acl.response.201.result.entries`; array of object, required, nullable) — Per-domain action overrides. Each domain appears at most once.
    - `action` (`cws-create-domain-acl.response.201.result.entries.action`; string, required) — Per-domain decision overriding the parent ACL's default_action
      - one of `"ALLOW"`, `"BLOCK"`
    - `domain` (`cws-create-domain-acl.response.201.result.entries.domain`; string, required) — Hostname or domain pattern, capped at 255 UTF-8 bytes
      - maxLength: `255` · minLength: `1`
  - `id` (`cws-create-domain-acl.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-create-domain-acl.response.201.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `updated_at` (`cws-create-domain-acl.response.201.result.updated_at`; string, required)
    - format: `date-time`
- `success` (`cws-create-domain-acl.response.201.success`; boolean, required)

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

- `errors` (`cws-create-domain-acl.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-domain-acl.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-domain-acl.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-domain-acl.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-domain-acl.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-domain-acl.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-domain-acl.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-domain-acl.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-domain-acl.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-domain-acl.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-domain-acl.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-domain-acl.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-domain-acl.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-domain-acl.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-domain-acl.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-domain-acl.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-domain-acl.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-domain-acl.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-domain-acl.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-domain-acl.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-domain-acl.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-domain-acl.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-domain-acl.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-domain-acl.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-domain-acl.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-domain-acl.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-domain-acl.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-domain-acl.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-domain-acl.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-domain-acl.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-domain-acl.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-domain-acl.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-domain-acl.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-domain-acl.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-domain-acl.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-domain-acl.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-domain-acl.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-domain-acl.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-domain-acl.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-domain-acl.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-domain-acl.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-domain-acl.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-domain-acl.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-domain-acl.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/domain-acls/methods/create/index.md
