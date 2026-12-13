---
title: "Add a secret to a Worker script"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a secret to a Worker script

Path: API Reference › Workers › Secrets

`PUT /accounts/{account_id}/workers/scripts/{script_name}/secrets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/secrets`

Add a secret to a Worker script by creating a new version with that secret.

When changing more than one secret at a time, prefer the "Patch multiple
script secrets" API instead of changing many secrets individually.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-put-script-secret.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-put-script-secret.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

Every option has:

- `name` (`<option>.name`; string, required) — A JavaScript variable name for the binding.
  - example: `"myBinding"`

One of the following, each adding:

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

Discriminator: `type`

## Example request

```json
{
  "name": "myBinding",
  "text": "My secret.",
  "type": "secret_text"
}
```

## Code samples

### cf CLI

```cf
cf workers secrets update <name> \
    --worker <worker> \
    --type <type>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/secrets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"myBinding","text":"My secret.","type":"secret_text"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const secret = await client.workers.scripts.secrets.update('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'myBinding',
  text: 'My secret.',
  type: 'secret_text',
});

console.log(secret);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
secret = client.workers.scripts.secrets.update(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="myBinding",
    text="My secret.",
    type="secret_text",
)
print(secret)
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
  secret, err := client.Workers.Scripts.Secrets.Update(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptSecretUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: workers.ScriptSecretUpdateParamsBodyWorkersBindingKindSecretText{
        Name: cloudflare.F("myBinding"),
        Text: cloudflare.F("My secret."),
        Type: cloudflare.F(workers.ScriptSecretUpdateParamsBodyWorkersBindingKindSecretTextTypeSecretText),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", secret)
}

```

## Responses

### 200

Put script secret binding success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "name": "myBinding",
    "type": "secret_text"
  }
}
```

- `errors` (`worker-put-script-secret.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-put-script-secret.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-put-script-secret.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-put-script-secret.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-put-script-secret.response.200.errors.source`; object, optional)
    - `pointer` (`worker-put-script-secret.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-put-script-secret.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-put-script-secret.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-put-script-secret.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-put-script-secret.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-put-script-secret.response.200.messages.source`; object, optional)
    - `pointer` (`worker-put-script-secret.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-put-script-secret.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-put-script-secret.response.200.result`; workers\_secret, optional) — A secret value accessible through a binding.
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

### 429

Too many requests are currently modifying the script.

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

- `errors` (`worker-put-script-secret.response.429.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-put-script-secret.response.429.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-put-script-secret.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-put-script-secret.response.429.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Put script secret binding failure.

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

- `errors` (`worker-put-script-secret.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-put-script-secret.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-put-script-secret.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-put-script-secret.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/secrets/methods/update/index.md
