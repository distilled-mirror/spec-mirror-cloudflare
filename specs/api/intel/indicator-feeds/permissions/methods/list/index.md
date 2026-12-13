---
title: "List indicator feed permissions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List indicator feed permissions

Path: API Reference › Intel › Indicator Feeds › Permissions

`GET /accounts/{account_id}/intel/indicator-feeds/permissions/view`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/permissions/view`

Lists current access permissions for custom threat indicator feeds.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-view-permissions.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf intel indicator-feeds permissions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/permissions/view \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const permissions = await client.intel.indicatorFeeds.permissions.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(permissions);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
permissions = client.intel.indicator_feeds.permissions.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(permissions)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  permissions, err := client.Intel.IndicatorFeeds.Permissions.List(context.TODO(), intel.IndicatorFeedPermissionListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", permissions)
}

```

## Responses

### 200

Get indicator feed metadata

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "description": "An important indicator list",
      "id": 1,
      "is_attributable": false,
      "is_downloadable": false,
      "is_public": false,
      "name": "indicator_list_1"
    },
    {
      "description": "An even more important indicator list",
      "id": 2,
      "is_attributable": true,
      "is_downloadable": false,
      "is_public": true,
      "name": "indicator_list_2"
    }
  ]
}
```

- `errors` (`custom-indicator-feeds-view-permissions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-view-permissions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-view-permissions.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-view-permissions.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-view-permissions.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-view-permissions.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-view-permissions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-view-permissions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-view-permissions.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-view-permissions.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-view-permissions.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-view-permissions.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-view-permissions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-view-permissions.response.200.result`; array of object, optional)
  - example: `[{"description":"An important indicator list","id":1,"is_attributable":false,"is_downloadable":false,"is_public":false,"name":"indicator_list_1"},{"description":"An even more important indicator list","id":2,"is_attributable":true,"is_downloadable":false,"is_public":true,"name":"indicator_list_2"}]`
  - `description` (`custom-indicator-feeds-view-permissions.response.200.result.description`; string, optional) — The description of the example test
  - `id` (`custom-indicator-feeds-view-permissions.response.200.result.id`; integer, optional) — The unique identifier for the indicator feed
  - `is_attributable` (`custom-indicator-feeds-view-permissions.response.200.result.is_attributable`; boolean, optional) — Whether the indicator feed can be attributed to a provider
  - `is_downloadable` (`custom-indicator-feeds-view-permissions.response.200.result.is_downloadable`; boolean, optional) — Whether the indicator feed can be downloaded
  - `is_public` (`custom-indicator-feeds-view-permissions.response.200.result.is_public`; boolean, optional) — Whether the indicator feed is exposed to customers
  - `name` (`custom-indicator-feeds-view-permissions.response.200.result.name`; string, optional) — The name of the indicator feed

### 4XX

Get indicator feeds response failure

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

- `errors` (`custom-indicator-feeds-view-permissions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-view-permissions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-view-permissions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-view-permissions.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/permissions/methods/list/index.md
