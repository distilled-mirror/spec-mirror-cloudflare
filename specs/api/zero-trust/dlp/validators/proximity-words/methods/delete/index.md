---
title: "Delete a proximity word validator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a proximity word validator

Path: API Reference › Zero Trust › DLP › Validators › Proximity Words

`DELETE /accounts/{account_id}/dlp/validators/proximity_words/{validator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/proximity_words/{validator_id}`

Deletes a `proximity_words` validator. Fails with `409` while any detection entry is still
attached to it; detach it from those entries first.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-delete-proximity-words-validator.path.account_id`; string, required)
- `validator_id` (`dlp-validators-delete-proximity-words-validator.path.validator_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators proximity-words delete <validator-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/proximity_words/$VALIDATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const proximityWord = await client.zeroTrust.dlp.validators.proximityWords.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(proximityWord);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
proximity_word = client.zero_trust.dlp.validators.proximity_words.delete(
    validator_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(proximity_word)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  proximityWord, err := client.ZeroTrust.DLP.Validators.ProximityWords.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPValidatorProximityWordDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", proximityWord)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_proximity_validator" "example_zero_trust_dlp_proximity_validator" {
  account_id = "account_id"
  name = "HIPAA context words"
  words = [{
    weight = "strong"
    word = "social security number"
  }]
}

# Import an existing cloudflare_zero_trust_dlp_proximity_validator:
# terraform import cloudflare_zero_trust_dlp_proximity_validator.example '<account_id>/<validator_id>'
```

## Responses

### 200

Delete proximity word validator response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-validators-delete-proximity-words-validator.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-delete-proximity-words-validator.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-delete-proximity-words-validator.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-delete-proximity-words-validator.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-delete-proximity-words-validator.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-delete-proximity-words-validator.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-delete-proximity-words-validator.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-delete-proximity-words-validator.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-delete-proximity-words-validator.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-delete-proximity-words-validator.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-delete-proximity-words-validator.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-delete-proximity-words-validator.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-delete-proximity-words-validator.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-delete-proximity-words-validator.response.200.result`; object, optional, nullable)

### 4XX

Delete proximity word validator failure response.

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

- `errors` (`dlp-validators-delete-proximity-words-validator.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-delete-proximity-words-validator.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-delete-proximity-words-validator.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-delete-proximity-words-validator.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/proximity-words/methods/delete/index.md
