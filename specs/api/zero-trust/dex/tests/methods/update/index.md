---
title: "Update Device DEX test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Device DEX test

Path: API Reference › Zero Trust › DEX › Tests

`PUT /accounts/{account_id}/dex/devices/dex_tests/{dex_test_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/devices/dex_tests/{dex_test_id}`

Update a DEX test.

Accepted token permissions (at least one required): `Cloudflare DEX Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`device-dex-test-update-device-dex-test.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `dex_test_id` (`device-dex-test-update-device-dex-test.path.dex_test_id`; string, required) — Unique identifier for a DEX test.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `data` (`device-dex-test-update-device-dex-test.data`; object, required) — The configuration object which contains the details for the WARP client to conduct the test.
  - example: `{"host":"https://dash.cloudflare.com","kind":"http","method":"GET"}`
  - `host` (`device-dex-test-update-device-dex-test.data.host`; string, required) — The desired endpoint to test.
    - example: `"https://dash.cloudflare.com"`
  - `kind` (`device-dex-test-update-device-dex-test.data.kind`; string, required) — The type of test.
    - one of `"http"`, `"traceroute"` · example: `"http"`
  - `method` (`device-dex-test-update-device-dex-test.data.method`; string, optional) — The HTTP request method type.
    - one of `"GET"` · example: `"GET"`
- `enabled` (`device-dex-test-update-device-dex-test.enabled`; boolean, required) — Determines whether or not the test is active.
  - example: `true`
- `interval` (`device-dex-test-update-device-dex-test.interval`; string, required) — How often the test will run.
  - example: `"30m"`
- `name` (`device-dex-test-update-device-dex-test.name`; string, required) — The name of the DEX test. Must be unique.
  - example: `"HTTP dash health check"`
- `description` (`device-dex-test-update-device-dex-test.description`; string, optional) — Additional details about the test.
  - example: `"Checks the dash endpoint every 30 minutes"`
- `target_policies` (`device-dex-test-update-device-dex-test.target_policies`; array of object, optional) — DEX rules targeted by this test
- `targeted` (`device-dex-test-update-device-dex-test.targeted`; boolean, optional)

## Example request

```json
{
  "data": {
    "host": "https://dash.cloudflare.com",
    "kind": "http",
    "method": "GET"
  },
  "description": "Checks the dash endpoint every 30 minutes",
  "enabled": true,
  "interval": "30m",
  "name": "HTTP dash health check",
  "target_policies": [
    {
      "default": true,
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "string"
    }
  ],
  "targeted": true
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dex tests update <dex-test-id> \
    --data-host <data-host> \
    --data-kind <data-kind> \
    --enabled \
    --interval <interval> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/devices/dex_tests/$DEX_TEST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"data":{"host":"https://dash.cloudflare.com","kind":"http","method":"GET"},"enabled":true,"interval":"30m","name":"HTTP dash health check"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schemaHTTP = await client.zeroTrust.devices.dexTests.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '01a7362d577a6c3019a474fd6f485823',
    data: { host: 'https://dash.cloudflare.com', kind: 'http' },
    enabled: true,
    interval: '30m',
    name: 'HTTP dash health check',
  },
);

console.log(schemaHTTP.test_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schema_http = client.zero_trust.devices.dex_tests.update(
    dex_test_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
    data={
        "host": "https://dash.cloudflare.com",
        "kind": "http",
    },
    enabled=True,
    interval="30m",
    name="HTTP dash health check",
)
print(schema_http.test_id)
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
  schemaHTTP, err := client.ZeroTrust.Devices.DEXTests.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DeviceDEXTestUpdateParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      SchemaHTTP: zero_trust.SchemaHTTPParam{
        Data: cloudflare.F(zero_trust.SchemaDataParam{
          Host: cloudflare.F("https://dash.cloudflare.com"),
          Kind: cloudflare.F(zero_trust.SchemaDataKindHTTP),
        }),
        Enabled: cloudflare.F(true),
        Interval: cloudflare.F("30m"),
        Name: cloudflare.F("HTTP dash health check"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schemaHTTP.TestID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dex_test" "example_zero_trust_dex_test" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
  data = {
    host = "https://dash.cloudflare.com"
    kind = "http"
    method = "GET"
  }
  enabled = true
  interval = "30m"
  name = "HTTP dash health check"
  description = "Checks the dash endpoint every 30 minutes"
  target_policies = [{
    id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    default = true
    name = "name"
  }]
}

# Import an existing cloudflare_zero_trust_dex_test:
# terraform import cloudflare_zero_trust_dex_test.example '<account_id>/<dex_test_id>'
```

