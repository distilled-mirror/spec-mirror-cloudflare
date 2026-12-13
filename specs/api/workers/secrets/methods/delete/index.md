---
title: "Delete Worker script secret"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Worker script secret

Path: API Reference › Workers › Secrets

`DELETE /accounts/{account_id}/workers/scripts/{script_name}/secrets/{secret_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/secrets/{secret_name}`

Remove a secret from a Worker script by creating a new version without that
secret.

When changing more than one secret at a time, prefer the "Patch multiple
script secrets" API instead of changing many secrets individually.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-delete-script-secret.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-delete-script-secret.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
- `secret_name` (`worker-delete-script-secret.path.secret_name`; string, required) — A JavaScript variable name for the secret binding.
  - example: `"mySecret"`

## Query parameters

- `url_encoded` (`worker-delete-script-secret.query.url_encoded`; boolean, optional) — Flag that indicates whether the secret name is URL encoded.
  - example: `true`

## Code samples

### cf CLI

```cf
cf workers secrets delete <secret-name> \
    --worker <worker>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/secrets/$SECRET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const secret = await client.workers.scripts.secrets.delete('mySecret', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  script_name: 'this-is_my_script-01',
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
secret = client.workers.scripts.secrets.delete(
    secret_name="mySecret",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  secret, err := client.Workers.Scripts.Secrets.Delete(
    context.TODO(),
    "this-is_my_script-01",
    "mySecret",
    workers.ScriptSecretDeleteParams{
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

Delete script secret binding.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": null
}
```

- `errors` (`worker-delete-script-secret.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-delete-script-secret.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-delete-script-secret.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-delete-script-secret.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-delete-script-secret.response.200.errors.source`; object, optional)
    - `pointer` (`worker-delete-script-secret.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-delete-script-secret.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-delete-script-secret.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-delete-script-secret.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-delete-script-secret.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-delete-script-secret.response.200.messages.source`; object, optional)
    - `pointer` (`worker-delete-script-secret.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-delete-script-secret.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-delete-script-secret.response.200.result`; object, optional, nullable)
  - one of `null`

### 4XX

Delete script secret failure.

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

- `errors` (`worker-delete-script-secret.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-delete-script-secret.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-delete-script-secret.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-delete-script-secret.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/secrets/methods/delete/index.md
