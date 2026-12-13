---
title: "Create Web3 Hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Web3 Hostname

Path: API Reference › Web3 › Hostnames

`POST /zones/{zone_id}/web3/hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/web3/hostnames`

Creates a new Web3 hostname for serving decentralized web content.

Accepted token permissions (at least one required): `Web3 Hostnames Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`web3-hostname-create-web3-hostname.path.zone_id`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`web3-hostname-create-web3-hostname.name`; string, required) — Specify the hostname that points to the target gateway via CNAME.
  - maxLength: `255` · example: `"gateway.example.com"`
- `target` (`web3-hostname-create-web3-hostname.target`; string, required) — Specify the target gateway of the hostname.
  - one of `"ethereum"`, `"ipfs"`, `"ipfs_universal_path"` · example: `"ipfs"`
- `description` (`web3-hostname-create-web3-hostname.description`; string, optional) — Specify an optional description of the hostname.
  - maxLength: `500` · example: `"This is my IPFS gateway."`
- `dnslink` (`web3-hostname-create-web3-hostname.dnslink`; string, optional) — Specify the DNSLink value used if the target is ipfs.
  - example: `"/ipns/onboarding.ipfs.cloudflare.com"`

## Example request

```json
{
  "description": "This is my IPFS gateway.",
  "dnslink": "/ipns/onboarding.ipfs.cloudflare.com",
  "name": "gateway.example.com",
  "target": "ipfs"
}
```

## Code samples

### cf CLI

```cf
cf web3 hostnames create \
    --name <name> \
    --target <target>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/web3/hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"gateway.example.com","target":"ipfs"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const hostname = await client.web3.hostnames.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'gateway.example.com',
  target: 'ipfs',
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
hostname = client.web3.hostnames.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="gateway.example.com",
    target="ipfs",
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
  hostname, err := client.Web3.Hostnames.New(context.TODO(), web3.HostnameNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("gateway.example.com"),
    Target: cloudflare.F(web3.HostnameNewParamsTargetIPFS),
  })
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

Create Web3 Hostname response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_on": "2014-01-01T05:20:00.12345Z",
    "description": "This is my IPFS gateway.",
    "dnslink": "/ipns/onboarding.ipfs.cloudflare.com",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "name": "gateway.example.com",
    "status": "active",
    "target": "ipfs"
  },
  "success": true,
  "result_info": {}
}
```

- `errors` (`web3-hostname-create-web3-hostname.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-create-web3-hostname.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-create-web3-hostname.response.200.errors.message`; string, required)
- `messages` (`web3-hostname-create-web3-hostname.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-create-web3-hostname.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-create-web3-hostname.response.200.messages.message`; string, required)
- `result` (`web3-hostname-create-web3-hostname.response.200.result`; object, required)
  - `created_on` (`web3-hostname-create-web3-hostname.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`web3-hostname-create-web3-hostname.response.200.result.description`; string, optional) — Specify an optional description of the hostname.
    - maxLength: `500` · example: `"This is my IPFS gateway."`
  - `dnslink` (`web3-hostname-create-web3-hostname.response.200.result.dnslink`; string, optional) — Specify the DNSLink value used if the target is ipfs.
    - example: `"/ipns/onboarding.ipfs.cloudflare.com"`
  - `id` (`web3-hostname-create-web3-hostname.response.200.result.id`; string, optional) — Specify the identifier of the hostname.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`web3-hostname-create-web3-hostname.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`web3-hostname-create-web3-hostname.response.200.result.name`; string, optional) — Specify the hostname that points to the target gateway via CNAME.
    - maxLength: `255` · example: `"gateway.example.com"`
  - `status` (`web3-hostname-create-web3-hostname.response.200.result.status`; string, optional) — Specifies the status of the hostname's activation.
    - one of `"active"`, `"pending"`, `"deleting"`, `"error"` · example: `"active"`
  - `target` (`web3-hostname-create-web3-hostname.response.200.result.target`; string, optional) — Specify the target gateway of the hostname.
    - one of `"ethereum"`, `"ipfs"`, `"ipfs_universal_path"` · example: `"ipfs"`
- `success` (`web3-hostname-create-web3-hostname.response.200.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`web3-hostname-create-web3-hostname.response.200.result_info`; any of, optional) — Provides the API response.
  - any of the following: `object`, `string`

### 4XX

Create Web3 Hostname error response (4XX).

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

- `errors` (`web3-hostname-create-web3-hostname.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-create-web3-hostname.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-create-web3-hostname.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-create-web3-hostname.response.4XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Create Web3 Hostname response failure.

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

- `errors` (`web3-hostname-create-web3-hostname.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-create-web3-hostname.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-create-web3-hostname.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-create-web3-hostname.response.5XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web3/hostnames/methods/create/index.md
