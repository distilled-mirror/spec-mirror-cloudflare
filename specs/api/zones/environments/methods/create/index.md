---
title: "Create zone environments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create zone environments

Path: API Reference › Zones › Environments

`POST /zones/{zone_id}/environments`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/environments`

Creates environments for a zone.

Accepted token permissions (at least one required): `Zone Versioning Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zonesEnvironmentsCreate.path.zone_id`; string, required) — Identifier of the zone.

## Request body

_Required._

- `environments` (`zonesEnvironmentsCreate.environments`; array of object, required)
  - `expression` (`zonesEnvironmentsCreate.environments.expression`; string, required)
  - `locked_on_deployment` (`zonesEnvironmentsCreate.environments.locked_on_deployment`; boolean, required, nullable)
  - `name` (`zonesEnvironmentsCreate.environments.name`; string, required)
  - `position` (`zonesEnvironmentsCreate.environments.position`; object, required)
    - `after` (`zonesEnvironmentsCreate.environments.position.after`; string, optional)
    - `before` (`zonesEnvironmentsCreate.environments.position.before`; string, optional)
  - `ref` (`zonesEnvironmentsCreate.environments.ref`; string, required)
  - `version` (`zonesEnvironmentsCreate.environments.version`; integer, required, nullable)
    - format: `int64`
  - `http_application_id` (`zonesEnvironmentsCreate.environments.http_application_id`; string, optional, nullable)

## Example request

```json
{
  "environments": [
    {
      "expression": "string",
      "http_application_id": "string",
      "locked_on_deployment": true,
      "name": "string",
      "position": {
        "after": "string",
        "before": "string"
      },
      "ref": "string",
      "version": 0
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/environments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"environments":[{"expression":"<expression>","locked_on_deployment":true,"name":"<name>","position":{},"ref":"<ref>","version":0}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const environment = await client.zones.environments.create({
  zone_id: 'zone_id',
  environments: [
    {
      expression: 'expression',
      locked_on_deployment: true,
      name: 'name',
      position: {},
      ref: 'ref',
      version: 0,
    },
  ],
});

console.log(environment.environments);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
environment = client.zones.environments.create(
    zone_id="zone_id",
    environments=[{
        "expression": "expression",
        "locked_on_deployment": True,
        "name": "name",
        "position": {},
        "ref": "ref",
        "version": 0,
    }],
)
print(environment.environments)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  environment, err := client.Zones.Environments.New(context.TODO(), zones.EnvironmentNewParams{
    ZoneID: cloudflare.F("zone_id"),
    Environments: cloudflare.F([]zones.EnvironmentNewParamsEnvironment{zones.EnvironmentNewParamsEnvironment{
      Expression: cloudflare.F("expression"),
      LockedOnDeployment: cloudflare.F(true),
      Name: cloudflare.F("name"),
      Position: cloudflare.F(zones.EnvironmentNewParamsEnvironmentsPosition{

      }),
      Ref: cloudflare.F("ref"),
      Version: cloudflare.F(int64(0)),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", environment.Environments)
}

```

## Responses

### 200

Successfully created zone environments.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "environments": [
      {
        "expression": "string",
        "http_application_id": "string",
        "locked_on_deployment": true,
        "name": "string",
        "position": {
          "after": "string",
          "before": "string"
        },
        "ref": "string",
        "version": 0
      }
    ]
  },
  "success": true
}
```

- `errors` (`zonesEnvironmentsCreate.response.200.errors`; array of object, required)
  - `code` (`zonesEnvironmentsCreate.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsCreate.response.200.errors.message`; string, required)
- `messages` (`zonesEnvironmentsCreate.response.200.messages`; array of object, required)
  - `code` (`zonesEnvironmentsCreate.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsCreate.response.200.messages.message`; string, required)
- `result` (`zonesEnvironmentsCreate.response.200.result`; object, required)
  - `environments` (`zonesEnvironmentsCreate.response.200.result.environments`; array of object, required)
    - `expression` (`zonesEnvironmentsCreate.response.200.result.environments.expression`; string, required)
    - `locked_on_deployment` (`zonesEnvironmentsCreate.response.200.result.environments.locked_on_deployment`; boolean, required, nullable)
    - `name` (`zonesEnvironmentsCreate.response.200.result.environments.name`; string, required)
    - `position` (`zonesEnvironmentsCreate.response.200.result.environments.position`; object, required)
      - `after` (`zonesEnvironmentsCreate.response.200.result.environments.position.after`; string, optional)
      - `before` (`zonesEnvironmentsCreate.response.200.result.environments.position.before`; string, optional)
    - `ref` (`zonesEnvironmentsCreate.response.200.result.environments.ref`; string, required)
    - `version` (`zonesEnvironmentsCreate.response.200.result.environments.version`; integer, required, nullable)
      - format: `int64`
    - `http_application_id` (`zonesEnvironmentsCreate.response.200.result.environments.http_application_id`; string, optional, nullable)
- `success` (`zonesEnvironmentsCreate.response.200.success`; boolean, required)

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`zonesEnvironmentsCreate.response.4XX.errors`; array of object, required)
  - `code` (`zonesEnvironmentsCreate.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsCreate.response.4XX.errors.message`; string, required)
- `messages` (`zonesEnvironmentsCreate.response.4XX.messages`; array of object, required)
  - `code` (`zonesEnvironmentsCreate.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsCreate.response.4XX.messages.message`; string, required)
- `result` (`zonesEnvironmentsCreate.response.4XX.result`; object, required, nullable)
- `success` (`zonesEnvironmentsCreate.response.4XX.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/zones/environments/methods/create/index.md
