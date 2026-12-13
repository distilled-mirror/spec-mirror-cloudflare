---
title: "Get Zero Trust certificate configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Zero Trust certificate configuration

> **Deprecated.**

Path: API Reference › Zero Trust › Gateway › Configurations › Custom Certificate

`GET /accounts/{account_id}/gateway/configuration/custom_certificate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/configuration/custom_certificate`

Retrieve the current Zero Trust certificate configuration.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-get-zero-trust-certificate-configuration.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/configuration/custom_certificate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customCertificateSettings =
  await client.zeroTrust.gateway.configurations.customCertificate.get({
    account_id: '699d98642c564d2e855e9661899b7252',
  });

console.log(customCertificateSettings.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_certificate_settings = client.zero_trust.gateway.configurations.custom_certificate.get(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(custom_certificate_settings.id)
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
  customCertificateSettings, err := client.ZeroTrust.Gateway.Configurations.CustomCertificate.Get(context.TODO(), zero_trust.GatewayConfigurationCustomCertificateGetParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customCertificateSettings.ID)
}

```

## Responses

### 200

Zero Trust account configuration response.

#### Example

```json
{
  "binding_status": "pending_deployment",
  "enabled": true,
  "id": "d1b364c5-1311-466e-a194-f0e943e0799f",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

- `enabled` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.200.enabled`; boolean, required, nullable) — Specify whether to enable a custom certificate authority for signing Gateway traffic.
  - example: `true`
- `binding_status` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.200.binding_status`; string, optional) — Indicate the internal certificate status.
  - example: `"pending_deployment"`
- `id` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.200.id`; string, optional) — Specify the UUID of the certificate (ID from MTLS certificate store).
  - example: `"d1b364c5-1311-466e-a194-f0e943e0799f"`
- `updated_at` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.200.updated_at`; string, optional)
  - format: `date-time`

### 4XX

Zero Trust account configuration response failure.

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

- `errors` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-get-zero-trust-certificate-configuration.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/configurations/custom-certificate/methods/get/index.md
