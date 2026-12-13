---
title: "Update a domain ACL and replace its entries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a domain ACL and replace its entries

Path: API Reference › Zero Trust › CWS › Domain ACLs

`PUT /accounts/{account_id}/cws/domain-acls/{domain_acl_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/domain-acls/{domain_acl_id}`

Replaces the domain access control list's name, default action, and entries.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-update-domain-acl.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `domain_acl_id` (`cws-update-domain-acl.path.domain_acl_id`; string, required) — ID of the domain ACL to update
  - format: `uuid`

## Request body

_Required._

- `default_action` (`cws-update-domain-acl.default_action`; string, required) — Default action when no entry matches
  - one of `"ALLOW"`, `"BLOCK"`
- `entries` (`cws-update-domain-acl.entries`; array of object, required, nullable) — Replacement set of domain entries. Each domain must appear at most once.
  - `action` (`cws-update-domain-acl.entries.action`; string, required) — Per-domain decision overriding the parent ACL's default_action
    - one of `"ALLOW"`, `"BLOCK"`
  - `domain` (`cws-update-domain-acl.entries.domain`; string, required) — Hostname or domain pattern, capped at 255 UTF-8 bytes
    - maxLength: `255` · minLength: `1`
- `name` (`cws-update-domain-acl.name`; string, required) — Name of the domain ACL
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
cf zero-trust cws domain-acls update <domain-acl-id> \
    --default-action <default-action> \
    --entries <entries> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/domain-acls/$DOMAIN_ACL_ID \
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

const domainACL = await client.zeroTrust.cws.domainACLs.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    default_action: 'ALLOW',
    entries: [{ action: 'ALLOW', domain: 'x' }],
    name: 'x',
  },
);

console.log(domainACL.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain_acl = client.zero_trust.cws.domain_acls.update(
    domain_acl_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  domainACL, err := client.ZeroTrust.CWS.DomainACLs.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSDomainACLUpdateParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
      DefaultAction: cloudflare.F(zero_trust.CWSDomainACLUpdateParamsDefaultActionAllow),
      Entries: cloudflare.F([]zero_trust.CWSDomainACLUpdateParamsEntry{zero_trust.CWSDomainACLUpdateParamsEntry{
        Action: cloudflare.F(zero_trust.CWSDomainACLUpdateParamsEntriesActionAllow),
        Domain: cloudflare.F("x"),
      }}),
      Name: cloudflare.F("x"),
    },
  )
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

- `errors` (`cws-update-domain-acl.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-update-domain-acl.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-domain-acl.response.200.errors.message`; string, required)
  - `details` (`cws-update-domain-acl.response.200.errors.details`; object, optional)
    - `references` (`cws-update-domain-acl.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-domain-acl.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-domain-acl.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-domain-acl.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-domain-acl.response.200.errors.source`; object, optional)
    - `pointer` (`cws-update-domain-acl.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-update-domain-acl.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-update-domain-acl.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-domain-acl.response.200.messages.message`; string, required)
  - `details` (`cws-update-domain-acl.response.200.messages.details`; object, optional)
    - `references` (`cws-update-domain-acl.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-domain-acl.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-domain-acl.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-domain-acl.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-domain-acl.response.200.messages.source`; object, optional)
    - `pointer` (`cws-update-domain-acl.response.200.messages.source.pointer`; string, required)
- `result` (`cws-update-domain-acl.response.200.result`; object, required)
  - `created_at` (`cws-update-domain-acl.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `default_action` (`cws-update-domain-acl.response.200.result.default_action`; string, required) — Action applied when no entry matches the request domain
    - one of `"ALLOW"`, `"BLOCK"`
  - `entries` (`cws-update-domain-acl.response.200.result.entries`; array of object, required, nullable) — Per-domain action overrides. Each domain appears at most once.
    - `action` (`cws-update-domain-acl.response.200.result.entries.action`; string, required) — Per-domain decision overriding the parent ACL's default_action
      - one of `"ALLOW"`, `"BLOCK"`
    - `domain` (`cws-update-domain-acl.response.200.result.entries.domain`; string, required) — Hostname or domain pattern, capped at 255 UTF-8 bytes
      - maxLength: `255` · minLength: `1`
  - `id` (`cws-update-domain-acl.response.200.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `name` (`cws-update-domain-acl.response.200.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `updated_at` (`cws-update-domain-acl.response.200.result.updated_at`; string, required)
    - format: `date-time`
- `success` (`cws-update-domain-acl.response.200.success`; boolean, required)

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

- `errors` (`cws-update-domain-acl.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-update-domain-acl.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-domain-acl.response.4XX.errors.message`; string, required)
  - `details` (`cws-update-domain-acl.response.4XX.errors.details`; object, optional)
    - `references` (`cws-update-domain-acl.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-domain-acl.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-domain-acl.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-domain-acl.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-domain-acl.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-update-domain-acl.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-update-domain-acl.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-update-domain-acl.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-domain-acl.response.4XX.messages.message`; string, required)
  - `details` (`cws-update-domain-acl.response.4XX.messages.details`; object, optional)
    - `references` (`cws-update-domain-acl.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-domain-acl.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-domain-acl.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-domain-acl.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-domain-acl.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-update-domain-acl.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-update-domain-acl.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-update-domain-acl.response.4XX.success`; boolean, required)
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

- `errors` (`cws-update-domain-acl.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-update-domain-acl.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-domain-acl.response.5XX.errors.message`; string, required)
  - `details` (`cws-update-domain-acl.response.5XX.errors.details`; object, optional)
    - `references` (`cws-update-domain-acl.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-domain-acl.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-domain-acl.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-domain-acl.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-domain-acl.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-update-domain-acl.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-update-domain-acl.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-update-domain-acl.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-domain-acl.response.5XX.messages.message`; string, required)
  - `details` (`cws-update-domain-acl.response.5XX.messages.details`; object, optional)
    - `references` (`cws-update-domain-acl.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-domain-acl.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-domain-acl.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-domain-acl.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-domain-acl.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-update-domain-acl.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-update-domain-acl.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-update-domain-acl.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/domain-acls/methods/update/index.md
