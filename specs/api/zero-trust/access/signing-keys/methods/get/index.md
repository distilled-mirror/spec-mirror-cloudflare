---
title: "Get the Access key configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the Access key configuration

Path: API Reference › Zero Trust › Access › Signing Keys

`GET /accounts/{account_id}/access/keys`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/keys`

Gets the Access key rotation settings for an account.

Accepted token permissions (at least one required): `Access: Keys Write`, `Access: Keys Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Access: Organizations, Identity Providers, and Groups Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-key-configuration-get-the-access-key-configuration.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access signing-keys get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/keys \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const key = await client.zeroTrust.access.keys.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(key.days_until_next_rotation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
key = client.zero_trust.access.keys.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(key.days_until_next_rotation)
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
  key, err := client.ZeroTrust.Access.Keys.Get(context.TODO(), zero_trust.AccessKeyGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", key.DaysUntilNextRotation)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_key_configuration" "example_zero_trust_access_key_configuration" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  key_rotation_interval_days = 30
}

# Import an existing cloudflare_zero_trust_access_key_configuration:
# terraform import cloudflare_zero_trust_access_key_configuration.example '<account_id>'

data "cloudflare_zero_trust_access_key_configuration" "example_zero_trust_access_key_configuration" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get the Access key configuration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "days_until_next_rotation": 1,
    "enable_post_quantum_keys": true,
    "key_rotation_interval_days": 30,
    "last_key_rotation_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-key-configuration-get-the-access-key-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-key-configuration-get-the-access-key-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-key-configuration-get-the-access-key-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`access-key-configuration-get-the-access-key-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-key-configuration-get-the-access-key-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`access-key-configuration-get-the-access-key-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-key-configuration-get-the-access-key-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-key-configuration-get-the-access-key-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-key-configuration-get-the-access-key-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`access-key-configuration-get-the-access-key-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-key-configuration-get-the-access-key-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`access-key-configuration-get-the-access-key-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`access-key-configuration-get-the-access-key-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-key-configuration-get-the-access-key-configuration.response.200.result`; object, optional)
  - `days_until_next_rotation` (`access-key-configuration-get-the-access-key-configuration.response.200.result.days_until_next_rotation`; number, optional) — The number of days until the next key rotation.
    - example: `1`
  - `enable_post_quantum_keys` (`access-key-configuration-get-the-access-key-configuration.response.200.result.enable_post_quantum_keys`; boolean, optional) — Whether the account has post-quantum (ML-DSA-44) signing keys. Setting it to `true` provisions them, after which applications can set `assertion_alg`. The keys cannot be removed, so it cannot be set back to `false`. Post-quantum signing keys are currently in beta.
    - default: `false` · example: `true`
  - `key_rotation_interval_days` (`access-key-configuration-get-the-access-key-configuration.response.200.result.key_rotation_interval_days`; number, optional) — The number of days between key rotations.
    - maximum: `365` · minimum: `21` · example: `30`
  - `last_key_rotation_at` (`access-key-configuration-get-the-access-key-configuration.response.200.result.last_key_rotation_at`; string, optional) — The timestamp of the previous key rotation.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get the Access key configuration response failure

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

- `errors` (`access-key-configuration-get-the-access-key-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-key-configuration-get-the-access-key-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-key-configuration-get-the-access-key-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-key-configuration-get-the-access-key-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/signing-keys/methods/get/index.md
