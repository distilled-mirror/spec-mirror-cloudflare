---
title: "Create account commands"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create account commands

Path: API Reference › Zero Trust › DEX › Commands

`POST /accounts/{account_id}/dex/commands`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/commands`

Initiate commands for up to 10 devices per account.

Accepted token permissions (at least one required): `Cloudflare DEX Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`post-commands.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Request body

_Required._

- `commands` (`post-commands.commands`; array of object, required) — List of device-level commands to execute
  - `device_id` (`post-commands.commands.device_id`; string, required) — Unique identifier for the physical device
  - `type` (`post-commands.commands.type`; string, required) — Type of command to execute on the device
    - one of `"pcap"`, `"speed-test"`, `"warp-diag"`
  - `user_email` (`post-commands.commands.user_email`; string, required) — Email tied to the device
  - `args` (`post-commands.commands.args`; one of, optional) — Command arguments. Allowed fields depend on `type`.
    - one of the following:
      - `warp-diag args`
        - `test-all-routes` (`post-commands.commands.args.1.test-all-routes`; boolean, optional) — Test an IP address from all included or excluded ranges. Essentially the same as running 'route get <ip>' and collecting the results. This option may increase the time taken to collect the warp-diag.
          - default: `true`
      - `pcap args`
        - `max-file-size-mb` (`post-commands.commands.args.2.max-file-size-mb`; number, optional) — Maximum file size (in MB) for the capture file. If the capture artifact exceeds the specified max file size, it will NOT be uploaded.
          - minimum: `1` · default: `5`
        - `packet-size-bytes` (`post-commands.commands.args.2.packet-size-bytes`; number, optional) — Maximum number of bytes to save for each packet
          - minimum: `1` · default: `160`
        - `time-limit-min` (`post-commands.commands.args.2.time-limit-min`; number, optional) — Limit on capture duration (in minutes)
          - minimum: `1` · default: `5`
      - `speed-test args`
        - `interfaces` (`post-commands.commands.args.3.interfaces`; array of string, optional) — List of interfaces to run the speed test on
          - one of `"default"`, `"tunnel"`
  - `registration_id` (`post-commands.commands.registration_id`; string, optional) — Unique identifier for the device registration. Required for multi-user devices to target the correct user session.

## Example request

```json
{
  "commands": [
    {
      "args": {
        "test-all-routes": true
      },
      "device_id": "string",
      "registration_id": "string",
      "type": "pcap",
      "user_email": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dex commands create \
    --commands <commands>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/commands \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"commands":[{"device_id":"<device_id>","type":"pcap","user_email":"<user_email>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const command = await client.zeroTrust.dex.commands.create({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  commands: [
    {
      device_id: 'device_id',
      type: 'pcap',
      user_email: 'user_email',
    },
  ],
});

console.log(command.commands);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
command = client.zero_trust.dex.commands.create(
    account_id="01a7362d577a6c3019a474fd6f485823",
    commands=[{
        "device_id": "device_id",
        "type": "pcap",
        "user_email": "user_email",
    }],
)
print(command.commands)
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
  command, err := client.ZeroTrust.DEX.Commands.New(context.TODO(), zero_trust.DEXCommandNewParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    Commands: cloudflare.F([]zero_trust.DEXCommandNewParamsCommand{zero_trust.DEXCommandNewParamsCommand{
      DeviceID: cloudflare.F("device_id"),
      Type: cloudflare.F(zero_trust.DEXCommandNewParamsCommandsTypePCAP),
      UserEmail: cloudflare.F("user_email"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", command.Commands)
}

```

## Responses

### 200

Create commands response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "commands": [
      {
        "args": {
          "property1": "string",
          "property2": "string"
        },
        "device_id": "string",
        "id": "string",
        "registration_id": "string",
        "status": "PENDING_EXEC",
        "type": "string"
      }
    ]
  }
}
```

- `errors` (`post-commands.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-commands.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-commands.response.200.errors.message`; string, required)
  - `documentation_url` (`post-commands.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-commands.response.200.errors.source`; object, optional)
    - `pointer` (`post-commands.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-commands.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-commands.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-commands.response.200.messages.message`; string, required)
  - `documentation_url` (`post-commands.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-commands.response.200.messages.source`; object, optional)
    - `pointer` (`post-commands.response.200.messages.source.pointer`; string, optional)
- `success` (`post-commands.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`post-commands.response.200.result_info`; object, optional)
  - `count` (`post-commands.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`post-commands.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`post-commands.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`post-commands.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`post-commands.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`post-commands.response.200.result`; object, optional)
  - `commands` (`post-commands.response.200.result.commands`; array of object, optional) — List of created commands
    - `args` (`post-commands.response.200.result.commands.args`; map of string, optional) — Command arguments
    - `device_id` (`post-commands.response.200.result.commands.device_id`; string, optional) — Identifier for the device associated with the command
    - `id` (`post-commands.response.200.result.commands.id`; string, optional) — Unique identifier for the command
    - `registration_id` (`post-commands.response.200.result.commands.registration_id`; string, optional) — Unique identifier for the device registration
    - `status` (`post-commands.response.200.result.commands.status`; string, optional) — Current status of the command
      - one of `"PENDING_EXEC"`, `"PENDING_UPLOAD"`, `"SUCCESS"`, `"FAILED"`
    - `type` (`post-commands.response.200.result.commands.type`; string, optional) — Type of the command (e.g., "pcap", "speed-test", or "warp-diag")

### 4XX

Create commands failure response.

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

- `errors` (`post-commands.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-commands.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-commands.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-commands.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/commands/methods/create/index.md
