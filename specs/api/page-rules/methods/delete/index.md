---
title: "Delete a Page Rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Page Rule

Path: API Reference › Page Rules

`DELETE /zones/{zone_id}/pagerules/{pagerule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/pagerules/{pagerule_id}`

Deletes an existing Page Rule.

Accepted token permissions (at least one required): `Zone Write`, `Page Rules Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `pagerule_id` (`page-rules-delete-a-page-rule.path.pagerule_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`page-rules-delete-a-page-rule.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf page-rules delete <pagerule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/pagerules/$PAGERULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pageRule = await client.pageRules.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(pageRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page_rule = client.page_rules.delete(
    pagerule_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(page_rule.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/page_rules"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  pageRule, err := client.PageRules.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    page_rules.PageRuleDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pageRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_page_rule" "example_page_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  target = "example.com/*"
  priority = 1
  status = "active"
  actions = {
    forwarding_url = {
      url = "https://example.com/foo"
      status_code = 301
    }
  }
}

# Import an existing cloudflare_page_rule:
# terraform import cloudflare_page_rule.example '<zone_id>/<pagerule_id>'
```

## Responses

### 200

Delete a Page Rule response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`page-rules-delete-a-page-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`page-rules-delete-a-page-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-rules-delete-a-page-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`page-rules-delete-a-page-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`page-rules-delete-a-page-rule.response.200.errors.source`; object, optional)
    - `pointer` (`page-rules-delete-a-page-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`page-rules-delete-a-page-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`page-rules-delete-a-page-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-rules-delete-a-page-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`page-rules-delete-a-page-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`page-rules-delete-a-page-rule.response.200.messages.source`; object, optional)
    - `pointer` (`page-rules-delete-a-page-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`page-rules-delete-a-page-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`page-rules-delete-a-page-rule.response.200.result`; object, optional, nullable)
  - `id` (`page-rules-delete-a-page-rule.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete a Page Rule response failure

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

- `errors` (`page-rules-delete-a-page-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`page-rules-delete-a-page-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`page-rules-delete-a-page-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`page-rules-delete-a-page-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/page-rules/methods/delete/index.md
