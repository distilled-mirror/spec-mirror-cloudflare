---
title: "Get the current status of an interconnect object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the current status of an interconnect object

Path: API Reference › Network Interconnects › Interconnects

`GET /accounts/{account_id}/cni/interconnects/{icon}/status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/interconnects/{icon}/status`

Gets the current operational status of a network interconnect, including link state and
traffic metrics.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `icon` (`get_interconnect_status.path.icon`; string, required) — Interconnect name to retrieve information about
- `account_id` (`get_interconnect_status.path.account_id`; string, required) — Customer account tag

## Code samples

### cf CLI

```cf
cf network-interconnects interconnects status <icon>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/interconnects/$ICON/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.networkInterconnects.interconnects.status('icon', {
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.network_interconnects.interconnects.status(
    icon="icon",
    account_id="account_id",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/network_interconnects"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.NetworkInterconnects.Interconnects.Status(
    context.TODO(),
    "icon",
    network_interconnects.InterconnectStatusParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Current interconnect status

#### Example

```json
{
  "state": "Pending"
}
```

One of the following:

- `object`
  - `state` (`get_interconnect_status.response.200.1.state`; string, required)
    - one of `"Pending"`
- `object`
  - `state` (`get_interconnect_status.response.200.2.state`; string, required)
    - one of `"Down"`
  - `reason` (`get_interconnect_status.response.200.2.reason`; string, optional, nullable) — Diagnostic information, if available
- `object`
  - `state` (`get_interconnect_status.response.200.3.state`; string, required)
    - one of `"Unhealthy"`
  - `reason` (`get_interconnect_status.response.200.3.reason`; string, optional, nullable) — Diagnostic information, if available
- `object`
  - `state` (`get_interconnect_status.response.200.4.state`; string, required)
    - one of `"Healthy"`

Discriminator: `state`

### 400

Bad request

### 404

Interconnect not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/interconnects/methods/status/index.md
