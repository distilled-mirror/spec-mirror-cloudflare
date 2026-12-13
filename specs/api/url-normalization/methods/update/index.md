---
title: "Update URL normalization settings for a zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update URL normalization settings for a zone

Path: API Reference › URL Normalization

`PUT /zones/{zone_id}/url_normalization`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/url_normalization`

Sets the URL normalization type and scope for the zone and returns the updated settings. The scope selects whether to normalize incoming URLs only, both incoming URLs and URLs sent to the origin, or neither. Cloudflare's baseline URL normalization still applies when the scope is none.

Accepted token permissions (at least one required): `Sanitize Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`updateUrlNormalization.path.zone_id`; string, required) — The unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`

## Request body

_Required._

- `scope` (`updateUrlNormalization.scope`; string, required) — The scope of the URL normalization.
  - one of `"incoming"`, `"both"`, `"none"` · example: `"incoming"`
- `type` (`updateUrlNormalization.type`; string, required) — The type of URL normalization performed by Cloudflare.
  - one of `"cloudflare"`, `"rfc3986"` · example: `"cloudflare"`

## Example request

```json
{
  "scope": "incoming",
  "type": "cloudflare"
}
```

## Code samples

### cf CLI

```cf
cf url-normalization update \
    --scope <scope> \
    --type <type>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/url_normalization \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"scope":"incoming","type":"cloudflare"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const urlNormalization = await client.urlNormalization.update({
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
  scope: 'incoming',
  type: 'cloudflare',
});

console.log(urlNormalization);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
url_normalization = client.url_normalization.update(
    zone_id="9f1839b6152d298aca64c4e906b6d074",
    scope="incoming",
    type="cloudflare",
)
print(url_normalization)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/url_normalization"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  urlNormalization, err := client.URLNormalization.Update(context.TODO(), url_normalization.URLNormalizationUpdateParams{
    ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
    Scope: cloudflare.F(url_normalization.URLNormalizationUpdateParamsScopeIncoming),
    Type: cloudflare.F(url_normalization.URLNormalizationUpdateParamsTypeCloudflare),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", urlNormalization)
}

```

### Terraform

```terraform
resource "cloudflare_url_normalization_settings" "example_url_normalization_settings" {
  zone_id = "9f1839b6152d298aca64c4e906b6d074"
  scope = "incoming"
  type = "cloudflare"
}

# Import an existing cloudflare_url_normalization_settings:
# terraform import cloudflare_url_normalization_settings.example '<zone_id>'
```

## Responses

### 200

A URL Normalization response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": {
    "scope": "incoming",
    "type": "cloudflare"
  },
  "success": true
}
```

- `errors` (`updateUrlNormalization.response.200.errors`; array of object, required)
  - one of `[]`
  - `message` (`updateUrlNormalization.response.200.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateUrlNormalization.response.200.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateUrlNormalization.response.200.errors.source`; object, optional) — The source of this message.
    - `pointer` (`updateUrlNormalization.response.200.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`updateUrlNormalization.response.200.messages`; array of object, required) — A list of warning messages.
  - `message` (`updateUrlNormalization.response.200.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateUrlNormalization.response.200.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateUrlNormalization.response.200.messages.source`; object, optional) — The source of this message.
    - `pointer` (`updateUrlNormalization.response.200.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`updateUrlNormalization.response.200.result`; object, required) — A URL Normalization object.
  - `scope` (`updateUrlNormalization.response.200.result.scope`; string, required) — The scope of the URL normalization.
    - one of `"incoming"`, `"both"`, `"none"` · example: `"incoming"`
  - `type` (`updateUrlNormalization.response.200.result.type`; string, required) — The type of URL normalization performed by Cloudflare.
    - one of `"cloudflare"`, `"rfc3986"` · example: `"cloudflare"`
- `success` (`updateUrlNormalization.response.200.success`; boolean, required)
  - one of `true`

### 4XX

A failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`updateUrlNormalization.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`updateUrlNormalization.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateUrlNormalization.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateUrlNormalization.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`updateUrlNormalization.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`updateUrlNormalization.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`updateUrlNormalization.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateUrlNormalization.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateUrlNormalization.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`updateUrlNormalization.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`updateUrlNormalization.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateUrlNormalization.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/url-normalization/methods/update/index.md
