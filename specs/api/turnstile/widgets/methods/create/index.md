---
title: "Create a Turnstile Widget"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Turnstile Widget

Path: API Reference › Turnstile › Widgets

`POST /accounts/{account_id}/challenges/widgets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/challenges/widgets`

Creates a Turnstile widget for an account.

Accepted token permissions (at least one required): `Turnstile Sites Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`accounts-turnstile-widget-create.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `domains` (`accounts-turnstile-widget-create.domains`; array of string, required)
  - maxLength: `10` · example: `["203.0.113.1","cloudflare.com","blog.example.com"]`
- `mode` (`accounts-turnstile-widget-create.mode`; string, required) — Widget Mode
  - one of `"non-interactive"`, `"invisible"`, `"managed"` · example: `"invisible"`
- `name` (`accounts-turnstile-widget-create.name`; string, required) — Human readable widget name. Not unique. Cloudflare suggests that you set this to a meaningful string to make it easier to identify your widget, and where it is used.
  - maxLength: `254` · minLength: `1` · example: `"blog.cloudflare.com login form"`
- `bot_fight_mode` (`accounts-turnstile-widget-create.bot_fight_mode`; boolean, optional) — If bot_fight_mode is set to `true`, Cloudflare issues computationally expensive challenges in response to malicious bots (ENT only).
  - example: `false`
- `clearance_level` (`accounts-turnstile-widget-create.clearance_level`; string, optional) — If Turnstile is embedded on a Cloudflare site and the widget should grant challenge clearance, this setting can determine the clearance level to be set
  - one of `"no_clearance"`, `"jschallenge"`, `"managed"`, `"interactive"` · example: `"interactive"`
- `ephemeral_id` (`accounts-turnstile-widget-create.ephemeral_id`; boolean, optional) — Return the Ephemeral ID in /siteverify (ENT only).
  - example: `false`
- `offlabel` (`accounts-turnstile-widget-create.offlabel`; boolean, optional) — Do not show any Cloudflare branding on the widget (ENT only).
  - example: `false`
- `region` (`accounts-turnstile-widget-create.region`; string, optional) — Region where this widget can be used. This cannot be changed after creation.
  - one of `"world"`, `"china"` · default: `"world"`

## Example request

```json
{
  "bot_fight_mode": false,
  "clearance_level": "interactive",
  "domains": [
    "203.0.113.1",
    "cloudflare.com",
    "blog.example.com"
  ],
  "ephemeral_id": false,
  "mode": "invisible",
  "name": "blog.cloudflare.com login form",
  "offlabel": false,
  "region": "world"
}
```

## Code samples

### cf CLI

```cf
cf turnstile widgets create \
    --domains <domains> \
    --widget-mode <widget-mode> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/challenges/widgets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domains":["203.0.113.1","cloudflare.com","blog.example.com"],"mode":"invisible","name":"blog.cloudflare.com login form"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const widget = await client.turnstile.widgets.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  domains: ['203.0.113.1', 'cloudflare.com', 'blog.example.com'],
  mode: 'invisible',
  name: 'blog.cloudflare.com login form',
});

console.log(widget.ephemeral_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
widget = client.turnstile.widgets.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    domains=["203.0.113.1", "cloudflare.com", "blog.example.com"],
    mode="invisible",
    name="blog.cloudflare.com login form",
)
print(widget.ephemeral_id)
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
  widget, err := client.Turnstile.Widgets.New(context.TODO(), turnstile.WidgetNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Domains: cloudflare.F([]turnstile.WidgetDomainParam{"203.0.113.1", "cloudflare.com", "blog.example.com"}),
    Mode: cloudflare.F(turnstile.WidgetNewParamsModeInvisible),
    Name: cloudflare.F("blog.cloudflare.com login form"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", widget.EphemeralID)
}

```

### Terraform

```terraform
resource "cloudflare_turnstile_widget" "example_turnstile_widget" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  domains = ["203.0.113.1", "cloudflare.com", "blog.example.com"]
  mode = "invisible"
  name = "blog.cloudflare.com login form"
  bot_fight_mode = false
  clearance_level = "interactive"
  ephemeral_id = false
  offlabel = false
  region = "world"
}

# Import an existing cloudflare_turnstile_widget:
# terraform import cloudflare_turnstile_widget.example '<account_id>/<sitekey>'
```

## Responses

### 200

