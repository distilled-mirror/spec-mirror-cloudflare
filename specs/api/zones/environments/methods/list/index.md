---
title: "List zone environments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List zone environments

Path: API Reference › Zones › Environments

`GET /zones/{zone_id}/environments`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/environments`

Lists configured environments for a zone.

Accepted token permissions (at least one required): `Zone Versioning Write`, `Zone Versioning Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zonesEnvironmentsList.path.zone_id`; string, required) — Identifier of the zone.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/environments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const environments = await client.zones.environments.list({ zone_id: 'zone_id' });

console.log(environments.environments);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
environments = client.zones.environments.list(
    zone_id="zone_id",
)
print(environments.environments)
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
  environments, err := client.Zones.Environments.List(context.TODO(), zones.EnvironmentListParams{
    ZoneID: cloudflare.F("zone_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", environments.Environments)
}

```

## Responses

### 200

Successfully listed zone environments.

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

- `errors` (`zonesEnvironmentsList.response.200.errors`; array of object, required)
  - `code` (`zonesEnvironmentsList.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsList.response.200.errors.message`; string, required)
- `messages` (`zonesEnvironmentsList.response.200.messages`; array of object, required)
  - `code` (`zonesEnvironmentsList.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsList.response.200.messages.message`; string, required)
- `result` (`zonesEnvironmentsList.response.200.result`; object, required)
  - `environments` (`zonesEnvironmentsList.response.200.result.environments`; array of object, required)
    - `expression` (`zonesEnvironmentsList.response.200.result.environments.expression`; string, required)
    - `locked_on_deployment` (`zonesEnvironmentsList.response.200.result.environments.locked_on_deployment`; boolean, required, nullable)
    - `name` (`zonesEnvironmentsList.response.200.result.environments.name`; string, required)
    - `position` (`zonesEnvironmentsList.response.200.result.environments.position`; object, required)
      - `after` (`zonesEnvironmentsList.response.200.result.environments.position.after`; string, optional)
      - `before` (`zonesEnvironmentsList.response.200.result.environments.position.before`; string, optional)
    - `ref` (`zonesEnvironmentsList.response.200.result.environments.ref`; string, required)
    - `version` (`zonesEnvironmentsList.response.200.result.environments.version`; integer, required, nullable)
      - format: `int64`
    - `http_application_id` (`zonesEnvironmentsList.response.200.result.environments.http_application_id`; string, optional, nullable)
- `success` (`zonesEnvironmentsList.response.200.success`; boolean, required)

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

- `errors` (`zonesEnvironmentsList.response.4XX.errors`; array of object, required)
  - `code` (`zonesEnvironmentsList.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsList.response.4XX.errors.message`; string, required)
- `messages` (`zonesEnvironmentsList.response.4XX.messages`; array of object, required)
  - `code` (`zonesEnvironmentsList.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`zonesEnvironmentsList.response.4XX.messages.message`; string, required)
- `result` (`zonesEnvironmentsList.response.4XX.result`; object, required, nullable)
- `success` (`zonesEnvironmentsList.response.4XX.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/zones/environments/methods/list/index.md
