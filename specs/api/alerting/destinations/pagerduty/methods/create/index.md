---
title: "Create PagerDuty integration token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create PagerDuty integration token

Path: API Reference › Alerting › Destinations › Pagerduty

`POST /accounts/{account_id}/alerting/v3/destinations/pagerduty/connect`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/pagerduty/connect`

Creates a new token for integrating with PagerDuty.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-destinations-with-pager-duty-connect-pager-duty.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf alerting destinations pagerduty create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/pagerduty/connect \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pagerduty = await client.alerting.destinations.pagerduty.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(pagerduty.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
pagerduty = client.alerting.destinations.pagerduty.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(pagerduty.id)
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
  pagerduty, err := client.Alerting.Destinations.Pagerduty.New(context.TODO(), alerting.DestinationPagerdutyNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pagerduty.ID)
}

```

## Responses

### 201

Token for PagerDuty integration

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "a313ba7d3e464c0ea40808fafbc3816a"
  }
}
```

- `errors` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.errors.message`; string, required)
  - `code` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.messages.message`; string, required)
  - `code` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.result`; object, optional)
  - `id` (`notification-destinations-with-pager-duty-connect-pager-duty.response.201.result.id`; string, optional) — token in form of UUID
    - maxLength: `32` · example: `"a313ba7d3e464c0ea40808fafbc3816a"`

### 4XX

Create a token for PagerDuty integration failure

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
  "success": false,
  "result": {
    "id": "f174e90afafe4643bbbc4a0ed4fc8415"
  }
}
```

- `errors` (`notification-destinations-with-pager-duty-connect-pager-duty.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-destinations-with-pager-duty-connect-pager-duty.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-destinations-with-pager-duty-connect-pager-duty.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result` (`notification-destinations-with-pager-duty-connect-pager-duty.response.4XX.result`; object, optional)
  - `id` (`notification-destinations-with-pager-duty-connect-pager-duty.response.4XX.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/pagerduty/methods/create/index.md
