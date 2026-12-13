---
title: "Get transformer content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get transformer content

Path: API Reference › Logpush › Transformers › Content

`GET /accounts/{account_id}/logpush/transformers/{transformer_id}/content`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logpush/transformers/{transformer_id}/content`

Returns the SQL query content for a transformer. Without query params, returns the latest version. With `version_id`, returns the specified version.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-accounts-account_id-logpush-transformers-transformer_id-content.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `transformer_id` (`get-accounts-account_id-logpush-transformers-transformer_id-content.path.transformer_id`; integer, required) — The transformer ID.
  - minimum: `1` · example: `42`

## Query parameters

- `version_id` (`get-accounts-account_id-logpush-transformers-transformer_id-content.query.version_id`; integer, optional) — Specific version ID to retrieve. When omitted, the latest version is returned.
  - format: `int64`

## Code samples

### cf CLI

```cf
cf logpush transformers content get <transformer-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logpush/transformers/$TRANSFORMER_ID/content \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const content = await client.logpush.transformers.content.get(42, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(content.content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
content = client.logpush.transformers.content.get(
    transformer_id=42,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(content.content)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  content, err := client.Logpush.Transformers.Content.Get(
    context.TODO(),
    int64(42),
    logpush.TransformerContentGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", content.Content)
}

```

## Responses

### 200

Get transformer content response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "content": "SELECT ClientIP, RayID FROM http_requests"
  }
}
```

- `errors` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.errors.message`; string, required)
  - `documentation_url` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.errors.source`; object, optional)
    - `pointer` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.messages.message`; string, required)
  - `documentation_url` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.messages.source`; object, optional)
    - `pointer` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.messages.source.pointer`; string, optional)
- `success` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.result`; object, optional)
  - `content` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.200.result.content`; string, optional) — The SQL query content.
    - example: `"SELECT ClientIP, RayID FROM http_requests"`

### 4XX

Get transformer content response failure.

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

- `errors` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-accounts-account_id-logpush-transformers-transformer_id-content.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/transformers/content/methods/get/index.md
