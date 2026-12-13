---
title: "Get ASN Overview."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get ASN Overview.

Path: API Reference › Intel › ASN

`GET /accounts/{account_id}/intel/asn/{asn}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/asn/{asn}`

Gets an overview of the Autonomous System Number (ASN) and a list of subnets for it.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`asn-intelligence-get-asn-overview.path.asn`; integer, required)
- `account_id` (`asn-intelligence-get-asn-overview.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf intel asn get <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/asn/$ASN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asn = await client.intel.asn.get(0, { account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(asn);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asn = client.intel.asn.get(
    asn=0,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(asn)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  asn, err := client.Intel.ASN.Get(
    context.TODO(),
    int64(0),
    intel.ASNGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asn)
}

```

## Responses

### 200

Get ASN Overview response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": 0
}
```

- `errors` (`asn-intelligence-get-asn-overview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`asn-intelligence-get-asn-overview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`asn-intelligence-get-asn-overview.response.200.errors.message`; string, required)
  - `documentation_url` (`asn-intelligence-get-asn-overview.response.200.errors.documentation_url`; string, optional)
  - `source` (`asn-intelligence-get-asn-overview.response.200.errors.source`; object, optional)
    - `pointer` (`asn-intelligence-get-asn-overview.response.200.errors.source.pointer`; string, optional)
- `messages` (`asn-intelligence-get-asn-overview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`asn-intelligence-get-asn-overview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`asn-intelligence-get-asn-overview.response.200.messages.message`; string, required)
  - `documentation_url` (`asn-intelligence-get-asn-overview.response.200.messages.documentation_url`; string, optional)
  - `source` (`asn-intelligence-get-asn-overview.response.200.messages.source`; object, optional)
    - `pointer` (`asn-intelligence-get-asn-overview.response.200.messages.source.pointer`; string, optional)
- `success` (`asn-intelligence-get-asn-overview.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`asn-intelligence-get-asn-overview.response.200.result`; integer, optional)

### 4XX

Get ASN Overview response failure.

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

- `errors` (`asn-intelligence-get-asn-overview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`asn-intelligence-get-asn-overview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`asn-intelligence-get-asn-overview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`asn-intelligence-get-asn-overview.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/intel/asn/methods/get/index.md
