---
title: "Update allowlist prefix."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update allowlist prefix.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Allowlist › Prefix

`PATCH /accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist/{prefix_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist/{prefix_id}`

Update an allowlist prefix specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateAllowlistPrefix.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `prefix_id` (`updateAllowlistPrefix.path.prefix_id`; string, required) — The UUID of the allowlist prefix to update.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

The updates to apply to the allowlist prefix.

- `comment` (`updateAllowlistPrefix.comment`; string, optional) — A comment describing the allowlist prefix. Optional.
- `enabled` (`updateAllowlistPrefix.enabled`; boolean, optional) — Whether to enable the allowlist prefix into effect. Optional.

## Example request

```json
{
  "comment": "string",
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs allowlist prefix update <prefix-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/allowlist/$PREFIX_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.DDoSProtection.advancedTCPProtection.allowlist.items.edit(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ddos_protection.advanced_tcp_protection.allowlist.items.edit(
    prefix_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.DDoSProtection.AdvancedTCPProtection.Allowlist.Items.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionAllowlistItemEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Update allowlist prefix response.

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

- `errors` (`updateAllowlistPrefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updateAllowlistPrefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateAllowlistPrefix.response.200.errors.message`; string, required)
  - `documentation_url` (`updateAllowlistPrefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`updateAllowlistPrefix.response.200.errors.source`; object, optional)
    - `pointer` (`updateAllowlistPrefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`updateAllowlistPrefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updateAllowlistPrefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateAllowlistPrefix.response.200.messages.message`; string, required)
  - `documentation_url` (`updateAllowlistPrefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`updateAllowlistPrefix.response.200.messages.source`; object, optional)
    - `pointer` (`updateAllowlistPrefix.response.200.messages.source.pointer`; string, optional)
- `success` (`updateAllowlistPrefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updateAllowlistPrefix.response.200.result`; object, optional)
  - `comment` (`updateAllowlistPrefix.response.200.result.comment`; string, required) — An optional comment describing the allowlist prefix.
  - `created_on` (`updateAllowlistPrefix.response.200.result.created_on`; string, required) — The creation timestamp of the allowlist prefix.
    - format: `date-time`
  - `enabled` (`updateAllowlistPrefix.response.200.result.enabled`; boolean, required) — Whether to enable the allowlist prefix into effect. Defaults to false.
  - `id` (`updateAllowlistPrefix.response.200.result.id`; string, required) — The unique ID of the allowlist prefix.
  - `modified_on` (`updateAllowlistPrefix.response.200.result.modified_on`; string, required) — The last modification timestamp of the allowlist prefix.
    - format: `date-time`
  - `prefix` (`updateAllowlistPrefix.response.200.result.prefix`; string, required) — The allowlist prefix in CIDR format.

### 4XX

Update allowlist prefix failure.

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

- `errors` (`updateAllowlistPrefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateAllowlistPrefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updateAllowlistPrefix.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateAllowlistPrefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/allowlist/prefix/methods/update/index.md
