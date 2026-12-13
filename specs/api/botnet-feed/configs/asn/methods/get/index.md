---
title: "Get list of ASNs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get list of ASNs

Path: API Reference › Botnet Feed › Configs › ASN

`GET /accounts/{account_id}/botnet_feed/configs/asn`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/botnet_feed/configs/asn`

Gets a list of all ASNs registered for a user for the DDoS Botnet Feed API.

Accepted token permissions (at least one required): `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`botnet-threat-feed-list-asn.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf botnet-feed configs asn get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/botnet_feed/configs/asn \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asn = await client.botnetFeed.configs.asn.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(asn.asn);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asn = client.botnet_feed.configs.asn.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(asn.asn)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/botnet_feed"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  asn, err := client.BotnetFeed.Configs.ASN.Get(context.TODO(), botnet_feed.ConfigASNGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asn.ASN)
}

```

### Terraform

```terraform
data "cloudflare_botnet_feed_config_asn" "example_botnet_feed_config_asn" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get list of ASNs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "asn": 13335
  }
}
```

- `errors` (`botnet-threat-feed-list-asn.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`botnet-threat-feed-list-asn.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`botnet-threat-feed-list-asn.response.200.errors.message`; string, required)
  - `documentation_url` (`botnet-threat-feed-list-asn.response.200.errors.documentation_url`; string, optional)
  - `source` (`botnet-threat-feed-list-asn.response.200.errors.source`; object, optional)
    - `pointer` (`botnet-threat-feed-list-asn.response.200.errors.source.pointer`; string, optional)
- `messages` (`botnet-threat-feed-list-asn.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`botnet-threat-feed-list-asn.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`botnet-threat-feed-list-asn.response.200.messages.message`; string, required)
  - `documentation_url` (`botnet-threat-feed-list-asn.response.200.messages.documentation_url`; string, optional)
  - `source` (`botnet-threat-feed-list-asn.response.200.messages.source`; object, optional)
    - `pointer` (`botnet-threat-feed-list-asn.response.200.messages.source.pointer`; string, optional)
- `success` (`botnet-threat-feed-list-asn.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`botnet-threat-feed-list-asn.response.200.result`; object, optional)
  - `asn` (`botnet-threat-feed-list-asn.response.200.result.asn`; integer, optional)
    - example: `13335`

### 4XX

Get list of ASNs response failure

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

- `errors` (`botnet-threat-feed-list-asn.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`botnet-threat-feed-list-asn.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`botnet-threat-feed-list-asn.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`botnet-threat-feed-list-asn.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/botnet-feed/configs/asn/methods/get/index.md
