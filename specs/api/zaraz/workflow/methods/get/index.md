---
title: "Get Zaraz workflow"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Zaraz workflow

Path: API Reference › Zaraz › Workflow

`GET /zones/{zone_id}/settings/zaraz/workflow`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/zaraz/workflow`

Gets Zaraz workflow for a zone.

Accepted token permissions (at least one required): `Zaraz Edit`, `Zaraz Read`, `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`get-zones-zone_identifier-zaraz-workflow.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zaraz workflow get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/zaraz/workflow \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflow = await client.zaraz.workflow.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(workflow);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow = client.zaraz.workflow.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  workflow, err := client.Zaraz.Workflow.Get(context.TODO(), zaraz.WorkflowGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", workflow)
}

```

## Responses

### 200

Get Zaraz workflow response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "realtime"
}
```

- `errors` (`get-zones-zone_identifier-zaraz-workflow.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_identifier-zaraz-workflow.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_identifier-zaraz-workflow.response.200.errors.message`; string, required)
  - `documentation_url` (`get-zones-zone_identifier-zaraz-workflow.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-zones-zone_identifier-zaraz-workflow.response.200.errors.source`; object, optional)
    - `pointer` (`get-zones-zone_identifier-zaraz-workflow.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-zones-zone_identifier-zaraz-workflow.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_identifier-zaraz-workflow.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_identifier-zaraz-workflow.response.200.messages.message`; string, required)
  - `documentation_url` (`get-zones-zone_identifier-zaraz-workflow.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-zones-zone_identifier-zaraz-workflow.response.200.messages.source`; object, optional)
    - `pointer` (`get-zones-zone_identifier-zaraz-workflow.response.200.messages.source.pointer`; string, optional)
- `success` (`get-zones-zone_identifier-zaraz-workflow.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`get-zones-zone_identifier-zaraz-workflow.response.200.result`; string, required) — Zaraz workflow.
  - one of `"realtime"`, `"preview"`

### 4XX

Get Zaraz workflow response failure.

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

- `errors` (`get-zones-zone_identifier-zaraz-workflow.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_identifier-zaraz-workflow.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_identifier-zaraz-workflow.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_identifier-zaraz-workflow.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zaraz/workflow/methods/get/index.md
