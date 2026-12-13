---
title: "Delete a Zero Trust Gateway rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Zero Trust Gateway rule

Path: API Reference › Zero Trust › Gateway › Rules

`DELETE /accounts/{account_id}/gateway/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/rules/{rule_id}`

Delete a Zero Trust Gateway rule.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.path.rule_id`; string, required) — Identify the API resource with a UUID.
  - format: `uuid` · maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.zeroTrust.gateway.rules.delete('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(rule);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rule = client.zero_trust.gateway.rules.delete(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(rule)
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
  rule, err := client.ZeroTrust.Gateway.Rules.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.GatewayRuleDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_gateway_policy" "example_zero_trust_gateway_policy" {
  account_id = "699d98642c564d2e855e9661899b7252"
  action = "allow"
  name = "block bad websites"
  description = "Block bad websites based on their host name."
  device_posture = "any(device_posture.checks.passed[*] in {\"1308749e-fcfb-4ebc-b051-fe022b632644\"})"
  enabled = true
  expiration = {
    expires_at = "2014-01-01T05:20:20Z"
    duration = 10
  }
  filters = ["http"]
  identity = "any(identity.groups.name[*] in {\"finance\"})"
  precedence = 0
  rule_settings = {
    add_headers = {
      My-Next-Header = ["foo", "bar"]
      X-Custom-Header-Name = ["somecustomvalue"]
    }
    allow_child_bypass = false
    biso_admin_controls = {
      copy = "remote_only"
      dcp = true
      dd = true
      dk = true
      download = "enabled"
      dp = false
      du = true
      keyboard = "enabled"
      paste = "enabled"
      printing = "enabled"
      upload = "enabled"
      version = "v1"
      wm_id = "475345dc-5299-4b6e-8f6a-3d3e4c8e9f1a"
    }
    block_page = {
      target_uri = "https://example.com"
      include_context = true
    }
    block_page_enabled = true
    block_reason = "This website is a security risk"
    bypass_parent_rule = false
    check_session = {
      duration = "300s"
      enforce = true
    }
    delete_headers = ["X-Old-Header", "X-Remove-Me"]
    dns_resolvers = {
      ipv4 = [{
        ip = "2.2.2.2"
        port = 5053
        route_through_private_network = true
        vnet_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }]
      ipv6 = [{
        ip = "2001:DB8::"
        port = 5053
        route_through_private_network = true
        vnet_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }]
    }
    egress = {
      ipv4 = "192.0.2.2"
      ipv4_fallback = "192.0.2.3"
      ipv6 = "2001:DB8::/64"
    }
    forensic_copy = {
      enabled = true
    }
    forward = {
      worker_id = "0123456789abcdef0123456789abcdef"
    }
    ignore_cname_category_matches = true
    insecure_disable_dnssec_validation = false
    ip_categories = true
    ip_indicator_feeds = true
    l4override = {
      ip = "1.1.1.1"
      port = 0
    }
    notification_settings = {
      enabled = true
      include_context = true
      msg = "msg"
      support_url = "support_url"
    }
    override_host = "example.com"
    override_ips = ["1.1.1.1", "2.2.2.2"]
    payload_log = {
      enabled = true
    }
    quarantine = {
      file_types = ["exe"]
    }
    redirect = {
      target_uri = "https://example.com"
      include_context = true
      preserve_path_and_query = true
    }
    resolve_dns_internally = {
      fallback = "none"
      view_id = "view_id"
    }
    resolve_dns_through_cloudflare = true
    set_headers = {
      X-User-Identity = ["user=@{identity.name}"]
    }
    untrusted_cert = {
      action = "error"
    }
  }
  schedule = {
    fri = "08:00-12:30,13:30-17:00"
    mon = "08:00-12:30,13:30-17:00"
    sat = "08:00-12:30,13:30-17:00"
    sun = "08:00-12:30,13:30-17:00"
    thu = "08:00-12:30,13:30-17:00"
    time_zone = "America/New York"
    tue = "08:00-12:30,13:30-17:00"
    wed = "08:00-12:30,13:30-17:00"
  }
  traffic = "http.request.uri matches \".*a/partial/uri.*\" and http.request.host in $01302951-49f9-47c9-a400-0297e60b6a10"
}

# Import an existing cloudflare_zero_trust_gateway_policy:
# terraform import cloudflare_zero_trust_gateway_policy.example '<account_id>/<rule_id>'
```

## Responses

### 200

Delete a Zero Trust Gateway rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.200.result`; object, optional)

### 4XX

Delete a Zero Trust Gateway rule response failure.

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

- `errors` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-rules-delete-zero-trust-gateway-rule.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/rules/methods/delete/index.md
