---
title: "Fetch all presets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch all presets

Path: API Reference › Realtime › Kit › Presets

`GET /accounts/{account_id}/realtime/kit/{app_id}/presets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/presets`

Fetches all the presets belonging to an App.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get-presets.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get-presets.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Query parameters

- `per_page` (`get-presets.query.per_page`; number, optional) — Number of results per page
  - minimum: `0`
- `page_no` (`get-presets.query.page_no`; number, optional) — The page number from which you want your page search results to be displayed.
  - minimum: `0`
- `search` (`get-presets.query.search`; string, optional) — Search presets by name.

## Code samples

### cf CLI

```cf
cf realtime kit presets list \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/presets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preset = await client.realtimeKit.presets.get('14a396e7-ca44-4937-bf1f-050a69118543', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(preset.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
preset = client.realtime_kit.presets.get(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(preset.data)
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
  preset, err := client.RealtimeKit.Presets.Get(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.PresetGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", preset.Data)
}

```

## Responses

### 200

Example response

#### Example

```json
{
  "data": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "name": "string",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ],
  "paging": {
    "end_offset": 30,
    "start_offset": 1,
    "total_count": 30
  },
  "success": true
}
```

- `data` (`get-presets.response.200.data`; array of object, required)
  - `created_at` (`get-presets.response.200.data.created_at`; string, optional) — Timestamp this preset was created at
    - format: `date-time`
  - `id` (`get-presets.response.200.data.id`; string, optional) — ID of the preset
    - format: `uuid`
  - `name` (`get-presets.response.200.data.name`; string, optional) — Name of the preset
  - `updated_at` (`get-presets.response.200.data.updated_at`; string, optional) — Timestamp this preset was last updated
    - format: `date-time`
- `paging` (`get-presets.response.200.paging`; object, required)
  - `end_offset` (`get-presets.response.200.paging.end_offset`; number, required)
    - example: `30`
  - `start_offset` (`get-presets.response.200.paging.start_offset`; number, required)
    - example: `1`
  - `total_count` (`get-presets.response.200.paging.total_count`; number, required)
    - minimum: `0` · example: `30`
- `success` (`get-presets.response.200.success`; boolean, required)
  - example: `true`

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

- `error` (`get-presets.response.4XX.error`; object, required)
  - `code` (`get-presets.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get-presets.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get-presets.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get-presets.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get-presets.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get-presets.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get-presets.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get-presets.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get-presets.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/presets/methods/list/index.md
