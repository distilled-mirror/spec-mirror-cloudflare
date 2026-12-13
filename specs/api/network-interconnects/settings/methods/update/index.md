---
title: "Update the current settings for the active account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the current settings for the active account

Path: API Reference › Network Interconnects › Settings

`PUT /accounts/{account_id}/cni/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/settings`

Updates configuration settings for the specified resource or service.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`update_settings.path.account_id`; string, required) — Account tag to update settings for

## Request body

_Required._

- `default_asn` (`update_settings.default_asn`; integer, optional, nullable)
  - format: `int32` · minimum: `0`

## Example request

```json
{
  "default_asn": 0
}
```

## Code samples

### cf CLI

```cf
cf network-interconnects settings update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const setting = await client.networkInterconnects.settings.update({ account_id: 'account_id' });

console.log(setting.default_asn);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.network_interconnects.settings.update(
    account_id="account_id",
)
print(setting.default_asn)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/network_interconnects"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  setting, err := client.NetworkInterconnects.Settings.Update(context.TODO(), network_interconnects.SettingUpdateParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.DefaultASN)
}

```

## Responses

### 200

The active account settings values

#### Example

```json
{
  "default_asn": 0
}
```

- `default_asn` (`update_settings.response.200.default_asn`; integer, required)
  - format: `int32` · minimum: `0`

### 400

Bad request

### 404

Account not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/settings/methods/update/index.md
