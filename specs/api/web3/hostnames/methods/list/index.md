---
title: "List Web3 Hostnames"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Web3 Hostnames

Path: API Reference › Web3 › Hostnames

`GET /zones/{zone_id}/web3/hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/web3/hostnames`

Lists all Web3 hostnames configured for the zone.

Accepted token permissions (at least one required): `Web3 Hostnames Write`, `Web3 Hostnames Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`web3-hostname-list-web3-hostnames.path.zone_id`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf web3 hostnames list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/web3/hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const hostname of client.web3.hostnames.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(hostname.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.web3.hostnames.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Web3.Hostnames.List(context.TODO(), web3.HostnameListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_web3_hostnames" "example_web3_hostnames" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Web3 Hostnames response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "created_on": "2014-01-01T05:20:00.12345Z",
      "description": "This is my IPFS gateway.",
      "dnslink": "/ipns/onboarding.ipfs.cloudflare.com",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "modified_on": "2014-01-01T05:20:00.12345Z",
      "name": "gateway.example.com",
      "status": "active",
      "target": "ipfs"
    }
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "success": true
}
```

- `errors` (`web3-hostname-list-web3-hostnames.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-list-web3-hostnames.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-list-web3-hostnames.response.200.errors.message`; string, required)
- `messages` (`web3-hostname-list-web3-hostnames.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-list-web3-hostnames.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-list-web3-hostnames.response.200.messages.message`; string, required)
- `result` (`web3-hostname-list-web3-hostnames.response.200.result`; array of object, required)
  - `created_on` (`web3-hostname-list-web3-hostnames.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`web3-hostname-list-web3-hostnames.response.200.result.description`; string, optional) — Specify an optional description of the hostname.
    - maxLength: `500` · example: `"This is my IPFS gateway."`
  - `dnslink` (`web3-hostname-list-web3-hostnames.response.200.result.dnslink`; string, optional) — Specify the DNSLink value used if the target is ipfs.
    - example: `"/ipns/onboarding.ipfs.cloudflare.com"`
  - `id` (`web3-hostname-list-web3-hostnames.response.200.result.id`; string, optional) — Specify the identifier of the hostname.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`web3-hostname-list-web3-hostnames.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`web3-hostname-list-web3-hostnames.response.200.result.name`; string, optional) — Specify the hostname that points to the target gateway via CNAME.
    - maxLength: `255` · example: `"gateway.example.com"`
  - `status` (`web3-hostname-list-web3-hostnames.response.200.result.status`; string, optional) — Specifies the status of the hostname's activation.
    - one of `"active"`, `"pending"`, `"deleting"`, `"error"` · example: `"active"`
  - `target` (`web3-hostname-list-web3-hostnames.response.200.result.target`; string, optional) — Specify the target gateway of the hostname.
    - one of `"ethereum"`, `"ipfs"`, `"ipfs_universal_path"` · example: `"ipfs"`
- `success` (`web3-hostname-list-web3-hostnames.response.200.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`web3-hostname-list-web3-hostnames.response.200.result_info`; object, optional)
  - `count` (`web3-hostname-list-web3-hostnames.response.200.result_info.count`; number, optional) — Specifies the total number of results for the requested service.
    - example: `1`
  - `page` (`web3-hostname-list-web3-hostnames.response.200.result_info.page`; number, optional) — Specifies the current page within paginated list of results.
    - example: `1`
  - `per_page` (`web3-hostname-list-web3-hostnames.response.200.result_info.per_page`; number, optional) — Specifies the number of results per page of results.
    - example: `20`
  - `total_count` (`web3-hostname-list-web3-hostnames.response.200.result_info.total_count`; number, optional) — Specifies the total results available without any search parameters.
    - example: `2000`

### 4XX

List Web3 Hostnames error response (4XX).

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

- `errors` (`web3-hostname-list-web3-hostnames.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-list-web3-hostnames.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-list-web3-hostnames.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-list-web3-hostnames.response.4XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

List Web3 Hostnames response failure.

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

- `errors` (`web3-hostname-list-web3-hostnames.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-list-web3-hostnames.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-list-web3-hostnames.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-list-web3-hostnames.response.5XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web3/hostnames/methods/list/index.md
