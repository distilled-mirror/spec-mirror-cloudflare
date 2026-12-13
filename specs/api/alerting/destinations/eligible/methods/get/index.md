---
title: "Get delivery mechanism eligibility"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get delivery mechanism eligibility

Path: API Reference › Alerting › Destinations › Eligible

`GET /accounts/{account_id}/alerting/v3/destinations/eligible`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/eligible`

Get a list of all delivery mechanism types for which an account is eligible.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf alerting destinations eligible get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/eligible \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const eligible = await client.alerting.destinations.eligible.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(eligible);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
eligible = client.alerting.destinations.eligible.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(eligible)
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
  eligible, err := client.Alerting.Destinations.Eligible.Get(context.TODO(), alerting.DestinationEligibleGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", eligible)
}

```

## Responses

### 200

Get delivery mechanism eligibility response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "email": {
      "eligible": true,
      "ready": true,
      "type": "email"
    }
  }
}
```

- `errors` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.errors.message`; string, required)
  - `code` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.messages.message`; string, required)
  - `code` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.200.result`; map of array\<object\>, optional)
  - example: `{"email":{"eligible":true,"ready":true,"type":"email"}}`

### 4XX

Get delivery mechanism eligibility response failure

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

- `errors` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-mechanism-eligibility-get-delivery-mechanism-eligibility.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/eligible/methods/get/index.md
