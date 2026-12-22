---
title: "Create a new sinkhole for your account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new sinkhole for your account

Path: API Reference › Intel › Sinkholes

`POST /accounts/{account_id}/intel/sinkholes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/sinkholes`

Create a new sinkhole. Logs of large request bodies will be truncated, but the full request body can be recorded in R2. If you wish to record large request bodies in R2, include the R2 key ID, key secret, and bucket name in the request body.

Accepted token permissions (at least one required): `Intel Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sinkhole-config-create-sinkhole.path.account_id`; string, required) — The unique identifier for the Cloudflare account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`sinkhole-config-create-sinkhole.name`; string, required) — The name of the sinkhole.
- `r2_bucket` (`sinkhole-config-create-sinkhole.r2_bucket`; string, optional) — The name of the R2 bucket to store results. Required if you want to store large request bodies in R2.
- `r2_id` (`sinkhole-config-create-sinkhole.r2_id`; string, optional) — The id of the R2 instance. Required if you want to store large request bodies in R2.
- `r2_secret` (`sinkhole-config-create-sinkhole.r2_secret`; string, optional) — The secret key for the R2 API token. Required if you want to store large request bodies in R2.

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
cf intel sinkholes create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/sinkholes \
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

const sinkhole = await client.intel.sinkholes.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'name',
});

console.log(sinkhole.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
sinkhole = client.intel.sinkholes.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="name",
)
print(sinkhole.id)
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
  sinkhole, err := client.Intel.Sinkholes.New(context.TODO(), intel.SinkholeNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sinkhole.ID)
}

```

## Responses

### 201

Sinkhole created.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_tag": "233f45e61fd1f7e21e1e154ede4q2859",
    "created_on": "2023-05-12T12:21:56.777653Z",
    "id": "93defa6e909e464e8c89a85859f36d3c",
    "modified_on": "2023-06-18T03:13:34.123321Z",
    "name": "my_sinkhole",
    "r2_bucket": "my_bucket",
    "r2_id": "example_r2_id"
  }
}
```

Headers:

- `Location` (`sinkhole-config-create-sinkhole.response.201.header.Location`; string, optional) — URI of the created sinkhole.

Body:

- `errors` (`sinkhole-config-create-sinkhole.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-create-sinkhole.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-create-sinkhole.response.201.errors.message`; string, required)
  - `documentation_url` (`sinkhole-config-create-sinkhole.response.201.errors.documentation_url`; string, optional)
  - `source` (`sinkhole-config-create-sinkhole.response.201.errors.source`; object, optional)
    - `pointer` (`sinkhole-config-create-sinkhole.response.201.errors.source.pointer`; string, optional)
- `messages` (`sinkhole-config-create-sinkhole.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-create-sinkhole.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-create-sinkhole.response.201.messages.message`; string, required)
  - `documentation_url` (`sinkhole-config-create-sinkhole.response.201.messages.documentation_url`; string, optional)
  - `source` (`sinkhole-config-create-sinkhole.response.201.messages.source`; object, optional)
    - `pointer` (`sinkhole-config-create-sinkhole.response.201.messages.source.pointer`; string, optional)
- `success` (`sinkhole-config-create-sinkhole.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`sinkhole-config-create-sinkhole.response.201.result`; object, optional)
  - example: `{"account_tag":"233f45e61fd1f7e21e1e154ede4q2859","created_on":"2023-05-12T12:21:56.777653Z","id":"93defa6e909e464e8c89a85859f36d3c","modified_on":"2023-06-18T03:13:34.123321Z","name":"my_sinkhole","r2_bucket":"my_bucket","r2_id":"example_r2_id"}`
  - `account_tag` (`sinkhole-config-create-sinkhole.response.201.result.account_tag`; string, optional) — The account tag that owns this sinkhole.
  - `created_on` (`sinkhole-config-create-sinkhole.response.201.result.created_on`; string, optional) — The date and time when the sinkhole was created.
    - format: `date-time`
  - `id` (`sinkhole-config-create-sinkhole.response.201.result.id`; string, optional) — The unique identifier for the sinkhole.
  - `modified_on` (`sinkhole-config-create-sinkhole.response.201.result.modified_on`; string, optional) — The date and time when the sinkhole was last modified.
    - format: `date-time`
  - `name` (`sinkhole-config-create-sinkhole.response.201.result.name`; string, optional) — The name of the sinkhole.
  - `r2_bucket` (`sinkhole-config-create-sinkhole.response.201.result.r2_bucket`; string, optional) — The name of the R2 bucket to store results.
  - `r2_id` (`sinkhole-config-create-sinkhole.response.201.result.r2_id`; string, optional) — The id of the R2 instance.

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

- `errors` (`sinkhole-config-create-sinkhole.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-create-sinkhole.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-create-sinkhole.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-create-sinkhole.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/sinkholes/methods/create/index.md
