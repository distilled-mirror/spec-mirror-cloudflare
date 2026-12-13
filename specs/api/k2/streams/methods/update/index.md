---
title: "Update K2 stream"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update K2 stream

Path: API Reference › K2 › Streams

`PATCH /accounts/{account_id}/k2/streams/{stream_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/k2/streams/{stream_id}`

Update a K2 stream. Omitted `http` settings, such as `authentication` and `cors`, keep their current values. Disabling HTTP keeps them, so enabling HTTP again restores them. At least one input must remain enabled.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`patchV4AccountsByAccount_idK2StreamsByStream_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `stream_id` (`patchV4AccountsByAccount_idK2StreamsByStream_id.path.stream_id`; string, required) — Specifies the public ID of the K2 stream.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"053e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `http` (`patchV4AccountsByAccount_idK2StreamsByStream_id.http`; object, optional) — Configures the HTTP endpoint. Disabling HTTP keeps `authentication` and `cors`, so enabling it again restores them.
  - `enabled` (`patchV4AccountsByAccount_idK2StreamsByStream_id.http.enabled`; boolean, required) — Indicates whether the HTTP endpoint accepts records.
  - `authentication` (`patchV4AccountsByAccount_idK2StreamsByStream_id.http.authentication`; boolean, optional) — Indicates whether the HTTP endpoint requires an API token with K2 produce permission. When false, the endpoint accepts unauthenticated records. Defaults to true when HTTP is enabled without a stored value.
  - `cors` (`patchV4AccountsByAccount_idK2StreamsByStream_id.http.cors`; object, optional)
    - `origins` (`patchV4AccountsByAccount_idK2StreamsByStream_id.http.cors.origins`; array of string, optional) — Allows browser requests from these HTTP or HTTPS origins. Use a wildcard only as the sole origin. An empty list blocks cross-origin browser requests. Defaults to `['*']` when HTTP is enabled without stored origins.
      - pattern: `^(\*|https?://[^/?#@]+)$`
- `retention_seconds` (`patchV4AccountsByAccount_idK2StreamsByStream_id.retention_seconds`; integer, optional) — Sets the record retention period from 1 hour (3600 seconds) to 30 days (2592000 seconds), inclusive.
  - maximum: `2592000` · minimum: `3600`
- `worker_binding` (`patchV4AccountsByAccount_idK2StreamsByStream_id.worker_binding`; object, optional) — Configures whether Workers bindings can produce records to the stream.
  - `enabled` (`patchV4AccountsByAccount_idK2StreamsByStream_id.worker_binding.enabled`; boolean, required) — Indicates whether Workers bindings can produce records to the stream.

## Example request

```json
{
  "http": {
    "authentication": true,
    "cors": {
      "origins": [
        "string"
      ]
    },
    "enabled": true
  },
  "retention_seconds": 3600,
  "worker_binding": {
    "enabled": true
  }
}
```

## Code samples

### cf CLI

```cf
cf k2 streams update <stream-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/k2/streams/$STREAM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const stream = await client.k2.streams.update('053e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
});

console.log(stream.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
stream = client.k2.streams.update(
    stream_id="053e105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
print(stream.id)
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
  stream, err := client.K2.Streams.Update(
    context.TODO(),
    "053e105f4ecef8ad9ca31a8372d0c353",
    k2.StreamUpdateParams{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", stream.ID)
}

```

## Responses

### 200

Indicates a successfully updated K2 stream.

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
  "result": {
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
  },
  "success": true
}
```

- `errors` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.errors`; array of object, required)
  - `message` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.errors.message`; string, required)
  - `code` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.errors.code`; integer, optional)
- `messages` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.messages`; array of object, required)
  - `message` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.messages.message`; string, required)
  - `code` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.messages.code`; integer, optional)
- `result` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result`; object, required)
  - `created_at` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `endpoint` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.endpoint`; string, required) — Indicates the base HTTP endpoint for producing and consuming records.
    - format: `uri` · example: `"https://053e105f4ecef8ad9ca31a8372d0c353.k2.cloudflarestorage.com"`
  - `http` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.http`; object, required) — Configures the HTTP endpoint. Disabling HTTP keeps `authentication` and `cors`, so enabling it again restores them.
    - `enabled` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.http.enabled`; boolean, required) — Indicates whether the HTTP endpoint accepts records.
    - `authentication` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.http.authentication`; boolean, optional) — Indicates whether the HTTP endpoint requires an API token with K2 produce permission. When false, the endpoint accepts unauthenticated records. Defaults to true when HTTP is enabled without a stored value.
    - `cors` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.http.cors`; object, optional)
      - `origins` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.http.cors.origins`; array of string, optional) — Allows browser requests from these HTTP or HTTPS origins. Use a wildcard only as the sole origin. An empty list blocks cross-origin browser requests. Defaults to `['*']` when HTTP is enabled without stored origins.
        - pattern: `^(\*|https?://[^/?#@]+)$`
  - `id` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.id`; string, required) — Specifies the public ID of the K2 stream.
    - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"053e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_at` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.name`; string, required) — Indicates the name of the K2 stream.
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z0-9_]+$` · example: `"my_k2_stream"`
  - `retention_seconds` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.retention_seconds`; integer, required) — Shows the configured record retention period from 1 hour (3600 seconds) to 30 days (2592000 seconds), inclusive.
    - maximum: `2592000` · minimum: `3600` · example: `604800`
  - `worker_binding` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.worker_binding`; object, required) — Configures whether Workers bindings can produce records to the stream.
    - `enabled` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.result.worker_binding.enabled`; boolean, required) — Indicates whether Workers bindings can produce records to the stream.
- `success` (`patchV4AccountsByAccount_idK2StreamsByStream_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in updating a K2 stream.

### 5XX

Indicates a server error.


Source: https://docs.cf-api-docs.workers.dev/api/k2/streams/methods/update/index.md
