---
title: "List all TCP Flow Protection rules."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all TCP Flow Protection rules.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Flow › Protection › Rules

`GET /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules`

List all TCP Flow Protection rules for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listTcpFlowProtectionRulesForAccount.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`listTcpFlowProtectionRulesForAccount.query.page`; integer, optional) — The page number for pagination. Defaults to 1.
  - format: `int64`
- `per_page` (`listTcpFlowProtectionRulesForAccount.query.per_page`; integer, optional) — The number of items per page. Must be between 10 and 1000. Defaults to 25.
  - format: `int64`
- `order` (`listTcpFlowProtectionRulesForAccount.query.order`; string, optional) — The field to order by. Defaults to 'prefix'.
- `direction` (`listTcpFlowProtectionRulesForAccount.query.direction`; string, optional) — The direction of ordering (ASC or DESC). Defaults to 'ASC'.

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp flow protection rules list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ruleListResponse of client.DDoSProtection.advancedTCPProtection.tcpFlowProtection.rules.list(
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(ruleListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ddos_protection.advanced_tcp_protection.tcp_flow_protection.rules.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.DDoSProtection.AdvancedTCPProtection.TCPFlowProtection.Rules.List(context.TODO(), ddos_protection.AdvancedTCPProtectionTCPFlowProtectionRuleListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List all TCP Flow Protection rules response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "burst_sensitivity": "string",
      "created_on": "2019-08-24T14:15:22Z",
      "id": "string",
      "mode": "string",
      "modified_on": "2019-08-24T14:15:22Z",
      "name": "string",
      "rate_sensitivity": "string",
      "scope": "string"
    }
  ]
}
```

- `errors` (`listTcpFlowProtectionRulesForAccount.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listTcpFlowProtectionRulesForAccount.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listTcpFlowProtectionRulesForAccount.response.200.errors.message`; string, required)
  - `documentation_url` (`listTcpFlowProtectionRulesForAccount.response.200.errors.documentation_url`; string, optional)
  - `source` (`listTcpFlowProtectionRulesForAccount.response.200.errors.source`; object, optional)
    - `pointer` (`listTcpFlowProtectionRulesForAccount.response.200.errors.source.pointer`; string, optional)
- `messages` (`listTcpFlowProtectionRulesForAccount.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listTcpFlowProtectionRulesForAccount.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listTcpFlowProtectionRulesForAccount.response.200.messages.message`; string, required)
  - `documentation_url` (`listTcpFlowProtectionRulesForAccount.response.200.messages.documentation_url`; string, optional)
  - `source` (`listTcpFlowProtectionRulesForAccount.response.200.messages.source`; object, optional)
    - `pointer` (`listTcpFlowProtectionRulesForAccount.response.200.messages.source.pointer`; string, optional)
- `success` (`listTcpFlowProtectionRulesForAccount.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`listTcpFlowProtectionRulesForAccount.response.200.result_info`; object, optional)
  - `count` (`listTcpFlowProtectionRulesForAccount.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`listTcpFlowProtectionRulesForAccount.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`listTcpFlowProtectionRulesForAccount.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`listTcpFlowProtectionRulesForAccount.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`listTcpFlowProtectionRulesForAccount.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`listTcpFlowProtectionRulesForAccount.response.200.result`; array of object, optional)
  - `burst_sensitivity` (`listTcpFlowProtectionRulesForAccount.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`listTcpFlowProtectionRulesForAccount.response.200.result.created_on`; string, required) — The creation timestamp of the TCP Flow Protection rule.
    - format: `date-time`
  - `id` (`listTcpFlowProtectionRulesForAccount.response.200.result.id`; string, required) — The unique ID of the TCP Flow Protection rule.
  - `mode` (`listTcpFlowProtectionRulesForAccount.response.200.result.mode`; string, required) — The mode for TCP Flow Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`listTcpFlowProtectionRulesForAccount.response.200.result.modified_on`; string, required) — The last modification timestamp of the TCP Flow Protection rule.
    - format: `date-time`
  - `name` (`listTcpFlowProtectionRulesForAccount.response.200.result.name`; string, required) — The name of the TCP Flow Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `rate_sensitivity` (`listTcpFlowProtectionRulesForAccount.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`listTcpFlowProtectionRulesForAccount.response.200.result.scope`; string, required) — The scope for the TCP Flow Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

List all TCP Flow Protection rules failure.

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

- `errors` (`listTcpFlowProtectionRulesForAccount.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listTcpFlowProtectionRulesForAccount.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`listTcpFlowProtectionRulesForAccount.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`listTcpFlowProtectionRulesForAccount.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/flow/protection/rules/methods/list/index.md
