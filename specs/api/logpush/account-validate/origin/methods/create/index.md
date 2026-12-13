---
title: "Validate origin"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate origin

Path: API Reference › Logpush › Account Validate › Origin

`POST /{account_or_zone}/{account_or_zone_id}/logpush/validate/origin`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logpush/validate/origin`

Validates logpull origin with logpull_options.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`post-accounts-account_id-logpush-validate-origin.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`post-accounts-account_id-logpush-validate-origin.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `logpull_options` (`post-accounts-account_id-logpush-validate-origin.logpull_options`; string, required, nullable, deprecated) — This field is deprecated. Use `output_options` instead. Configuration string. It specifies things like requested fields and timestamp formats. If migrating from the logpull api, copy the url (full url or just the query string) of your call here, and logpush will keep on making this call for you, setting start and end times appropriately.
  - format: `uri-reference` · maxLength: `4096` · example: `"fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"`

## Example request

```json
{
  "logpull_options": "fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"
}
```

## Code samples

### cf CLI

```cf
cf logpush account-validate origin create \
    --logpull-options <logpull-options>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logpush/validate/origin \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"logpull_options":"fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.logpush.validate.origin({
  logpull_options: 'fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339',
  account_id: 'account_id',
});

console.log(response.valid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.logpush.validate.origin(
    logpull_options="fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339",
    account_id="account_id",
)
print(response.valid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Logpush.Validate.Origin(context.TODO(), logpush.ValidateOriginParams{
    LogpullOptions: cloudflare.F("fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Valid)
}

```

## Responses

### 200

Validate origin response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "message": "",
    "valid": true
  }
}
```

- `errors` (`post-accounts-account_id-logpush-validate-origin.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-validate-origin.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-validate-origin.response.200.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-validate-origin.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-validate-origin.response.200.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-validate-origin.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logpush-validate-origin.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-validate-origin.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-validate-origin.response.200.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-validate-origin.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-validate-origin.response.200.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-validate-origin.response.200.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logpush-validate-origin.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logpush-validate-origin.response.200.result`; object, optional, nullable)
  - `message` (`post-accounts-account_id-logpush-validate-origin.response.200.result.message`; string, optional)
    - example: `""`
  - `valid` (`post-accounts-account_id-logpush-validate-origin.response.200.result.valid`; boolean, optional)
    - example: `true`

### 4XX

Validate origin response failure.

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

- `errors` (`post-accounts-account_id-logpush-validate-origin.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logpush-validate-origin.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logpush-validate-origin.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logpush-validate-origin.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/account-validate/origin/methods/create/index.md
