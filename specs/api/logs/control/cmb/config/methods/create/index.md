---
title: "Update CMB config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update CMB config

> **Deprecated.**

Path: API Reference › Logs › Control › CMB › Config

`POST /accounts/{account_id}/logs/control/cmb/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/control/cmb/config`

Updates CMB config.

Accepted token permissions (at least one required): `Observability Write`, `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post-accounts-account_id-logs-control-cmb-config.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `allow_out_of_region_access` (`post-accounts-account_id-logs-control-cmb-config.allow_out_of_region_access`; boolean, optional) — Allow out of region access
  - example: `false`
- `regions` (`post-accounts-account_id-logs-control-cmb-config.regions`; string, optional) — Name of the region.
  - maxLength: `256` · pattern: `^[a-z]*$` · example: `"eu"`

## Example request

```json
{
  "allow_out_of_region_access": false,
  "regions": "eu"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/control/cmb/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allow_out_of_region_access":false,"regions":"eu"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cmbConfig = await client.logs.control.cmb.config.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(cmbConfig.allow_out_of_region_access);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cmb_config = client.logs.control.cmb.config.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cmb_config.allow_out_of_region_access)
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
  cmbConfig, err := client.Logs.Control.Cmb.Config.New(context.TODO(), logs.ControlCmbConfigNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    CmbConfig: logs.CmbConfigParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cmbConfig.AllowOutOfRegionAccess)
}

```

## Responses

### 200

Update CMB config response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allow_out_of_region_access": false,
    "regions": "eu"
  }
}
```

- `errors` (`post-accounts-account_id-logs-control-cmb-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logs-control-cmb-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logs-control-cmb-config.response.200.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logs-control-cmb-config.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logs-control-cmb-config.response.200.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logs-control-cmb-config.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logs-control-cmb-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logs-control-cmb-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logs-control-cmb-config.response.200.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logs-control-cmb-config.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logs-control-cmb-config.response.200.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logs-control-cmb-config.response.200.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logs-control-cmb-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logs-control-cmb-config.response.200.result`; object, optional, nullable)
  - `allow_out_of_region_access` (`post-accounts-account_id-logs-control-cmb-config.response.200.result.allow_out_of_region_access`; boolean, optional) — Allow out of region access
    - example: `false`
  - `regions` (`post-accounts-account_id-logs-control-cmb-config.response.200.result.regions`; string, optional) — Name of the region.
    - maxLength: `256` · pattern: `^[a-z]*$` · example: `"eu"`

### 4XX

Update CMB config response failure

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

- `errors` (`post-accounts-account_id-logs-control-cmb-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logs-control-cmb-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logs-control-cmb-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logs-control-cmb-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/control/cmb/config/methods/create/index.md
