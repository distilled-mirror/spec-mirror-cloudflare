---
title: "Delete the payload logging key"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete the payload logging key

Path: API Reference › Firewall › Payload Logging

`DELETE /{account_or_zone}/{account_or_zone_id}/firewall/payload_logging/key`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/firewall/payload_logging/key`

Deletes the payload logging public key of the account or zone.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf firewall payload-logging delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/firewall/payload_logging/key \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const payloadLoggingKey = await client.firewall.payloadLogging.delete({ account_id: 'account_id' });

console.log(payloadLoggingKey.public_key);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
payload_logging_key = client.firewall.payload_logging.delete(
    account_id="account_id",
)
print(payload_logging_key.public_key)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  payloadLoggingKey, err := client.Firewall.PayloadLogging.Delete(context.TODO(), firewall.PayloadLoggingDeleteParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", payloadLoggingKey.PublicKey)
}

```

## Responses

### 200

Delete the payload logging key response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "public_key": "Ycig/Zr/pZmklmFUN99nr+taURlYItL91g+NcHGYpB8="
  },
  "success": true
}
```

- `errors` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.errors.message`; string, required)
- `messages` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.messages.message`; string, required)
- `result` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.result`; object, required)
  - `public_key` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.result.public_key`; string, required) — Defines the X25519 public key, as standard base64 of exactly 32 bytes, that encrypts matched payloads. Cloudflare stores only the public key; keep the private key to decrypt logged payloads.
    - maxLength: `44` · minLength: `44` · example: `"Ycig/Zr/pZmklmFUN99nr+taURlYItL91g+NcHGYpB8="`
- `success` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete the payload logging key response failure.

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

- `errors` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`payload-logging-keys-for-an-account-delete-the-payload-logging-key.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/payload-logging/methods/delete/index.md
