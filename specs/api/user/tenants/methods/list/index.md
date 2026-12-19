---
title: "List user tenants"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List user tenants

Path: API Reference › User › Tenants

`GET /user/tenants`

URL: `https://api.cloudflare.com/client/v4/user/tenants`

Lists the Cloudflare tenants in which the authenticated user has direct membership using the
legacy Tenant response shape. Use `GET /organizations` to list Organizations the user can
access, including through hierarchy, using the modern Organization response shape.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### cf CLI

```cf
cf user tenants list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/tenants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tenantListResponse of client.user.tenants.list()) {
  console.log(tenantListResponse.customer_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.user.tenants.list()
page = page.result[0]
print(page.customer_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.User.Tenants.List(context.TODO())
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

The request has succeeded.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": [
    {
      "cdate": "2019-08-24T14:15:22Z",
      "customer_id": "string",
      "edate": "2019-08-24T14:15:22Z",
      "tenant_contacts": {
        "email": "string",
        "website": "string"
      },
      "tenant_labels": [
        "string"
      ],
      "tenant_metadata": {
        "billing_account_type": "string",
        "configuration_account": "string",
        "created_by": "string",
        "dns": {
          "ns_pool": {
            "primary": "string",
            "secondary": "string"
          }
        },
        "flags": {
          "property1": "string",
          "property2": "string"
        },
        "innate_account_entitlements": [
          {
            "allocation": {
              "type": "string",
              "value": true
            },
            "feature": {
              "key": "string"
            }
          }
        ],
        "tenant_entitlements": [
          {
            "allocation": {
              "type": "string",
              "value": true
            },
            "feature": {
              "key": "string"
            }
          }
        ]
      },
      "tenant_name": "string",
      "tenant_network": {
        "choices": {
          "property1": {},
          "property2": {}
        }
      },
      "tenant_status": "string",
      "tenant_tag": "string",
      "tenant_type": "string",
      "tenant_units": [
        {
          "unit_memberships": [
            {
              "member_metadata": {},
              "member_status": "string",
              "member_tag": "string"
            }
          ],
          "unit_metadata": {},
          "unit_name": "string",
          "unit_status": "string",
          "unit_tag": "string"
        }
      ],
      "ui_flags": {
        "show_orgs_ui": true,
        "show_tenants_ui": true
      }
    }
  ]
}
```

- `errors` (`User_listUserTenants.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`User_listUserTenants.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`User_listUserTenants.response.200.messages.code`; integer, required)
  - `message` (`User_listUserTenants.response.200.messages.message`; string, required)
