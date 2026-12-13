---
title: "List secrets bound to a Worker script"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List secrets bound to a Worker script

Path: API Reference › Workers › Secrets

`GET /accounts/{account_id}/workers/scripts/{script_name}/secrets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/secrets`

List the names of secrets bound to a Worker script.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-list-script-secrets.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-list-script-secrets.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Code samples

### cf CLI

```cf
cf workers secrets list \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/secrets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const secretListResponse of client.workers.scripts.secrets.list('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(secretListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workers.scripts.secrets.list(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Workers.Scripts.Secrets.List(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptSecretListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List script secrets.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "name": "myBinding",
      "type": "secret_text"
    }
  ]
}
```

- `errors` (`worker-list-script-secrets.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-list-script-secrets.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-list-script-secrets.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-list-script-secrets.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-list-script-secrets.response.200.errors.source`; object, optional)
    - `pointer` (`worker-list-script-secrets.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-list-script-secrets.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-list-script-secrets.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-list-script-secrets.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-list-script-secrets.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-list-script-secrets.response.200.messages.source`; object, optional)
    - `pointer` (`worker-list-script-secrets.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-list-script-secrets.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-list-script-secrets.response.200.result`; array of workers\_secret, optional)
  - every option has:
    - `name` (`<option>.name`; string, required) — A JavaScript variable name for the binding.
      - example: `"myBinding"`
  - one of the following, each adding:
    - `workers_binding_kind_secret_key` (`secret_key`)
      - `algorithm` (`workers_binding_kind_secret_key.algorithm`; object, required) — Algorithm-specific key parameters. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#algorithm).
      - `format` (`workers_binding_kind_secret_key.format`; string, required) — Data format of the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#format).
        - one of `"raw"`, `"pkcs8"`, `"spki"`, `"jwk"` · example: `"raw"`
      - `type` (`workers_binding_kind_secret_key.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secret_key"`
      - `usages` (`workers_binding_kind_secret_key.usages`; array of string, required) — Allowed operations with the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#keyUsages).
        - one of `"encrypt"`, `"decrypt"`, `"sign"`, `"verify"`, `"deriveKey"`, `"deriveBits"`, `"wrapKey"`, `"unwrapKey"` · example: `["encrypt","decrypt"]`
      - `key_base64` (`workers_binding_kind_secret_key.key_base64`; string, optional) — Base64-encoded key data. Required if `format` is "raw", "pkcs8", or "spki".
      - `key_jwk` (`workers_binding_kind_secret_key.key_jwk`; object, optional) — Key data in [JSON Web Key](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#json_web_key) format. Required if `format` is "jwk".
    - `workers_binding_kind_secret_text` (`secret_text`)
      - `text` (`workers_binding_kind_secret_text.text`; string, required) — The secret value to use.
        - example: `"My secret."`
      - `type` (`workers_binding_kind_secret_text.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secret_text"`
  - discriminator: `type`

### 4XX

List script secrets failure.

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

- `errors` (`worker-list-script-secrets.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-list-script-secrets.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-list-script-secrets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-list-script-secrets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/secrets/methods/list/index.md
