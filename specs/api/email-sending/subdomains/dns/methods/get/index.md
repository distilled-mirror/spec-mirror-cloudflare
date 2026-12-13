---
title: "Get sending subdomain DNS records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get sending subdomain DNS records

Path: API Reference › Email Sending › Subdomains › DNS

`GET /zones/{zone_id}/email/sending/subdomains/{subdomain_id}/dns`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/sending/subdomains/{subdomain_id}/dns`

Returns the expected DNS records for a sending subdomain.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `subdomain_id` (`email-sending-subdomains-get-sending-subdomain-dns.path.subdomain_id`; string, required) — Sending subdomain identifier.
  - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
- `zone_id` (`email-sending-subdomains-get-sending-subdomain-dns.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-sending subdomains dns get <subdomain-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/sending/subdomains/$SUBDOMAIN_ID/dns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const dnsRecord of client.emailSending.subdomains.dns.get(
  'aabbccdd11223344aabbccdd11223344',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(dnsRecord.content);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_sending.subdomains.dns.get(
    subdomain_id="aabbccdd11223344aabbccdd11223344",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.content)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_sending"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSending.Subdomains.DNS.Get(
    context.TODO(),
    "aabbccdd11223344aabbccdd11223344",
    email_sending.SubdomainDNSGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get sending subdomain DNS records response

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

- `errors` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result_info`; object, optional)
  - `count` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result`; array of object, optional)
  - `content` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result.content`; string, optional) — DNS record content.
    - example: `"route1.mx.cloudflare.net"`
  - `name` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result.name`; string, optional) — DNS record name (or @ for the zone apex).
    - maxLength: `255` · example: `"example.com"`
  - `priority` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result.priority`; number, optional) — Required for MX, SRV and URI records. Unused by other record types. Records with lower priorities are preferred.
    - maximum: `65535` · minimum: `0` · example: `12`
  - `ttl` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result.ttl`; any of, optional) — Time to live, in seconds, of the DNS record. Must be between 60 and 86400, or 1 for 'automatic'.
    - example: `1`
    - any of the following:
      - `number`
      - `number`: one of `1`
  - `type` (`email-sending-subdomains-get-sending-subdomain-dns.response.200.result.type`; string, optional) — DNS record type.
    - one of `"A"`, `"AAAA"`, `"CNAME"`, `"HTTPS"`, `"TXT"`, `"SRV"`, `"LOC"`, `"MX"`, `"NS"`, `"CERT"`, `"DNSKEY"`, `"DS"`, `"NAPTR"`, `"SMIMEA"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"URI"` · example: `"NS"`

### 404

Error 2033: sending subdomain not found.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/subdomains/dns/methods/get/index.md
