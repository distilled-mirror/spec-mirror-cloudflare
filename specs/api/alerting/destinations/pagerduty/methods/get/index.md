---
title: "List PagerDuty services"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List PagerDuty services

Path: API Reference › Alerting › Destinations › Pagerduty

`GET /accounts/{account_id}/alerting/v3/destinations/pagerduty`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/pagerduty`

Get a list of all configured PagerDuty services.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-destinations-with-pager-duty-list-pager-duty-services.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf alerting destinations pagerduty get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/pagerduty \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const pagerduty of client.alerting.destinations.pagerduty.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(pagerduty.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.alerting.destinations.pagerduty.get(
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
  "github.com/cloudflare/cloudflare-go/alerting"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Alerting.Destinations.Pagerduty.Get(context.TODO(), alerting.DestinationPagerdutyGetParams{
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

List PagerDuty services response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "id": "f174e90afafe4643bbbc4a0ed4fc8415",
      "name": "My PagerDuty Service"
    }
  ]
}
```

- `errors` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.errors.message`; string, required)
  - `code` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.messages.message`; string, required)
  - `code` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.result`; array of object, optional)
  - `id` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `name` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.200.result.name`; string, optional) — The name of the pagerduty service.
    - example: `"My PagerDuty Service"`

### 4XX

List PagerDuty services response failure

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

- `errors` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-destinations-with-pager-duty-list-pager-duty-services.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/pagerduty/methods/get/index.md
