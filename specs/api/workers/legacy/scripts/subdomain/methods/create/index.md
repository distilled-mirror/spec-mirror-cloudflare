---
title: "Update Worker Script Subdomain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Worker Script Subdomain

> **Deprecated.**

Path: API Reference › Workers › Legacy › Scripts › Subdomain

`POST /accounts/{account_id}/workers/scripts/{script_name}/subdomain`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/subdomain`

Enable or disable a Worker script on the workers.dev subdomain.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-post-subdomain.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-script-post-subdomain.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

- `enabled` (`worker-script-post-subdomain.enabled`; boolean, required) — Whether the Worker should be available on the workers.dev subdomain.
  - example: `true`
- `previews_enabled` (`worker-script-post-subdomain.previews_enabled`; boolean, optional) — Whether the Worker's Preview URLs should be available on the workers.dev subdomain.
  - example: `false`

## Example request

```json
{
  "enabled": true,
  "previews_enabled": false
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/subdomain \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subdomain = await client.workers.scripts.subdomain.create('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
});

console.log(subdomain.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subdomain = client.workers.scripts.subdomain.create(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
)
print(subdomain.enabled)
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
  subdomain, err := client.Workers.Scripts.Subdomain.New(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptSubdomainNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Enabled: cloudflare.F(true),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subdomain.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_workers_script_subdomain" "example_workers_script_subdomain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
  enabled = true
  previews_enabled = false
}

# Import an existing cloudflare_workers_script_subdomain:
# terraform import cloudflare_workers_script_subdomain.example '<account_id>/<script_name>'
```

## Responses

### 200

Post subdomain response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": false,
    "previews_enabled": false
  }
}
```

- `errors` (`worker-script-post-subdomain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-post-subdomain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-post-subdomain.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-script-post-subdomain.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-script-post-subdomain.response.200.errors.source`; object, optional)
    - `pointer` (`worker-script-post-subdomain.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-script-post-subdomain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-post-subdomain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-post-subdomain.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-script-post-subdomain.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-script-post-subdomain.response.200.messages.source`; object, optional)
    - `pointer` (`worker-script-post-subdomain.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-script-post-subdomain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-script-post-subdomain.response.200.result`; object, required)
  - `enabled` (`worker-script-post-subdomain.response.200.result.enabled`; boolean, required) — Whether the Worker is available on the workers.dev subdomain.
    - default: `false` · example: `false`
  - `previews_enabled` (`worker-script-post-subdomain.response.200.result.previews_enabled`; boolean, required) — Whether the Worker's Preview URLs are available on the workers.dev subdomain.
    - example: `false`

### 4XX

Post subdomain response failure.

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

- `errors` (`worker-script-post-subdomain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-script-post-subdomain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-script-post-subdomain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-script-post-subdomain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/legacy/scripts/subdomain/methods/create/index.md
