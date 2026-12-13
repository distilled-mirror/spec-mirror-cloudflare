---
title: "Fetch all apps"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch all apps

Path: API Reference › Realtime › Kit › Apps

`GET /accounts/{account_id}/realtime/kit/apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/apps`

Fetch all apps for your account

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_apps.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page_no` (`get_apps.query.page_no`; integer, optional) — The page number from which you want your page search results to be displayed.
  - minimum: `1` · default: `1`
- `per_page` (`get_apps.query.per_page`; integer, optional) — Number of results per page.
  - minimum: `1` · default: `20`
- `search` (`get_apps.query.search`; string, optional) — Search string that matches apps by name.
  - maxLength: `125`
- `sort_order` (`get_apps.query.sort_order`; string, optional) — Sort order for apps by creation time.
  - one of `"ASC"`, `"DESC"` · default: `"DESC"`

## Code samples

### cf CLI

```cf
cf realtime kit apps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const app = await client.realtimeKit.apps.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(app.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
app = client.realtime_kit.apps.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(app.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/realtime_kit"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  app, err := client.RealtimeKit.Apps.Get(context.TODO(), realtime_kit.AppGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", app.Data)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "data": [
    {
      "created_at": "2025-01-01T08:16:40.644Z",
      "id": "14a396e7-ca44-4937-bf1f-050a69118543",
      "name": "my-first-app"
    }
  ],
  "paging": {
    "end_offset": 1,
    "start_offset": 1,
    "total_count": 1
  },
  "success": true
}
```

- `data` (`get_apps.response.200.data`; array of object, optional)
  - `created_at` (`get_apps.response.200.data.created_at`; string, optional)
    - format: `date-time`
  - `id` (`get_apps.response.200.data.id`; string, optional)
    - format: `uuid`
  - `name` (`get_apps.response.200.data.name`; string, optional)
- `paging` (`get_apps.response.200.paging`; object, optional)
  - `end_offset` (`get_apps.response.200.paging.end_offset`; number, optional)
  - `start_offset` (`get_apps.response.200.paging.start_offset`; number, optional)
  - `total_count` (`get_apps.response.200.paging.total_count`; number, optional)
- `success` (`get_apps.response.200.success`; boolean, optional)

### 4XX

Failure response

#### Example

```json
{
  "error": {
    "code": 0,
    "details": [
      {
        "code": "string",
        "field": "string",
        "location": "path",
        "message": "string"
      }
    ],
    "message": "string",
    "reason": "participant_token_expired"
  },
  "success": false
}
```

- `error` (`get_apps.response.4XX.error`; object, required)
  - `code` (`get_apps.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get_apps.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get_apps.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get_apps.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get_apps.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get_apps.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get_apps.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get_apps.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get_apps.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/apps/methods/list/index.md
