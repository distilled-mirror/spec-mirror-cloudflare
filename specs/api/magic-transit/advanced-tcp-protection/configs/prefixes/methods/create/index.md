---
title: "Create prefix."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create prefix.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Prefixes

`POST /accounts/{account_id}/magic/advanced_tcp_protection/configs/prefixes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/prefixes`

Create a prefix for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createPrefix.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The new prefix to create.

- `comment` (`createPrefix.comment`; string, required) — A comment describing the prefix.
- `excluded` (`createPrefix.excluded`; boolean, required) — Whether to exclude the prefix from protection.
- `prefix` (`createPrefix.prefix`; string, required) — The prefix to add in CIDR format.
  - example: `"192.0.2.0/24"`

## Example request

```json
{
  "comment": "string",
  "excluded": true,
  "prefix": "192.0.2.0/24"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs prefixes create \
    --comment <comment> \
    --excluded \
    --prefix <prefix>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/prefixes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"comment":"<comment>","excluded":true,"prefix":"192.0.2.0/24"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const prefix = await client.DDoSProtection.advancedTCPProtection.prefixes.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  comment: 'comment',
  excluded: true,
  prefix: '192.0.2.0/24',
});

console.log(prefix.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
prefix = client.ddos_protection.advanced_tcp_protection.prefixes.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    comment="comment",
    excluded=True,
    prefix="192.0.2.0/24",
)
print(prefix.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ddos_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  prefix, err := client.DDoSProtection.AdvancedTCPProtection.Prefixes.New(context.TODO(), ddos_protection.AdvancedTCPProtectionPrefixNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Comment: cloudflare.F("comment"),
    Excluded: cloudflare.F(true),
    Prefix: cloudflare.F("192.0.2.0/24"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", prefix.ID)
}

```

## Responses

### 200

Create prefix response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comment": "string",
    "created_on": "2019-08-24T14:15:22Z",
    "excluded": true,
    "id": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "prefix": "192.0.2.0/24"
  }
}
```

- `errors` (`createPrefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`createPrefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createPrefix.response.200.errors.message`; string, required)
  - `documentation_url` (`createPrefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`createPrefix.response.200.errors.source`; object, optional)
    - `pointer` (`createPrefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`createPrefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`createPrefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createPrefix.response.200.messages.message`; string, required)
  - `documentation_url` (`createPrefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`createPrefix.response.200.messages.source`; object, optional)
    - `pointer` (`createPrefix.response.200.messages.source.pointer`; string, optional)
- `success` (`createPrefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`createPrefix.response.200.result`; object, optional)
  - `comment` (`createPrefix.response.200.result.comment`; string, required) — A comment describing the prefix.
  - `created_on` (`createPrefix.response.200.result.created_on`; string, required) — The creation timestamp of the prefix.
    - format: `date-time`
  - `excluded` (`createPrefix.response.200.result.excluded`; boolean, required) — Whether to exclude the prefix from protection.
  - `id` (`createPrefix.response.200.result.id`; string, required) — The unique ID of the prefix.
  - `modified_on` (`createPrefix.response.200.result.modified_on`; string, required) — The last modification timestamp of the prefix.
    - format: `date-time`
  - `prefix` (`createPrefix.response.200.result.prefix`; string, required) — The prefix in CIDR format.
    - example: `"192.0.2.0/24"`

### 4XX

Create prefix failure.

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

- `errors` (`createPrefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createPrefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`createPrefix.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`createPrefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/prefixes/methods/create/index.md
