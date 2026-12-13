---
title: "Get Zaraz historical configurations by ID(s)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Zaraz historical configurations by ID(s)

Path: API Reference › Zaraz › History › Configs

`GET /zones/{zone_id}/settings/zaraz/history/configs`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/zaraz/history/configs`

Gets a history of published Zaraz configurations by ID(s) for a zone.

Accepted token permissions (at least one required): `Zaraz Edit`, `Zaraz Read`, `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`get-zones-zone_identifier-zaraz-config-history.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `ids` (`get-zones-zone_identifier-zaraz-config-history.query.ids`; array of integer, required) — Comma separated list of Zaraz configuration IDs.
  - example: `[12345,23456]`

## Code samples

### cf CLI

```cf
cf zaraz history configs get \
    --ids <ids>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/zaraz/history/configs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "ids=$IDS"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.zaraz.history.configs.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  ids: [0],
});

console.log(config);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
config = client.zaraz.history.configs.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    ids=[0],
)
print(config)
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
  config, err := client.Zaraz.History.Configs.Get(context.TODO(), zaraz.HistoryConfigGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    IDs: cloudflare.F([]int64{int64(0)}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config)
}

```

## Responses

### 200

Get Zaraz historical configurations by ID(s) response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "12345": {
      "config": {
        "consent": {
          "cookieName": "zaraz-consent",
          "customIntroDisclaimerDismissed": true,
          "enabled": false
        },
        "dataLayer": true,
        "debugKey": "my-debug-key",
        "settings": {
          "autoInjectScript": true
        },
        "tools": {
          "aJvt": {
            "component": "facebook-pixel",
            "defaultFields": {
              "testKey": "TEST123456"
            },
            "enabled": true,
            "name": "Facebook Pixel",
            "neoEvents": [
              {
                "actionType": "pageview",
                "blockingTriggers": [],
                "data": {
                  "__zaraz_setting_name": "Page view",
                  "ev": "PageView"
                },
                "firingTriggers": [
                  "Pageview"
                ]
              }
            ],
            "permissions": [
              "access_client_kv"
            ],
            "settings": {
              "accessToken": "ABcdEFg",
              "ecommerce": true,
              "property": "12345"
            },
            "type": "component"
          }
        },
        "triggers": {
          "ktBn": {
            "Pageview": {
              "clientRules": [],
              "description": "All page loads",
              "excludeRules": [],
              "loadRules": [
                {
                  "match": "{{ client.__zarazTrack }}",
                  "op": "EQUALS",
                  "value": "Pageview"
                }
              ],
              "name": "Pageview",
              "system": "pageload"
            }
          }
        },
        "variables": {
          "Autd": {
            "name": "ip",
            "type": "string",
            "value": "{{ system.device.ip }}"
          }
        },
        "zarazVersion": 43
      },
      "createdAt": "2023-02-23T05:05:55.155273Z",
      "id": 12345,
      "updatedAt": "2023-02-23T05:05:55.155273Z",
      "userId": "278d0d0g123cd8e49d45ea64f12faa37"
    },
    "23456": null
  }
}
```

- `errors` (`get-zones-zone_identifier-zaraz-config-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_identifier-zaraz-config-history.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_identifier-zaraz-config-history.response.200.errors.message`; string, required)
  - `documentation_url` (`get-zones-zone_identifier-zaraz-config-history.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-zones-zone_identifier-zaraz-config-history.response.200.errors.source`; object, optional)
    - `pointer` (`get-zones-zone_identifier-zaraz-config-history.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-zones-zone_identifier-zaraz-config-history.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_identifier-zaraz-config-history.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_identifier-zaraz-config-history.response.200.messages.message`; string, required)
  - `documentation_url` (`get-zones-zone_identifier-zaraz-config-history.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-zones-zone_identifier-zaraz-config-history.response.200.messages.source`; object, optional)
    - `pointer` (`get-zones-zone_identifier-zaraz-config-history.response.200.messages.source.pointer`; string, optional)
- `success` (`get-zones-zone_identifier-zaraz-config-history.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`get-zones-zone_identifier-zaraz-config-history.response.200.result`; map of object, required) — Object where keys are numeric configuration IDs.
  - example: `{"12345":{"config":{"consent":{"cookieName":"zaraz-consent","customIntroDisclaimerDismissed":true,"enabled":false},"dataLayer":true,"debugKey":"my-debug-key","settings":{"autoInjectScript":true},"tools":{"aJvt":{"component":"facebook-pixel","defaultFields":{"testKey":"TEST123456"},"enabled":true,"name":"Facebook Pixel","neoEvents":[{"actionType":"pageview","blockingTriggers":[],"data":{"__zaraz_setting_name":"Page view","ev":"PageView"},"firingTriggers":["Pageview"]}],"permissions":["access_client_kv"],"settings":{"accessToken":"ABcdEFg","ecommerce":true,"property":"12345"},"type":"component"}},"triggers":{"ktBn":{"Pageview":{"clientRules":[],"description":"All page loads","excludeRules":[],"loadRules":[{"match":"{{ client.__zarazTrack }}","op":"EQUALS","value":"Pageview"}],"name":"Pageview","system":"pageload"}}},"variables":{"Autd":{"name":"ip","type":"string","value":"{{ system.device.ip }}"}},"zarazVersion":43},"createdAt":"2023-02-23T05:05:55.155273Z","id":12345,"updatedAt":"2023-02-23T05:05:55.155273Z","userId":"278d0d0g123cd8e49d45ea64f12faa37"},"23456":null}`

### 4XX

Get Zaraz historical configurations by ID(s) failure.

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

- `errors` (`get-zones-zone_identifier-zaraz-config-history.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_identifier-zaraz-config-history.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_identifier-zaraz-config-history.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_identifier-zaraz-config-history.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zaraz/history/configs/methods/get/index.md
