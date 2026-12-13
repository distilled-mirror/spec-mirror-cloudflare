---
title: "Download Worker Script"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download Worker Script

> **Deprecated.**

Path: API Reference › Workers › Legacy › Scripts

`GET /accounts/{account_id}/workers/scripts/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}`

Fetch raw content for a Worker script. Note this is the original script content, not JSON encoded.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-download-worker.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-script-download-worker.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const script = await client.workers.scripts.get('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(script);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
script = client.workers.scripts.get(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(script)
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
  script, err := client.Workers.Scripts.Get(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", script)
}

```

### Terraform

```terraform
resource "cloudflare_workers_script" "example_workers_script" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
  assets = {
    config = {
      headers = <<EOT
        /dashboard/*
        X-Frame-Options: DENY

        /static/*
        Access-Control-Allow-Origin: *
        EOT
      redirects = <<EOT
        /foo /bar 301
        /news/* /blog/:splat
        EOT
        html_handling = "auto-trailing-slash"
        not_found_handling = "404-page"
        run_worker_first = []
        serve_directly = true
      }
      jwt = "jwt"
    }
    bindings = [{
      name = "MY_ENV_VAR"
      text = "my_data"
      type = "plain_text"
    }]
    body_part = "worker.js"
    cache_options = {
      enabled = true
      cross_version_cache = true
    }
    code_update_strategy = {
      mode = "immediate"
    }
    compatibility_date = "2021-01-01T00:00:00Z"
    compatibility_flags = ["nodejs_compat"]
    exports = {
      Admin = {
        type = "worker"
        cache = {
          enabled = true
        }
        renamed_to = "renamed_to"
        state = "created"
        storage = "sqlite"
        transfer_from = "transfer_from"
        transferred_to = "transferred_to"
      }
      default = {
        type = "worker"
        cache = {
          enabled = false
        }
        renamed_to = "renamed_to"
        state = "created"
        storage = "sqlite"
        transfer_from = "transfer_from"
        transferred_to = "transferred_to"
      }
    }
    keep_assets = false
    keep_bindings = ["string"]
    limits = {
      cpu_ms = 50
      subrequests = 1000
    }
    logpush = false
    main_module = "worker.js"
    migrations = {
      deleted_classes = ["string"]
      new_classes = ["string"]
      new_sqlite_classes = ["string"]
      new_tag = "v2"
      old_tag = "v1"
      renamed_classes = [{
        from = "from"
        to = "to"
      }]
      transferred_classes = [{
        from = "from"
        from_script = "from_script"
        to = "to"
      }]
    }
    observability = {
      enabled = true
      head_sampling_rate = 0.1
      issues = {
        enabled = true
      }
      logs = {
        enabled = true
        invocation_logs = true
        destinations = ["cloudflare"]
        head_sampling_rate = 0.1
        persist = true
      }
      redact_query_string = false
      traces = {
        destinations = ["cloudflare"]
        enabled = true
        head_sampling_rate = 0.1
        persist = true
      }
    }
    package_dependencies = [{
      installed_version = "4.17.22"
      name = "lodash"
      package_json_version = "^4.17.21"
    }]
    placement = {
      mode = "smart"
    }
    tags = ["string"]
    tail_consumers = [{
      service = "my-log-consumer"
      environment = "production"
      namespace = "my-namespace"
    }]
    usage_model = "standard"
  files = {
    "module.wasm" = {
      content_base64 = "AGFzbQEAAAA="
      content_type   = "application/wasm"
    }
  }
}

# Import an existing cloudflare_workers_script:
# terraform import cloudflare_workers_script.example '<account_id>/<script_name>'

data "cloudflare_workers_script" "example_workers_script" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
}
```

## Responses

### 200

Worker successfully downloaded. Returns script content as a multipart form, with no metadata part and no JSON encoding applied.

#### Body (multipart/form-data)

Type: `map<string>`

##### Example

```text
{
  "property1": "string",
  "property2": "string"
}
```

#### Body (application/javascript)

Type: `string`

- example: `"addEventListener('fetch', (event) => event.respondWith(new Response('Hello, world!')))"`

##### Example

```text
addEventListener('fetch', (event) => event.respondWith(new Response('Hello, world!')))
```

### 204

The Worker has no script content, such as a Worker that only serves static assets.

### 4XX

Download Worker response failure.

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

- `errors` (`worker-script-download-worker.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-script-download-worker.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-script-download-worker.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-script-download-worker.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/legacy/scripts/methods/get/index.md
