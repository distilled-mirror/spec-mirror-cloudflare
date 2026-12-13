---
title: "Get a managed operation label"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a managed operation label

Path: API Reference › Web Assets › Labels › Managed

`GET /zones/{zone_id}/api_gateway/labels/managed/{name}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/labels/managed/{name}`

Returns a managed label and the web and API operations associated with it.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-labels-get-managed-label.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `name` (`api-shield-labels-get-managed-label.path.name`; string, required) — The label name
  - example: `"login"`

## Query parameters

- `with_mapped_resource_counts` (`api-shield-labels-get-managed-label.query.with_mapped_resource_counts`; boolean, optional) — Include `mapped_resources` for each label
  - default: `false` · example: `true`

## Code samples

### cf CLI

```cf
cf web-assets labels managed get <name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/labels/managed/$NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const managed = await client.apiGateway.labels.managed.get('login', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(managed.created_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
managed = client.api_gateway.labels.managed.get(
    name="login",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(managed.created_at)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  managed, err := client.APIGateway.Labels.Managed.Get(
    context.TODO(),
    "login",
    api_gateway.LabelManagedGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", managed.CreatedAt)
}

```

## Responses

### 200

Retrieve managed label response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "string",
    "description": "All endpoints that deal with logins",
    "last_updated": "string",
    "metadata": {
      "foo": "bar"
    },
    "name": "login",
    "source": "managed",
    "mapped_resources": {
      "operations": 29
    }
  }
}
```

- `errors` (`api-shield-labels-get-managed-label.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-labels-get-managed-label.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-labels-get-managed-label.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-labels-get-managed-label.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-labels-get-managed-label.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-labels-get-managed-label.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-labels-get-managed-label.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-labels-get-managed-label.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-labels-get-managed-label.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-labels-get-managed-label.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-labels-get-managed-label.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-labels-get-managed-label.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-labels-get-managed-label.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-labels-get-managed-label.response.200.result`; object, required)
  - `created_at` (`api-shield-labels-get-managed-label.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`api-shield-labels-get-managed-label.response.200.result.description`; string, required) — The description of the label
    - example: `"All endpoints that deal with logins"`
  - `last_updated` (`api-shield-labels-get-managed-label.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `metadata` (`api-shield-labels-get-managed-label.response.200.result.metadata`; object, required) — Metadata for the label
    - example: `{"foo":"bar"}`
  - `name` (`api-shield-labels-get-managed-label.response.200.result.name`; string, required) — The name of the label
    - example: `"login"`
  - `source` (`api-shield-labels-get-managed-label.response.200.result.source`; string, required)
    - example: `"managed"`
  - `mapped_resources` (`api-shield-labels-get-managed-label.response.200.result.mapped_resources`; object, optional) — Provides counts of what resources are linked to this label
    - example: `{"operations":29}`

### 4XX

Retrieve managed label response failure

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

- `errors` (`api-shield-labels-get-managed-label.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-labels-get-managed-label.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-labels-get-managed-label.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-labels-get-managed-label.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/labels/managed/methods/get/index.md
