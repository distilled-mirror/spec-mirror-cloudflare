---
title: "Get override codes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get override codes

Path: API Reference › Zero Trust › Devices › Registrations › Override Codes

`GET /accounts/{account_id}/devices/registrations/{registration_id}/override_codes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/registrations/{registration_id}/override_codes`

Fetches one-time use admin override codes for a registration. This relies on the **Admin Override** setting being enabled in your device configuration.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-registration-override-codes.path.account_id`; string, required)
- `registration_id` (`get-registration-override-codes.path.registration_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust devices registrations override-codes get <registration-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/registrations/$REGISTRATION_ID/override_codes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const overrideCode = await client.zeroTrust.devices.overrideCodes.get('registration_id', {
  account_id: 'account_id',
});

console.log(overrideCode.disable_for_time);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
override_code = client.zero_trust.devices.override_codes.get(
    registration_id="registration_id",
    account_id="account_id",
)
print(override_code.disable_for_time)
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
  overrideCode, err := client.ZeroTrust.Devices.OverrideCodes.Get(
    context.TODO(),
    "registration_id",
    zero_trust.DeviceOverrideCodeGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", overrideCode.DisableForTime)
}

```

## Responses

### 200

Get admin override codes for a registration response.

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
  "result": {
    "disable_for_time": {
      "property1": "string",
      "property2": "string"
    }
  },
  "success": true
}
```

- `errors` (`get-registration-override-codes.response.200.errors`; array of object, required)
  - `code` (`get-registration-override-codes.response.200.errors.code`; integer, required)
  - `message` (`get-registration-override-codes.response.200.errors.message`; string, required)
- `messages` (`get-registration-override-codes.response.200.messages`; array of object, required)
  - `code` (`get-registration-override-codes.response.200.messages.code`; integer, required)
  - `message` (`get-registration-override-codes.response.200.messages.message`; string, required)
- `result` (`get-registration-override-codes.response.200.result`; object, required)
  - `disable_for_time` (`get-registration-override-codes.response.200.result.disable_for_time`; map of string, optional) — Admin override codes keyed by the number of hours they remain valid.
- `success` (`get-registration-override-codes.response.200.success`; boolean, required) — Whether the API call was successful.

### 4XX

Client error response.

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

- `errors` (`get-registration-override-codes.response.4XX.errors`; array of object, required)
  - `code` (`get-registration-override-codes.response.4XX.errors.code`; integer, required)
  - `message` (`get-registration-override-codes.response.4XX.errors.message`; string, required)
- `messages` (`get-registration-override-codes.response.4XX.messages`; array of object, required)
  - `code` (`get-registration-override-codes.response.4XX.messages.code`; integer, required)
  - `message` (`get-registration-override-codes.response.4XX.messages.message`; string, required)
- `result` (`get-registration-override-codes.response.4XX.result`; object, required, nullable)
- `success` (`get-registration-override-codes.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/registrations/override-codes/methods/get/index.md
