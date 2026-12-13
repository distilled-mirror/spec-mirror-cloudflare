---
title: "Restore Zaraz historical configuration by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Restore Zaraz historical configuration by ID

Path: API Reference › Zaraz › History

`PUT /zones/{zone_id}/settings/zaraz/history`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/zaraz/history`

Restores a historical published Zaraz configuration by ID for a zone.

Accepted token permissions (at least one required): `Zaraz Edit`, `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`put-zones-zone_identifier-zaraz-history.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Type: `integer`

- minimum: `1` · example: `12345`

## Example request

```json
12345
```

## Code samples

### cf CLI

```cf
cf zaraz history update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/zaraz/history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '12345'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const configuration = await client.zaraz.history.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: 12345,
});

console.log(configuration.dataLayer);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.zaraz.history.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=12345,
)
print(configuration.data_layer)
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
  configuration, err := client.Zaraz.History.Update(context.TODO(), zaraz.HistoryUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: int64(12345),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.DataLayer)
}

```

## Responses

### 200

Restore Zaraz historical configuration by ID response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "consent": {
      "cookieName": "zaraz-consent",
      "customIntroDisclaimerDismissed": true,
      "enabled": false
    },
    "dataLayer": true,
    "debugKey": "my-debug-key",
    "settings": {
      "autoInjectScript": true,
      "ecommerce": true,
      "initPath": "/i"
    },
    "tools": {
      "aJvt": {
        "actions": {
          "hrnc": {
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
        },
        "component": "facebook-pixel",
        "defaultFields": {
          "testKey": "TEST123456"
        },
        "enabled": true,
        "name": "Facebook Pixel",
        "permissions": [
          "access_client_kv"
        ],
        "settings": {
          "accessToken": "ABcdEFg",
          "ecommerce": true,
          "property": "12345"
        },
        "type": "component"
      },
      "property1": {
        "blockingTriggers": [
          "string"
        ],
        "defaultFields": {
          "property1": "string",
          "property2": "string"
        },
        "defaultPurpose": "string",
        "enabled": true,
        "name": "string",
        "vendorName": "string",
        "vendorPolicyUrl": "string",
        "actions": {
          "property1": {
            "actionType": "string",
            "blockingTriggers": [
              "string"
            ],
            "data": {},
            "firingTriggers": [
              "string"
            ]
          },
          "property2": {
            "actionType": "string",
            "blockingTriggers": [
              "string"
            ],
            "data": {},
            "firingTriggers": [
              "string"
            ]
          }
        },
        "component": "string",
        "neoEvents": [
          {
            "actionType": "string",
            "blockingTriggers": [
              "string"
            ],
            "data": {},
            "firingTriggers": [
              "string"
            ]
          }
        ],
        "permissions": [
          "string"
        ],
        "settings": {
          "property1": "string",
          "property2": "string"
        },
        "type": "component"
      },
      "property2": {
        "blockingTriggers": [
          "string"
        ],
        "defaultFields": {
          "property1": "string",
          "property2": "string"
        },
        "defaultPurpose": "string",
        "enabled": true,
        "name": "string",
        "vendorName": "string",
        "vendorPolicyUrl": "string",
        "actions": {
          "property1": {
            "actionType": "string",
            "blockingTriggers": [
              "string"
            ],
            "data": {},
            "firingTriggers": [
              "string"
            ]
          },
          "property2": {
            "actionType": "string",
            "blockingTriggers": [
              "string"
            ],
            "data": {},
            "firingTriggers": [
              "string"
            ]
          }
        },
        "component": "string",
        "neoEvents": [
          {
            "actionType": "string",
            "blockingTriggers": [
              "string"
            ],
            "data": {},
            "firingTriggers": [
              "string"
            ]
          }
        ],
        "permissions": [
          "string"
        ],
        "settings": {
          "property1": "string",
          "property2": "string"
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
  }
}
```

- `errors` (`put-zones-zone_identifier-zaraz-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`put-zones-zone_identifier-zaraz-history.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`put-zones-zone_identifier-zaraz-history.response.200.errors.message`; string, required)
  - `documentation_url` (`put-zones-zone_identifier-zaraz-history.response.200.errors.documentation_url`; string, optional)
  - `source` (`put-zones-zone_identifier-zaraz-history.response.200.errors.source`; object, optional)
    - `pointer` (`put-zones-zone_identifier-zaraz-history.response.200.errors.source.pointer`; string, optional)
