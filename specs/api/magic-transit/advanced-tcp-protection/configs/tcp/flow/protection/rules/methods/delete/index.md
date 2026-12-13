---
title: "Delete TCP Flow Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete TCP Flow Protection rule.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Flow › Protection › Rules

`DELETE /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/{rule_id}`

Delete a TCP Flow Protection rule specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteTcpFlowProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `rule_id` (`deleteTcpFlowProtectionRule.path.rule_id`; string, required) — The UUID of the TCP Flow Protection rule to delete.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp flow protection rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.DDoSProtection.advancedTCPProtection.tcpFlowProtection.rules.items.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(item.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.ddos_protection.advanced_tcp_protection.tcp_flow_protection.rules.items.delete(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(item.errors)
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
  item, err := client.DDoSProtection.AdvancedTCPProtection.TCPFlowProtection.Rules.Items.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionTCPFlowProtectionRuleItemDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.Errors)
}

```

## Responses

### 200

Delete TCP Flow Protection rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`deleteTcpFlowProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteTcpFlowProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteTcpFlowProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteTcpFlowProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteTcpFlowProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`deleteTcpFlowProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteTcpFlowProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteTcpFlowProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteTcpFlowProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteTcpFlowProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteTcpFlowProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`deleteTcpFlowProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteTcpFlowProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete TCP Flow Protection rule failure.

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

- `errors` (`deleteTcpFlowProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteTcpFlowProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteTcpFlowProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteTcpFlowProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/flow/protection/rules/methods/delete/index.md
