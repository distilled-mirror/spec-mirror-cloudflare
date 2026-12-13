---
title: "Get Endpoint Health Check"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Endpoint Health Check

Path: API Reference › Diagnostics › Endpoint Healthchecks

`GET /accounts/{account_id}/diagnostics/endpoint-healthchecks/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/diagnostics/endpoint-healthchecks/{id}`

Get a single Endpoint Health Check.

Accepted token permissions (at least one required): `Magic Transit Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`diagnostics-endpoint-healthcheck-get.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`diagnostics-endpoint-healthcheck-get.path.id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf diagnostics endpoint-healthchecks get <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/diagnostics/endpoint-healthchecks/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const endpointHealthcheck = await client.diagnostics.endpointHealthchecks.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(endpointHealthcheck.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
endpoint_healthcheck = client.diagnostics.endpoint_healthchecks.get(
    id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(endpoint_healthcheck.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/diagnostics"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  endpointHealthcheck, err := client.Diagnostics.EndpointHealthchecks.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    diagnostics.EndpointHealthcheckGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", endpointHealthcheck.ID)
}

```

## Responses

### 200

Endpoint Health Checks response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "check_type": "icmp",
    "endpoint": "203.0.113.1",
    "name": "My Endpoint",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`diagnostics-endpoint-healthcheck-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`diagnostics-endpoint-healthcheck-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`diagnostics-endpoint-healthcheck-get.response.200.errors.message`; string, required)
  - `documentation_url` (`diagnostics-endpoint-healthcheck-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`diagnostics-endpoint-healthcheck-get.response.200.errors.source`; object, optional)
    - `pointer` (`diagnostics-endpoint-healthcheck-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`diagnostics-endpoint-healthcheck-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`diagnostics-endpoint-healthcheck-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`diagnostics-endpoint-healthcheck-get.response.200.messages.message`; string, required)
  - `documentation_url` (`diagnostics-endpoint-healthcheck-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`diagnostics-endpoint-healthcheck-get.response.200.messages.source`; object, optional)
    - `pointer` (`diagnostics-endpoint-healthcheck-get.response.200.messages.source.pointer`; string, optional)
- `success` (`diagnostics-endpoint-healthcheck-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`diagnostics-endpoint-healthcheck-get.response.200.result`; object, optional)
  - `check_type` (`diagnostics-endpoint-healthcheck-get.response.200.result.check_type`; string, required) — type of check to perform
    - one of `"icmp"` · default: `"icmp"` · example: `"icmp"`
  - `endpoint` (`diagnostics-endpoint-healthcheck-get.response.200.result.endpoint`; string, required) — the IP address of the host to perform checks against
    - example: `"203.0.113.1"`
  - `id` (`diagnostics-endpoint-healthcheck-get.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`diagnostics-endpoint-healthcheck-get.response.200.result.name`; string, optional) — Optional name associated with this check
    - example: `"My Endpoint"`

### 4XX

Endpoint Health Check failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`diagnostics-endpoint-healthcheck-get.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`diagnostics-endpoint-healthcheck-get.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`diagnostics-endpoint-healthcheck-get.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`diagnostics-endpoint-healthcheck-get.response.4XX.messages.message`; string, required)
  - `documentation_url` (`diagnostics-endpoint-healthcheck-get.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`diagnostics-endpoint-healthcheck-get.response.4XX.messages.source`; object, optional)
    - `pointer` (`diagnostics-endpoint-healthcheck-get.response.4XX.messages.source.pointer`; string, optional)
- `result` (`diagnostics-endpoint-healthcheck-get.response.4XX.result`; object, required, nullable)
- `success` (`diagnostics-endpoint-healthcheck-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/diagnostics/endpoint-healthchecks/methods/get/index.md
