---
title: "Delete a Scan Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Scan Config

Path: API Reference › Cloudforce One › Scans › Config

`DELETE /accounts/{account_id}/cloudforce-one/scans/config/{config_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/scans/config/{config_id}`

Deletes a scan configuration from Cloudforce One's network scanning service.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`delete_DeleteScans.path.account_id`; string, required) — Defines the Account ID.
- `config_id` (`delete_DeleteScans.path.config_id`; string, required) — Defines the Config ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one scans config delete <config-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/scans/config/$CONFIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.cloudforceOne.scans.config.delete('config_id', {
  account_id: 'account_id',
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
config = client.cloudforce_one.scans.config.delete(
    config_id="config_id",
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  config, err := client.CloudforceOne.Scans.Config.Delete(
    context.TODO(),
    "config_id",
    cloudforce_one.ScanConfigDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config)
}

```

## Responses

### 200

Delete a Scan Config.

#### Example

```json
{
  "errors": [
    "string"
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "success": true
}
```

- `errors` (`delete_DeleteScans.response.200.errors`; array of string, required)
- `messages` (`delete_DeleteScans.response.200.messages`; array of string, required)
- `result` (`delete_DeleteScans.response.200.result`; object, required)
- `success` (`delete_DeleteScans.response.200.success`; boolean, required)

### 4XX

Delete a Scan Config failure.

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

- `errors` (`delete_DeleteScans.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`delete_DeleteScans.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete_DeleteScans.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete_DeleteScans.response.4XX.messages.message`; string, required)
  - `documentation_url` (`delete_DeleteScans.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`delete_DeleteScans.response.4XX.messages.source`; object, optional)
    - `pointer` (`delete_DeleteScans.response.4XX.messages.source.pointer`; string, optional)
- `success` (`delete_DeleteScans.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/scans/config/methods/delete/index.md
