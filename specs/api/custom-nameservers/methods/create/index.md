---
title: "Add account or zone Custom Nameserver"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add account or zone Custom Nameserver

Path: API Reference › Custom Nameservers

`POST /{account_or_zone}/{account_or_zone_id}/custom_ns`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_ns`

Adds a custom nameserver to the account or zone for use as a vanity nameserver on zones.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`account-level-custom-nameservers-add-account-custom-nameserver.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`account-level-custom-nameservers-add-account-custom-nameserver.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`

## Request body

_Required._

- `ns_name` (`account-level-custom-nameservers-add-account-custom-nameserver.ns_name`; string, required) — The FQDN of the name server.
  - format: `hostname` · example: `"ns1.example.com"`
- `ns_set` (`account-level-custom-nameservers-add-account-custom-nameserver.ns_set`; number, optional) — The number of the set that this name server belongs to.
  - maximum: `5` · minimum: `1` · default: `1` · example: `1`

## Example request

```json
{
  "ns_name": "ns1.example.com",
  "ns_set": 1
}
```

## Code samples

### cf CLI

```cf
cf custom-nameservers create \
    --ns-name <ns-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_ns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ns_name":"ns1.example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customNameserver = await client.customNameservers.create({
  account_id: '372e67954025e0ba6aaa6d586b9e0b59',
  ns_name: 'ns1.example.com',
});

console.log(customNameserver.dns_records);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_nameserver = client.custom_nameservers.create(
    account_id="372e67954025e0ba6aaa6d586b9e0b59",
    ns_name="ns1.example.com",
)
print(custom_nameserver.dns_records)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_nameservers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customNameserver, err := client.CustomNameservers.New(context.TODO(), custom_nameservers.CustomNameserverNewParams{
    AccountID: cloudflare.F("372e67954025e0ba6aaa6d586b9e0b59"),
    NSName: cloudflare.F("ns1.example.com"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customNameserver.DNSRecords)
}

```

## Responses

### 200

Add account or zone Custom Nameserver response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "dns_records": [
      {
        "type": "A",
        "value": "1.1.1.1"
      }
    ],
    "ns_name": "ns1.example.com",
    "ns_set": 1,
    "status": "verified",
    "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.errors.message`; string, required)
  - `documentation_url` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.errors.source`; object, optional)
    - `pointer` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.messages.message`; string, required)
  - `documentation_url` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.messages.source`; object, optional)
    - `pointer` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.messages.source.pointer`; string, optional)
- `success` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result`; object, optional) — A single account custom nameserver.
  - `dns_records` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.dns_records`; array of object, required) — A and AAAA records associated with the nameserver.
    - `type` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.dns_records.type`; string, optional) — DNS record type.
      - one of `"A"`, `"AAAA"` · example: `"A"`
    - `value` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.dns_records.value`; string, optional) — DNS record contents (an IPv4 or IPv6 address).
      - example: `"1.1.1.1"`
  - `ns_name` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.ns_name`; string, required) — The FQDN of the name server.
    - format: `hostname` · example: `"ns1.example.com"`
  - `status` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.status`; string, required, deprecated) — Verification status of the nameserver.
    - one of `"moved"`, `"pending"`, `"verified"` · example: `"verified"`
  - `zone_tag` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.zone_tag`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `ns_set` (`account-level-custom-nameservers-add-account-custom-nameserver.response.200.result.ns_set`; number, optional) — The number of the set that this name server belongs to.
    - maximum: `5` · minimum: `1` · default: `1` · example: `1`

### 4XX

Add account or zone Custom Nameserver response failure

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
  "success": false,
  "result": null
}
```

- `errors` (`account-level-custom-nameservers-add-account-custom-nameserver.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-level-custom-nameservers-add-account-custom-nameserver.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`account-level-custom-nameservers-add-account-custom-nameserver.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`account-level-custom-nameservers-add-account-custom-nameserver.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/custom-nameservers/methods/create/index.md
