---
title: "Get count of devices targeted"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get count of devices targeted

Path: API Reference › Zero Trust › DEX › Overview › Tests › Unique Devices

`GET /accounts/{account_id}/dex/tests/unique-devices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/tests/unique-devices`

Returns unique count of devices that have run synthetic application monitoring tests in the past 7 days.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-tests-unique-devices.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `testName` (`dex-endpoints-tests-unique-devices.query.testName`; string, optional) — Optionally filter results by test name.
- `deviceId` (`dex-endpoints-tests-unique-devices.query.deviceId`; array of string, optional) — Optionally filter result stats to a specific device(s). Cannot be used in combination with colo param.

## Code samples

### cf CLI

```cf
cf zero-trust dex overview tests unique-devices get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/tests/unique-devices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const uniqueDevices = await client.zeroTrust.dex.tests.uniqueDevices.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
});

console.log(uniqueDevices.uniqueDevicesTotal);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
unique_devices = client.zero_trust.dex.tests.unique_devices.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
)
print(unique_devices.unique_devices_total)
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
  uniqueDevices, err := client.ZeroTrust.DEX.Tests.UniqueDevices.List(context.TODO(), zero_trust.DEXTestUniqueDeviceListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", uniqueDevices.UniqueDevicesTotal)
}

```

## Responses

### 200

DEX unique devices targeted response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "uniqueDevicesTotal": 0
  }
}
```

- `errors` (`dex-endpoints-tests-unique-devices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-tests-unique-devices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-tests-unique-devices.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-tests-unique-devices.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-tests-unique-devices.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-tests-unique-devices.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-tests-unique-devices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-tests-unique-devices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-tests-unique-devices.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-tests-unique-devices.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-tests-unique-devices.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-tests-unique-devices.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-tests-unique-devices.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-tests-unique-devices.response.200.result`; object, optional)
  - `uniqueDevicesTotal` (`dex-endpoints-tests-unique-devices.response.200.result.uniqueDevicesTotal`; integer, required) — total number of unique devices

### 4XX

DEX unique devices targeted failure response.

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

- `errors` (`dex-endpoints-tests-unique-devices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-tests-unique-devices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-tests-unique-devices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-tests-unique-devices.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/overview/tests/unique-devices/methods/get/index.md
