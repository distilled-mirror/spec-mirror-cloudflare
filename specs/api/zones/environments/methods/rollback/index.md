---
title: "Roll back zone environment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Roll back zone environment

Path: API Reference › Zones › Environments

`POST /zones/{zone_id}/environments/{environment_id}/rollback`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/environments/{environment_id}/rollback`

Rolls a zone environment back to its previous version.

Accepted token permissions (at least one required): `Zone Versioning Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zonesEnvironmentsRollback.path.zone_id`; string, required) — Identifier of the zone.
- `environment_id` (`zonesEnvironmentsRollback.path.environment_id`; string, required) — Reference identifier for the environment.

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/environments/$ENVIRONMENT_ID/rollback \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zones.environments.rollback('environment_id', { zone_id: 'zone_id' });

console.log(response.environments);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zones.environments.rollback(
    environment_id="environment_id",
    zone_id="zone_id",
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
  response, err := client.Zones.Environments.Rollback(
    context.TODO(),
    "environment_id",
    zones.EnvironmentRollbackParams{
      ZoneID: cloudflare.F("zone_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Environments)
}

```

## Responses

### 200

Successfully rolled back zone environment.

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

- `errors` (`zonesEnvironmentsRollback.response.200.errors`; array of object, required)
  - `code` (`zonesEnvironmentsRollback.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsRollback.response.200.errors.message`; string, required)
- `messages` (`zonesEnvironmentsRollback.response.200.messages`; array of object, required)
  - `code` (`zonesEnvironmentsRollback.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsRollback.response.200.messages.message`; string, required)
- `result` (`zonesEnvironmentsRollback.response.200.result`; object, required)
  - `environments` (`zonesEnvironmentsRollback.response.200.result.environments`; array of object, required)
    - `expression` (`zonesEnvironmentsRollback.response.200.result.environments.expression`; string, required)
    - `locked_on_deployment` (`zonesEnvironmentsRollback.response.200.result.environments.locked_on_deployment`; boolean, required, nullable)
    - `name` (`zonesEnvironmentsRollback.response.200.result.environments.name`; string, required)
    - `position` (`zonesEnvironmentsRollback.response.200.result.environments.position`; object, required)
      - `after` (`zonesEnvironmentsRollback.response.200.result.environments.position.after`; string, optional)
      - `before` (`zonesEnvironmentsRollback.response.200.result.environments.position.before`; string, optional)
    - `ref` (`zonesEnvironmentsRollback.response.200.result.environments.ref`; string, required)
    - `version` (`zonesEnvironmentsRollback.response.200.result.environments.version`; integer, required, nullable)
      - format: `int64`
    - `http_application_id` (`zonesEnvironmentsRollback.response.200.result.environments.http_application_id`; string, optional, nullable)
- `success` (`zonesEnvironmentsRollback.response.200.success`; boolean, required)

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

- `errors` (`zonesEnvironmentsRollback.response.4XX.errors`; array of object, required)
  - `code` (`zonesEnvironmentsRollback.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsRollback.response.4XX.errors.message`; string, required)
- `messages` (`zonesEnvironmentsRollback.response.4XX.messages`; array of object, required)
  - `code` (`zonesEnvironmentsRollback.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsRollback.response.4XX.messages.message`; string, required)
- `result` (`zonesEnvironmentsRollback.response.4XX.result`; object, required, nullable)
- `success` (`zonesEnvironmentsRollback.response.4XX.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/zones/environments/methods/rollback/index.md
