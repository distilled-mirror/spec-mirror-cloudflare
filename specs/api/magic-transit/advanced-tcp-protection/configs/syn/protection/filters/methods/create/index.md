---
title: "Create a SYN Protection filter."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a SYN Protection filter.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › SYN › Protection › Filters

`POST /accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/filters`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/filters`

Create a SYN Protection filter for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createSynProtectionFilter.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The new filter to create.

- `expression` (`createSynProtectionFilter.expression`; string, required) — The filter expression.
  - example: `"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"`
- `mode` (`createSynProtectionFilter.mode`; string, required) — The filter's mode. Must be one of 'enabled', 'disabled', 'monitoring'.

## Example request

```json
{
  "expression": "ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }",
  "mode": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs syn protection filters create \
    --expression <expression> \
    --filter-mode <filter-mode>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/syn_protection/filters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"expression":"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }","mode":"<mode>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const filter = await client.DDoSProtection.advancedTCPProtection.synProtection.filters.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  expression:
    'ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }',
  mode: 'mode',
});

console.log(filter.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
filter = client.ddos_protection.advanced_tcp_protection.syn_protection.filters.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    expression="ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }",
    mode="mode",
)
print(filter.id)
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
  filter, err := client.DDoSProtection.AdvancedTCPProtection.SynProtection.Filters.New(context.TODO(), ddos_protection.AdvancedTCPProtectionSynProtectionFilterNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Expression: cloudflare.F("ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"),
    Mode: cloudflare.F("mode"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", filter.ID)
}

```

## Responses

### 200

Create SYN Protection filter response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2019-08-24T14:15:22Z",
    "expression": "ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }",
    "id": "string",
    "mode": "string",
    "modified_on": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`createSynProtectionFilter.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`createSynProtectionFilter.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createSynProtectionFilter.response.200.errors.message`; string, required)
  - `documentation_url` (`createSynProtectionFilter.response.200.errors.documentation_url`; string, optional)
  - `source` (`createSynProtectionFilter.response.200.errors.source`; object, optional)
    - `pointer` (`createSynProtectionFilter.response.200.errors.source.pointer`; string, optional)
- `messages` (`createSynProtectionFilter.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`createSynProtectionFilter.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createSynProtectionFilter.response.200.messages.message`; string, required)
  - `documentation_url` (`createSynProtectionFilter.response.200.messages.documentation_url`; string, optional)
  - `source` (`createSynProtectionFilter.response.200.messages.source`; object, optional)
    - `pointer` (`createSynProtectionFilter.response.200.messages.source.pointer`; string, optional)
- `success` (`createSynProtectionFilter.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`createSynProtectionFilter.response.200.result`; object, optional)
  - `created_on` (`createSynProtectionFilter.response.200.result.created_on`; string, required) — The creation timestamp of the expression filter.
    - format: `date-time`
  - `expression` (`createSynProtectionFilter.response.200.result.expression`; string, required) — The filter expression.
    - example: `"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"`
  - `id` (`createSynProtectionFilter.response.200.result.id`; string, required) — The unique ID of the expression filter.
  - `mode` (`createSynProtectionFilter.response.200.result.mode`; string, required) — The filter's mode. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`createSynProtectionFilter.response.200.result.modified_on`; string, required) — The last modification timestamp of the expression filter.
    - format: `date-time`

### 4XX

Create SYN Protection filter failure.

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

- `errors` (`createSynProtectionFilter.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createSynProtectionFilter.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`createSynProtectionFilter.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`createSynProtectionFilter.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/syn/protection/filters/methods/create/index.md
