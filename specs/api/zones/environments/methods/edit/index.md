---
title: "Partially update zone environments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Partially update zone environments

Path: API Reference › Zones › Environments

`PATCH /zones/{zone_id}/environments`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/environments`

Applies partial updates to zone environments.

Accepted token permissions (at least one required): `Zone Versioning Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zonesEnvironmentsEdit.path.zone_id`; string, required) — Identifier of the zone.

## Request body

_Required._

- `environments` (`zonesEnvironmentsEdit.environments`; array of object, required)
  - `expression` (`zonesEnvironmentsEdit.environments.expression`; string, required)
  - `locked_on_deployment` (`zonesEnvironmentsEdit.environments.locked_on_deployment`; boolean, required, nullable)
  - `name` (`zonesEnvironmentsEdit.environments.name`; string, required)
  - `position` (`zonesEnvironmentsEdit.environments.position`; object, required)
    - `after` (`zonesEnvironmentsEdit.environments.position.after`; string, optional)
    - `before` (`zonesEnvironmentsEdit.environments.position.before`; string, optional)
  - `ref` (`zonesEnvironmentsEdit.environments.ref`; string, required)
  - `version` (`zonesEnvironmentsEdit.environments.version`; integer, required, nullable)
    - format: `int64`
  - `http_application_id` (`zonesEnvironmentsEdit.environments.http_application_id`; string, optional, nullable)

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
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/environments \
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

const response = await client.zones.environments.edit({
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

console.log(response.environments);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zones.environments.edit(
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
print(response.environments)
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
  response, err := client.Zones.Environments.Edit(context.TODO(), zones.EnvironmentEditParams{
    ZoneID: cloudflare.F("zone_id"),
    Environments: cloudflare.F([]zones.EnvironmentEditParamsEnvironment{zones.EnvironmentEditParamsEnvironment{
      Expression: cloudflare.F("expression"),
      LockedOnDeployment: cloudflare.F(true),
      Name: cloudflare.F("name"),
      Position: cloudflare.F(zones.EnvironmentEditParamsEnvironmentsPosition{

      }),
      Ref: cloudflare.F("ref"),
      Version: cloudflare.F(int64(0)),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Environments)
}

```

## Responses

### 200

Successfully updated zone environments.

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

- `errors` (`zonesEnvironmentsEdit.response.200.errors`; array of object, required)
  - `code` (`zonesEnvironmentsEdit.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsEdit.response.200.errors.message`; string, required)
- `messages` (`zonesEnvironmentsEdit.response.200.messages`; array of object, required)
  - `code` (`zonesEnvironmentsEdit.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsEdit.response.200.messages.message`; string, required)
- `result` (`zonesEnvironmentsEdit.response.200.result`; object, required)
  - `environments` (`zonesEnvironmentsEdit.response.200.result.environments`; array of object, required)
    - `expression` (`zonesEnvironmentsEdit.response.200.result.environments.expression`; string, required)
    - `locked_on_deployment` (`zonesEnvironmentsEdit.response.200.result.environments.locked_on_deployment`; boolean, required, nullable)
    - `name` (`zonesEnvironmentsEdit.response.200.result.environments.name`; string, required)
    - `position` (`zonesEnvironmentsEdit.response.200.result.environments.position`; object, required)
      - `after` (`zonesEnvironmentsEdit.response.200.result.environments.position.after`; string, optional)
      - `before` (`zonesEnvironmentsEdit.response.200.result.environments.position.before`; string, optional)
    - `ref` (`zonesEnvironmentsEdit.response.200.result.environments.ref`; string, required)
    - `version` (`zonesEnvironmentsEdit.response.200.result.environments.version`; integer, required, nullable)
      - format: `int64`
    - `http_application_id` (`zonesEnvironmentsEdit.response.200.result.environments.http_application_id`; string, optional, nullable)
- `success` (`zonesEnvironmentsEdit.response.200.success`; boolean, required)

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

- `errors` (`zonesEnvironmentsEdit.response.4XX.errors`; array of object, required)
  - `code` (`zonesEnvironmentsEdit.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsEdit.response.4XX.errors.message`; string, required)
- `messages` (`zonesEnvironmentsEdit.response.4XX.messages`; array of object, required)
  - `code` (`zonesEnvironmentsEdit.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsEdit.response.4XX.messages.message`; string, required)
- `result` (`zonesEnvironmentsEdit.response.4XX.result`; object, required, nullable)
- `success` (`zonesEnvironmentsEdit.response.4XX.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/zones/environments/methods/edit/index.md
