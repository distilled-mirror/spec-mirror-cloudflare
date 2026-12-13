---
title: "Delete CMB config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete CMB config

> **Deprecated.**

Path: API Reference › Logs › Control › CMB › Config

`DELETE /accounts/{account_id}/logs/control/cmb/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/control/cmb/config`

Deletes CMB config.

Accepted token permissions (at least one required): `Observability Write`, `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-accounts-account_id-logs-control-cmb-config.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/control/cmb/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.logs.control.cmb.config.delete({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(config);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
config = client.logs.control.cmb.config.delete(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(config)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  config, err := client.Logs.Control.Cmb.Config.Delete(context.TODO(), logs.ControlCmbConfigDeleteParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config)
}

```

## Responses

### 200

Delete CMB config response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": null
}
```

- `errors` (`delete-accounts-account_id-logs-control-cmb-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-accounts-account_id-logs-control-cmb-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-accounts-account_id-logs-control-cmb-config.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-accounts-account_id-logs-control-cmb-config.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-accounts-account_id-logs-control-cmb-config.response.200.errors.source`; object, optional)
    - `pointer` (`delete-accounts-account_id-logs-control-cmb-config.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-accounts-account_id-logs-control-cmb-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-accounts-account_id-logs-control-cmb-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-accounts-account_id-logs-control-cmb-config.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-accounts-account_id-logs-control-cmb-config.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-accounts-account_id-logs-control-cmb-config.response.200.messages.source`; object, optional)
    - `pointer` (`delete-accounts-account_id-logs-control-cmb-config.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-accounts-account_id-logs-control-cmb-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-accounts-account_id-logs-control-cmb-config.response.200.result`; object, optional, nullable)
  - one of `null`

### 4XX

Delete CMB config response failure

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

- `errors` (`delete-accounts-account_id-logs-control-cmb-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`delete-accounts-account_id-logs-control-cmb-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`delete-accounts-account_id-logs-control-cmb-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`delete-accounts-account_id-logs-control-cmb-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/control/cmb/config/methods/delete/index.md
