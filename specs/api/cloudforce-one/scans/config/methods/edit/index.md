---
title: "Update an existing Scan Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an existing Scan Config

Path: API Reference › Cloudforce One › Scans › Config

`PATCH /accounts/{account_id}/cloudforce-one/scans/config/{config_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/scans/config/{config_id}`

Updates an existing scan configuration in Cloudforce One's network scanning service.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`post_ConfigUpdate.path.account_id`; string, required) — Defines the Account ID.
- `config_id` (`post_ConfigUpdate.path.config_id`; string, required) — Defines the Config ID.

## Request body

- `frequency` (`post_ConfigUpdate.frequency`; number, optional) — Defines the number of days between each scan (0 = One-off scan).
  - example: `7`
- `ips` (`post_ConfigUpdate.ips`; array of string, optional) — Defines a list of IP addresses or CIDR blocks to scan. The maximum number of total IP addresses allowed is 5000.
  - example: `["1.1.1.1","2606:4700:4700::1111"]`
- `ports` (`post_ConfigUpdate.ports`; array of string, optional) — Defines a list of ports to scan. Valid values are:"default", "all", or a comma-separated list of ports or range of ports (e.g. ["1-80", "443"]). "default" scans the 100 most commonly open ports.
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
cf cloudforce-one scans config edit <config-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/scans/config/$CONFIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"frequency":7,"ips":["1.1.1.1","2606:4700:4700::1111"],"ports":["default"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.scans.config.edit('config_id', {
  account_id: 'account_id',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.scans.config.edit(
    config_id="config_id",
    account_id="account_id",
)
print(response.id)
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
  response, err := client.CloudforceOne.Scans.Config.Edit(
    context.TODO(),
    "config_id",
    cloudforce_one.ScanConfigEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Returns the updated config.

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

- `errors` (`post_ConfigUpdate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post_ConfigUpdate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post_ConfigUpdate.response.200.errors.message`; string, required)
  - `documentation_url` (`post_ConfigUpdate.response.200.errors.documentation_url`; string, optional)
  - `source` (`post_ConfigUpdate.response.200.errors.source`; object, optional)
    - `pointer` (`post_ConfigUpdate.response.200.errors.source.pointer`; string, optional)
- `messages` (`post_ConfigUpdate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post_ConfigUpdate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post_ConfigUpdate.response.200.messages.message`; string, required)
  - `documentation_url` (`post_ConfigUpdate.response.200.messages.documentation_url`; string, optional)
  - `source` (`post_ConfigUpdate.response.200.messages.source`; object, optional)
    - `pointer` (`post_ConfigUpdate.response.200.messages.source.pointer`; string, optional)
- `success` (`post_ConfigUpdate.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post_ConfigUpdate.response.200.result`; object, optional)
  - `account_id` (`post_ConfigUpdate.response.200.result.account_id`; string, required)
    - example: `"abcd1234abcd1234abcd1234abcd1234"`
  - `frequency` (`post_ConfigUpdate.response.200.result.frequency`; number, required) — Defines the number of days between each scan (0 = One-off scan).
    - example: `7`
  - `id` (`post_ConfigUpdate.response.200.result.id`; string, required) — Defines the Config ID.
    - example: `"uuid"`
  - `ips` (`post_ConfigUpdate.response.200.result.ips`; array of string, required) — Defines a list of IP addresses or CIDR blocks to scan. The maximum number of total IP addresses allowed is 5000.
    - example: `["1.1.1.1","2606:4700:4700::1111"]`
  - `ports` (`post_ConfigUpdate.response.200.result.ports`; array of string, required) — Defines a list of ports to scan. Valid values are:"default", "all", or a comma-separated list of ports or range of ports (e.g. ["1-80", "443"]). "default" scans the 100 most commonly open ports.
    - example: `["default"]`

### 4XX

Update an Existing Scan Config failure.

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

- `errors` (`post_ConfigUpdate.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`post_ConfigUpdate.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`post_ConfigUpdate.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post_ConfigUpdate.response.4XX.messages.message`; string, required)
  - `documentation_url` (`post_ConfigUpdate.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`post_ConfigUpdate.response.4XX.messages.source`; object, optional)
    - `pointer` (`post_ConfigUpdate.response.4XX.messages.source.pointer`; string, optional)
- `success` (`post_ConfigUpdate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/scans/config/methods/edit/index.md
