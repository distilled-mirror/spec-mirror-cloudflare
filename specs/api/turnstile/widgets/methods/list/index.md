---
title: "List Turnstile Widgets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Turnstile Widgets

Path: API Reference › Turnstile › Widgets

`GET /accounts/{account_id}/challenges/widgets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/challenges/widgets`

Lists Turnstile widgets for an account.

Accepted token permissions (at least one required): `Turnstile Sites Write`, `Turnstile Sites Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`accounts-turnstile-widgets-list.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`accounts-turnstile-widgets-list.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`accounts-turnstile-widgets-list.query.per_page`; number, optional) — Number of items per page.
  - maximum: `1000` · minimum: `5` · default: `25`
- `order` (`accounts-turnstile-widgets-list.query.order`; string, optional) — Field to order widgets by.
  - one of `"id"`, `"sitekey"`, `"name"`, `"created_on"`, `"modified_on"` · example: `"id"`
- `direction` (`accounts-turnstile-widgets-list.query.direction`; string, optional) — Direction to order widgets.
  - one of `"asc"`, `"desc"` · example: `"asc"`
- `filter` (`accounts-turnstile-widgets-list.query.filter`; string, optional) — Filter widgets by field. The `name` field uses case-insensitive substring matching; `sitekey` uses exact matching. Format: `field:value` Supported fields: - `name` - Filter by widget name (e.g., `filter=name:login-form`) - `sitekey` - Filter by sitekey (e.g., `filter=sitekey:0x4AAA`) Returns 400 Bad Request if the field is unsupported or format is invalid. An empty filter value returns all results.
  - example: `"name:my-widget"`

## Code samples

### cf CLI

```cf
cf turnstile widgets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/challenges/widgets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const widgetListResponse of client.turnstile.widgets.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(widgetListResponse.ephemeral_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.turnstile.widgets.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.ephemeral_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/turnstile"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Turnstile.Widgets.List(context.TODO(), turnstile.WidgetListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_turnstile_widget" "example_turnstile_widget" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  sitekey = "0x4AAF00AAAABn0R22HWm-YUc"
}

data "cloudflare_turnstile_widgets" "example_turnstile_widgets" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  filter = "name:my-widget"
  order = "id"
}
```

## Responses

### 200

List Turnstile Widgets

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
      "bot_fight_mode": false,
      "clearance_level": "interactive",
      "created_on": "2014-01-01T05:20:00.123123Z",
      "deployed_via": "wrangler",
      "domains": [
        "203.0.113.1",
        "cloudflare.com",
        "blog.example.com"
      ],
      "ephemeral_id": false,
      "last_modified_via": "dashboard",
      "mode": "invisible",
      "modified_on": "2014-01-01T05:20:00.123123Z",
      "name": "blog.cloudflare.com login form",
      "offlabel": false,
      "region": "world",
      "sitekey": "0x4AAF00AAAABn0R22HWm-YUc"
    }
  ]
}
```

- `errors` (`accounts-turnstile-widgets-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`accounts-turnstile-widgets-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-turnstile-widgets-list.response.200.errors.message`; string, required)
- `messages` (`accounts-turnstile-widgets-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`accounts-turnstile-widgets-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-turnstile-widgets-list.response.200.messages.message`; string, required)
- `success` (`accounts-turnstile-widgets-list.response.200.success`; boolean, required) — Whether the API call was successful
  - example: `true`
- `result_info` (`accounts-turnstile-widgets-list.response.200.result_info`; object, optional)
  - `count` (`accounts-turnstile-widgets-list.response.200.result_info.count`; number, required) — Total number of results for the requested service
    - example: `1`
  - `page` (`accounts-turnstile-widgets-list.response.200.result_info.page`; number, required) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`accounts-turnstile-widgets-list.response.200.result_info.per_page`; number, required) — Number of results per page of results
    - example: `20`
  - `total_count` (`accounts-turnstile-widgets-list.response.200.result_info.total_count`; number, required) — Total results available without any search parameters
    - example: `2000`
