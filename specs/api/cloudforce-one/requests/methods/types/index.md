---
title: "Get Request Types"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Request Types

Path: API Reference › Cloudforce One › Requests

`GET /accounts/{account_id}/cloudforce-one/requests/types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/types`

Lists available request types for Cloudforce One intelligence requests.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-request-types.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const requestTypesResponse of client.cloudforceOne.requests.types({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(requestTypesResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.cloudforce_one.requests.types(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.CloudforceOne.Requests.Types(context.TODO(), cloudforce_one.RequestTypesParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get request types response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    "Indicators of Compromise",
    "Victomology"
  ]
}
```

- `errors` (`cloudforce-one-request-types.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-types.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-types.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-types.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-types.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-request-types.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-request-types.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-types.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-types.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-types.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-types.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-types.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-types.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-request-types.response.200.result`; array of string, optional)
  - example: `["Indicators of Compromise","Victomology"]`

### 4XX

Get request types response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`cloudforce-one-request-types.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-request-types.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-types.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-types.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-types.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-types.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-types.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-types.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/methods/types/index.md
