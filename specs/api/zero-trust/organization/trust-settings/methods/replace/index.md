---
title: "Replace Zero Trust organization trust settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace Zero Trust organization trust settings

Path: API Reference › Zero Trust › Organization › Trust Settings

`PUT /accounts/{account_id}/access/organizations/trust_settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/organizations/trust_settings`

Replaces the trust settings for your Zero Trust organization. Requires the `tenant.unit.update` permission.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`zero-trust-organization-replace-trust-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `grant_trust_to_all_accounts_in_org` (`zero-trust-organization-replace-trust-settings.grant_trust_to_all_accounts_in_org`; boolean, required) — Whether all accounts in the organization are trusted to use this account's cross-account Access resources.
  - example: `false`
- `trusting_accounts` (`zero-trust-organization-replace-trust-settings.trusting_accounts`; array of string, optional) — Explicit account IDs trusted to use this account's cross-account Access resources. At most 100 unique valid account IDs are accepted. Omitted from responses when empty.
  - pattern: `^[0-9a-fA-F]{32}$` · example: `["023e105f4ecef8ad9ca31a8372d0c353"]`

## Example request

```json
{
  "grant_trust_to_all_accounts_in_org": false,
  "trusting_accounts": [
    "023e105f4ecef8ad9ca31a8372d0c353"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust organization trust-settings replace \
    --grant-trust-to-all-accounts-in-org
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/organizations/trust_settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"grant_trust_to_all_accounts_in_org":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.organizations.trustSettings.replace({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  grant_trust_to_all_accounts_in_org: false,
});

console.log(response.grant_trust_to_all_accounts_in_org);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.organizations.trust_settings.replace(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    grant_trust_to_all_accounts_in_org=False,
)
print(response.grant_trust_to_all_accounts_in_org)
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
  response, err := client.ZeroTrust.Organizations.TrustSettings.Replace(context.TODO(), zero_trust.OrganizationTrustSettingReplaceParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    GrantTrustToAllAccountsInOrg: cloudflare.F(false),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.GrantTrustToAllAccountsInOrg)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_organization_trust_settings" "example_zero_trust_organization_trust_settings" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  grant_trust_to_all_accounts_in_org = false
  trusting_accounts = ["023e105f4ecef8ad9ca31a8372d0c353"]
}

# Import an existing cloudflare_zero_trust_organization_trust_settings:
# terraform import cloudflare_zero_trust_organization_trust_settings.example '<account_id>'
```

## Responses

### 200

Replaced Zero Trust organization trust settings

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "grant_trust_to_all_accounts_in_org": false,
    "trusting_accounts": [
      "023e105f4ecef8ad9ca31a8372d0c353"
    ]
  }
}
```

- `errors` (`zero-trust-organization-replace-trust-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-organization-replace-trust-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-organization-replace-trust-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-organization-replace-trust-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-organization-replace-trust-settings.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-organization-replace-trust-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-organization-replace-trust-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-organization-replace-trust-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-organization-replace-trust-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-organization-replace-trust-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-organization-replace-trust-settings.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-organization-replace-trust-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-organization-replace-trust-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-organization-replace-trust-settings.response.200.result`; object, optional)
  - `grant_trust_to_all_accounts_in_org` (`zero-trust-organization-replace-trust-settings.response.200.result.grant_trust_to_all_accounts_in_org`; boolean, required) — Whether all accounts in the organization are trusted to use this account's cross-account Access resources.
    - example: `false`
  - `trusting_accounts` (`zero-trust-organization-replace-trust-settings.response.200.result.trusting_accounts`; array of string, optional) — Explicit account IDs trusted to use this account's cross-account Access resources. At most 100 unique valid account IDs are accepted. Omitted from responses when empty.
    - pattern: `^[0-9a-fA-F]{32}$` · example: `["023e105f4ecef8ad9ca31a8372d0c353"]`

### 4XX

Failed to replace Zero Trust organization trust settings

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`zero-trust-organization-replace-trust-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-organization-replace-trust-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-organization-replace-trust-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-organization-replace-trust-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/organization/trust-settings/methods/replace/index.md
