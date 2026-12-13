---
title: "Get Workers for Platforms Script Secret"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workers for Platforms Script Secret

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Secrets

`GET /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/secrets/{secret_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/secrets/{secret_name}`

Get a given secret binding (value omitted) on a script uploaded to a Workers for Platforms dispatch namespace.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Workers Namespace Admin`, `Workers Namespace Editor`, `Workers Namespace Content Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-get-script-secrets.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-get-script-secrets.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-get-script-secrets.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
- `secret_name` (`namespace-worker-get-script-secrets.path.secret_name`; string, required) — A JavaScript variable name for the secret binding.
  - example: `"mySecret"`

## Query parameters

- `url_encoded` (`namespace-worker-get-script-secrets.query.url_encoded`; boolean, optional) — Flag that indicates whether the secret name is URL encoded.
  - example: `true`

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces scripts secrets get <secret-name> \
    --dispatch-namespace <dispatch-namespace> \
    --script-name <script-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/secrets/$SECRET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const secret = await client.workersForPlatforms.dispatch.namespaces.scripts.secrets.get(
  'mySecret',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    dispatch_namespace: 'my-dispatch-namespace',
    script_name: 'this-is_my_script-01',
  },
);

console.log(secret);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
secret = client.workers_for_platforms.dispatch.namespaces.scripts.secrets.get(
    secret_name="mySecret",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
    script_name="this-is_my_script-01",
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
  "github.com/cloudflare/cloudflare-go/workers_for_platforms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  secret, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Secrets.Get(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    "mySecret",
    workers_for_platforms.DispatchNamespaceScriptSecretGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Get script secret (Workers for Platforms).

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

- `errors` (`namespace-worker-get-script-secrets.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-get-script-secrets.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-get-script-secrets.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-get-script-secrets.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-get-script-secrets.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-get-script-secrets.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-get-script-secrets.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-get-script-secrets.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-get-script-secrets.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-get-script-secrets.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-get-script-secrets.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-get-script-secrets.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-get-script-secrets.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-get-script-secrets.response.200.result`; workers\_secret, required) — A secret value accessible through a binding.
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

Get script secret failure (Workers for Platforms).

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

- `errors` (`namespace-worker-get-script-secrets.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-get-script-secrets.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-get-script-secrets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-get-script-secrets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/secrets/methods/get/index.md
