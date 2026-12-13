---
title: "Storage use"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Storage use

Path: API Reference › Stream

`GET /accounts/{account_id}/stream/storage-usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/storage-usage`

Returns information about an account's storage use.

Accepted token permissions (at least one required): `Stream Metadata Read`, `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-videos-storage-usage.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `creator` (`stream-videos-storage-usage.query.creator`; string, optional) — A user-defined identifier for the media creator.
  - maxLength: `64` · example: `"creator-id_abcde12345"`

## Code samples

### cf CLI

```cf
cf stream storage-usage
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/storage-usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.stream.videos.storageUsage({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.videoCount);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.stream.videos.storage_usage(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.video_count)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/stream"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Stream.Videos.StorageUsage(context.TODO(), stream.VideoStorageUsageParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.VideoCount)
}

```

## Responses

### 200

Returns information about an account's storage use response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "creator": "creator-id_abcde12345",
    "totalStorageMinutes": 0.1,
    "totalStorageMinutesLimit": 0,
    "videoCount": 0
  }
}
```

- `errors` (`stream-videos-storage-usage.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-videos-storage-usage.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-videos-storage-usage.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-videos-storage-usage.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-videos-storage-usage.response.200.errors.source`; object, optional)
    - `pointer` (`stream-videos-storage-usage.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-videos-storage-usage.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-videos-storage-usage.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-videos-storage-usage.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-videos-storage-usage.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-videos-storage-usage.response.200.messages.source`; object, optional)
    - `pointer` (`stream-videos-storage-usage.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-videos-storage-usage.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-videos-storage-usage.response.200.result`; object, optional)
  - `creator` (`stream-videos-storage-usage.response.200.result.creator`; string, optional) — A user-defined identifier for the media creator.
    - maxLength: `64` · example: `"creator-id_abcde12345"`
  - `totalStorageMinutes` (`stream-videos-storage-usage.response.200.result.totalStorageMinutes`; number, optional) — The total minutes of video content stored in the account. May contain decimal values.
    - format: `float`
  - `totalStorageMinutesLimit` (`stream-videos-storage-usage.response.200.result.totalStorageMinutesLimit`; integer, optional) — The storage capacity alloted for the account.
  - `videoCount` (`stream-videos-storage-usage.response.200.result.videoCount`; integer, optional) — The total count of videos associated with the account.

### 4XX

Returns information about an account's storage use response failure.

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

- `errors` (`stream-videos-storage-usage.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-videos-storage-usage.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-videos-storage-usage.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-videos-storage-usage.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/methods/storage-usage/index.md
