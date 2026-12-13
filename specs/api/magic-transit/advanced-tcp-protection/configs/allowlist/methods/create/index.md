---
title: "Create allowlist prefix."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create allowlist prefix.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Allowlist

`POST /accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist`

Create an allowlist prefix for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createAllowlistedPrefix.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The new allowlist prefix to create.

- `comment` (`createAllowlistedPrefix.comment`; string, required) — An comment describing the allowlist prefix.
- `enabled` (`createAllowlistedPrefix.enabled`; boolean, required) — Whether to enable the allowlist prefix into effect.
- `prefix` (`createAllowlistedPrefix.prefix`; string, required) — The allowlist prefix to add in CIDR format.

## Example request

```json
{
  "comment": "string",
  "enabled": true,
  "prefix": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs allowlist create \
    --comment <comment> \
    --enabled \
    --prefix <prefix>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/allowlist \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"comment":"<comment>","enabled":true,"prefix":"<prefix>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const allowlist = await client.DDoSProtection.advancedTCPProtection.allowlist.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  comment: 'comment',
  enabled: true,
  prefix: 'prefix',
});

console.log(allowlist.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
allowlist = client.ddos_protection.advanced_tcp_protection.allowlist.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    comment="comment",
    enabled=True,
    prefix="prefix",
)
print(allowlist.id)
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
  allowlist, err := client.DDoSProtection.AdvancedTCPProtection.Allowlist.New(context.TODO(), ddos_protection.AdvancedTCPProtectionAllowlistNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Comment: cloudflare.F("comment"),
    Enabled: cloudflare.F(true),
    Prefix: cloudflare.F("prefix"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", allowlist.ID)
}

```

## Responses

### 200

Create allowlist prefix response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comment": "string",
    "created_on": "2019-08-24T14:15:22Z",
    "enabled": true,
    "id": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "prefix": "string"
  }
}
```

- `errors` (`createAllowlistedPrefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`createAllowlistedPrefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createAllowlistedPrefix.response.200.errors.message`; string, required)
  - `documentation_url` (`createAllowlistedPrefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`createAllowlistedPrefix.response.200.errors.source`; object, optional)
    - `pointer` (`createAllowlistedPrefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`createAllowlistedPrefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`createAllowlistedPrefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createAllowlistedPrefix.response.200.messages.message`; string, required)
  - `documentation_url` (`createAllowlistedPrefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`createAllowlistedPrefix.response.200.messages.source`; object, optional)
    - `pointer` (`createAllowlistedPrefix.response.200.messages.source.pointer`; string, optional)
- `success` (`createAllowlistedPrefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`createAllowlistedPrefix.response.200.result`; object, optional)
  - `comment` (`createAllowlistedPrefix.response.200.result.comment`; string, required) — An optional comment describing the allowlist prefix.
  - `created_on` (`createAllowlistedPrefix.response.200.result.created_on`; string, required) — The creation timestamp of the allowlist prefix.
    - format: `date-time`
  - `enabled` (`createAllowlistedPrefix.response.200.result.enabled`; boolean, required) — Whether to enable the allowlist prefix into effect. Defaults to false.
  - `id` (`createAllowlistedPrefix.response.200.result.id`; string, required) — The unique ID of the allowlist prefix.
  - `modified_on` (`createAllowlistedPrefix.response.200.result.modified_on`; string, required) — The last modification timestamp of the allowlist prefix.
    - format: `date-time`
  - `prefix` (`createAllowlistedPrefix.response.200.result.prefix`; string, required) — The allowlist prefix in CIDR format.

### 4XX

Create allowlist prefix failure.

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

- `errors` (`createAllowlistedPrefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createAllowlistedPrefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`createAllowlistedPrefix.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`createAllowlistedPrefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/allowlist/methods/create/index.md
