---
title: "Get the Latest Scan Result"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the Latest Scan Result

Path: API Reference › Cloudforce One › Scans › Results

`GET /accounts/{account_id}/cloudforce-one/scans/results/{config_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/scans/results/{config_id}`

Retrieves the latest scan results for a Cloudforce One scan configuration, including discovered open ports.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_GetOpenPorts.path.account_id`; string, required) — Defines the Account ID.
- `config_id` (`get_GetOpenPorts.path.config_id`; string, required) — Defines the Config ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one scans results get <config-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/scans/results/$CONFIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const result = await client.cloudforceOne.scans.results.get('config_id', {
  account_id: 'account_id',
});

console.log(result['1.1.1.1']);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
result = client.cloudforce_one.scans.results.get(
    config_id="config_id",
    account_id="account_id",
)
print(result._1._1._1._1)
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
  result, err := client.CloudforceOne.Scans.Results.Get(
    context.TODO(),
    "config_id",
    cloudforce_one.ScanResultGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", result.Number1.Number1.Number1.Number1)
}

```

## Responses

### 200

Returns Current Open Ports.

#### Example

```json
{
  "errors": [
    "string"
  ],
  "messages": [
    "string"
  ],
  "result": {
    "1.1.1.1": [
      {
        "number": 8080,
        "proto": "tcp",
        "status": "open"
      }
    ]
  },
  "success": true
}
```

- `errors` (`get_GetOpenPorts.response.200.errors`; array of string, required)
- `messages` (`get_GetOpenPorts.response.200.messages`; array of string, required)
- `result` (`get_GetOpenPorts.response.200.result`; object, required)
  - `1.1.1.1` (`get_GetOpenPorts.response.200.result.1.1.1.1`; array of object, required)
    - `number` (`get_GetOpenPorts.response.200.result.1.1.1.1.number`; number, optional)
      - example: `8080`
    - `proto` (`get_GetOpenPorts.response.200.result.1.1.1.1.proto`; string, optional)
      - example: `"tcp"`
    - `status` (`get_GetOpenPorts.response.200.result.1.1.1.1.status`; string, optional)
      - example: `"open"`
- `success` (`get_GetOpenPorts.response.200.success`; boolean, required)

### 4XX

Get the Latest Scan Result failure.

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

- `errors` (`get_GetOpenPorts.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`get_GetOpenPorts.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`get_GetOpenPorts.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get_GetOpenPorts.response.4XX.messages.message`; string, required)
  - `documentation_url` (`get_GetOpenPorts.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`get_GetOpenPorts.response.4XX.messages.source`; object, optional)
    - `pointer` (`get_GetOpenPorts.response.4XX.messages.source.pointer`; string, optional)
- `success` (`get_GetOpenPorts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/scans/results/methods/get/index.md
