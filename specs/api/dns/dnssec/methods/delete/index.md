---
title: "Delete DNSSEC records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete DNSSEC records

Path: API Reference › DNS › DNSSEC

`DELETE /zones/{zone_id}/dnssec`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dnssec`

Delete DNSSEC.

Accepted token permissions (at least one required): `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dnssec-delete-dnssec-records.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns dnssec delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dnssec \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dnssec = await client.dns.dnssec.delete({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(dnssec);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dnssec = client.dns.dnssec.delete(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(dnssec)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dnssec, err := client.DNS.DNSSEC.Delete(context.TODO(), dns.DNSSECDeleteParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dnssec)
}

```

### Terraform

```terraform
resource "cloudflare_zone_dnssec" "example_zone_dnssec" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  dnssec_multi_signer = false
  dnssec_presigned = true
  dnssec_use_nsec3 = false
  status = "active"
}

# Import an existing cloudflare_zone_dnssec:
# terraform import cloudflare_zone_dnssec.example '<zone_id>'
```

## Responses

### 200

Delete DNSSEC records response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": ""
}
```

- `errors` (`dnssec-delete-dnssec-records.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dnssec-delete-dnssec-records.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dnssec-delete-dnssec-records.response.200.errors.message`; string, required)
  - `documentation_url` (`dnssec-delete-dnssec-records.response.200.errors.documentation_url`; string, optional)
  - `source` (`dnssec-delete-dnssec-records.response.200.errors.source`; object, optional)
    - `pointer` (`dnssec-delete-dnssec-records.response.200.errors.source.pointer`; string, optional)
- `messages` (`dnssec-delete-dnssec-records.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dnssec-delete-dnssec-records.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dnssec-delete-dnssec-records.response.200.messages.message`; string, required)
  - `documentation_url` (`dnssec-delete-dnssec-records.response.200.messages.documentation_url`; string, optional)
  - `source` (`dnssec-delete-dnssec-records.response.200.messages.source`; object, optional)
    - `pointer` (`dnssec-delete-dnssec-records.response.200.messages.source.pointer`; string, optional)
- `success` (`dnssec-delete-dnssec-records.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dnssec-delete-dnssec-records.response.200.result`; string, optional)
  - example: `""`

### 4XX

Delete DNSSEC records response failure.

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

- `errors` (`dnssec-delete-dnssec-records.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dnssec-delete-dnssec-records.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dnssec-delete-dnssec-records.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dnssec-delete-dnssec-records.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/dnssec/methods/delete/index.md
