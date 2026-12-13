---
title: "Create a Workers Subdomain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Workers Subdomain

Path: API Reference › Workers › Subdomains

`PUT /accounts/{account_id}/workers/subdomain`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/subdomain`

Creates a Workers subdomain for an account.

Accepted token permissions (at least one required): `Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-subdomain-create-subdomain.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `subdomain` (`worker-subdomain-create-subdomain.subdomain`; string, required)
  - example: `"my-subdomain"`

## Example request

```json
{
  "subdomain": "my-subdomain"
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/subdomain \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"subdomain":"my-subdomain"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subdomain = await client.workers.subdomains.update({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  subdomain: 'my-subdomain',
});

console.log(subdomain.subdomain);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subdomain = client.workers.subdomains.update(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    subdomain="my-subdomain",
)
print(subdomain.subdomain)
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
  subdomain, err := client.Workers.Subdomains.Update(context.TODO(), workers.SubdomainUpdateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Subdomain: cloudflare.F("my-subdomain"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subdomain.Subdomain)
}

```

## Responses

### 200

Create Subdomain response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "subdomain": "my-subdomain"
  }
}
```

- `errors` (`worker-subdomain-create-subdomain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-subdomain-create-subdomain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-subdomain-create-subdomain.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-subdomain-create-subdomain.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-subdomain-create-subdomain.response.200.errors.source`; object, optional)
    - `pointer` (`worker-subdomain-create-subdomain.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-subdomain-create-subdomain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-subdomain-create-subdomain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-subdomain-create-subdomain.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-subdomain-create-subdomain.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-subdomain-create-subdomain.response.200.messages.source`; object, optional)
    - `pointer` (`worker-subdomain-create-subdomain.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-subdomain-create-subdomain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-subdomain-create-subdomain.response.200.result`; object, required)
  - `subdomain` (`worker-subdomain-create-subdomain.response.200.result.subdomain`; string, required)
    - example: `"my-subdomain"`

### 4XX

Create Subdomain response failure.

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

- `errors` (`worker-subdomain-create-subdomain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-subdomain-create-subdomain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-subdomain-create-subdomain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-subdomain-create-subdomain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/subdomains/methods/update/index.md
