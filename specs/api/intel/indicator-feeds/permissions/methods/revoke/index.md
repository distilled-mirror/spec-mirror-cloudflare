---
title: "Revoke permission to indicator feed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke permission to indicator feed

Path: API Reference › Intel › Indicator Feeds › Permissions

`PUT /accounts/{account_id}/intel/indicator-feeds/permissions/remove`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/permissions/remove`

Revokes access permissions for a custom threat indicator feed.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-remove-permission.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `account_tag` (`custom-indicator-feeds-remove-permission.account_tag`; string, optional) — The Cloudflare account tag of the account to change permissions on
  - example: `"823f45f16fd2f7e21e1e054aga4d2859"`
- `feed_id` (`custom-indicator-feeds-remove-permission.feed_id`; integer, optional) — The ID of the feed to add/remove permissions on
  - example: `1`

## Example request

```json
{
  "account_tag": "823f45f16fd2f7e21e1e054aga4d2859",
  "feed_id": 1
}
```

## Code samples

### cf CLI

```cf
cf intel indicator-feeds permissions revoke
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/permissions/remove \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account_tag":"823f45f16fd2f7e21e1e054aga4d2859","feed_id":1}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const permission = await client.intel.indicatorFeeds.permissions.delete({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(permission.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
permission = client.intel.indicator_feeds.permissions.delete(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(permission.success)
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
  permission, err := client.Intel.IndicatorFeeds.Permissions.Delete(context.TODO(), intel.IndicatorFeedPermissionDeleteParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", permission.Success)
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
  "result": {
    "success": true
  }
}
```

- `errors` (`custom-indicator-feeds-remove-permission.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-remove-permission.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-remove-permission.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-remove-permission.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-remove-permission.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-remove-permission.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-remove-permission.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-remove-permission.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-remove-permission.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-remove-permission.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-remove-permission.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-remove-permission.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-remove-permission.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-remove-permission.response.200.result`; object, optional)
  - `success` (`custom-indicator-feeds-remove-permission.response.200.result.success`; boolean, optional) — Whether the update succeeded or not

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

- `errors` (`custom-indicator-feeds-remove-permission.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-remove-permission.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-remove-permission.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-remove-permission.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/permissions/methods/revoke/index.md
