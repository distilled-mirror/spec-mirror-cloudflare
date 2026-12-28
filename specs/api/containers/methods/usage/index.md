---
title: "Get live account usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get live account usage

Path: API Reference › Containers

`GET /accounts/{account_id}/containers/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/usage`

Get current live resource usage and maximum limits for your account. Usage includes active and assigned instances.

Accepted token permissions (at least one required): `Workers Containers Write`, `Workers Containers Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getUsage.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Code samples

### cf CLI

```cf
cf containers usage
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.containers.usage({ account_id: 'account-123' });

console.log(response.maximum);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.containers.usage(
    account_id="account-123",
)
print(response.maximum)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/containers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Containers.Usage(context.TODO(), containers.ContainerUsageParams{
    AccountID: cloudflare.F("account-123"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Maximum)
}

```

## Responses

### 200

Returns live account usage and maximum limits.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "maximum": {
      "disk_mb": 0,
      "memory_mib": 0,
      "vcpus": 0.1
    },
    "usage": {
      "disk_mb": 0,
      "instances": 0,
      "memory_mib": 0,
      "vcpus": 0.1
    },
    "utilization": {
      "disk_mb": 0.1,
      "memory_mib": 0.1,
      "vcpus": 0.1
    }
  }
}
```

- `errors` (`getUsage.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getUsage.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getUsage.response.200.errors.message`; string, required)
  - `documentation_url` (`getUsage.response.200.errors.documentation_url`; string, optional)
  - `source` (`getUsage.response.200.errors.source`; object, optional)
    - `pointer` (`getUsage.response.200.errors.source.pointer`; string, optional)
- `messages` (`getUsage.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getUsage.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getUsage.response.200.messages.message`; string, required)
  - `documentation_url` (`getUsage.response.200.messages.documentation_url`; string, optional)
  - `source` (`getUsage.response.200.messages.source`; object, optional)
    - `pointer` (`getUsage.response.200.messages.source.pointer`; string, optional)
- `success` (`getUsage.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`getUsage.response.200.result`; object, required) — Current live usage, maximum limits, and utilization percentages for your account. Usage includes active and assigned instances and is a current snapshot, not a historical or billable metric.
  - `maximum` (`getUsage.response.200.result.maximum`; object, required) — Lists account limits for the resources reported in usage.
    - `disk_mb` (`getUsage.response.200.result.maximum.disk_mb`; integer, required) — Maximum disk in MB for the account.
    - `memory_mib` (`getUsage.response.200.result.maximum.memory_mib`; integer, required) — Maximum memory in MiB for the account.
    - `vcpus` (`getUsage.response.200.result.maximum.vcpus`; number, required) — Maximum vCPU for the account.
      - format: `float`
  - `usage` (`getUsage.response.200.result.usage`; object, required) — Lists current resource consumption for active and assigned instances.
    - `disk_mb` (`getUsage.response.200.result.usage.disk_mb`; integer, required)
    - `instances` (`getUsage.response.200.result.usage.instances`; integer, required)
    - `memory_mib` (`getUsage.response.200.result.usage.memory_mib`; integer, required)
    - `vcpus` (`getUsage.response.200.result.usage.vcpus`; number, required)
      - format: `float`
  - `utilization` (`getUsage.response.200.result.utilization`; object, required) — Live resource utilization percentages. A value of 100 represents full utilization. Values can exceed 100 when usage exceeds quota. The API omits fields whose corresponding maximum is zero.
    - `disk_mb` (`getUsage.response.200.result.utilization.disk_mb`; number, optional) — Live disk usage as a percentage of maximum disk.
      - format: `float`
    - `memory_mib` (`getUsage.response.200.result.utilization.memory_mib`; number, optional) — Live memory usage as a percentage of maximum memory.
      - format: `float`
    - `vcpus` (`getUsage.response.200.result.utilization.vcpus`; number, optional) — Live vCPU usage as a percentage of maximum vCPU.
      - format: `float`

### 401

Unauthorized.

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
  "success": true
}
```

- `errors` (`getUsage.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getUsage.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`getUsage.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`getUsage.response.401.success`; boolean, required) — Whether the API call was successful.

### 403

The account does not have the required capability for this operation.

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
  "success": true
}
```

- `errors` (`getUsage.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getUsage.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`getUsage.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`getUsage.response.403.success`; boolean, required) — Whether the API call was successful.

### 500

An internal error has occurred.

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
  "success": true
}
```

- `errors` (`getUsage.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getUsage.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`getUsage.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`getUsage.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/methods/usage/index.md
