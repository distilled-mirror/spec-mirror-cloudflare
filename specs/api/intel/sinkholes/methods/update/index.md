---
title: "Update a sinkhole"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a sinkhole

Path: API Reference › Intel › Sinkholes

`PUT /accounts/{account_id}/intel/sinkholes/{sinkhole_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/sinkholes/{sinkhole_id}`

Replaces the name or R2 configuration of the specified sinkhole. This is a full replacement. All fields, including r2_secret, must be re-supplied. Omitting r2_secret overwrites the stored value with an empty string.

Accepted token permissions (at least one required): `Intel Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sinkhole-config-update-sinkhole.path.account_id`; string, required) — The unique identifier for the Cloudflare account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sinkhole_id` (`sinkhole-config-update-sinkhole.path.sinkhole_id`; string, required) — The unique identifier for the sinkhole.
  - example: `"93defa6e909e464e8c89a85859f36d3c"`

## Request body

_Required._

- `name` (`sinkhole-config-update-sinkhole.name`; string, required) — The name of the sinkhole.
- `r2_bucket` (`sinkhole-config-update-sinkhole.r2_bucket`; string, optional) — The name of the R2 bucket to store results. Required if you want to store large request bodies in R2.
- `r2_id` (`sinkhole-config-update-sinkhole.r2_id`; string, optional) — The id of the R2 instance. Required if you want to store large request bodies in R2.
- `r2_secret` (`sinkhole-config-update-sinkhole.r2_secret`; string, optional) — The secret key for the R2 API token. Required if you want to store large request bodies in R2.

## Example request

```json
{
  "name": "string",
  "r2_bucket": "string",
  "r2_id": "string",
  "r2_secret": "string"
}
```

## Code samples

### cf CLI

```cf
cf intel sinkholes update <sinkhole-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/sinkholes/$SINKHOLE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const sinkhole = await client.intel.sinkholes.update('93defa6e909e464e8c89a85859f36d3c', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'name',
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
sinkhole = client.intel.sinkholes.update(
    sinkhole_id="93defa6e909e464e8c89a85859f36d3c",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="name",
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
  sinkhole, err := client.Intel.Sinkholes.Update(
    context.TODO(),
    "93defa6e909e464e8c89a85859f36d3c",
    intel.SinkholeUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("name"),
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

- `errors` (`sinkhole-config-update-sinkhole.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-update-sinkhole.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-update-sinkhole.response.200.errors.message`; string, required)
  - `documentation_url` (`sinkhole-config-update-sinkhole.response.200.errors.documentation_url`; string, optional)
  - `source` (`sinkhole-config-update-sinkhole.response.200.errors.source`; object, optional)
    - `pointer` (`sinkhole-config-update-sinkhole.response.200.errors.source.pointer`; string, optional)
- `messages` (`sinkhole-config-update-sinkhole.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-update-sinkhole.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-update-sinkhole.response.200.messages.message`; string, required)
  - `documentation_url` (`sinkhole-config-update-sinkhole.response.200.messages.documentation_url`; string, optional)
  - `source` (`sinkhole-config-update-sinkhole.response.200.messages.source`; object, optional)
    - `pointer` (`sinkhole-config-update-sinkhole.response.200.messages.source.pointer`; string, optional)
- `success` (`sinkhole-config-update-sinkhole.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`sinkhole-config-update-sinkhole.response.200.result`; object, optional)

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

- `errors` (`sinkhole-config-update-sinkhole.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-update-sinkhole.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-update-sinkhole.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-update-sinkhole.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/sinkholes/methods/update/index.md
