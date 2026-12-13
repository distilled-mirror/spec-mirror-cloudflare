---
title: "Create Miscategorization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Miscategorization

Path: API Reference › Intel › Miscategorizations

`POST /accounts/{account_id}/intel/miscategorization`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/miscategorization`

Allows you to submit requests to change a domain’s category.

Requests that include category `169` (New Domains) or category `177` (Newly Seen)
in any of `content_adds`, `content_removes`, `security_adds`, or `security_removes`
will be rejected with a `400 Bad Request`. These categories are automatically
managed and fall off 30 days after they are applied.

Accepted token permissions (at least one required): `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`miscategorization-create-miscategorization.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `content_adds` (`miscategorization-create-miscategorization.content_adds`; array of integer, optional) — Content category IDs to add.
  - example: `[82]`
- `content_removes` (`miscategorization-create-miscategorization.content_removes`; array of integer, optional) — Content category IDs to remove.
  - example: `[155]`
- `indicator_type` (`miscategorization-create-miscategorization.indicator_type`; string, optional)
  - one of `"domain"`, `"ipv4"`, `"ipv6"`, `"url"` · example: `"domain"`
- `ip` (`miscategorization-create-miscategorization.ip`; string, optional, nullable) — Provide only if indicator_type is `ipv4` or `ipv6`.
- `security_adds` (`miscategorization-create-miscategorization.security_adds`; array of integer, optional) — Security category IDs to add.
  - example: `[117,131]`
- `security_removes` (`miscategorization-create-miscategorization.security_removes`; array of integer, optional) — Security category IDs to remove.
  - example: `[83]`
- `url` (`miscategorization-create-miscategorization.url`; string, optional) — Provide only if indicator_type is `domain` or `url`. Example if indicator_type is `domain`: `example.com`. Example if indicator_type is `url`: `https://example.com/news/`.

## Example request

```json
{
  "content_adds": [
    82
  ],
  "content_removes": [
    155
  ],
  "indicator_type": "domain",
  "ip": "string",
  "security_adds": [
    117,
    131
  ],
  "security_removes": [
    83
  ],
  "url": "string"
}
```

## Code samples

### cf CLI

```cf
cf intel miscategorizations create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/miscategorization \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content_adds":[82],"content_removes":[155],"indicator_type":"domain","security_adds":[117,131],"security_removes":[83]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const miscategorization = await client.intel.miscategorizations.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(miscategorization.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
miscategorization = client.intel.miscategorizations.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(miscategorization.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  miscategorization, err := client.Intel.Miscategorizations.New(context.TODO(), intel.MiscategorizationNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", miscategorization.Errors)
}

```

## Responses

### 200

Create Miscategorization response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`miscategorization-create-miscategorization.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`miscategorization-create-miscategorization.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`miscategorization-create-miscategorization.response.200.errors.message`; string, required)
  - `documentation_url` (`miscategorization-create-miscategorization.response.200.errors.documentation_url`; string, optional)
  - `source` (`miscategorization-create-miscategorization.response.200.errors.source`; object, optional)
    - `pointer` (`miscategorization-create-miscategorization.response.200.errors.source.pointer`; string, optional)
- `messages` (`miscategorization-create-miscategorization.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`miscategorization-create-miscategorization.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`miscategorization-create-miscategorization.response.200.messages.message`; string, required)
  - `documentation_url` (`miscategorization-create-miscategorization.response.200.messages.documentation_url`; string, optional)
  - `source` (`miscategorization-create-miscategorization.response.200.messages.source`; object, optional)
    - `pointer` (`miscategorization-create-miscategorization.response.200.messages.source.pointer`; string, optional)
- `success` (`miscategorization-create-miscategorization.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create Miscategorization response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`miscategorization-create-miscategorization.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`miscategorization-create-miscategorization.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`miscategorization-create-miscategorization.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`miscategorization-create-miscategorization.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/intel/miscategorizations/methods/create/index.md
