---
title: "Get protection status."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get protection status.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Protection › Status

`GET /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_protection_status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_protection_status`

Get the protection status of the account.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getProtectionStatus.path.account_id`; string, required) — The account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp protection status get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_protection_status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const status = await client.DDoSProtection.advancedTCPProtection.status.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(status.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
status = client.ddos_protection.advanced_tcp_protection.status.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(status.enabled)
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
  status, err := client.DDoSProtection.AdvancedTCPProtection.Status.Get(context.TODO(), ddos_protection.AdvancedTCPProtectionStatusGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", status.Enabled)
}

```

## Responses

### 200

Get protection status response.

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

- `errors` (`getProtectionStatus.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getProtectionStatus.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getProtectionStatus.response.200.errors.message`; string, required)
  - `documentation_url` (`getProtectionStatus.response.200.errors.documentation_url`; string, optional)
  - `source` (`getProtectionStatus.response.200.errors.source`; object, optional)
    - `pointer` (`getProtectionStatus.response.200.errors.source.pointer`; string, optional)
- `messages` (`getProtectionStatus.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getProtectionStatus.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getProtectionStatus.response.200.messages.message`; string, required)
  - `documentation_url` (`getProtectionStatus.response.200.messages.documentation_url`; string, optional)
  - `source` (`getProtectionStatus.response.200.messages.source`; object, optional)
    - `pointer` (`getProtectionStatus.response.200.messages.source.pointer`; string, optional)
- `success` (`getProtectionStatus.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getProtectionStatus.response.200.result`; object, optional)
  - `enabled` (`getProtectionStatus.response.200.result.enabled`; boolean, required)

### 4XX

Get protection status failure.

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

- `errors` (`getProtectionStatus.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getProtectionStatus.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getProtectionStatus.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getProtectionStatus.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/protection/status/methods/get/index.md
