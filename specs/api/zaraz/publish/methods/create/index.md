---
title: "Publish Zaraz preview configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Publish Zaraz preview configuration

Path: API Reference › Zaraz › Publish

`POST /zones/{zone_id}/settings/zaraz/publish`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/zaraz/publish`

Publish current Zaraz preview configuration for a zone.

Accepted token permissions (at least one required): `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`post-zones-zone_identifier-zaraz-publish.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

Type: `string`

- example: `"Config with enabled ecommerce tracking"`

## Example request

```json
"Config with enabled ecommerce tracking"
```

## Code samples

### cf CLI

```cf
cf zaraz publish create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/zaraz/publish \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '"Config with enabled ecommerce tracking"'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const publish = await client.zaraz.publish.create({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(publish);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
publish = client.zaraz.publish.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(publish)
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
  publish, err := client.Zaraz.Publish.New(context.TODO(), zaraz.PublishNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", publish)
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
  "result": "Config has been published successfully"
}
```

- `errors` (`post-zones-zone_identifier-zaraz-publish.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-zones-zone_identifier-zaraz-publish.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-zones-zone_identifier-zaraz-publish.response.200.errors.message`; string, required)
  - `documentation_url` (`post-zones-zone_identifier-zaraz-publish.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-zones-zone_identifier-zaraz-publish.response.200.errors.source`; object, optional)
    - `pointer` (`post-zones-zone_identifier-zaraz-publish.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-zones-zone_identifier-zaraz-publish.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-zones-zone_identifier-zaraz-publish.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-zones-zone_identifier-zaraz-publish.response.200.messages.message`; string, required)
  - `documentation_url` (`post-zones-zone_identifier-zaraz-publish.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-zones-zone_identifier-zaraz-publish.response.200.messages.source`; object, optional)
    - `pointer` (`post-zones-zone_identifier-zaraz-publish.response.200.messages.source.pointer`; string, optional)
- `success` (`post-zones-zone_identifier-zaraz-publish.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`post-zones-zone_identifier-zaraz-publish.response.200.result`; string, required)
  - example: `"Config has been published successfully"`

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

- `errors` (`post-zones-zone_identifier-zaraz-publish.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-zones-zone_identifier-zaraz-publish.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-zones-zone_identifier-zaraz-publish.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-zones-zone_identifier-zaraz-publish.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zaraz/publish/methods/create/index.md
