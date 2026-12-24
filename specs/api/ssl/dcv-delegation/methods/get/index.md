---
title: "Retrieve the DCV Delegation unique identifier."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve the DCV Delegation unique identifier.

Path: API Reference › SSL › DCV Delegation

`GET /zones/{zone_id}/dcv_delegation/uuid`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dcv_delegation/uuid`

Retrieve the account and zone specific unique identifier used as part of the CNAME target for DCV Delegation.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dcv-delegation-uuid-get.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ssl dcv-delegation get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dcv_delegation/uuid \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dcvDelegationUUID = await client.dcvDelegation.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(dcvDelegationUUID.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dcv_delegation_uuid = client.dcv_delegation.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(dcv_delegation_uuid.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dcv_delegation"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dcvDelegationUUID, err := client.DCVDelegation.Get(context.TODO(), dcv_delegation.DCVDelegationGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dcvDelegationUUID.UUID)
}

```

### Terraform

```terraform
data "cloudflare_dcv_delegation" "example_dcv_delegation" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Retrieve the DCV Delegation unique identifier response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "uuid": "abc123def456ghi7"
  }
}
```

- `errors` (`dcv-delegation-uuid-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dcv-delegation-uuid-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dcv-delegation-uuid-get.response.200.errors.message`; string, required)
  - `documentation_url` (`dcv-delegation-uuid-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`dcv-delegation-uuid-get.response.200.errors.source`; object, optional)
    - `pointer` (`dcv-delegation-uuid-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`dcv-delegation-uuid-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dcv-delegation-uuid-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dcv-delegation-uuid-get.response.200.messages.message`; string, required)
  - `documentation_url` (`dcv-delegation-uuid-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`dcv-delegation-uuid-get.response.200.messages.source`; object, optional)
    - `pointer` (`dcv-delegation-uuid-get.response.200.messages.source.pointer`; string, optional)
- `success` (`dcv-delegation-uuid-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dcv-delegation-uuid-get.response.200.result`; object, optional)
  - `uuid` (`dcv-delegation-uuid-get.response.200.result.uuid`; string, optional) — The DCV Delegation unique identifier.
    - example: `"abc123def456ghi7"`

### 4XX

Retrieve the DCV Delegation unique identifier response failure.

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

- `errors` (`dcv-delegation-uuid-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dcv-delegation-uuid-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dcv-delegation-uuid-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dcv-delegation-uuid-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/dcv-delegation/methods/get/index.md
