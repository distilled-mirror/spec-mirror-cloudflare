---
title: "Delete Web3 Hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Web3 Hostname

Path: API Reference › Web3 › Hostnames

`DELETE /zones/{zone_id}/web3/hostnames/{identifier}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/web3/hostnames/{identifier}`

Deletes a Web3 hostname and its configuration from the zone.

Accepted token permissions (at least one required): `Web3 Hostnames Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`web3-hostname-delete-web3-hostname.path.identifier`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`web3-hostname-delete-web3-hostname.path.zone_id`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf web3 hostnames delete <identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/web3/hostnames/$IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const hostname = await client.web3.hostnames.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(hostname.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
hostname = client.web3.hostnames.delete(
    identifier="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(hostname.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/web3"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  hostname, err := client.Web3.Hostnames.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    web3.HostnameDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", hostname.ID)
}

```

### Terraform

```terraform
resource "cloudflare_web3_hostname" "example_web3_hostname" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "gateway.example.com"
  target = "ipfs"
  description = "This is my IPFS gateway."
  dnslink = "/ipns/onboarding.ipfs.cloudflare.com"
}

# Import an existing cloudflare_web3_hostname:
# terraform import cloudflare_web3_hostname.example '<zone_id>/<identifier>'
```

## Responses

### 200

Delete Web3 Hostname response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  },
  "success": true
}
```

- `errors` (`web3-hostname-delete-web3-hostname.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-delete-web3-hostname.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-delete-web3-hostname.response.200.errors.message`; string, required)
- `messages` (`web3-hostname-delete-web3-hostname.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-delete-web3-hostname.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-delete-web3-hostname.response.200.messages.message`; string, required)
- `result` (`web3-hostname-delete-web3-hostname.response.200.result`; object, required, nullable)
  - `id` (`web3-hostname-delete-web3-hostname.response.200.result.id`; string, required) — Specify the identifier of the hostname.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `success` (`web3-hostname-delete-web3-hostname.response.200.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete Web3 Hostname error response (4XX).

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

- `errors` (`web3-hostname-delete-web3-hostname.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-delete-web3-hostname.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-delete-web3-hostname.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-delete-web3-hostname.response.4XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Delete Web3 Hostname response failure.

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

- `errors` (`web3-hostname-delete-web3-hostname.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-delete-web3-hostname.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-delete-web3-hostname.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-delete-web3-hostname.response.5XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web3/hostnames/methods/delete/index.md
