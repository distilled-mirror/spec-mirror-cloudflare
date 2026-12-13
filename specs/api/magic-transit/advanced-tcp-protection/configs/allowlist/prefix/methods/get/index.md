---
title: "Get allowlist prefix."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get allowlist prefix.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Allowlist › Prefix

`GET /accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist/{prefix_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist/{prefix_id}`

Get an allowlist prefix specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getAllowlistPrefix.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `prefix_id` (`getAllowlistPrefix.path.prefix_id`; string, required) — The UUID of the allowlist prefix.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs allowlist prefix get <prefix-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/allowlist/$PREFIX_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.DDoSProtection.advancedTCPProtection.allowlist.items.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(item.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.ddos_protection.advanced_tcp_protection.allowlist.items.get(
    prefix_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(item.id)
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
  item, err := client.DDoSProtection.AdvancedTCPProtection.Allowlist.Items.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionAllowlistItemGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.ID)
}

```

## Responses

### 200

Get allowlist prefix response.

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

- `errors` (`getAllowlistPrefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getAllowlistPrefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getAllowlistPrefix.response.200.errors.message`; string, required)
  - `documentation_url` (`getAllowlistPrefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`getAllowlistPrefix.response.200.errors.source`; object, optional)
    - `pointer` (`getAllowlistPrefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`getAllowlistPrefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getAllowlistPrefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getAllowlistPrefix.response.200.messages.message`; string, required)
  - `documentation_url` (`getAllowlistPrefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`getAllowlistPrefix.response.200.messages.source`; object, optional)
    - `pointer` (`getAllowlistPrefix.response.200.messages.source.pointer`; string, optional)
- `success` (`getAllowlistPrefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getAllowlistPrefix.response.200.result`; object, optional)
  - `comment` (`getAllowlistPrefix.response.200.result.comment`; string, required) — An optional comment describing the allowlist prefix.
  - `created_on` (`getAllowlistPrefix.response.200.result.created_on`; string, required) — The creation timestamp of the allowlist prefix.
    - format: `date-time`
  - `enabled` (`getAllowlistPrefix.response.200.result.enabled`; boolean, required) — Whether to enable the allowlist prefix into effect. Defaults to false.
  - `id` (`getAllowlistPrefix.response.200.result.id`; string, required) — The unique ID of the allowlist prefix.
  - `modified_on` (`getAllowlistPrefix.response.200.result.modified_on`; string, required) — The last modification timestamp of the allowlist prefix.
    - format: `date-time`
  - `prefix` (`getAllowlistPrefix.response.200.result.prefix`; string, required) — The allowlist prefix in CIDR format.

### 4XX

Get allowlist prefix failure.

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

- `errors` (`getAllowlistPrefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getAllowlistPrefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getAllowlistPrefix.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getAllowlistPrefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/allowlist/prefix/methods/get/index.md
