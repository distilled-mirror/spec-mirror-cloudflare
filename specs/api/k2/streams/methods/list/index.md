---
title: "List K2 streams"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List K2 streams

Path: API Reference › K2 › Streams

`GET /accounts/{account_id}/k2/streams`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/k2/streams`

List or filter K2 streams in an account.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getV4AccountsByAccount_idK2Streams.path.account_id`; string, required) — Specifies the public ID of the account.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"0123105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`getV4AccountsByAccount_idK2Streams.query.name`; string, optional) — Filters K2 streams by name using a case-insensitive substring.
  - maxLength: `128` · minLength: `1`
- `page` (`getV4AccountsByAccount_idK2Streams.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `per_page` (`getV4AccountsByAccount_idK2Streams.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf k2 streams list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/k2/streams \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const streamListResponse of client.k2.streams.list({
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(streamListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.k2.streams.list(
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/k2"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.K2.Streams.List(context.TODO(), k2.StreamListParams{
    AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Indicates successfully listed K2 streams.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "endpoint": "https://053e105f4ecef8ad9ca31a8372d0c353.k2.cloudflarestorage.com",
      "http": {
        "authentication": true,
        "cors": {
          "origins": [
            "string"
          ]
        },
        "enabled": true
      },
      "id": "053e105f4ecef8ad9ca31a8372d0c353",
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "my_k2_stream",
      "retention_seconds": 604800,
      "worker_binding": {
        "enabled": true
      }
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`getV4AccountsByAccount_idK2Streams.response.200.errors`; array of object, required)
  - `message` (`getV4AccountsByAccount_idK2Streams.response.200.errors.message`; string, required)
  - `code` (`getV4AccountsByAccount_idK2Streams.response.200.errors.code`; integer, optional)
- `messages` (`getV4AccountsByAccount_idK2Streams.response.200.messages`; array of object, required)
  - `message` (`getV4AccountsByAccount_idK2Streams.response.200.messages.message`; string, required)
  - `code` (`getV4AccountsByAccount_idK2Streams.response.200.messages.code`; integer, optional)
- `result` (`getV4AccountsByAccount_idK2Streams.response.200.result`; array of object, required)
  - `created_at` (`getV4AccountsByAccount_idK2Streams.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `endpoint` (`getV4AccountsByAccount_idK2Streams.response.200.result.endpoint`; string, required) — Indicates the base HTTP endpoint for producing and consuming records.
    - format: `uri` · example: `"https://053e105f4ecef8ad9ca31a8372d0c353.k2.cloudflarestorage.com"`
  - `http` (`getV4AccountsByAccount_idK2Streams.response.200.result.http`; object, required) — Configures the HTTP endpoint. Disabling HTTP keeps `authentication` and `cors`, so enabling it again restores them.
    - `enabled` (`getV4AccountsByAccount_idK2Streams.response.200.result.http.enabled`; boolean, required) — Indicates whether the HTTP endpoint accepts records.
    - `authentication` (`getV4AccountsByAccount_idK2Streams.response.200.result.http.authentication`; boolean, optional) — Indicates whether the HTTP endpoint requires an API token with K2 produce permission. When false, the endpoint accepts unauthenticated records. Defaults to true when HTTP is enabled without a stored value.
    - `cors` (`getV4AccountsByAccount_idK2Streams.response.200.result.http.cors`; object, optional)
      - `origins` (`getV4AccountsByAccount_idK2Streams.response.200.result.http.cors.origins`; array of string, optional) — Allows browser requests from these HTTP or HTTPS origins. Use a wildcard only as the sole origin. An empty list blocks cross-origin browser requests. Defaults to `['*']` when HTTP is enabled without stored origins.
        - pattern: `^(\*|https?://[^/?#@]+)$`
  - `id` (`getV4AccountsByAccount_idK2Streams.response.200.result.id`; string, required) — Specifies the public ID of the K2 stream.
    - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"053e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_at` (`getV4AccountsByAccount_idK2Streams.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`getV4AccountsByAccount_idK2Streams.response.200.result.name`; string, required) — Indicates the name of the K2 stream.
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z0-9_]+$` · example: `"my_k2_stream"`
  - `retention_seconds` (`getV4AccountsByAccount_idK2Streams.response.200.result.retention_seconds`; integer, required) — Shows the configured record retention period from 1 hour (3600 seconds) to 30 days (2592000 seconds), inclusive.
    - maximum: `2592000` · minimum: `3600` · example: `604800`
  - `worker_binding` (`getV4AccountsByAccount_idK2Streams.response.200.result.worker_binding`; object, required) — Configures whether Workers bindings can produce records to the stream.
    - `enabled` (`getV4AccountsByAccount_idK2Streams.response.200.result.worker_binding.enabled`; boolean, required) — Indicates whether Workers bindings can produce records to the stream.
- `result_info` (`getV4AccountsByAccount_idK2Streams.response.200.result_info`; object, required)
  - `count` (`getV4AccountsByAccount_idK2Streams.response.200.result_info.count`; number, required)
  - `page` (`getV4AccountsByAccount_idK2Streams.response.200.result_info.page`; number, required)
  - `per_page` (`getV4AccountsByAccount_idK2Streams.response.200.result_info.per_page`; number, required)
  - `total_count` (`getV4AccountsByAccount_idK2Streams.response.200.result_info.total_count`; number, required)
- `success` (`getV4AccountsByAccount_idK2Streams.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in listing K2 streams.

### 5XX

Indicates a server error.


Source: https://docs.cf-api-docs.workers.dev/api/k2/streams/methods/list/index.md
