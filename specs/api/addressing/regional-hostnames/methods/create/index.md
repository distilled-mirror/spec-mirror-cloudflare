---
title: "Create Regional Hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Regional Hostname

Path: API Reference › Addressing › Regional Hostnames

`POST /zones/{zone_id}/addressing/regional_hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/addressing/regional_hostnames`

Create a new Regional Hostname entry. Cloudflare will only use data centers that are physically located within the chosen region to decrypt and service HTTPS traffic. Learn more about [Regional Services](https://developers.cloudflare.com/data-localization/regional-services/get-started/).

Accepted token permissions (at least one required): `DLS: Write`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dls-zone-regional-hostnames-create.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `hostname` (`dls-zone-regional-hostnames-create.hostname`; string, required) — DNS hostname to be regionalized, must be a subdomain of the zone. Wildcards are supported for one level, e.g `*.example.com`
  - example: `"foo.example.com"`
- `region_key` (`dls-zone-regional-hostnames-create.region_key`; string, required) — Identifying key for the region
  - example: `"ca"`
- `routing` (`dls-zone-regional-hostnames-create.routing`; string, optional) — Configure which routing method to use for the regional hostname
  - default: `"dns"` · example: `"dns"`

## Example request

```json
{
  "hostname": "foo.example.com",
  "region_key": "ca",
  "routing": "dns"
}
```

## Code samples

### cf CLI

```cf
cf addressing regional-hostnames create \
    --hostname <hostname> \
    --region-key <region-key>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/addressing/regional_hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hostname":"foo.example.com","region_key":"ca"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const regionalHostname = await client.addressing.regionalHostnames.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  hostname: 'foo.example.com',
  region_key: 'ca',
});

console.log(regionalHostname.created_on);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
regional_hostname = client.addressing.regional_hostnames.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    hostname="foo.example.com",
    region_key="ca",
)
print(regional_hostname.created_on)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  regionalHostname, err := client.Addressing.RegionalHostnames.New(context.TODO(), addressing.RegionalHostnameNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Hostname: cloudflare.F("foo.example.com"),
    RegionKey: cloudflare.F("ca"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", regionalHostname.CreatedOn)
}

```

### Terraform

```terraform
resource "cloudflare_regional_hostname" "example_regional_hostname" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  hostname = "foo.example.com"
  region_key = "ca"
  routing = "dns"
}

# Import an existing cloudflare_regional_hostname:
# terraform import cloudflare_regional_hostname.example '<zone_id>/<hostname>'
```

## Responses

### 200

Create hostname response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2014-01-01T05:20:00.12345Z",
    "hostname": "foo.example.com",
    "region_key": "ca",
    "routing": "dns"
  }
}
```

- `errors` (`dls-zone-regional-hostnames-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dls-zone-regional-hostnames-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dls-zone-regional-hostnames-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dls-zone-regional-hostnames-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dls-zone-regional-hostnames-create.response.200.errors.source`; object, optional)
    - `pointer` (`dls-zone-regional-hostnames-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dls-zone-regional-hostnames-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dls-zone-regional-hostnames-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dls-zone-regional-hostnames-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dls-zone-regional-hostnames-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dls-zone-regional-hostnames-create.response.200.messages.source`; object, optional)
    - `pointer` (`dls-zone-regional-hostnames-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dls-zone-regional-hostnames-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dls-zone-regional-hostnames-create.response.200.result`; object, optional)
  - `created_on` (`dls-zone-regional-hostnames-create.response.200.result.created_on`; string, required) — When the regional hostname was created
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `hostname` (`dls-zone-regional-hostnames-create.response.200.result.hostname`; string, required) — DNS hostname to be regionalized, must be a subdomain of the zone. Wildcards are supported for one level, e.g `*.example.com`
    - example: `"foo.example.com"`
  - `region_key` (`dls-zone-regional-hostnames-create.response.200.result.region_key`; string, required) — Identifying key for the region
    - example: `"ca"`
  - `routing` (`dls-zone-regional-hostnames-create.response.200.result.routing`; string, required) — Configure which routing method to use for the regional hostname
    - default: `"dns"` · example: `"dns"`

### 4XX

Failure to create hostname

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

- `errors` (`dls-zone-regional-hostnames-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dls-zone-regional-hostnames-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dls-zone-regional-hostnames-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dls-zone-regional-hostnames-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/regional-hostnames/methods/create/index.md
