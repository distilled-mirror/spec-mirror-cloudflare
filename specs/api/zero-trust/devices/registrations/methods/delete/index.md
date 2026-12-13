---
title: "Delete registration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete registration

Path: API Reference › Zero Trust › Devices › Registrations

`DELETE /accounts/{account_id}/devices/registrations/{registration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/registrations/{registration_id}`

Deletes a WARP registration.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `registration_id` (`delete-registration.path.registration_id`; string, required)
- `account_id` (`delete-registration.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust devices registrations delete <registration-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/registrations/$REGISTRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registration = await client.zeroTrust.devices.registrations.delete('registration_id', {
  account_id: 'account_id',
});

console.log(registration);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registration = client.zero_trust.devices.registrations.delete(
    registration_id="registration_id",
    account_id="account_id",
)
print(registration)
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
  registration, err := client.ZeroTrust.Devices.Registrations.Delete(
    context.TODO(),
    "registration_id",
    zero_trust.DeviceRegistrationDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registration)
}

```

## Responses

### 200

Registration deleted response.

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
  "success": true
}
```

- `errors` (`delete-registration.response.200.errors`; array of object, required)
  - `code` (`delete-registration.response.200.errors.code`; integer, required)
  - `message` (`delete-registration.response.200.errors.message`; string, required)
- `messages` (`delete-registration.response.200.messages`; array of object, required)
  - `code` (`delete-registration.response.200.messages.code`; integer, required)
  - `message` (`delete-registration.response.200.messages.message`; string, required)
- `success` (`delete-registration.response.200.success`; boolean, required) — Whether the API call was successful.
- `result` (`delete-registration.response.200.result`; object, optional, nullable)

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

- `errors` (`delete-registration.response.4XX.errors`; array of object, required)
  - `code` (`delete-registration.response.4XX.errors.code`; integer, required)
  - `message` (`delete-registration.response.4XX.errors.message`; string, required)
- `messages` (`delete-registration.response.4XX.messages`; array of object, required)
  - `code` (`delete-registration.response.4XX.messages.code`; integer, required)
  - `message` (`delete-registration.response.4XX.messages.message`; string, required)
- `result` (`delete-registration.response.4XX.result`; object, required, nullable)
- `success` (`delete-registration.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/registrations/methods/delete/index.md
