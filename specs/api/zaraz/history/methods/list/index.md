---
title: "List Zaraz historical configuration records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zaraz historical configuration records

Path: API Reference › Zaraz › History

`GET /zones/{zone_id}/settings/zaraz/history`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/zaraz/history`

Lists a history of published Zaraz configuration records for a zone.

Accepted token permissions (at least one required): `Zaraz Edit`, `Zaraz Read`, `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`get-zones-zone_identifier-zaraz-history.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `offset` (`get-zones-zone_identifier-zaraz-history.query.offset`; integer, optional) — Ordinal number to start listing the results with. Default value is 0.
  - minimum: `0` · example: `0`
- `limit` (`get-zones-zone_identifier-zaraz-history.query.limit`; integer, optional) — Maximum amount of results to list. Default value is 10.
  - minimum: `1` · example: `10`
- `sortField` (`get-zones-zone_identifier-zaraz-history.query.sortField`; string, optional) — The field to sort by. Default is updated_at.
  - one of `"id"`, `"user_id"`, `"description"`, `"created_at"`, `"updated_at"` · example: `"updated_at"`
- `sortOrder` (`get-zones-zone_identifier-zaraz-history.query.sortOrder`; string, optional) — Sorting order. Default is DESC.
  - one of `"DESC"`, `"ASC"` · example: `"DESC"`

## Code samples

### cf CLI

```cf
cf zaraz history list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/zaraz/history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const historyListResponse of client.zaraz.history.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(historyListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zaraz.history.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zaraz"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Zaraz.History.List(context.TODO(), zaraz.HistoryListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Zaraz historical configuration records response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "createdAt": "2023-02-23T05:05:55.155273Z",
      "id": 12345,
      "updatedAt": "2023-02-23T05:05:55.155273Z",
      "userId": "278d0d0g123cd8e49d45ea64f12faa37",
      "description": "Config with enabled ecommerce tracking"
    }
  ]
}
```

- `errors` (`get-zones-zone_identifier-zaraz-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_identifier-zaraz-history.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_identifier-zaraz-history.response.200.errors.message`; string, required)
  - `documentation_url` (`get-zones-zone_identifier-zaraz-history.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-zones-zone_identifier-zaraz-history.response.200.errors.source`; object, optional)
    - `pointer` (`get-zones-zone_identifier-zaraz-history.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-zones-zone_identifier-zaraz-history.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_identifier-zaraz-history.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_identifier-zaraz-history.response.200.messages.message`; string, required)
  - `documentation_url` (`get-zones-zone_identifier-zaraz-history.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-zones-zone_identifier-zaraz-history.response.200.messages.source`; object, optional)
    - `pointer` (`get-zones-zone_identifier-zaraz-history.response.200.messages.source.pointer`; string, optional)
- `success` (`get-zones-zone_identifier-zaraz-history.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`get-zones-zone_identifier-zaraz-history.response.200.result`; array of unknown, required)
  - `createdAt` (`get-zones-zone_identifier-zaraz-history.response.200.result.createdAt`; string, required) — Date and time the configuration was created.
    - format: `date-time`
  - `id` (`get-zones-zone_identifier-zaraz-history.response.200.result.id`; integer, required) — ID of the configuration.
  - `updatedAt` (`get-zones-zone_identifier-zaraz-history.response.200.result.updatedAt`; string, required) — Date and time the configuration was last updated.
    - format: `date-time`
  - `userId` (`get-zones-zone_identifier-zaraz-history.response.200.result.userId`; string, required) — Alpha-numeric ID of the account user who published the configuration.
  - `description` (`get-zones-zone_identifier-zaraz-history.response.200.result.description`; string, required) — Configuration description provided by the user who published this configuration.

### 4XX

List Zaraz historical configuration records failure.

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

- `errors` (`get-zones-zone_identifier-zaraz-history.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_identifier-zaraz-history.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_identifier-zaraz-history.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_identifier-zaraz-history.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zaraz/history/methods/list/index.md
