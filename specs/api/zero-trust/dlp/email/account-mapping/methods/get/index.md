---
title: "Get mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get mapping

Path: API Reference › Zero Trust › DLP › Email › Account Mapping

`GET /accounts/{account_id}/dlp/email/account_mapping`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/email/account_mapping`

Retrieves the email provider mapping configuration for DLP email scanning.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-email-scanner-get-account-mapping.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust dlp email account-mapping get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/email/account_mapping \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const accountMapping = await client.zeroTrust.dlp.email.accountMapping.get({
  account_id: 'account_id',
});

console.log(accountMapping.addin_identifier_token);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account_mapping = client.zero_trust.dlp.email.account_mapping.get(
    account_id="account_id",
)
print(account_mapping.addin_identifier_token)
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
  accountMapping, err := client.ZeroTrust.DLP.Email.AccountMapping.Get(context.TODO(), zero_trust.DLPEmailAccountMappingGetParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accountMapping.AddinIdentifierToken)
}

```

## Responses

### 200

Get Email Scanner Account Mapping response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "addin_identifier_token": "581e0b62-058c-44de-8b45-5952bd445f59",
    "auth_requirements": {
      "allowed_microsoft_organizations": [
        "string"
      ],
      "type": "Org"
    }
  }
}
```

- `errors` (`dlp-email-scanner-get-account-mapping.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-email-scanner-get-account-mapping.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-email-scanner-get-account-mapping.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-email-scanner-get-account-mapping.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-email-scanner-get-account-mapping.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-email-scanner-get-account-mapping.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-email-scanner-get-account-mapping.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-email-scanner-get-account-mapping.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-email-scanner-get-account-mapping.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-email-scanner-get-account-mapping.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-email-scanner-get-account-mapping.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-email-scanner-get-account-mapping.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-email-scanner-get-account-mapping.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-email-scanner-get-account-mapping.response.200.result`; object, optional)
  - `addin_identifier_token` (`dlp-email-scanner-get-account-mapping.response.200.result.addin_identifier_token`; string, required)
    - format: `uuid`
  - `auth_requirements` (`dlp-email-scanner-get-account-mapping.response.200.result.auth_requirements`; dlp\_AddinAuth, required)
    - one of the following:
      - `object`
        - `allowed_microsoft_organizations` (`dlp-email-scanner-get-account-mapping.response.200.result.auth_requirements.1.allowed_microsoft_organizations`; array of string, required)
        - `type` (`dlp-email-scanner-get-account-mapping.response.200.result.auth_requirements.1.type`; string, required)
          - one of `"Org"`
      - `object`
        - `type` (`dlp-email-scanner-get-account-mapping.response.200.result.auth_requirements.2.type`; string, required)
          - one of `"NoAuth"`

### 4XX

Get Email Scanner Account Mapping failure response.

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

- `errors` (`dlp-email-scanner-get-account-mapping.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-email-scanner-get-account-mapping.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-email-scanner-get-account-mapping.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-email-scanner-get-account-mapping.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/email/account-mapping/methods/get/index.md
