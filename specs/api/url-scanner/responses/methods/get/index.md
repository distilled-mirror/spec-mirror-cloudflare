---
title: "Get raw response"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get raw response

Path: API Reference › URL Scanner › Responses

`GET /accounts/{account_id}/urlscanner/v2/responses/{response_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/responses/{response_id}`

Returns the raw response of the network request. Find the `response_id` in the `data.requests.response.hash`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `response_id` (`urlscanner-get-response-v2.path.response_id`; string, required) — Response hash.
- `account_id` (`urlscanner-get-response-v2.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf url-scanner responses get <response-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/responses/$RESPONSE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.urlScanner.responses.get('response_id', { account_id: 'account_id' });

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.url_scanner.responses.get(
    response_id="response_id",
    account_id="account_id",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/url_scanner"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.URLScanner.Responses.Get(
    context.TODO(),
    "response_id",
    url_scanner.ResponseGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Get the raw response by its hash.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

### 400

Invalid input.

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "status": 400,
      "title": "Invalid url"
    }
  ],
  "message": "string",
  "status": 400
}
```

- `errors` (`urlscanner-get-response-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-get-response-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-get-response-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-get-response-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-get-response-v2.response.400.message`; string, required)
- `status` (`urlscanner-get-response-v2.response.400.status`; integer, required) — Status code.
  - example: `400`


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/responses/methods/get/index.md
