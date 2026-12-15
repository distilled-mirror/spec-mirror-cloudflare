---
title: "Get your Local Domain Fallback list"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get your Local Domain Fallback list

Path: API Reference › Zero Trust › Devices › Profiles › Default › Fallback Domains

`GET /accounts/{account_id}/devices/policy/fallback_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policy/fallback_domains`

Fetches a list of domains to bypass Gateway DNS resolution. These domains will use the specified local DNS resolver instead.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`devices-get-local-domain-fallback-list.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `page` (`devices-get-local-domain-fallback-list.query.page`; integer, optional) — Page number, starting at 1. Defaults to 1 when pagination is requested. Omit both page and per_page to return all entries.
  - minimum: `1`
- `per_page` (`devices-get-local-domain-fallback-list.query.per_page`; integer, optional) — Number of entries per page. Defaults to 30 when pagination is requested. Omit both page and per_page to return all entries.
  - minimum: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policy/fallback_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const fallbackDomain of client.zeroTrust.devices.policies.default.fallbackDomains.get({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(fallbackDomain.suffix);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.policies.default.fallback_domains.get(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.suffix)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Devices.Policies.Default.FallbackDomains.Get(context.TODO(), zero_trust.DevicePolicyDefaultFallbackDomainGetParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_default_profile_local_domain_fallback" "example_zero_trust_device_default_profile_local_domain_fallback" {
  account_id = "699d98642c564d2e855e9661899b7252"
  domains = [{
    suffix = "example.com"
    description = "Domain bypass for local development"
    dns_server = ["1.1.1.1"]
  }]
}

# Import an existing cloudflare_zero_trust_device_default_profile_local_domain_fallback:
# terraform import cloudflare_zero_trust_device_default_profile_local_domain_fallback.example '<account_id>'

data "cloudflare_zero_trust_device_default_profile_local_domain_fallback" "example_zero_trust_device_default_profile_local_domain_fallback" {
  account_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

Get your Local Domain Fallback list response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "description": "Domain bypass for local development",
      "dns_server": [
        "1.1.1.1"
      ],
      "suffix": "example.com"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`devices-get-local-domain-fallback-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-get-local-domain-fallback-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-get-local-domain-fallback-list.response.200.errors.message`; string, required)
- `messages` (`devices-get-local-domain-fallback-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-get-local-domain-fallback-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-get-local-domain-fallback-list.response.200.messages.message`; string, required)
- `result` (`devices-get-local-domain-fallback-list.response.200.result`; array of object, required)
  - `suffix` (`devices-get-local-domain-fallback-list.response.200.result.suffix`; string, required) — The domain suffix to match when resolving locally.
    - example: `"example.com"`
  - `description` (`devices-get-local-domain-fallback-list.response.200.result.description`; string, optional) — A description of the fallback domain, displayed in the client UI.
    - maxLength: `100` · example: `"Domain bypass for local development"`
  - `dns_server` (`devices-get-local-domain-fallback-list.response.200.result.dns_server`; array of string, optional) — A list of IP addresses to handle domain resolution.
- `success` (`devices-get-local-domain-fallback-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-get-local-domain-fallback-list.response.200.result_info`; object, optional)
  - `count` (`devices-get-local-domain-fallback-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-get-local-domain-fallback-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-get-local-domain-fallback-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-get-local-domain-fallback-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Get your Local Domain Fallback list response failure.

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

- `errors` (`devices-get-local-domain-fallback-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-get-local-domain-fallback-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-get-local-domain-fallback-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-get-local-domain-fallback-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/default/fallback-domains/methods/get/index.md
