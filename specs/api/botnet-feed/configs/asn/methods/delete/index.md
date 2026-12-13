---
title: "Delete an ASN"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an ASN

Path: API Reference › Botnet Feed › Configs › ASN

`DELETE /accounts/{account_id}/botnet_feed/configs/asn/{asn_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/botnet_feed/configs/asn/{asn_id}`

Delete an ASN from botnet threat feed for a given user.

Accepted token permissions (at least one required): `DDoS Botnet Feed Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`botnet-threat-feed-delete-asn.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `asn_id` (`botnet-threat-feed-delete-asn.path.asn_id`; integer, required)

## Code samples

### cf CLI

```cf
cf botnet-feed configs asn delete <asn-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/botnet_feed/configs/asn/$ASN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asn = await client.botnetFeed.configs.asn.delete(0, {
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
asn = client.botnet_feed.configs.asn.delete(
    asn_id=0,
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
  asn, err := client.BotnetFeed.Configs.ASN.Delete(
    context.TODO(),
    int64(0),
    botnet_feed.ConfigASNDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asn.ASN)
}

```

## Responses

### 200

Delete ASN response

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

- `errors` (`botnet-threat-feed-delete-asn.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`botnet-threat-feed-delete-asn.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`botnet-threat-feed-delete-asn.response.200.errors.message`; string, required)
  - `documentation_url` (`botnet-threat-feed-delete-asn.response.200.errors.documentation_url`; string, optional)
  - `source` (`botnet-threat-feed-delete-asn.response.200.errors.source`; object, optional)
    - `pointer` (`botnet-threat-feed-delete-asn.response.200.errors.source.pointer`; string, optional)
- `messages` (`botnet-threat-feed-delete-asn.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`botnet-threat-feed-delete-asn.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`botnet-threat-feed-delete-asn.response.200.messages.message`; string, required)
  - `documentation_url` (`botnet-threat-feed-delete-asn.response.200.messages.documentation_url`; string, optional)
  - `source` (`botnet-threat-feed-delete-asn.response.200.messages.source`; object, optional)
    - `pointer` (`botnet-threat-feed-delete-asn.response.200.messages.source.pointer`; string, optional)
- `success` (`botnet-threat-feed-delete-asn.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`botnet-threat-feed-delete-asn.response.200.result`; object, optional)
  - `asn` (`botnet-threat-feed-delete-asn.response.200.result.asn`; integer, optional)
    - example: `13335`

### 4XX

Delete ASN response failure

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

- `errors` (`botnet-threat-feed-delete-asn.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`botnet-threat-feed-delete-asn.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`botnet-threat-feed-delete-asn.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`botnet-threat-feed-delete-asn.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/botnet-feed/configs/asn/methods/delete/index.md
