---
title: "Create Silences"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Silences

Path: API Reference › Alerting › Silences

`POST /accounts/{account_id}/alerting/v3/silences`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/silences`

Creates a new silence for an account.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-silences-create-silences.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `end_time` (`notification-silences-create-silences.end_time`; string, optional) — When the silence ends.
  - example: `"2022-01-01T00:00:00Z"`
- `policy_id` (`notification-silences-create-silences.policy_id`; string, optional) — The unique identifier of a notification policy
  - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
- `start_time` (`notification-silences-create-silences.start_time`; string, optional) — When the silence starts.
  - example: `"2022-01-01T00:00:00Z"`

## Example request

```json
[
  {
    "end_time": "2022-01-01T00:00:00Z",
    "policy_id": "0da2b59ef118439d8097bdfb215203c9",
    "start_time": "2022-01-01T00:00:00Z"
  }
]
```

## Code samples

### cf CLI

```cf
cf alerting silences create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/silences \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const silence = await client.alerting.silences.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [{}],
});

console.log(silence.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
silence = client.alerting.silences.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{}],
)
print(silence.errors)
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
  silence, err := client.Alerting.Silences.New(context.TODO(), alerting.SilenceNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []alerting.SilenceNewParamsBody{alerting.SilenceNewParamsBody{

    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", silence.Errors)
}

```

## Responses

### 200

Create Silences response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`notification-silences-create-silences.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-silences-create-silences.response.200.errors.message`; string, required)
  - `code` (`notification-silences-create-silences.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-silences-create-silences.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-silences-create-silences.response.200.messages.message`; string, required)
  - `code` (`notification-silences-create-silences.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-silences-create-silences.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Silences response failure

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
  "result": [
    {
      "created_at": "2022-01-01T00:00:00Z",
      "end_time": "2022-01-01T00:00:00Z",
      "id": "f878e90c23f44126ae3cfc399f646977",
      "policy_id": "0da2b59ef118439d8097bdfb215203c9",
      "start_time": "2022-01-01T00:00:00Z",
      "updated_at": "2022-01-01T00:00:00Z"
    }
  ]
}
```

- `errors` (`notification-silences-create-silences.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-silences-create-silences.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-silences-create-silences.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result` (`notification-silences-create-silences.response.4XX.result`; array of object, optional)
  - `created_at` (`notification-silences-create-silences.response.4XX.result.created_at`; string, optional) — When the silence was created.
    - example: `"2022-01-01T00:00:00Z"`
  - `end_time` (`notification-silences-create-silences.response.4XX.result.end_time`; string, optional) — When the silence ends.
    - example: `"2022-01-01T00:00:00Z"`
  - `id` (`notification-silences-create-silences.response.4XX.result.id`; string, optional) — Silence ID
    - maxLength: `32` · example: `"f878e90c23f44126ae3cfc399f646977"`
  - `policy_id` (`notification-silences-create-silences.response.4XX.result.policy_id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `start_time` (`notification-silences-create-silences.response.4XX.result.start_time`; string, optional) — When the silence starts.
    - example: `"2022-01-01T00:00:00Z"`
  - `updated_at` (`notification-silences-create-silences.response.4XX.result.updated_at`; string, optional) — When the silence was modified.
    - example: `"2022-01-01T00:00:00Z"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/silences/methods/create/index.md
