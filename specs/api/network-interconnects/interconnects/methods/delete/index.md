---
title: "Delete an interconnect object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an interconnect object

Path: API Reference › Network Interconnects › Interconnects

`DELETE /accounts/{account_id}/cni/interconnects/{icon}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/interconnects/{icon}`

Permanently removes a network interconnect configuration. The physical or virtual connection
will be terminated.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `icon` (`delete_interconnect.path.icon`; string, required) — Interconnect name to retrieve information about
- `account_id` (`delete_interconnect.path.account_id`; string, required) — Customer account tag

## Code samples

### cf CLI

```cf
cf network-interconnects interconnects delete <icon>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/interconnects/$ICON \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.networkInterconnects.interconnects.delete('icon', { account_id: 'account_id' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.network_interconnects.interconnects.delete(
    icon="icon",
    account_id="account_id",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/network_interconnects"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.NetworkInterconnects.Interconnects.Delete(
    context.TODO(),
    "icon",
    network_interconnects.InterconnectDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 200

Successfully deleted interconnect

### 400

Bad request

### 404

Interconnect not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/interconnects/methods/delete/index.md
