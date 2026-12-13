---
title: "Connect PagerDuty"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Connect PagerDuty

Path: API Reference › Alerting › Destinations › Pagerduty

`GET /accounts/{account_id}/alerting/v3/destinations/pagerduty/connect/{token_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/pagerduty/connect/{token_id}`

Links PagerDuty with the account using the integration token.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-destinations-with-pager-duty-connect-pager-duty-token.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `token_id` (`notification-destinations-with-pager-duty-connect-pager-duty-token.path.token_id`; string, required) — The token integration key
  - maxLength: `32` · example: `"8c71e667571b4f61b94d9e4b12158038"`

## Code samples

### cf CLI

```cf
cf alerting destinations pagerduty link <token-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/pagerduty/connect/$TOKEN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.alerting.destinations.pagerduty.link(
  '8c71e667571b4f61b94d9e4b12158038',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.alerting.destinations.pagerduty.link(
    token_id="8c71e667571b4f61b94d9e4b12158038",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.Alerting.Destinations.Pagerduty.Link(
    context.TODO(),
    "8c71e667571b4f61b94d9e4b12158038",
    alerting.DestinationPagerdutyLinkParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Create a Notification policy response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90afafe4643bbbc4a0ed4fc8415"
  }
}
```

- `errors` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.errors.message`; string, required)
  - `code` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.messages.message`; string, required)
  - `code` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.result`; object, optional)
  - `id` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.200.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`

### 4XX

Create a Notification policy response failure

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

- `errors` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.4XX.result`; object, optional)
  - `id` (`notification-destinations-with-pager-duty-connect-pager-duty-token.response.4XX.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/pagerduty/methods/link/index.md
