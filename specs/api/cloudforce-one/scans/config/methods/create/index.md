---
title: "Create a new Scan Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new Scan Config

Path: API Reference › Cloudforce One › Scans › Config

`POST /accounts/{account_id}/cloudforce-one/scans/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/scans/config`

Creates a new scan configuration for Cloudforce One's network scanning service.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`post_ConfigCreate.path.account_id`; string, required) — Defines the Account ID.

## Request body

- `ips` (`post_ConfigCreate.ips`; array of string, required) — Defines a list of IP addresses or CIDR blocks to scan. The maximum number of total IP addresses allowed is 5000.
  - example: `["1.1.1.1","2606:4700:4700::1111"]`
- `frequency` (`post_ConfigCreate.frequency`; number, optional) — Defines the number of days between each scan (0 = One-off scan).
  - example: `7`
- `ports` (`post_ConfigCreate.ports`; array of string, optional) — Defines a list of ports to scan. Valid values are:"default", "all", or a comma-separated list of ports or range of ports (e.g. ["1-80", "443"]). "default" scans the 100 most commonly open ports.
  - example: `["default"]`

## Example request

```json
{
  "frequency": 7,
  "ips": [
    "1.1.1.1",
    "2606:4700:4700::1111"
  ],
  "ports": [
    "default"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one scans config create \
    --ips <ips>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/scans/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ips":["1.1.1.1","2606:4700:4700::1111"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.cloudforceOne.scans.config.create({
  account_id: 'account_id',
  ips: ['1.1.1.1', '2606:4700:4700::1111'],
});

console.log(config.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
config = client.cloudforce_one.scans.config.create(
    account_id="account_id",
    ips=["1.1.1.1", "2606:4700:4700::1111"],
)
print(config.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  config, err := client.CloudforceOne.Scans.Config.New(context.TODO(), cloudforce_one.ScanConfigNewParams{
    AccountID: cloudflare.F("account_id"),
    IPs: cloudflare.F([]string{"1.1.1.1", "2606:4700:4700::1111"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config.ID)
}

```

## Responses

### 200

Returns the created config.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "abcd1234abcd1234abcd1234abcd1234",
    "frequency": 7,
    "id": "uuid",
    "ips": [
      "1.1.1.1",
      "2606:4700:4700::1111"
    ],
    "ports": [
      "default"
    ]
  }
}
```

- `errors` (`post_ConfigCreate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post_ConfigCreate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post_ConfigCreate.response.200.errors.message`; string, required)
  - `documentation_url` (`post_ConfigCreate.response.200.errors.documentation_url`; string, optional)
  - `source` (`post_ConfigCreate.response.200.errors.source`; object, optional)
    - `pointer` (`post_ConfigCreate.response.200.errors.source.pointer`; string, optional)
- `messages` (`post_ConfigCreate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post_ConfigCreate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post_ConfigCreate.response.200.messages.message`; string, required)
  - `documentation_url` (`post_ConfigCreate.response.200.messages.documentation_url`; string, optional)
  - `source` (`post_ConfigCreate.response.200.messages.source`; object, optional)
    - `pointer` (`post_ConfigCreate.response.200.messages.source.pointer`; string, optional)
- `success` (`post_ConfigCreate.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post_ConfigCreate.response.200.result`; object, optional)
  - `account_id` (`post_ConfigCreate.response.200.result.account_id`; string, required)
    - example: `"abcd1234abcd1234abcd1234abcd1234"`
  - `frequency` (`post_ConfigCreate.response.200.result.frequency`; number, required) — Defines the number of days between each scan (0 = One-off scan).
    - example: `7`
  - `id` (`post_ConfigCreate.response.200.result.id`; string, required) — Defines the Config ID.
    - example: `"uuid"`
  - `ips` (`post_ConfigCreate.response.200.result.ips`; array of string, required) — Defines a list of IP addresses or CIDR blocks to scan. The maximum number of total IP addresses allowed is 5000.
    - example: `["1.1.1.1","2606:4700:4700::1111"]`
  - `ports` (`post_ConfigCreate.response.200.result.ports`; array of string, required) — Defines a list of ports to scan. Valid values are:"default", "all", or a comma-separated list of ports or range of ports (e.g. ["1-80", "443"]). "default" scans the 100 most commonly open ports.
    - example: `["default"]`

### 4XX

Create a new Scan Config failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`post_ConfigCreate.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`post_ConfigCreate.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`post_ConfigCreate.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post_ConfigCreate.response.4XX.messages.message`; string, required)
  - `documentation_url` (`post_ConfigCreate.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`post_ConfigCreate.response.4XX.messages.source`; object, optional)
    - `pointer` (`post_ConfigCreate.response.4XX.messages.source.pointer`; string, optional)
- `success` (`post_ConfigCreate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/scans/config/methods/create/index.md
