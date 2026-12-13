---
title: "DNSSEC Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# DNSSEC Details

Path: API Reference › DNS › DNSSEC

`GET /zones/{zone_id}/dnssec`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dnssec`

Details about DNSSEC status and configuration.

Accepted token permissions (at least one required): `DNS Read`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dnssec-dnssec-details.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns dnssec get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dnssec \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dnssec = await client.dns.dnssec.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(dnssec.algorithm);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dnssec = client.dns.dnssec.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(dnssec.algorithm)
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
  dnssec, err := client.DNS.DNSSEC.Get(context.TODO(), dns.DNSSECGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dnssec.Algorithm)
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

data "cloudflare_zone_dnssec" "example_zone_dnssec" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

DNSSEC Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "algorithm": "13",
    "digest": "48E939042E82C22542CB377B580DFDC52A361CEFDC72E7F9107E2B6BD9306A45",
    "digest_algorithm": "SHA256",
    "digest_type": "2",
    "dnssec_multi_signer": false,
    "dnssec_presigned": true,
    "dnssec_use_nsec3": false,
    "ds": "example.com. 3600 IN DS 16953 13 2 48E939042E82C22542CB377B580DFDC52A361CEFDC72E7F9107E2B6BD9306A45",
    "flags": 257,
    "key_tag": 42,
    "key_type": "ECDSAP256SHA256",
    "modified_on": "2014-01-01T05:20:00Z",
    "public_key": "oXiGYrSTO+LSCJ3mohc8EP+CzF9KxBj8/ydXJ22pKuZP3VAC3/Md/k7xZfz470CoRyZJ6gV6vml07IC3d8xqhA==",
    "status": "active"
  }
}
```

- `errors` (`dnssec-dnssec-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dnssec-dnssec-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dnssec-dnssec-details.response.200.errors.message`; string, required)
  - `documentation_url` (`dnssec-dnssec-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`dnssec-dnssec-details.response.200.errors.source`; object, optional)
    - `pointer` (`dnssec-dnssec-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`dnssec-dnssec-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dnssec-dnssec-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dnssec-dnssec-details.response.200.messages.message`; string, required)
  - `documentation_url` (`dnssec-dnssec-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`dnssec-dnssec-details.response.200.messages.source`; object, optional)
    - `pointer` (`dnssec-dnssec-details.response.200.messages.source.pointer`; string, optional)
- `success` (`dnssec-dnssec-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dnssec-dnssec-details.response.200.result`; object, optional)
  - `algorithm` (`dnssec-dnssec-details.response.200.result.algorithm`; string, optional, nullable) — Algorithm key code.
    - example: `"13"`
  - `digest` (`dnssec-dnssec-details.response.200.result.digest`; string, optional, nullable) — Digest hash.
    - example: `"48E939042E82C22542CB377B580DFDC52A361CEFDC72E7F9107E2B6BD9306A45"`
  - `digest_algorithm` (`dnssec-dnssec-details.response.200.result.digest_algorithm`; string, optional, nullable) — Type of digest algorithm.
    - example: `"SHA256"`
  - `digest_type` (`dnssec-dnssec-details.response.200.result.digest_type`; string, optional, nullable) — Coded type for digest algorithm.
    - example: `"2"`
  - `dnssec_multi_signer` (`dnssec-dnssec-details.response.200.result.dnssec_multi_signer`; boolean, optional) — If true, multi-signer DNSSEC is enabled on the zone, allowing multiple providers to serve a DNSSEC-signed zone at the same time. This is required for DNSKEY records (except those automatically generated by Cloudflare) to be added to the zone. See [Multi-signer DNSSEC](https://developers.cloudflare.com/dns/dnssec/multi-signer-dnssec/) for details.
    - example: `false`
  - `dnssec_presigned` (`dnssec-dnssec-details.response.200.result.dnssec_presigned`; boolean, optional) — If true, allows Cloudflare to transfer in a DNSSEC-signed zone including signatures from an external provider, without requiring Cloudflare to sign any records on the fly. Note that this feature has some limitations. See [Cloudflare as Secondary](https://developers.cloudflare.com/dns/zone-setups/zone-transfers/cloudflare-as-secondary/setup/#dnssec) for details.
    - example: `true`
  - `dnssec_use_nsec3` (`dnssec-dnssec-details.response.200.result.dnssec_use_nsec3`; boolean, optional) — If true, enables the use of NSEC3 together with DNSSEC on the zone. Combined with setting dnssec_presigned to true, this enables the use of NSEC3 records when transferring in from an external provider. If dnssec_presigned is instead set to false (default), NSEC3 records will be generated and signed at request time. See [DNSSEC with NSEC3](https://developers.cloudflare.com/dns/dnssec/enable-nsec3/) for details.
    - example: `false`
  - `ds` (`dnssec-dnssec-details.response.200.result.ds`; string, optional, nullable) — Full DS record.
    - example: `"example.com. 3600 IN DS 16953 13 2 48E939042E82C22542CB377B580DFDC52A361CEFDC72E7F9107E2B6BD9306A45"`
  - `flags` (`dnssec-dnssec-details.response.200.result.flags`; number, optional, nullable) — Flag for DNSSEC record.
    - example: `257`
  - `key_tag` (`dnssec-dnssec-details.response.200.result.key_tag`; number, optional, nullable) — Code for key tag.
    - example: `42`
  - `key_type` (`dnssec-dnssec-details.response.200.result.key_type`; string, optional, nullable) — Algorithm key type.
    - example: `"ECDSAP256SHA256"`
  - `modified_on` (`dnssec-dnssec-details.response.200.result.modified_on`; string, optional, nullable) — When DNSSEC was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `public_key` (`dnssec-dnssec-details.response.200.result.public_key`; string, optional, nullable) — Public key for DS record.
    - example: `"oXiGYrSTO+LSCJ3mohc8EP+CzF9KxBj8/ydXJ22pKuZP3VAC3/Md/k7xZfz470CoRyZJ6gV6vml07IC3d8xqhA=="`
  - `status` (`dnssec-dnssec-details.response.200.result.status`; unknown, optional) — Status of DNSSEC, based on user-desired state and presence of necessary records.
    - one of `"active"`, `"pending"`, `"disabled"`, `"pending-disabled"`, `"error"` · example: `"active"`

### 4XX

DNSSEC Details response failure.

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

- `errors` (`dnssec-dnssec-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dnssec-dnssec-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dnssec-dnssec-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dnssec-dnssec-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/dnssec/methods/get/index.md
