---
title: "Delete a specified CNI object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a specified CNI object

Path: API Reference › Network Interconnects › CNIs

`DELETE /accounts/{account_id}/cni/cnis/{cni}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/cnis/{cni}`

Permanently removes a Cloud Network Interconnect (CNI) configuration. The private network
connection will be terminated.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `cni` (`delete_cni.path.cni`; string, required) — CNI ID to retrieve information about
  - format: `uuid`
- `account_id` (`delete_cni.path.account_id`; string, required) — Customer account tag

## Code samples

### cf CLI

```cf
cf network-interconnects cnis delete <cni>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/cnis/$CNI \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.networkInterconnects.cnis.delete('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.network_interconnects.cnis.delete(
    cni="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  err := client.NetworkInterconnects.CNIs.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    network_interconnects.CNIDeleteParams{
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

CNI has been successfully deleted

### 400

Bad request

### 404

CNI not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/cnis/methods/delete/index.md
