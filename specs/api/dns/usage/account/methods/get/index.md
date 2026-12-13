---
title: "Get DNS Record Usage for account or zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get DNS Record Usage for account or zone

Path: API Reference › DNS › Usage › Account

`GET /{account_or_zone}/{account_or_zone_id}/dns_records/usage`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/dns_records/usage`

Get the current DNS record usage and quota for an account or zone. May include internal DNS usage and quota.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`dns-records-for-an-account-get-usage.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`dns-records-for-an-account-get-usage.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns usage account get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/dns_records/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript (account)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const account = await client.dns.usage.account.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(account.record_quota);
```

### TypeScript (zone)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const zone = await client.dns.usage.zone.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(zone.record_quota);
```

### Python (account)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account = client.dns.usage.account.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(account.record_quota)
```

### Python (zone)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
zone = client.dns.usage.zone.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(zone.record_quota)
```

### Go (account)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  account, err := client.DNS.Usage.Account.Get(context.TODO(), dns.UsageAccountGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", account.RecordQuota)
}

```

### Go (zone)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  zone, err := client.DNS.Usage.Zone.Get(context.TODO(), dns.UsageZoneGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", zone.RecordQuota)
}

```

## Responses

### 200

Get DNS Record Usage response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "internal_record_quota": 1000000,
    "internal_record_usage": 5000,
    "record_quota": 1000000,
    "record_usage": 5000
  }
}
```

- `errors` (`dns-records-for-an-account-get-usage.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-an-account-get-usage.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-an-account-get-usage.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-records-for-an-account-get-usage.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-records-for-an-account-get-usage.response.200.errors.source`; object, optional)
    - `pointer` (`dns-records-for-an-account-get-usage.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-records-for-an-account-get-usage.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-an-account-get-usage.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-an-account-get-usage.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-records-for-an-account-get-usage.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-records-for-an-account-get-usage.response.200.messages.source`; object, optional)
    - `pointer` (`dns-records-for-an-account-get-usage.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-records-for-an-account-get-usage.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-records-for-an-account-get-usage.response.200.result`; object, optional)
  - `record_quota` (`dns-records-for-an-account-get-usage.response.200.result.record_quota`; integer, required, nullable) — Maximum number of DNS records allowed across all public zones in the account. Null if using zone-level quota.
    - minimum: `0` · example: `1000000`
  - `record_usage` (`dns-records-for-an-account-get-usage.response.200.result.record_usage`; integer, required) — Current number of DNS records across all public zones in the account.
    - minimum: `0` · example: `5000`
  - `internal_record_quota` (`dns-records-for-an-account-get-usage.response.200.result.internal_record_quota`; integer, optional) — Maximum number of DNS records allowed across all internal zones in the account. Only present if internal DNS is enabled.
    - minimum: `0` · example: `1000000`
  - `internal_record_usage` (`dns-records-for-an-account-get-usage.response.200.result.internal_record_usage`; integer, optional) — Current number of DNS records across all internal zones in the account. Only present if internal DNS is enabled.
    - minimum: `0` · example: `5000`

### 4XX

Get DNS Record Usage response failure.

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

- `errors` (`dns-records-for-an-account-get-usage.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-records-for-an-account-get-usage.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-records-for-an-account-get-usage.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-records-for-an-account-get-usage.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/usage/account/methods/get/index.md
