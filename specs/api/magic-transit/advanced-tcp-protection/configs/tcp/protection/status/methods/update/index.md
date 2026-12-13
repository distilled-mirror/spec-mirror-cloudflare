---
title: "Update protection status."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update protection status.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Protection › Status

`PATCH /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_protection_status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_protection_status`

Update the protection status of the account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateProtectionStatus.path.account_id`; string, required) — The account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The update to apply to the protection status.

- `enabled` (`updateProtectionStatus.enabled`; boolean, required) — Enables or disables protection.

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp protection status update \
    --enabled
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_protection_status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.DDoSProtection.advancedTCPProtection.status.edit({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
});

console.log(response.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ddos_protection.advanced_tcp_protection.status.edit(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
)
print(response.enabled)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ddos_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DDoSProtection.AdvancedTCPProtection.Status.Edit(context.TODO(), ddos_protection.AdvancedTCPProtectionStatusEditParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Enabled: cloudflare.F(true),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Enabled)
}

```

## Responses

### 200

Update protection status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": true
  }
}
```

- `errors` (`updateProtectionStatus.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updateProtectionStatus.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateProtectionStatus.response.200.errors.message`; string, required)
  - `documentation_url` (`updateProtectionStatus.response.200.errors.documentation_url`; string, optional)
  - `source` (`updateProtectionStatus.response.200.errors.source`; object, optional)
    - `pointer` (`updateProtectionStatus.response.200.errors.source.pointer`; string, optional)
- `messages` (`updateProtectionStatus.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updateProtectionStatus.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateProtectionStatus.response.200.messages.message`; string, required)
  - `documentation_url` (`updateProtectionStatus.response.200.messages.documentation_url`; string, optional)
  - `source` (`updateProtectionStatus.response.200.messages.source`; object, optional)
    - `pointer` (`updateProtectionStatus.response.200.messages.source.pointer`; string, optional)
- `success` (`updateProtectionStatus.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updateProtectionStatus.response.200.result`; object, optional)
  - `enabled` (`updateProtectionStatus.response.200.result.enabled`; boolean, required)

### 4XX

Update protection status failure.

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

- `errors` (`updateProtectionStatus.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateProtectionStatus.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updateProtectionStatus.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateProtectionStatus.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/protection/status/methods/update/index.md
