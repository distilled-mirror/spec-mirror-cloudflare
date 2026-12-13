---
title: "Generate the Letter of Authorization (LOA) for a given interconnect"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate the Letter of Authorization (LOA) for a given interconnect

Path: API Reference › Network Interconnects › Interconnects

`GET /accounts/{account_id}/cni/interconnects/{icon}/loa`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/interconnects/{icon}/loa`

Downloads the Letter of Authorization (LOA) for a network interconnect, required for
physical cross-connect provisioning.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `icon` (`get_interconnect_loa.path.icon`; string, required) — Interconnect name to retrieve information about
- `account_id` (`get_interconnect_loa.path.account_id`; string, required) — Customer account tag

## Query parameters

- `name` (`get_interconnect_loa.query.name`; string, optional) — Custom name to use in the LOA instead of the account name (200 Character limit)

## Code samples

### cf CLI

```cf
cf network-interconnects interconnects loa <icon>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/interconnects/$ICON/loa \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.networkInterconnects.interconnects.loa('icon', { account_id: 'account_id' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.network_interconnects.interconnects.loa(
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
  err := client.NetworkInterconnects.Interconnects.LOA(
    context.TODO(),
    "icon",
    network_interconnects.InterconnectLOAParams{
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

Generated LOA in PDF format

### 400

Bad request

### 404

Interconnect not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/interconnects/methods/loa/index.md
