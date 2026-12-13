---
title: "Fetch Workers Account Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch Workers Account Settings

Path: API Reference › Workers › Account Settings

`GET /accounts/{account_id}/workers/account-settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/account-settings`

Fetches Workers account settings for an account.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-account-settings-fetch-worker-account-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/account-settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const accountSetting = await client.workers.accountSettings.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(accountSetting.default_usage_model);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account_setting = client.workers.account_settings.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(account_setting.default_usage_model)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  accountSetting, err := client.Workers.AccountSettings.Get(context.TODO(), workers.AccountSettingGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accountSetting.DefaultUsageModel)
}

```

## Responses

### 200

Fetch Workers Account Settings response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "default_usage_model": "string",
    "green_compute": true
  }
}
```

- `errors` (`worker-account-settings-fetch-worker-account-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-account-settings-fetch-worker-account-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-account-settings-fetch-worker-account-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-account-settings-fetch-worker-account-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-account-settings-fetch-worker-account-settings.response.200.errors.source`; object, optional)
    - `pointer` (`worker-account-settings-fetch-worker-account-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-account-settings-fetch-worker-account-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-account-settings-fetch-worker-account-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-account-settings-fetch-worker-account-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-account-settings-fetch-worker-account-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-account-settings-fetch-worker-account-settings.response.200.messages.source`; object, optional)
    - `pointer` (`worker-account-settings-fetch-worker-account-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-account-settings-fetch-worker-account-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-account-settings-fetch-worker-account-settings.response.200.result`; object, required)
  - `default_usage_model` (`worker-account-settings-fetch-worker-account-settings.response.200.result.default_usage_model`; string, optional)
  - `green_compute` (`worker-account-settings-fetch-worker-account-settings.response.200.result.green_compute`; boolean, optional)

### 4XX

Fetch Workers Account Settings response failure.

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

- `errors` (`worker-account-settings-fetch-worker-account-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-account-settings-fetch-worker-account-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-account-settings-fetch-worker-account-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-account-settings-fetch-worker-account-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/account-settings/methods/get/index.md