- `messages` (`put-zones-zone_identifier-zaraz-history.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`put-zones-zone_identifier-zaraz-history.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`put-zones-zone_identifier-zaraz-history.response.200.messages.message`; string, required)
  - `documentation_url` (`put-zones-zone_identifier-zaraz-history.response.200.messages.documentation_url`; string, optional)
  - `source` (`put-zones-zone_identifier-zaraz-history.response.200.messages.source`; object, optional)
    - `pointer` (`put-zones-zone_identifier-zaraz-history.response.200.messages.source.pointer`; string, optional)
- `success` (`put-zones-zone_identifier-zaraz-history.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`put-zones-zone_identifier-zaraz-history.response.200.result`; object, required) — Zaraz configuration.
  - example: `{"consent":{"cookieName":"zaraz-consent","customIntroDisclaimerDismissed":true,"enabled":false},"dataLayer":true,"debugKey":"my-debug-key","settings":{"autoInjectScript":true,"ecommerce":true,"initPath":"/i"},"tools":{"aJvt":{"actions":{"hrnc":{"actionType":"pageview","blockingTriggers":[],"data":{"__zaraz_setting_name":"Page view","ev":"PageView"},"firingTriggers":["Pageview"]}},"component":"facebook-pixel","defaultFields":{"testKey":"TEST123456"},"enabled":true,"name":"Facebook Pixel","permissions":["access_client_kv"],"settings":{"accessToken":"ABcdEFg","ecommerce":true,"property":"12345"},"type":"component"}},"triggers":{"ktBn":{"Pageview":{"clientRules":[],"description":"All page loads","excludeRules":[],"loadRules":[{"match":"{{ client.__zarazTrack }}","op":"EQUALS","value":"Pageview"}],"name":"Pageview","system":"pageload"}}},"variables":{"Autd":{"name":"ip","type":"string","value":"{{ system.device.ip }}"}},"zarazVersion":43}`
  - `dataLayer` (`put-zones-zone_identifier-zaraz-history.response.200.result.dataLayer`; boolean, required) — Data layer compatibility mode enabled.
  - `debugKey` (`put-zones-zone_identifier-zaraz-history.response.200.result.debugKey`; string, required) — The key for Zaraz debug mode.
  - `settings` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings`; object, required) — General Zaraz settings.
    - `autoInjectScript` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.autoInjectScript`; boolean, required) — Automatic injection of Zaraz scripts enabled.
    - `botScoreThreshold` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.botScoreThreshold`; integer, optional) — Minimum bot score required to load Zaraz.
      - format: `int64`
    - `contextEnricher` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.contextEnricher`; object, optional) — Details of the worker that receives and edits Zaraz Context object.
      - `escapedWorkerName` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.contextEnricher.escapedWorkerName`; string, required)
      - `workerTag` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.contextEnricher.workerTag`; string, required)
    - `cookieDomain` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.cookieDomain`; string, optional) — The domain Zaraz will use for writing and reading its cookies.
    - `ecommerce` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.ecommerce`; boolean, optional) — Ecommerce API enabled.
    - `eventsApiPath` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.eventsApiPath`; string, optional) — Custom endpoint for server-side track events.
    - `hideExternalReferer` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.hideExternalReferer`; boolean, optional) — Hiding external referrer URL enabled.
    - `hideIPAddress` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.hideIPAddress`; boolean, optional) — Trimming IP address enabled.
    - `hideQueryParams` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.hideQueryParams`; boolean, optional) — Removing URL query params enabled.
    - `hideUserAgent` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.hideUserAgent`; boolean, optional) — Removing sensitive data from User Agent string enabled.
    - `initPath` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.initPath`; string, optional) — Custom endpoint for Zaraz init script.
    - `injectIframes` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.injectIframes`; boolean, optional) — Injection of Zaraz scripts into iframes enabled.
    - `mcRootPath` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.mcRootPath`; string, optional) — Custom path for Managed Components server functionalities.
    - `scriptPath` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.scriptPath`; string, optional) — Custom endpoint for Zaraz main script.
    - `trackPath` (`put-zones-zone_identifier-zaraz-history.response.200.result.settings.trackPath`; string, optional) — Custom endpoint for Zaraz tracking requests.
  - `triggers` (`put-zones-zone_identifier-zaraz-history.response.200.result.triggers`; map of object, required) — Triggers set up under Zaraz configuration, where key is the trigger alpha-numeric ID and value is the trigger configuration.
  - `variables` (`put-zones-zone_identifier-zaraz-history.response.200.result.variables`; map of any of, required) — Variables set up under Zaraz configuration, where key is the variable alpha-numeric ID and value is the variable configuration. Values of variables of type secret are not included.
  - `zarazVersion` (`put-zones-zone_identifier-zaraz-history.response.200.result.zarazVersion`; integer, required) — Zaraz internal version of the config.
  - `tools` (`put-zones-zone_identifier-zaraz-history.response.200.result.tools`; map of any of, required) — Tools set up under Zaraz configuration, where key is the alpha-numeric tool ID and value is the tool configuration object.
  - `analytics` (`put-zones-zone_identifier-zaraz-history.response.200.result.analytics`; object, optional) — Cloudflare Monitoring settings.
    - `defaultPurpose` (`put-zones-zone_identifier-zaraz-history.response.200.result.analytics.defaultPurpose`; string, optional) — Consent purpose assigned to Monitoring.
    - `enabled` (`put-zones-zone_identifier-zaraz-history.response.200.result.analytics.enabled`; boolean, optional) — Whether Advanced Monitoring reports are enabled.
    - `sessionExpTime` (`put-zones-zone_identifier-zaraz-history.response.200.result.analytics.sessionExpTime`; integer, optional) — Session expiration time (seconds).
      - maximum: `86400` · minimum: `60`
  - `consent` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent`; object, optional) — Consent management configuration.
    - `enabled` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.enabled`; boolean, required)
    - `buttonTextTranslations` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.buttonTextTranslations`; object, optional)
      - `accept_all` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.buttonTextTranslations.accept_all`; map of string, required) — Object where keys are language codes.
      - `confirm_my_choices` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.buttonTextTranslations.confirm_my_choices`; map of string, required) — Object where keys are language codes.
      - `reject_all` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.buttonTextTranslations.reject_all`; map of string, required) — Object where keys are language codes.
    - `companyEmail` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.companyEmail`; string, optional)
    - `companyName` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.companyName`; string, optional)
    - `companyStreetAddress` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.companyStreetAddress`; string, optional)
    - `consentModalIntroHTML` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.consentModalIntroHTML`; string, optional)
    - `consentModalIntroHTMLWithTranslations` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.consentModalIntroHTMLWithTranslations`; map of string, optional) — Object where keys are language codes.
    - `cookieName` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.cookieName`; string, optional)
    - `customCSS` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.customCSS`; string, optional)
    - `customIntroDisclaimerDismissed` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.customIntroDisclaimerDismissed`; boolean, optional)
    - `defaultLanguage` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.defaultLanguage`; string, optional)
    - `hideModal` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.hideModal`; boolean, optional)
    - `purposes` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.purposes`; map of object, optional) — Object where keys are purpose alpha-numeric IDs.
    - `purposesWithTranslations` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.purposesWithTranslations`; map of object, optional) — Object where keys are purpose alpha-numeric IDs.
    - `tcfCompliant` (`put-zones-zone_identifier-zaraz-history.response.200.result.consent.tcfCompliant`; boolean, optional)
  - `historyChange` (`put-zones-zone_identifier-zaraz-history.response.200.result.historyChange`; boolean, optional) — Single Page Application support enabled.

### 4XX

Restore Zaraz historical configuration by ID failure.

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

- `errors` (`put-zones-zone_identifier-zaraz-history.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`put-zones-zone_identifier-zaraz-history.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`put-zones-zone_identifier-zaraz-history.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`put-zones-zone_identifier-zaraz-history.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zaraz/history/methods/update/index.md
