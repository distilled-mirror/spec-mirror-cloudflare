---
title: "Validate ownership challenge"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate ownership challenge

Path: API Reference › Logpush › Account Ownership › Validate

`POST /{account_or_zone}/{account_or_zone_id}/logpush/ownership/validate`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logpush/ownership/validate`

Validates ownership challenge of the destination.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`post-accounts-account_id-logpush-ownership-validate.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`post-accounts-account_id-logpush-ownership-validate.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `destination_conf` (`post-accounts-account_id-logpush-ownership-validate.destination_conf`; string, required) — Uniquely identifies a resource (such as an s3 bucket) where data. will be pushed. Additional configuration parameters supported by the destination may be included.
  - format: `uri` · maxLength: `4096` · example: `"s3://mybucket/logs?region=us-west-2"`
- `ownership_challenge` (`post-accounts-account_id-logpush-ownership-validate.ownership_challenge`; string, required) — Ownership challenge token to prove destination ownership.
  - maxLength: `4096` · pattern: `^[a-zA-Z0-9/\+\._-]*$` · example: `"00000000000000000000"`

## Example request

```json
{
  "destination_conf": "s3://mybucket/logs?region=us-west-2",
  "ownership_challenge": "00000000000000000000"
}
```

## Code samples

### cf CLI

```cf
cf logpush account-ownership validate create \
    --destination-conf <destination-conf> \
    --ownership-challenge <ownership-challenge>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logpush/ownership/validate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destination_conf":"s3://mybucket/logs?region=us-west-2","ownership_challenge":"00000000000000000000"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ownershipValidation = await client.logpush.ownership.validate({
  destination_conf: 's3://mybucket/logs?region=us-west-2',
  ownership_challenge: '00000000000000000000',
  account_id: 'account_id',
});

console.log(ownershipValidation.valid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ownership_validation = client.logpush.ownership.validate(
    destination_conf="s3://mybucket/logs?region=us-west-2",
    ownership_challenge="00000000000000000000",
    account_id="account_id",
)
print(ownership_validation.valid)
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
  ownershipValidation, err := client.Logpush.Ownership.Validate(context.TODO(), logpush.OwnershipValidateParams{
    DestinationConf: cloudflare.F("s3://mybucket/logs?region=us-west-2"),
    OwnershipChallenge: cloudflare.F("00000000000000000000"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ownershipValidation.Valid)
}

```

## Responses

### 200

Validate ownership challenge response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "valid": true
  }
}
```

- `errors` (`post-accounts-account_id-logpush-ownership-validate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-ownership-validate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-ownership-validate.response.200.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-ownership-validate.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-ownership-validate.response.200.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-ownership-validate.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logpush-ownership-validate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-ownership-validate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-ownership-validate.response.200.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-ownership-validate.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-ownership-validate.response.200.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-ownership-validate.response.200.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logpush-ownership-validate.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logpush-ownership-validate.response.200.result`; object, optional, nullable)
  - `valid` (`post-accounts-account_id-logpush-ownership-validate.response.200.result.valid`; boolean, optional)
    - example: `true`

### 4XX

Validate ownership challenge response failure.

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

- `errors` (`post-accounts-account_id-logpush-ownership-validate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logpush-ownership-validate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logpush-ownership-validate.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logpush-ownership-validate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/account-ownership/validate/methods/create/index.md
