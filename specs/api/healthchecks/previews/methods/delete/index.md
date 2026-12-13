---
title: "Delete Preview Health Check"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Preview Health Check

Path: API Reference › Healthchecks › Previews

`DELETE /zones/{zone_id}/healthchecks/preview/{healthcheck_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/healthchecks/preview/{healthcheck_id}`

Delete a health check.

Accepted token permissions (at least one required): `Health Checks Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `healthcheck_id` (`health-checks-delete-preview-health-check.path.healthcheck_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`health-checks-delete-preview-health-check.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf healthchecks previews delete <healthcheck-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/healthchecks/preview/$HEALTHCHECK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preview = await client.healthchecks.previews.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(preview.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
preview = client.healthchecks.previews.delete(
    healthcheck_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(preview.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/healthchecks"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  preview, err := client.Healthchecks.Previews.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    healthchecks.PreviewDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", preview.ID)
}

```

## Responses

### 200

Delete Preview Health Check response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  },
  "success": true
}
```

- `errors` (`health-checks-delete-preview-health-check.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`health-checks-delete-preview-health-check.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`health-checks-delete-preview-health-check.response.200.errors.message`; string, required)
- `messages` (`health-checks-delete-preview-health-check.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`health-checks-delete-preview-health-check.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`health-checks-delete-preview-health-check.response.200.messages.message`; string, required)
- `result` (`health-checks-delete-preview-health-check.response.200.result`; object, required)
  - `id` (`health-checks-delete-preview-health-check.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `success` (`health-checks-delete-preview-health-check.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete Preview Health Check response failure.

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

- `errors` (`health-checks-delete-preview-health-check.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`health-checks-delete-preview-health-check.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`health-checks-delete-preview-health-check.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`health-checks-delete-preview-health-check.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/healthchecks/previews/methods/delete/index.md
