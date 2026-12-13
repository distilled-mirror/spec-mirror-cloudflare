---
title: "List DNSSEC ZSKs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DNSSEC ZSKs

Path: API Reference › DNS › DNSSEC › ZSKs

`GET /zones/{zone_id}/dnssec/zsk`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dnssec/zsk`

List the Zone Signing Keys (ZSKs) that DNSSEC uses for the zone.

Accepted token permissions (at least one required): `DNS Read`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dnssec-list-dnssec-zsks.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns dnssec zsks list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dnssec/zsk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const zskListResponse of client.dns.dnssec.zsk.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(zskListResponse.DNSKEY);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.dnssec.zsk.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.dnskey)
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
  page, err := client.DNS.DNSSEC.Zsk.List(context.TODO(), dns.DNSSECZskListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List DNSSEC ZSKs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "DNSKEY": {
        "Algorithm": 13,
        "Flags": 256,
        "Hdr": {
          "Class": 1,
          "Name": "example.com.",
          "Rdlength": 0,
          "Rrtype": 48,
          "Ttl": 3600
        },
        "Protocol": 3,
        "PublicKey": "oXiGYrSTO+LSCJ3mohc8EP+CzF9KxBj8/ydXJ22pKuZP3VAC3/Md/k7xZfz470CoRyZJ6gV6vml07IC3d8xqhA=="
      },
      "Location": "database",
      "Name": "zsk_default",
      "SigningKey": {
        "kek": "edge_kek_default",
        "privkey": "U3ZlbidzIHZlcnkgc2VjcmV0IGtleQ==",
        "pubkey": "256 3 13 oXiGYrSTO+LSCJ3mohc8EP+CzF9KxBj8/ydXJ22pKuZP3VAC3/Md/k7xZfz470CoRyZJ6gV6vml07IC3d8xqhA=="
      },
      "Tag": "active"
    }
  ]
}
```

- `errors` (`dnssec-list-dnssec-zsks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dnssec-list-dnssec-zsks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dnssec-list-dnssec-zsks.response.200.errors.message`; string, required)
  - `documentation_url` (`dnssec-list-dnssec-zsks.response.200.errors.documentation_url`; string, optional)
  - `source` (`dnssec-list-dnssec-zsks.response.200.errors.source`; object, optional)
    - `pointer` (`dnssec-list-dnssec-zsks.response.200.errors.source.pointer`; string, optional)
- `messages` (`dnssec-list-dnssec-zsks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dnssec-list-dnssec-zsks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dnssec-list-dnssec-zsks.response.200.messages.message`; string, required)
  - `documentation_url` (`dnssec-list-dnssec-zsks.response.200.messages.documentation_url`; string, optional)
  - `source` (`dnssec-list-dnssec-zsks.response.200.messages.source`; object, optional)
    - `pointer` (`dnssec-list-dnssec-zsks.response.200.messages.source.pointer`; string, optional)
- `success` (`dnssec-list-dnssec-zsks.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dnssec-list-dnssec-zsks.response.200.result`; array of object, optional)
  - `DNSKEY` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY`; object, optional)
    - `Algorithm` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Algorithm`; integer, optional, nullable)
      - example: `13`
    - `Flags` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Flags`; integer, optional, nullable)
      - example: `256`
    - `Hdr` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Hdr`; object, optional)
      - `Class` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Hdr.Class`; integer, optional, nullable)
        - example: `1`
      - `Name` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Hdr.Name`; string, optional, nullable)
        - example: `"example.com."`
      - `Rdlength` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Hdr.Rdlength`; integer, optional, nullable)
        - example: `0`
      - `Rrtype` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Hdr.Rrtype`; integer, optional, nullable)
        - example: `48`
      - `Ttl` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Hdr.Ttl`; integer, optional, nullable)
        - example: `3600`
    - `Protocol` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.Protocol`; integer, optional, nullable)
      - example: `3`
    - `PublicKey` (`dnssec-list-dnssec-zsks.response.200.result.DNSKEY.PublicKey`; string, optional, nullable)
      - example: `"oXiGYrSTO+LSCJ3mohc8EP+CzF9KxBj8/ydXJ22pKuZP3VAC3/Md/k7xZfz470CoRyZJ6gV6vml07IC3d8xqhA=="`
  - `Location` (`dnssec-list-dnssec-zsks.response.200.result.Location`; string, optional) — Storage backend where the DNSSEC key material is stored.
    - one of `"database"`, `"vault"` · example: `"database"`
  - `Name` (`dnssec-list-dnssec-zsks.response.200.result.Name`; string, optional) — Internal key name for the ZSK.
    - example: `"zsk_default"`
  - `SigningKey` (`dnssec-list-dnssec-zsks.response.200.result.SigningKey`; object, optional)
    - `kek` (`dnssec-list-dnssec-zsks.response.200.result.SigningKey.kek`; string, optional, nullable) — Key encryption key name used to encrypt the private key.
      - example: `"edge_kek_default"`
    - `privkey` (`dnssec-list-dnssec-zsks.response.200.result.SigningKey.privkey`; string, optional, nullable) — Encrypted private key material for the signing key.
      - format: `byte` · example: `"U3ZlbidzIHZlcnkgc2VjcmV0IGtleQ=="`
    - `pubkey` (`dnssec-list-dnssec-zsks.response.200.result.SigningKey.pubkey`; string, optional, nullable) — Public key content associated with the signing key.
      - example: `"256 3 13 oXiGYrSTO+LSCJ3mohc8EP+CzF9KxBj8/ydXJ22pKuZP3VAC3/Md/k7xZfz470CoRyZJ6gV6vml07IC3d8xqhA=="`
  - `Tag` (`dnssec-list-dnssec-zsks.response.200.result.Tag`; string, optional) — Lifecycle state tag attached to the DNSSEC key.
    - one of `"active"`, `"publish"`, `"external"`, `"retired"`, `"revoked"`, `"removed"` · example: `"active"`

### 4XX

List DNSSEC ZSKs response failure.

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

- `errors` (`dnssec-list-dnssec-zsks.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dnssec-list-dnssec-zsks.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dnssec-list-dnssec-zsks.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dnssec-list-dnssec-zsks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/dnssec/zsks/methods/list/index.md
