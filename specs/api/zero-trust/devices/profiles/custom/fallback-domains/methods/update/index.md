---
title: "Set the Local Domain Fallback list for a device settings profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set the Local Domain Fallback list for a device settings profile

Path: API Reference › Zero Trust › Devices › Profiles › Custom › Fallback Domains

`PUT /accounts/{account_id}/devices/policy/{policy_id}/fallback_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policy/{policy_id}/fallback_domains`

Sets the list of domains to bypass Gateway DNS resolution. These domains will use the specified local DNS resolver instead. This will only apply to the specified device settings profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `policy_id` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.path.policy_id`; string, required)
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `suffix` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.suffix`; string, required) — The domain suffix to match when resolving locally.
  - example: `"example.com"`
- `description` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.description`; string, optional, nullable) — A description of the fallback domain, displayed in the client UI. Null is treated as an empty description.
  - maxLength: `100` · example: `"Domain bypass for local development"`
- `dns_server` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.dns_server`; array of string, optional, nullable) — A list of IP addresses to handle domain resolution. Null is treated as an empty list.

## Example request

```json
[
  {
    "suffix": "intranet"
  },
  {
    "suffix": "internal"
  },
  {
    "suffix": "private"
  },
  {
    "suffix": "localdomain"
  },
  {
    "suffix": "domain"
  },
  {
    "suffix": "lan"
  },
  {
    "suffix": "home"
  },
  {
    "suffix": "host"
  },
  {
    "suffix": "corp"
  },
  {
    "suffix": "local"
  },
  {
    "suffix": "localhost"
  },
  {
    "suffix": "home.arpa"
  },
  {
    "suffix": "invalid"
  },
  {
    "suffix": "test"
  }
]
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policy/$POLICY_ID/fallback_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"suffix":"example.com"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const fallbackDomain of client.zeroTrust.devices.policies.custom.fallbackDomains.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252', domains: [{ suffix: 'example.com' }] },
)) {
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
page = client.zero_trust.devices.policies.custom.fallback_domains.update(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    domains=[{
        "suffix": "example.com"
    }],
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
  page, err := client.ZeroTrust.Devices.Policies.Custom.FallbackDomains.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DevicePolicyCustomFallbackDomainUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Domains: []zero_trust.FallbackDomainParam{zero_trust.FallbackDomainParam{
        Suffix: cloudflare.F("example.com"),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_custom_profile_local_domain_fallback" "example_zero_trust_device_custom_profile_local_domain_fallback" {
  account_id = "699d98642c564d2e855e9661899b7252"
  policy_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  domains = [{
    suffix = "example.com"
    description = "Domain bypass for local development"
    dns_server = ["1.1.1.1"]
  }]
}

# Import an existing cloudflare_zero_trust_device_custom_profile_local_domain_fallback:
# terraform import cloudflare_zero_trust_device_custom_profile_local_domain_fallback.example '<account_id>/<policy_id>'
```

## Responses

### 200

Set the Local Domain Fallback list for a device settings profile response.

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

- `errors` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.errors.message`; string, required)
- `messages` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.messages.message`; string, required)
- `result` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result`; array of object, required)
  - `suffix` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result.suffix`; string, required) — The domain suffix to match when resolving locally.
    - example: `"example.com"`
  - `description` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result.description`; string, optional) — A description of the fallback domain, displayed in the client UI.
    - maxLength: `100` · example: `"Domain bypass for local development"`
  - `dns_server` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result.dns_server`; array of string, optional) — A list of IP addresses to handle domain resolution.
- `success` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info`; object, optional)
  - `count` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Set the Local Domain Fallback list for a device settings profile response failure.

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

- `errors` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-set-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/custom/fallback-domains/methods/update/index.md