- `result` (`accounts-turnstile-widgets-list.response.200.result`; array of object, optional)
  - `bot_fight_mode` (`accounts-turnstile-widgets-list.response.200.result.bot_fight_mode`; boolean, required) — If bot_fight_mode is set to `true`, Cloudflare issues computationally expensive challenges in response to malicious bots (ENT only).
    - example: `false`
  - `clearance_level` (`accounts-turnstile-widgets-list.response.200.result.clearance_level`; string, required) — If Turnstile is embedded on a Cloudflare site and the widget should grant challenge clearance, this setting can determine the clearance level to be set
    - one of `"no_clearance"`, `"jschallenge"`, `"managed"`, `"interactive"` · example: `"interactive"`
  - `created_on` (`accounts-turnstile-widgets-list.response.200.result.created_on`; string, required) — When the widget was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.123123Z"`
  - `domains` (`accounts-turnstile-widgets-list.response.200.result.domains`; array of string, required)
    - maxLength: `10` · example: `["203.0.113.1","cloudflare.com","blog.example.com"]`
  - `ephemeral_id` (`accounts-turnstile-widgets-list.response.200.result.ephemeral_id`; boolean, required) — Return the Ephemeral ID in /siteverify (ENT only).
    - example: `false`
  - `mode` (`accounts-turnstile-widgets-list.response.200.result.mode`; string, required) — Widget Mode
    - one of `"non-interactive"`, `"invisible"`, `"managed"` · example: `"invisible"`
  - `modified_on` (`accounts-turnstile-widgets-list.response.200.result.modified_on`; string, required) — When the widget was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.123123Z"`
  - `name` (`accounts-turnstile-widgets-list.response.200.result.name`; string, required) — Human readable widget name. Not unique. Cloudflare suggests that you set this to a meaningful string to make it easier to identify your widget, and where it is used.
    - maxLength: `254` · minLength: `1` · example: `"blog.cloudflare.com login form"`
  - `offlabel` (`accounts-turnstile-widgets-list.response.200.result.offlabel`; boolean, required) — Do not show any Cloudflare branding on the widget (ENT only).
    - example: `false`
  - `region` (`accounts-turnstile-widgets-list.response.200.result.region`; string, required) — Region where this widget can be used. This cannot be changed after creation.
    - one of `"world"`, `"china"` · default: `"world"`
  - `sitekey` (`accounts-turnstile-widgets-list.response.200.result.sitekey`; string, required) — Unique identifier for a Turnstile widget.
    - maxLength: `32` · example: `"0x4AAF00AAAABn0R22HWm-YUc"`
  - `deployed_via` (`accounts-turnstile-widgets-list.response.200.result.deployed_via`; string, optional) — Origin that created this widget, recorded at creation time and immutable afterward. Server-derived from the create request; not client-settable. Omitted from the response for widgets created before this field existed.
    - one of `"wrangler"`, `"dashboard"`, `"spin"`, `"api"`, `"unknown"` · example: `"wrangler"`
  - `last_modified_via` (`accounts-turnstile-widgets-list.response.200.result.last_modified_via`; string, optional) — Origin of the most recent mutation (create, update, delete, or secret rotation). Server-derived; not client-settable. Omitted for widgets last mutated before this field existed.
    - one of `"wrangler"`, `"dashboard"`, `"spin"`, `"api"`, `"unknown"` · example: `"dashboard"`

### 4XX

List Turnstile Widgets Error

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

- `errors` (`accounts-turnstile-widgets-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`accounts-turnstile-widgets-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`accounts-turnstile-widgets-list.response.4XX.result`; object, required, nullable)
- `success` (`accounts-turnstile-widgets-list.response.4XX.success`; boolean, required) — Whether the API call was successful
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/turnstile/widgets/methods/list/index.md
