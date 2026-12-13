---
title: "Get ownership challenge"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get ownership challenge

Path: API Reference › Logpush › Account Ownership

`POST /{account_or_zone}/{account_or_zone_id}/logpush/ownership`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logpush/ownership`

Gets a new ownership challenge sent to your destination.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`post-accounts-account_id-logpush-ownership.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`post-accounts-account_id-logpush-ownership.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `destination_conf` (`post-accounts-account_id-logpush-ownership.destination_conf`; string, required) — Uniquely identifies a resource (such as an s3 bucket) where data. will be pushed. Additional configuration parameters supported by the destination may be included.
  - format: `uri` · maxLength: `4096` · example: `"s3://mybucket/logs?region=us-west-2"`

## Example request

```json
{
  "destination_conf": "s3://mybucket/logs?region=us-west-2"
}
```

## Code samples

### cf CLI

```cf
cf logpush account-ownership create \
    --destination-conf <destination-conf>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logpush/ownership \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destination_conf":"s3://mybucket/logs?region=us-west-2"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ownership = await client.logpush.ownership.create({
  destination_conf: 's3://mybucket/logs?region=us-west-2',
  account_id: 'account_id',
});

console.log(ownership.valid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ownership = client.logpush.ownership.create(
    destination_conf="s3://mybucket/logs?region=us-west-2",
    account_id="account_id",
)
print(ownership.valid)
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
  ownership, err := client.Logpush.Ownership.New(context.TODO(), logpush.OwnershipNewParams{
    DestinationConf: cloudflare.F("s3://mybucket/logs?region=us-west-2"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ownership.Valid)
}

```

### Terraform

```terraform
resource "cloudflare_logpush_ownership_challenge" "example_logpush_ownership_challenge" {
  destination_conf = "s3://mybucket/logs?region=us-west-2"
  zone_id = "zone_id"
}
```

## Responses

### 200

Get ownership challenge response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "filename": "logs/challenge-filename.txt",
    "message": "",
    "valid": true
  }
}
```

- `errors` (`post-accounts-account_id-logpush-ownership.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-ownership.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-ownership.response.200.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-ownership.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-ownership.response.200.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-ownership.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logpush-ownership.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-ownership.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-ownership.response.200.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-ownership.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-ownership.response.200.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-ownership.response.200.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logpush-ownership.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logpush-ownership.response.200.result`; object, optional, nullable)
  - `filename` (`post-accounts-account_id-logpush-ownership.response.200.result.filename`; string, optional)
    - example: `"logs/challenge-filename.txt"`
  - `message` (`post-accounts-account_id-logpush-ownership.response.200.result.message`; string, optional)
    - example: `""`
  - `valid` (`post-accounts-account_id-logpush-ownership.response.200.result.valid`; boolean, optional)
    - example: `true`

### 4XX

Get ownership challenge response failure.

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

- `errors` (`post-accounts-account_id-logpush-ownership.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logpush-ownership.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logpush-ownership.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logpush-ownership.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/account-ownership/methods/create/index.md
