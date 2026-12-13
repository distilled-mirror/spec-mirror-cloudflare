---
title: "Rotate Zero Trust SSH account seed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rotate Zero Trust SSH account seed

Path: API Reference › Zero Trust › Access › Infrastructure › Audit SSH Settings

`POST /accounts/{account_id}/gateway/audit_ssh_settings/rotate_seed`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/audit_ssh_settings/rotate_seed`

Rotate the SSH account seed that generates the host key identity when connecting through the Cloudflare SSH Proxy.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-rotate-ssh-account-seed.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust access infrastructure audit-ssh-settings rotate-seed
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/audit_ssh_settings/rotate_seed \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gatewaySettings = await client.zeroTrust.gateway.auditSSHSettings.rotateSeed({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(gatewaySettings.seed_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateway_settings = client.zero_trust.gateway.audit_ssh_settings.rotate_seed(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(gateway_settings.seed_id)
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
  gatewaySettings, err := client.ZeroTrust.Gateway.AuditSSHSettings.RotateSeed(context.TODO(), zero_trust.GatewayAuditSSHSettingRotateSeedParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gatewaySettings.SeedID)
}

```

## Responses

### 200

Rotate Zero Trust SSH account seed response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "public_key": "1pyl6I1tL7xfJuFYVzXlUW8uXXlpxegHXBzGCBKaSFA=",
    "seed_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-rotate-ssh-account-seed.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-rotate-ssh-account-seed.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-rotate-ssh-account-seed.response.200.errors.message`; string, required)
- `messages` (`zero-trust-rotate-ssh-account-seed.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-rotate-ssh-account-seed.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-rotate-ssh-account-seed.response.200.messages.message`; string, required)
- `success` (`zero-trust-rotate-ssh-account-seed.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-rotate-ssh-account-seed.response.200.result`; object, optional)
  - `created_at` (`zero-trust-rotate-ssh-account-seed.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `public_key` (`zero-trust-rotate-ssh-account-seed.response.200.result.public_key`; string, optional) — Provide the Base64-encoded HPKE public key that encrypts SSH session logs. See https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/use-cases/ssh/ssh-infrastructure-access/#enable-ssh-command-logging.
    - example: `"1pyl6I1tL7xfJuFYVzXlUW8uXXlpxegHXBzGCBKaSFA="`
  - `seed_id` (`zero-trust-rotate-ssh-account-seed.response.200.result.seed_id`; string, optional) — Identify the seed ID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`zero-trust-rotate-ssh-account-seed.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Rotate Zero Trust SSH account seed response failure.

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

- `errors` (`zero-trust-rotate-ssh-account-seed.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-rotate-ssh-account-seed.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-rotate-ssh-account-seed.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-rotate-ssh-account-seed.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-rotate-ssh-account-seed.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-rotate-ssh-account-seed.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/infrastructure/audit-ssh-settings/methods/rotate-seed/index.md
