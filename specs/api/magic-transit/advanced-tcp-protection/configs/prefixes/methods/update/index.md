---
title: "Update prefix."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update prefix.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Prefixes

`PATCH /accounts/{account_id}/magic/advanced_tcp_protection/configs/prefixes/{prefix_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/prefixes/{prefix_id}`

Update a prefix specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updatePrefix.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `prefix_id` (`updatePrefix.path.prefix_id`; string, required) — The UUID of the prefix to update.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

The updates to apply to the prefix.

- `comment` (`updatePrefix.comment`; string, optional) — A new comment for the prefix. Optional.
- `excluded` (`updatePrefix.excluded`; boolean, optional) — Whether to exclude the prefix from protection. Optional.

## Example request

```json
{
  "comment": "string",
  "excluded": true
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs prefixes update <prefix-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/prefixes/$PREFIX_ID \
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

const response = await client.DDoSProtection.advancedTCPProtection.prefixes.items.edit(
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
response = client.ddos_protection.advanced_tcp_protection.prefixes.items.edit(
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
  response, err := client.DDoSProtection.AdvancedTCPProtection.Prefixes.Items.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionPrefixItemEditParams{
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

Update prefix response.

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

- `errors` (`updatePrefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updatePrefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updatePrefix.response.200.errors.message`; string, required)
  - `documentation_url` (`updatePrefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`updatePrefix.response.200.errors.source`; object, optional)
    - `pointer` (`updatePrefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`updatePrefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updatePrefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updatePrefix.response.200.messages.message`; string, required)
  - `documentation_url` (`updatePrefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`updatePrefix.response.200.messages.source`; object, optional)
    - `pointer` (`updatePrefix.response.200.messages.source.pointer`; string, optional)
- `success` (`updatePrefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updatePrefix.response.200.result`; object, optional)
  - `comment` (`updatePrefix.response.200.result.comment`; string, required) — A comment describing the prefix.
  - `created_on` (`updatePrefix.response.200.result.created_on`; string, required) — The creation timestamp of the prefix.
    - format: `date-time`
  - `excluded` (`updatePrefix.response.200.result.excluded`; boolean, required) — Whether to exclude the prefix from protection.
  - `id` (`updatePrefix.response.200.result.id`; string, required) — The unique ID of the prefix.
  - `modified_on` (`updatePrefix.response.200.result.modified_on`; string, required) — The last modification timestamp of the prefix.
    - format: `date-time`
  - `prefix` (`updatePrefix.response.200.result.prefix`; string, required) — The prefix in CIDR format.
    - example: `"192.0.2.0/24"`

### 4XX

Update prefix failure.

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

- `errors` (`updatePrefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updatePrefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updatePrefix.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updatePrefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/prefixes/methods/update/index.md