## Responses

### 200

Update Dex test response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2023-10-11T00:00:00Z",
    "data": {
      "host": "https://dash.cloudflare.com",
      "kind": "http",
      "method": "GET"
    },
    "description": "Checks the dash endpoint every 30 minutes",
    "enabled": true,
    "interval": "30m",
    "name": "HTTP dash health check",
    "target_policies": [
      {
        "default": true,
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "name": "string"
      }
    ],
    "targeted": true,
    "test_id": "372e67954025e0ba6aaa6d586b9e0b59",
    "updated": "2023-10-11T00:00:00Z"
  }
}
```

- `errors` (`device-dex-test-update-device-dex-test.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-dex-test-update-device-dex-test.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-dex-test-update-device-dex-test.response.200.errors.message`; string, required)
  - `documentation_url` (`device-dex-test-update-device-dex-test.response.200.errors.documentation_url`; string, optional)
  - `source` (`device-dex-test-update-device-dex-test.response.200.errors.source`; object, optional)
    - `pointer` (`device-dex-test-update-device-dex-test.response.200.errors.source.pointer`; string, optional)
- `messages` (`device-dex-test-update-device-dex-test.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-dex-test-update-device-dex-test.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-dex-test-update-device-dex-test.response.200.messages.message`; string, required)
  - `documentation_url` (`device-dex-test-update-device-dex-test.response.200.messages.documentation_url`; string, optional)
  - `source` (`device-dex-test-update-device-dex-test.response.200.messages.source`; object, optional)
    - `pointer` (`device-dex-test-update-device-dex-test.response.200.messages.source.pointer`; string, optional)
- `success` (`device-dex-test-update-device-dex-test.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`device-dex-test-update-device-dex-test.response.200.result`; object, optional)
  - `data` (`device-dex-test-update-device-dex-test.response.200.result.data`; object, required) — The configuration object which contains the details for the WARP client to conduct the test.
    - example: `{"host":"https://dash.cloudflare.com","kind":"http","method":"GET"}`
    - `host` (`device-dex-test-update-device-dex-test.response.200.result.data.host`; string, required) — The desired endpoint to test.
      - example: `"https://dash.cloudflare.com"`
    - `kind` (`device-dex-test-update-device-dex-test.response.200.result.data.kind`; string, required) — The type of test.
      - one of `"http"`, `"traceroute"` · example: `"http"`
    - `method` (`device-dex-test-update-device-dex-test.response.200.result.data.method`; string, optional) — The HTTP request method type.
      - one of `"GET"` · example: `"GET"`
  - `enabled` (`device-dex-test-update-device-dex-test.response.200.result.enabled`; boolean, required) — Determines whether or not the test is active.
    - example: `true`
  - `interval` (`device-dex-test-update-device-dex-test.response.200.result.interval`; string, required) — How often the test will run.
    - example: `"30m"`
  - `name` (`device-dex-test-update-device-dex-test.response.200.result.name`; string, required) — The name of the DEX test. Must be unique.
    - example: `"HTTP dash health check"`
  - `created` (`device-dex-test-update-device-dex-test.response.200.result.created`; string, optional) — Date the test was created, in RFC 3339 format.
    - format: `date-time` · example: `"2023-10-11T00:00:00Z"`
  - `description` (`device-dex-test-update-device-dex-test.response.200.result.description`; string, optional) — Additional details about the test.
    - example: `"Checks the dash endpoint every 30 minutes"`
  - `target_policies` (`device-dex-test-update-device-dex-test.response.200.result.target_policies`; array of object, optional) — DEX rules targeted by this test
  - `targeted` (`device-dex-test-update-device-dex-test.response.200.result.targeted`; boolean, optional)
  - `test_id` (`device-dex-test-update-device-dex-test.response.200.result.test_id`; string, optional) — The unique identifier for the test.
    - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
  - `updated` (`device-dex-test-update-device-dex-test.response.200.result.updated`; string, optional) — Date the test was last updated, in RFC 3339 format.
    - format: `date-time` · example: `"2023-10-11T00:00:00Z"`

### 4XX

Update Dex test response failure.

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

- `errors` (`device-dex-test-update-device-dex-test.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-dex-test-update-device-dex-test.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-dex-test-update-device-dex-test.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-dex-test-update-device-dex-test.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/tests/methods/update/index.md
