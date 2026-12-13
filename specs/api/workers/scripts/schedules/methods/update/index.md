---
title: "Update Worker Script Schedules (Cron Triggers)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Worker Script Schedules (Cron Triggers)

Path: API Reference › Workers › Scripts › Schedules

`PUT /accounts/{account_id}/workers/scripts/{script_name}/schedules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/schedules`

Update the schedules (Cron Triggers) for a Worker script.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-cron-trigger-update-cron-triggers.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-cron-trigger-update-cron-triggers.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

- `cron` (`worker-cron-trigger-update-cron-triggers.cron`; string, required)
  - example: `"*/30 * * * *"`

## Example request

```json
[
  {
    "cron": "*/30 * * * *"
  }
]
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/schedules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"cron":"*/30 * * * *"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schedule = await client.workers.scripts.schedules.update('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [{ cron: '*/30 * * * *' }],
});

console.log(schedule.schedules);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schedule = client.workers.scripts.schedules.update(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "cron": "*/30 * * * *"
    }],
)
print(schedule.schedules)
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
  schedule, err := client.Workers.Scripts.Schedules.Update(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptScheduleUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: []workers.ScriptScheduleUpdateParamsBody{workers.ScriptScheduleUpdateParamsBody{
        Cron: cloudflare.F("*/30 * * * *"),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schedule.Schedules)
}

```

### Terraform

```terraform
resource "cloudflare_workers_cron_trigger" "example_workers_cron_trigger" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
  schedules = [{
    cron = "*/30 * * * *"
  }]
}

# Import an existing cloudflare_workers_cron_trigger:
# terraform import cloudflare_workers_cron_trigger.example '<account_id>/<script_name>'
```

## Responses

### 200

Update Cron Triggers response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "schedules": [
      {
        "created_on": "string",
        "cron": "*/30 * * * *",
        "modified_on": "string"
      }
    ]
  }
}
```

- `errors` (`worker-cron-trigger-update-cron-triggers.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-cron-trigger-update-cron-triggers.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-cron-trigger-update-cron-triggers.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-cron-trigger-update-cron-triggers.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-cron-trigger-update-cron-triggers.response.200.errors.source`; object, optional)
    - `pointer` (`worker-cron-trigger-update-cron-triggers.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-cron-trigger-update-cron-triggers.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-cron-trigger-update-cron-triggers.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-cron-trigger-update-cron-triggers.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-cron-trigger-update-cron-triggers.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-cron-trigger-update-cron-triggers.response.200.messages.source`; object, optional)
    - `pointer` (`worker-cron-trigger-update-cron-triggers.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-cron-trigger-update-cron-triggers.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-cron-trigger-update-cron-triggers.response.200.result`; object, required)
  - `schedules` (`worker-cron-trigger-update-cron-triggers.response.200.result.schedules`; array of object, required)
    - `cron` (`worker-cron-trigger-update-cron-triggers.response.200.result.schedules.cron`; string, required)
      - example: `"*/30 * * * *"`
    - `created_on` (`worker-cron-trigger-update-cron-triggers.response.200.result.schedules.created_on`; string, optional)
    - `modified_on` (`worker-cron-trigger-update-cron-triggers.response.200.result.schedules.modified_on`; string, optional)

### 4XX

Update Cron Triggers response failure.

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

- `errors` (`worker-cron-trigger-update-cron-triggers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-cron-trigger-update-cron-triggers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-cron-trigger-update-cron-triggers.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-cron-trigger-update-cron-triggers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/scripts/schedules/methods/update/index.md
