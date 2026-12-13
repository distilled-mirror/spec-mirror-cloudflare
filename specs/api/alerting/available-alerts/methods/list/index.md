---
title: "Get Alert Types"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Alert Types

Path: API Reference › Alerting › Available Alerts

`GET /accounts/{account_id}/alerting/v3/available_alerts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/available_alerts`

Gets a list of all alert types for which an account is eligible.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-alert-types-get-alert-types.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf alerting available-alerts list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/available_alerts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const availableAlerts = await client.alerting.availableAlerts.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(availableAlerts);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
available_alerts = client.alerting.available_alerts.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(available_alerts)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/alerting"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  availableAlerts, err := client.Alerting.AvailableAlerts.List(context.TODO(), alerting.AvailableAlertListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", availableAlerts)
}

```

## Responses

### 200

Get Alert Types response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "Origin Monitoring": [
      {
        "description": "High levels of 5xx HTTP errors at your origin.",
        "display_name": "Origin Error Rate Alert",
        "filter_options": [
          {
            "AvailableValues": null,
            "ComparisonOperator": "==",
            "Key": "zones",
            "Range": "1-n"
          },
          {
            "AvailableValues": [
              {
                "Description": "Service-Level Objective of 99.7",
                "ID": "99.7"
              },
              {
                "Description": "Service-Level Objective of 99.8",
                "ID": "99.8"
              }
            ],
            "ComparisonOperator": ">=",
            "Key": "slo",
            "Range": "0-1"
          }
        ],
        "type": "http_alert_origin_error"
      }
    ]
  }
}
```

- `errors` (`notification-alert-types-get-alert-types.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-alert-types-get-alert-types.response.200.errors.message`; string, required)
  - `code` (`notification-alert-types-get-alert-types.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-alert-types-get-alert-types.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-alert-types-get-alert-types.response.200.messages.message`; string, required)
  - `code` (`notification-alert-types-get-alert-types.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-alert-types-get-alert-types.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-alert-types-get-alert-types.response.200.result`; map of array\<object\>, optional)
  - example: `{"Origin Monitoring":[{"description":"High levels of 5xx HTTP errors at your origin.","display_name":"Origin Error Rate Alert","filter_options":[{"AvailableValues":null,"ComparisonOperator":"==","Key":"zones","Range":"1-n"},{"AvailableValues":[{"Description":"Service-Level Objective of 99.7","ID":"99.7"},{"Description":"Service-Level Objective of 99.8","ID":"99.8"}],"ComparisonOperator":">=","Key":"slo","Range":"0-1"}],"type":"http_alert_origin_error"}]}`

### 4XX

Get Alert Types response failure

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
  "success": false
}
```

- `errors` (`notification-alert-types-get-alert-types.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-alert-types-get-alert-types.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-alert-types-get-alert-types.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/available-alerts/methods/list/index.md
