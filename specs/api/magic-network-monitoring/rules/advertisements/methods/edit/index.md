---
title: "Update advertisement for rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update advertisement for rule

Path: API Reference › Magic Network Monitoring › Rules › Advertisements

`PATCH /accounts/{account_id}/mnm/rules/{rule_id}/advertisement`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mnm/rules/{rule_id}/advertisement`

Update advertisement for rule.

Accepted token permissions (at least one required): `Magic Network Monitoring Admin`, `Magic Network Monitoring Config Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `rule_id` (`magic-network-monitoring-rules-update-advertisement-for-rule.path.rule_id`; string, required) — The id of the rule. Must be unique.
  - example: `"2890e6fa406311ed9b5a23f70f6fb8cf"`
- `account_id` (`magic-network-monitoring-rules-update-advertisement-for-rule.path.account_id`; string, required)
  - example: `"6f91088a406011ed95aed352566e8d4c"`

## Code samples

### cf CLI

```cf
cf magic-network-monitoring rules advertisements edit <rule-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mnm/rules/$RULE_ID/advertisement \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const advertisement = await client.magicNetworkMonitoring.rules.advertisements.edit(
  '2890e6fa406311ed9b5a23f70f6fb8cf',
  { account_id: '6f91088a406011ed95aed352566e8d4c' },
);

console.log(advertisement.automatic_advertisement);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
advertisement = client.magic_network_monitoring.rules.advertisements.edit(
    rule_id="2890e6fa406311ed9b5a23f70f6fb8cf",
    account_id="6f91088a406011ed95aed352566e8d4c",
)
print(advertisement.automatic_advertisement)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_network_monitoring"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  advertisement, err := client.MagicNetworkMonitoring.Rules.Advertisements.Edit(
    context.TODO(),
    "2890e6fa406311ed9b5a23f70f6fb8cf",
    magic_network_monitoring.RuleAdvertisementEditParams{
      AccountID: cloudflare.F("6f91088a406011ed95aed352566e8d4c"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", advertisement.AutomaticAdvertisement)
}

```

## Responses

### 200

Update advertisement for rule response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "automatic_advertisement": "false"
  },
  "success": true
}
```

- `errors` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.errors.message`; string, required)
- `messages` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.messages.message`; string, required)
- `result` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.result`; object, required, nullable)
  - `automatic_advertisement` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.result.automatic_advertisement`; boolean, required, nullable) — Toggle on if you would like Cloudflare to automatically advertise the IP Prefixes within the rule via Magic Transit when the rule is triggered. Only available for users of Magic Transit.
    - example: `"false"`
- `success` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update advertisement for rule response failure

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

- `errors` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-network-monitoring-rules-update-advertisement-for-rule.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-network-monitoring/rules/advertisements/methods/edit/index.md
