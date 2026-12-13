---
title: "Get D1 database bookmark"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get D1 database bookmark

Path: API Reference › D1 › Time Travel

`GET /accounts/{account_id}/d1/database/{database_id}/time_travel/bookmark`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database/{database_id}/time_travel/bookmark`

Retrieve the current bookmark, or the nearest bookmark at or before a provided timestamp.
Bookmarks can be used with the restore endpoint to revert the database to a previous point in time.

Accepted token permissions (at least one required): `AI Search Index Engine`, `D1 Read`, `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-time-travel-get-bookmark.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `database_id` (`d1-time-travel-get-bookmark.path.database_id`; string, required) — D1 database identifier (UUID).
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`

## Query parameters

- `timestamp` (`d1-time-travel-get-bookmark.query.timestamp`; string, optional) — An optional ISO 8601 timestamp. If provided, returns the nearest available bookmark at or before this timestamp. If omitted, returns the current bookmark.
  - format: `date-time` · example: `"2024-01-15T12:00:00Z"`

## Code samples

### cf CLI

```cf
cf d1 time-travel get-bookmark <database-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID/time_travel/bookmark \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.d1.database.timeTravel.getBookmark(
  'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.bookmark);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.d1.database.time_travel.get_bookmark(
    database_id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.bookmark)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/d1"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.D1.Database.TimeTravel.GetBookmark(
    context.TODO(),
    "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    d1.DatabaseTimeTravelGetBookmarkParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Bookmark)
}

```

## Responses

### 200

Bookmark retrieved successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "bookmark": "00000001-00000002-00004e2f-0a83ea2fceebc654de0640c422be4653"
  }
}
```

- `errors` (`d1-time-travel-get-bookmark.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-time-travel-get-bookmark.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-time-travel-get-bookmark.response.200.errors.message`; string, required)
- `messages` (`d1-time-travel-get-bookmark.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-time-travel-get-bookmark.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-time-travel-get-bookmark.response.200.messages.message`; string, required)
- `success` (`d1-time-travel-get-bookmark.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-time-travel-get-bookmark.response.200.result`; object, required)
  - `bookmark` (`d1-time-travel-get-bookmark.response.200.result.bookmark`; string, optional) — A bookmark representing a specific state of the database at a specific point in time.
    - example: `"00000001-00000002-00004e2f-0a83ea2fceebc654de0640c422be4653"`

### 4XX

Failed to retrieve bookmark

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

- `errors` (`d1-time-travel-get-bookmark.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-time-travel-get-bookmark.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-time-travel-get-bookmark.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-time-travel-get-bookmark.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/time-travel/methods/get-bookmark/index.md
