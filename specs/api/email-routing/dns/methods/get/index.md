---
title: "Email Routing - DNS settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Email Routing - DNS settings

Path: API Reference › Email Routing › DNS

`GET /zones/{zone_id}/email/routing/dns`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/routing/dns`

Show the DNS records needed to configure your Email Routing zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`email-routing-settings-email-routing-dns-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `subdomain` (`email-routing-settings-email-routing-dns-settings.query.subdomain`; string, optional, deprecated) — Deprecated. When supplied, the response shape differs from the documented default and is not modeled in generated SDKs. Do not rely on this parameter.
  - example: `"example.net"`

## Code samples

### cf CLI

```cf
cf email-routing dns get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/routing/dns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dnsRecords = await client.emailRouting.dns.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(dnsRecords);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dns_records = client.email_routing.dns.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(dns_records)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_routing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dnsRecords, err := client.EmailRouting.DNS.Get(context.TODO(), email_routing.DNSGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dnsRecords)
}

```

### Terraform

```terraform
resource "cloudflare_email_routing_dns" "example_email_routing_dns" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "example.net"
}

# Import an existing cloudflare_email_routing_dns:
# terraform import cloudflare_email_routing_dns.example '<zone_id>'

data "cloudflare_email_routing_dns" "example_email_routing_dns" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  subdomain = "example.net"
}
```

## Responses

### 200

Email Routing - DNS settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "content": "route1.mx.cloudflare.net",
      "name": "example.com",
      "priority": 12,
      "ttl": 1,
      "type": "NS"
    }
  ]
}
```

- `errors` (`email-routing-settings-email-routing-dns-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-settings-email-routing-dns-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-settings-email-routing-dns-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-settings-email-routing-dns-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-settings-email-routing-dns-settings.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-settings-email-routing-dns-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-settings-email-routing-dns-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-settings-email-routing-dns-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-settings-email-routing-dns-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-settings-email-routing-dns-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-settings-email-routing-dns-settings.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-settings-email-routing-dns-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-settings-email-routing-dns-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email-routing-settings-email-routing-dns-settings.response.200.result_info`; object, optional)
  - `count` (`email-routing-settings-email-routing-dns-settings.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email-routing-settings-email-routing-dns-settings.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email-routing-settings-email-routing-dns-settings.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email-routing-settings-email-routing-dns-settings.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`email-routing-settings-email-routing-dns-settings.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`email-routing-settings-email-routing-dns-settings.response.200.result`; array of object, optional)
  - `content` (`email-routing-settings-email-routing-dns-settings.response.200.result.content`; string, optional) — DNS record content.
    - example: `"route1.mx.cloudflare.net"`
  - `name` (`email-routing-settings-email-routing-dns-settings.response.200.result.name`; string, optional) — DNS record name (or @ for the zone apex).
    - maxLength: `255` · example: `"example.com"`
  - `priority` (`email-routing-settings-email-routing-dns-settings.response.200.result.priority`; number, optional) — Required for MX, SRV and URI records. Unused by other record types. Records with lower priorities are preferred.
    - maximum: `65535` · minimum: `0` · example: `12`
  - `ttl` (`email-routing-settings-email-routing-dns-settings.response.200.result.ttl`; any of, optional) — Time to live, in seconds, of the DNS record. Must be between 60 and 86400, or 1 for 'automatic'.
    - example: `1`
    - any of the following:
      - `number`
      - `number`: one of `1`
  - `type` (`email-routing-settings-email-routing-dns-settings.response.200.result.type`; string, optional) — DNS record type.
    - one of `"A"`, `"AAAA"`, `"CNAME"`, `"HTTPS"`, `"TXT"`, `"SRV"`, `"LOC"`, `"MX"`, `"NS"`, `"CERT"`, `"DNSKEY"`, `"DS"`, `"NAPTR"`, `"SMIMEA"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"URI"` · example: `"NS"`

### 403

Authentication error or missing zone email routing settings read permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/dns/methods/get/index.md
