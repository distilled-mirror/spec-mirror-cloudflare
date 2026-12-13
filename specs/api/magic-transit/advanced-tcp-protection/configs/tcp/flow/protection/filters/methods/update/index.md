---
title: "Update TCP Flow Protection filter."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update TCP Flow Protection filter.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Flow › Protection › Filters

`PATCH /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters/{filter_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters/{filter_id}`

Update a TCP Flow Protection filter specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateTcpFlowProtectionFilter.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `filter_id` (`updateTcpFlowProtectionFilter.path.filter_id`; string, required) — The UUID of the filter to update.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

The updates to apply to the filter.

- `expression` (`updateTcpFlowProtectionFilter.expression`; string, optional) — The new filter expression. Optional.
  - example: `"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"`
- `mode` (`updateTcpFlowProtectionFilter.mode`; string, optional) — The new mode for the filter. Optional. Must be one of 'enabled', 'disabled', 'monitoring'.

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
cf magic-transit advanced-tcp-protection configs tcp flow protection filters update <filter-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters/$FILTER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"expression":"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response =
  await client.DDoSProtection.advancedTCPProtection.tcpFlowProtection.filters.items.edit(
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
response = client.ddos_protection.advanced_tcp_protection.tcp_flow_protection.filters.items.edit(
    filter_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  response, err := client.DDoSProtection.AdvancedTCPProtection.TCPFlowProtection.Filters.Items.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionTCPFlowProtectionFilterItemEditParams{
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

Update TCP Flow Protection filter response.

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

- `errors` (`updateTcpFlowProtectionFilter.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updateTcpFlowProtectionFilter.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateTcpFlowProtectionFilter.response.200.errors.message`; string, required)
  - `documentation_url` (`updateTcpFlowProtectionFilter.response.200.errors.documentation_url`; string, optional)
  - `source` (`updateTcpFlowProtectionFilter.response.200.errors.source`; object, optional)
    - `pointer` (`updateTcpFlowProtectionFilter.response.200.errors.source.pointer`; string, optional)
- `messages` (`updateTcpFlowProtectionFilter.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updateTcpFlowProtectionFilter.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateTcpFlowProtectionFilter.response.200.messages.message`; string, required)
  - `documentation_url` (`updateTcpFlowProtectionFilter.response.200.messages.documentation_url`; string, optional)
  - `source` (`updateTcpFlowProtectionFilter.response.200.messages.source`; object, optional)
    - `pointer` (`updateTcpFlowProtectionFilter.response.200.messages.source.pointer`; string, optional)
- `success` (`updateTcpFlowProtectionFilter.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updateTcpFlowProtectionFilter.response.200.result`; object, optional)
  - `created_on` (`updateTcpFlowProtectionFilter.response.200.result.created_on`; string, required) — The creation timestamp of the expression filter.
    - format: `date-time`
  - `expression` (`updateTcpFlowProtectionFilter.response.200.result.expression`; string, required) — The filter expression.
    - example: `"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"`
  - `id` (`updateTcpFlowProtectionFilter.response.200.result.id`; string, required) — The unique ID of the expression filter.
  - `mode` (`updateTcpFlowProtectionFilter.response.200.result.mode`; string, required) — The filter's mode. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`updateTcpFlowProtectionFilter.response.200.result.modified_on`; string, required) — The last modification timestamp of the expression filter.
    - format: `date-time`

### 4XX

Update TCP Flow Protection filter failure.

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

- `errors` (`updateTcpFlowProtectionFilter.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateTcpFlowProtectionFilter.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updateTcpFlowProtectionFilter.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateTcpFlowProtectionFilter.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/flow/protection/filters/methods/update/index.md
