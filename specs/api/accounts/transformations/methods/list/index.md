---
title: "List Image Resizing configurations for account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Image Resizing configurations for account

Path: API Reference › Accounts › Transformations

`GET /accounts/{account_id}/settings/transformations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/settings/transformations`

Returns a list of Image Resizing configurations across all zones for the account.
This endpoint is useful for retrieving the transformations (image_resizing) state
for all zones belonging to an account.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-settings-list-transformations.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts transformations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/settings/transformations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const transformationsConfig of client.accounts.speedSettings.transformations.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(transformationsConfig.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.speed_settings.transformations.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Accounts.SpeedSettings.Transformations.Get(context.TODO(), accounts.SpeedSettingTransformationGetParams{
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

List Image Resizing configurations response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "cf_zone_tag": "023e105f4ecef8ad9ca31a8372d0c353",
      "editable": true,
      "id": "image_resizing",
      "modified_on": "2024-01-15T10:30:00Z",
      "value": "on"
    }
  ]
}
```

- `errors` (`account-settings-list-transformations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-list-transformations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-list-transformations.response.200.errors.message`; string, required)
- `messages` (`account-settings-list-transformations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-list-transformations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-list-transformations.response.200.messages.message`; string, required)
- `success` (`account-settings-list-transformations.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`account-settings-list-transformations.response.200.result`; array of object, optional)
  - `cf_zone_tag` (`account-settings-list-transformations.response.200.result.cf_zone_tag`; string, optional) — Zone tag identifier.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `editable` (`account-settings-list-transformations.response.200.result.editable`; boolean, optional) — Whether this setting can be modified.
    - example: `true`
  - `id` (`account-settings-list-transformations.response.200.result.id`; string, optional) — Feature identifier.
    - example: `"image_resizing"`
  - `modified_on` (`account-settings-list-transformations.response.200.result.modified_on`; string, optional, nullable) — When this setting was last modified.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `value` (`account-settings-list-transformations.response.200.result.value`; string, optional) — Current value of the feature setting.
    - example: `"on"`

### 4XX

List Image Resizing configurations response failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`account-settings-list-transformations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-settings-list-transformations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-settings-list-transformations.response.4XX.result`; object, required, nullable)
- `success` (`account-settings-list-transformations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/transformations/methods/list/index.md
