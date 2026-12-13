---
title: "Update DNS Firewall Cluster Reverse DNS"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update DNS Firewall Cluster Reverse DNS

Path: API Reference › DNS Firewall › Reverse DNS

`PATCH /accounts/{account_id}/dns_firewall/{dns_firewall_id}/reverse_dns`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_firewall/{dns_firewall_id}/reverse_dns`

Update reverse DNS configuration (PTR records) for a DNS Firewall cluster

Accepted token permissions (at least one required): `DNS Firewall Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dns_firewall_id` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.path.dns_firewall_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `ptr` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.ptr`; map of string, optional) — Map of cluster IP addresses to PTR record contents

## Example request

```json
{
  "ptr": {
    "property1": "string",
    "property2": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf dns-firewall reverse-dns edit <dns-firewall-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_firewall/$DNS_FIREWALL_ID/reverse_dns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dnsFirewall.reverseDNS.edit('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.ptr);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns_firewall.reverse_dns.edit(
    dns_firewall_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.ptr)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns_firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DNSFirewall.ReverseDNS.Edit(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    dns_firewall.ReverseDNSEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.PTR)
}

```

## Responses

### 200

Update DNS Firewall Cluster Reverse DNS response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "ptr": {
      "203.0.113.1": "mx.example.com"
    }
  },
  "success": true
}
```

- `errors` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.errors.source`; object, optional)
    - `pointer` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.messages.source`; object, optional)
    - `pointer` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.result`; object, optional)
  - `ptr` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.200.result.ptr`; map of string, required) — Map of cluster IP addresses to PTR record contents

### 4XX

Update DNS Firewall Cluster Reverse DNS response failure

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

- `errors` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-firewall-update-dns-firewall-cluster-reverse-dns.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns-firewall/reverse-dns/methods/edit/index.md
