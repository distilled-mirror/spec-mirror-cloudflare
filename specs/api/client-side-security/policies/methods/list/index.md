---
title: "List content security rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List content security rules

Path: API Reference › Client Side Security › Policies

`GET /zones/{zone_id}/page_shield/policies`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/policies`

Lists content security rules configured for the zone.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-list-policies.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf client-side-security policies list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const policyListResponse of client.pageShield.policies.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(policyListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.page_shield.policies.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/page_shield"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.PageShield.Policies.List(context.TODO(), page_shield.PolicyListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_page_shield_policies" "example_page_shield_policies" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Client-Side Security policies response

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
      "action": "allow",
      "description": "Checkout page CSP policy",
      "enabled": true,
      "expression": "ends_with(http.request.uri.path, \"/checkout\")",
      "value": "script-src 'none';",
      "id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ]
}
```

- `success` (`page-shield-list-policies.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`page-shield-list-policies.response.200.result_info`; object, required)
  - `count` (`page-shield-list-policies.response.200.result_info.count`; number, required) — Total number of results for the requested service
    - example: `1`
  - `page` (`page-shield-list-policies.response.200.result_info.page`; number, required) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`page-shield-list-policies.response.200.result_info.per_page`; number, required) — Number of results per page of results
    - example: `20`
  - `total_count` (`page-shield-list-policies.response.200.result_info.total_count`; number, required) — Total results available without any search parameters
    - example: `2000`
  - `total_pages` (`page-shield-list-policies.response.200.result_info.total_pages`; number, required) — Total number of pages
    - example: `100`
- `result` (`page-shield-list-policies.response.200.result`; array of unknown, required)
  - `action` (`page-shield-list-policies.response.200.result.action`; string, required) — The action to take if the expression matches
    - one of `"allow"`, `"log"`, `"add_reporting_directives"` · example: `"allow"`
  - `description` (`page-shield-list-policies.response.200.result.description`; string, required) — A description for the policy
    - example: `"Checkout page CSP policy"`
  - `enabled` (`page-shield-list-policies.response.200.result.enabled`; boolean, required) — Whether the policy is enabled
    - example: `true`
  - `expression` (`page-shield-list-policies.response.200.result.expression`; string, required) — The expression which must match for the policy to be applied, using the Cloudflare Firewall rule expression syntax
    - example: `"ends_with(http.request.uri.path, \"/checkout\")"`
  - `value` (`page-shield-list-policies.response.200.result.value`; string, required) — The policy which will be applied
    - example: `"script-src 'none';"`
  - `id` (`page-shield-list-policies.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `errors` (`page-shield-list-policies.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-policies.response.200.errors.message`; string, required)
- `messages` (`page-shield-list-policies.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-policies.response.200.messages.message`; string, required)

### 4XX

List Client-Side Security policies response failure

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

- `errors` (`page-shield-list-policies.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-list-policies.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-list-policies.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-list-policies.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/policies/methods/list/index.md