Create Turnstile Widget Response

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
  "result": {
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
    "secret": "0x4AAF00AAAABn0R22HWm098HVBjhdsYUc",
    "sitekey": "0x4AAF00AAAABn0R22HWm-YUc"
  }
}
```

- `errors` (`accounts-turnstile-widget-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`accounts-turnstile-widget-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-turnstile-widget-create.response.200.errors.message`; string, required)
- `messages` (`accounts-turnstile-widget-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`accounts-turnstile-widget-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-turnstile-widget-create.response.200.messages.message`; string, required)
- `success` (`accounts-turnstile-widget-create.response.200.success`; boolean, required) — Whether the API call was successful
  - example: `true`
- `result_info` (`accounts-turnstile-widget-create.response.200.result_info`; object, optional)
  - `count` (`accounts-turnstile-widget-create.response.200.result_info.count`; number, required) — Total number of results for the requested service
    - example: `1`
  - `page` (`accounts-turnstile-widget-create.response.200.result_info.page`; number, required) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`accounts-turnstile-widget-create.response.200.result_info.per_page`; number, required) — Number of results per page of results
    - example: `20`
  - `total_count` (`accounts-turnstile-widget-create.response.200.result_info.total_count`; number, required) — Total results available without any search parameters
    - example: `2000`
- `result` (`accounts-turnstile-widget-create.response.200.result`; object, optional) — A Turnstile widget's detailed configuration
  - `bot_fight_mode` (`accounts-turnstile-widget-create.response.200.result.bot_fight_mode`; boolean, required) — If bot_fight_mode is set to `true`, Cloudflare issues computationally expensive challenges in response to malicious bots (ENT only).
    - example: `false`
  - `clearance_level` (`accounts-turnstile-widget-create.response.200.result.clearance_level`; string, required) — If Turnstile is embedded on a Cloudflare site and the widget should grant challenge clearance, this setting can determine the clearance level to be set
    - one of `"no_clearance"`, `"jschallenge"`, `"managed"`, `"interactive"` · example: `"interactive"`
  - `created_on` (`accounts-turnstile-widget-create.response.200.result.created_on`; string, required) — When the widget was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.123123Z"`
  - `domains` (`accounts-turnstile-widget-create.response.200.result.domains`; array of string, required)
    - maxLength: `10` · example: `["203.0.113.1","cloudflare.com","blog.example.com"]`
  - `ephemeral_id` (`accounts-turnstile-widget-create.response.200.result.ephemeral_id`; boolean, required) — Return the Ephemeral ID in /siteverify (ENT only).
    - example: `false`
  - `mode` (`accounts-turnstile-widget-create.response.200.result.mode`; string, required) — Widget Mode
    - one of `"non-interactive"`, `"invisible"`, `"managed"` · example: `"invisible"`
  - `modified_on` (`accounts-turnstile-widget-create.response.200.result.modified_on`; string, required) — When the widget was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.123123Z"`
  - `name` (`accounts-turnstile-widget-create.response.200.result.name`; string, required) — Human readable widget name. Not unique. Cloudflare suggests that you set this to a meaningful string to make it easier to identify your widget, and where it is used.
    - maxLength: `254` · minLength: `1` · example: `"blog.cloudflare.com login form"`
  - `offlabel` (`accounts-turnstile-widget-create.response.200.result.offlabel`; boolean, required) — Do not show any Cloudflare branding on the widget (ENT only).
    - example: `false`
  - `region` (`accounts-turnstile-widget-create.response.200.result.region`; string, required) — Region where this widget can be used. This cannot be changed after creation.
    - one of `"world"`, `"china"` · default: `"world"`
  - `secret` (`accounts-turnstile-widget-create.response.200.result.secret`; string, required) — Secret key for this widget.
    - example: `"0x4AAF00AAAABn0R22HWm098HVBjhdsYUc"`
  - `sitekey` (`accounts-turnstile-widget-create.response.200.result.sitekey`; string, required) — Unique identifier for a Turnstile widget.
    - maxLength: `32` · example: `"0x4AAF00AAAABn0R22HWm-YUc"`
  - `deployed_via` (`accounts-turnstile-widget-create.response.200.result.deployed_via`; string, optional) — Origin that created this widget, recorded at creation time and immutable afterward. Server-derived from the create request; not client-settable. Omitted from the response for widgets created before this field existed.
    - one of `"wrangler"`, `"dashboard"`, `"spin"`, `"api"`, `"unknown"` · example: `"wrangler"`
  - `last_modified_via` (`accounts-turnstile-widget-create.response.200.result.last_modified_via`; string, optional) — Origin of the most recent mutation (create, update, delete, or secret rotation). Server-derived; not client-settable. Omitted for widgets last mutated before this field existed.
    - one of `"wrangler"`, `"dashboard"`, `"spin"`, `"api"`, `"unknown"` · example: `"dashboard"`

### 4XX

Create Turnstile Widget Response Error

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

- `errors` (`accounts-turnstile-widget-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`accounts-turnstile-widget-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`accounts-turnstile-widget-create.response.4XX.result`; object, required, nullable)
- `success` (`accounts-turnstile-widget-create.response.4XX.success`; boolean, required) — Whether the API call was successful
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/turnstile/widgets/methods/create/index.md
