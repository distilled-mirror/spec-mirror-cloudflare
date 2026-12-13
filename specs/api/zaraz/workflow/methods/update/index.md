---
title: "Update Zaraz workflow"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zaraz workflow

Path: API Reference › Zaraz › Workflow

`PUT /zones/{zone_id}/settings/zaraz/workflow`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/zaraz/workflow`

Updates Zaraz workflow for a zone.

Accepted token permissions (at least one required): `Zaraz Edit`, `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`put-zones-zone_identifier-zaraz-workflow.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (text/plain)

_Required._

Send the workflow name as plain text (`realtime` or `preview`), without JSON quotes.

Type: `string`

- one of `"realtime"`, `"preview"`

## Example request

```text
realtime
```

## Code samples

### cf CLI

```cf
cf zaraz workflow update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/zaraz/workflow \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: text/plain' \
    --data-raw 'realtime'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflow = await client.zaraz.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  workflow: 'realtime',
});

console.log(workflow);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow = client.zaraz.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    workflow="realtime",
)
print(workflow)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zaraz"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  workflow, err := client.Zaraz.Update(context.TODO(), zaraz.ZarazUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Workflow: zaraz.WorkflowRealtime,
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", workflow)
}

```

## Responses

### 200

Update Zaraz workflow response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "realtime"
}
```

- `errors` (`put-zones-zone_identifier-zaraz-workflow.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`put-zones-zone_identifier-zaraz-workflow.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`put-zones-zone_identifier-zaraz-workflow.response.200.errors.message`; string, required)
  - `documentation_url` (`put-zones-zone_identifier-zaraz-workflow.response.200.errors.documentation_url`; string, optional)
  - `source` (`put-zones-zone_identifier-zaraz-workflow.response.200.errors.source`; object, optional)
    - `pointer` (`put-zones-zone_identifier-zaraz-workflow.response.200.errors.source.pointer`; string, optional)
- `messages` (`put-zones-zone_identifier-zaraz-workflow.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`put-zones-zone_identifier-zaraz-workflow.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`put-zones-zone_identifier-zaraz-workflow.response.200.messages.message`; string, required)
  - `documentation_url` (`put-zones-zone_identifier-zaraz-workflow.response.200.messages.documentation_url`; string, optional)
  - `source` (`put-zones-zone_identifier-zaraz-workflow.response.200.messages.source`; object, optional)
    - `pointer` (`put-zones-zone_identifier-zaraz-workflow.response.200.messages.source.pointer`; string, optional)
- `success` (`put-zones-zone_identifier-zaraz-workflow.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`put-zones-zone_identifier-zaraz-workflow.response.200.result`; string, required) — Zaraz workflow.
  - one of `"realtime"`, `"preview"`

### 4XX

Update Zaraz workflow response failure.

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

- `errors` (`put-zones-zone_identifier-zaraz-workflow.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`put-zones-zone_identifier-zaraz-workflow.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`put-zones-zone_identifier-zaraz-workflow.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`put-zones-zone_identifier-zaraz-workflow.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zaraz/workflow/methods/update/index.md
