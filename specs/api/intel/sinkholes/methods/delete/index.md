---
title: "Delete a sinkhole"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a sinkhole

Path: API Reference › Intel › Sinkholes

`DELETE /accounts/{account_id}/intel/sinkholes/{sinkhole_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/sinkholes/{sinkhole_id}`

Delete the specified sinkhole. The sinkhole must not have any active ingress rules defined. A 409 response code indicates that this condition is not met.

Accepted token permissions (at least one required): `Intel Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sinkhole-config-delete-sinkhole.path.account_id`; string, required) — The unique identifier for the Cloudflare account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sinkhole_id` (`sinkhole-config-delete-sinkhole.path.sinkhole_id`; string, required) — The unique identifier for the sinkhole.
  - example: `"93defa6e909e464e8c89a85859f36d3c"`

## Code samples

### cf CLI

```cf
cf intel sinkholes delete <sinkhole-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/sinkholes/$SINKHOLE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const sinkhole = await client.intel.sinkholes.delete('93defa6e909e464e8c89a85859f36d3c', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(sinkhole);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
sinkhole = client.intel.sinkholes.delete(
    sinkhole_id="93defa6e909e464e8c89a85859f36d3c",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(sinkhole)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  sinkhole, err := client.Intel.Sinkholes.Delete(
    context.TODO(),
    "93defa6e909e464e8c89a85859f36d3c",
    intel.SinkholeDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sinkhole)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`sinkhole-config-delete-sinkhole.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-delete-sinkhole.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-delete-sinkhole.response.200.errors.message`; string, required)
  - `documentation_url` (`sinkhole-config-delete-sinkhole.response.200.errors.documentation_url`; string, optional)
  - `source` (`sinkhole-config-delete-sinkhole.response.200.errors.source`; object, optional)
    - `pointer` (`sinkhole-config-delete-sinkhole.response.200.errors.source.pointer`; string, optional)
- `messages` (`sinkhole-config-delete-sinkhole.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-delete-sinkhole.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-delete-sinkhole.response.200.messages.message`; string, required)
  - `documentation_url` (`sinkhole-config-delete-sinkhole.response.200.messages.documentation_url`; string, optional)
  - `source` (`sinkhole-config-delete-sinkhole.response.200.messages.source`; object, optional)
    - `pointer` (`sinkhole-config-delete-sinkhole.response.200.messages.source.pointer`; string, optional)
- `success` (`sinkhole-config-delete-sinkhole.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`sinkhole-config-delete-sinkhole.response.200.result`; object, optional)

### 409

Conflict -- the sinkhole has active ingress rules that must be deleted first.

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

- `errors` (`sinkhole-config-delete-sinkhole.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-delete-sinkhole.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-delete-sinkhole.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-delete-sinkhole.response.409.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Error response.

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

- `errors` (`sinkhole-config-delete-sinkhole.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-delete-sinkhole.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-delete-sinkhole.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-delete-sinkhole.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/sinkholes/methods/delete/index.md
