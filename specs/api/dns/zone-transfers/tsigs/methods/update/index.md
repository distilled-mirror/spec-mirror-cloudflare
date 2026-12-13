---
title: "Update TSIG"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update TSIG

Path: API Reference › DNS › Zone Transfers › TSIGs

`PUT /accounts/{account_id}/secondary_dns/tsigs/{tsig_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/tsigs/{tsig_id}`

Modify TSIG.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `tsig_id` (`secondary-dns-(-tsig)-update-tsig.path.tsig_id`; string, required)
  - example: `"69cd1e104af3e6ed3cb344f263fd0d5a"`
- `account_id` (`secondary-dns-(-tsig)-update-tsig.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Request body

_Required._

- `algo` (`secondary-dns-(-tsig)-update-tsig.algo`; string, required) — TSIG algorithm.
  - example: `"hmac-sha512."`
- `name` (`secondary-dns-(-tsig)-update-tsig.name`; string, required) — TSIG key name.
  - example: `"tsig.customer.cf."`
- `secret` (`secondary-dns-(-tsig)-update-tsig.secret`; string, required) — TSIG secret.
  - example: `"caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"`

## Example request

```json
{
  "algo": "hmac-sha512.",
  "name": "tsig.customer.cf.",
  "secret": "caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"
}
```

## Code samples

### cf CLI

```cf
cf dns zone-transfers tsigs update <tsig-id> \
    --algo <algo> \
    --name <name> \
    --secret <secret>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/tsigs/$TSIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"algo":"hmac-sha512.","id":"69cd1e104af3e6ed3cb344f263fd0d5a","name":"tsig.customer.cf.","secret":"caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tsig = await client.dns.zoneTransfers.tsigs.update('69cd1e104af3e6ed3cb344f263fd0d5a', {
  account_id: '01a7362d577a6c3019a474fd6f485823',
  algo: 'hmac-sha512.',
  name: 'tsig.customer.cf.',
  secret:
    'caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c',
});

console.log(tsig.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tsig = client.dns.zone_transfers.tsigs.update(
    tsig_id="69cd1e104af3e6ed3cb344f263fd0d5a",
    account_id="01a7362d577a6c3019a474fd6f485823",
    algo="hmac-sha512.",
    name="tsig.customer.cf.",
    secret="caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c",
)
print(tsig.id)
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
  tsig, err := client.DNS.ZoneTransfers.TSIGs.Update(
    context.TODO(),
    "69cd1e104af3e6ed3cb344f263fd0d5a",
    dns.ZoneTransferTSIGUpdateParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      TSIG: dns.TSIGParam{
        Algo: cloudflare.F("hmac-sha512."),
        Name: cloudflare.F("tsig.customer.cf."),
        Secret: cloudflare.F("caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tsig.ID)
}

```

### Terraform

```terraform
resource "cloudflare_dns_zone_transfers_tsig" "example_dns_zone_transfers_tsig" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
  algo = "hmac-sha512."
  name = "tsig.customer.cf."
  secret = "caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"
}

# Import an existing cloudflare_dns_zone_transfers_tsig:
# terraform import cloudflare_dns_zone_transfers_tsig.example '<account_id>/<tsig_id>'
```

## Responses

### 200

Update TSIG response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "algo": "hmac-sha512.",
    "id": "69cd1e104af3e6ed3cb344f263fd0d5a",
    "name": "tsig.customer.cf.",
    "secret": "caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"
  }
}
```

- `errors` (`secondary-dns-(-tsig)-update-tsig.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-tsig)-update-tsig.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-tsig)-update-tsig.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-tsig)-update-tsig.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-tsig)-update-tsig.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-tsig)-update-tsig.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-tsig)-update-tsig.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-tsig)-update-tsig.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-tsig)-update-tsig.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-tsig)-update-tsig.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-tsig)-update-tsig.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-tsig)-update-tsig.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-tsig)-update-tsig.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-tsig)-update-tsig.response.200.result`; object, optional)
  - `algo` (`secondary-dns-(-tsig)-update-tsig.response.200.result.algo`; string, required) — TSIG algorithm.
    - example: `"hmac-sha512."`
  - `id` (`secondary-dns-(-tsig)-update-tsig.response.200.result.id`; string, required)
    - example: `"69cd1e104af3e6ed3cb344f263fd0d5a"`
  - `name` (`secondary-dns-(-tsig)-update-tsig.response.200.result.name`; string, required) — TSIG key name.
    - example: `"tsig.customer.cf."`
  - `secret` (`secondary-dns-(-tsig)-update-tsig.response.200.result.secret`; string, required) — TSIG secret.
    - example: `"caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"`

### 4XX

Update TSIG response failure.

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

- `errors` (`secondary-dns-(-tsig)-update-tsig.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-tsig)-update-tsig.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-tsig)-update-tsig.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-tsig)-update-tsig.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/tsigs/methods/update/index.md
