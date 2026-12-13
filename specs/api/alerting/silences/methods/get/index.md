---
title: "Get Silence"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Silence

Path: API Reference › Alerting › Silences

`GET /accounts/{account_id}/alerting/v3/silences/{silence_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/silences/{silence_id}`

Gets a specific silence for an account.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-silences-get-silence.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `silence_id` (`notification-silences-get-silence.path.silence_id`; string, required) — Silence ID
  - maxLength: `32` · example: `"f878e90c23f44126ae3cfc399f646977"`

## Code samples

### cf CLI

```cf
cf alerting silences get <silence-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/silences/$SILENCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const silence = await client.alerting.silences.get('f878e90c23f44126ae3cfc399f646977', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(silence.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
silence = client.alerting.silences.get(
    silence_id="f878e90c23f44126ae3cfc399f646977",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(silence.id)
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
  silence, err := client.Alerting.Silences.Get(
    context.TODO(),
    "f878e90c23f44126ae3cfc399f646977",
    alerting.SilenceGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", silence.ID)
}

```

## Responses

### 200

Get Silence response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2022-01-01T00:00:00Z",
    "end_time": "2022-01-01T00:00:00Z",
    "id": "f878e90c23f44126ae3cfc399f646977",
    "policy_id": "0da2b59ef118439d8097bdfb215203c9",
    "start_time": "2022-01-01T00:00:00Z",
    "updated_at": "2022-01-01T00:00:00Z"
  }
}
```

- `errors` (`notification-silences-get-silence.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-silences-get-silence.response.200.errors.message`; string, required)
  - `code` (`notification-silences-get-silence.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-silences-get-silence.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-silences-get-silence.response.200.messages.message`; string, required)
  - `code` (`notification-silences-get-silence.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-silences-get-silence.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-silences-get-silence.response.200.result`; object, optional)
  - `created_at` (`notification-silences-get-silence.response.200.result.created_at`; string, optional) — When the silence was created.
    - example: `"2022-01-01T00:00:00Z"`
  - `end_time` (`notification-silences-get-silence.response.200.result.end_time`; string, optional) — When the silence ends.
    - example: `"2022-01-01T00:00:00Z"`
  - `id` (`notification-silences-get-silence.response.200.result.id`; string, optional) — Silence ID
    - maxLength: `32` · example: `"f878e90c23f44126ae3cfc399f646977"`
  - `policy_id` (`notification-silences-get-silence.response.200.result.policy_id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `start_time` (`notification-silences-get-silence.response.200.result.start_time`; string, optional) — When the silence starts.
    - example: `"2022-01-01T00:00:00Z"`
  - `updated_at` (`notification-silences-get-silence.response.200.result.updated_at`; string, optional) — When the silence was modified.
    - example: `"2022-01-01T00:00:00Z"`

### 4XX

Get Silence response failure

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
    "created_at": "2022-01-01T00:00:00Z",
    "end_time": "2022-01-01T00:00:00Z",
    "id": "f878e90c23f44126ae3cfc399f646977",
    "policy_id": "0da2b59ef118439d8097bdfb215203c9",
    "start_time": "2022-01-01T00:00:00Z",
    "updated_at": "2022-01-01T00:00:00Z"
  }
}
```

- `errors` (`notification-silences-get-silence.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-silences-get-silence.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-silences-get-silence.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result` (`notification-silences-get-silence.response.4XX.result`; object, optional)
  - `created_at` (`notification-silences-get-silence.response.4XX.result.created_at`; string, optional) — When the silence was created.
    - example: `"2022-01-01T00:00:00Z"`
  - `end_time` (`notification-silences-get-silence.response.4XX.result.end_time`; string, optional) — When the silence ends.
    - example: `"2022-01-01T00:00:00Z"`
  - `id` (`notification-silences-get-silence.response.4XX.result.id`; string, optional) — Silence ID
    - maxLength: `32` · example: `"f878e90c23f44126ae3cfc399f646977"`
  - `policy_id` (`notification-silences-get-silence.response.4XX.result.policy_id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `start_time` (`notification-silences-get-silence.response.4XX.result.start_time`; string, optional) — When the silence starts.
    - example: `"2022-01-01T00:00:00Z"`
  - `updated_at` (`notification-silences-get-silence.response.4XX.result.updated_at`; string, optional) — When the silence was modified.
    - example: `"2022-01-01T00:00:00Z"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/silences/methods/get/index.md