- `success` (`User_listUserTenants.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`User_listUserTenants.response.200.result`; array of object, required) — Tenants in which the authenticated user has direct membership.
  - `cdate` (`User_listUserTenants.response.200.result.cdate`; string, required)
    - format: `date-time`
  - `customer_id` (`User_listUserTenants.response.200.result.customer_id`; string, required, nullable)
  - `edate` (`User_listUserTenants.response.200.result.edate`; string, required)
    - format: `date-time`
  - `tenant_contacts` (`User_listUserTenants.response.200.result.tenant_contacts`; object, required)
    - `email` (`User_listUserTenants.response.200.result.tenant_contacts.email`; string, optional)
    - `website` (`User_listUserTenants.response.200.result.tenant_contacts.website`; string, optional)
  - `tenant_labels` (`User_listUserTenants.response.200.result.tenant_labels`; array of string, required, nullable)
  - `tenant_metadata` (`User_listUserTenants.response.200.result.tenant_metadata`; object, required)
    - `billing_account_type` (`User_listUserTenants.response.200.result.tenant_metadata.billing_account_type`; string, optional)
    - `configuration_account` (`User_listUserTenants.response.200.result.tenant_metadata.configuration_account`; string, optional)
    - `created_by` (`User_listUserTenants.response.200.result.tenant_metadata.created_by`; string, optional)
    - `dns` (`User_listUserTenants.response.200.result.tenant_metadata.dns`; object, optional)
      - `ns_pool` (`User_listUserTenants.response.200.result.tenant_metadata.dns.ns_pool`; object, required)
        - `primary` (`User_listUserTenants.response.200.result.tenant_metadata.dns.ns_pool.primary`; string, required, nullable)
        - `secondary` (`User_listUserTenants.response.200.result.tenant_metadata.dns.ns_pool.secondary`; string, required, nullable)
    - `flags` (`User_listUserTenants.response.200.result.tenant_metadata.flags`; map of string, optional)
    - `innate_account_entitlements` (`User_listUserTenants.response.200.result.tenant_metadata.innate_account_entitlements`; array of object, optional)
      - `allocation` (`User_listUserTenants.response.200.result.tenant_metadata.innate_account_entitlements.allocation`; object, required)
        - `type` (`User_listUserTenants.response.200.result.tenant_metadata.innate_account_entitlements.allocation.type`; string, required)
        - `value` (`User_listUserTenants.response.200.result.tenant_metadata.innate_account_entitlements.allocation.value`; organizations\_UserTenantAllocationValue, required)
          - any of the following:
            - `boolean`
            - `number`
            - `string`
            - `object`
            - `array<unknown>`
              - any of the following:
                - `boolean`
                - `number`
                - `string`
                - `object`
                - `array<unknown>`
      - `feature` (`User_listUserTenants.response.200.result.tenant_metadata.innate_account_entitlements.feature`; object, required)
        - `key` (`User_listUserTenants.response.200.result.tenant_metadata.innate_account_entitlements.feature.key`; string, required)
    - `tenant_entitlements` (`User_listUserTenants.response.200.result.tenant_metadata.tenant_entitlements`; array of object, optional)
      - `allocation` (`User_listUserTenants.response.200.result.tenant_metadata.tenant_entitlements.allocation`; object, required)
        - `type` (`User_listUserTenants.response.200.result.tenant_metadata.tenant_entitlements.allocation.type`; string, required)
        - `value` (`User_listUserTenants.response.200.result.tenant_metadata.tenant_entitlements.allocation.value`; organizations\_UserTenantAllocationValue, required)
          - any of the following:
            - `boolean`
            - `number`
            - `string`
            - `object`
            - `array<unknown>`
              - any of the following:
                - `boolean`
                - `number`
                - `string`
                - `object`
                - `array<unknown>`
      - `feature` (`User_listUserTenants.response.200.result.tenant_metadata.tenant_entitlements.feature`; object, required)
        - `key` (`User_listUserTenants.response.200.result.tenant_metadata.tenant_entitlements.feature.key`; string, required)
  - `tenant_name` (`User_listUserTenants.response.200.result.tenant_name`; string, required)
  - `tenant_network` (`User_listUserTenants.response.200.result.tenant_network`; object, required)
    - `choices` (`User_listUserTenants.response.200.result.tenant_network.choices`; map of object, optional)
  - `tenant_status` (`User_listUserTenants.response.200.result.tenant_status`; string, required)
  - `tenant_tag` (`User_listUserTenants.response.200.result.tenant_tag`; string, required)
  - `tenant_type` (`User_listUserTenants.response.200.result.tenant_type`; string, required)
  - `tenant_units` (`User_listUserTenants.response.200.result.tenant_units`; array of object, required, nullable)
    - `unit_memberships` (`User_listUserTenants.response.200.result.tenant_units.unit_memberships`; array of object, required, nullable)
      - `member_metadata` (`User_listUserTenants.response.200.result.tenant_units.unit_memberships.member_metadata`; object, required)
      - `member_status` (`User_listUserTenants.response.200.result.tenant_units.unit_memberships.member_status`; string, required)
      - `member_tag` (`User_listUserTenants.response.200.result.tenant_units.unit_memberships.member_tag`; string, required)
    - `unit_metadata` (`User_listUserTenants.response.200.result.tenant_units.unit_metadata`; object, required)
    - `unit_name` (`User_listUserTenants.response.200.result.tenant_units.unit_name`; string, required)
    - `unit_status` (`User_listUserTenants.response.200.result.tenant_units.unit_status`; string, required)
    - `unit_tag` (`User_listUserTenants.response.200.result.tenant_units.unit_tag`; string, required)
  - `ui_flags` (`User_listUserTenants.response.200.result.ui_flags`; object, required) — Which top-level dashboard experiences to render for this tenant; both may be true.
    - `show_orgs_ui` (`User_listUserTenants.response.200.result.ui_flags.show_orgs_ui`; boolean, required) — Render the Organizations experience for this tenant.
    - `show_tenants_ui` (`User_listUserTenants.response.200.result.ui_flags.show_tenants_ui`; boolean, required) — Render the legacy Tenants experience for this tenant.

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`User_listUserTenants.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`User_listUserTenants.response.4XX.errors.code`; integer, required)
  - `message` (`User_listUserTenants.response.4XX.errors.message`; string, required)
- `messages` (`User_listUserTenants.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`User_listUserTenants.response.4XX.messages.code`; integer, required)
  - `message` (`User_listUserTenants.response.4XX.messages.message`; string, required)
- `success` (`User_listUserTenants.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`User_listUserTenants.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

### 5XX

The request failed due to a server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`User_listUserTenants.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`User_listUserTenants.response.5XX.errors.code`; integer, required)
  - `message` (`User_listUserTenants.response.5XX.errors.message`; string, required)
- `messages` (`User_listUserTenants.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`User_listUserTenants.response.5XX.messages.code`; integer, required)
  - `message` (`User_listUserTenants.response.5XX.messages.message`; string, required)
- `success` (`User_listUserTenants.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`User_listUserTenants.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/user/tenants/methods/list/index.md
