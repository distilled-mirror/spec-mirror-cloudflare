---
title: "Edit Connector"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit Connector

Path: API Reference › Connectors

`PATCH /accounts/{account_id}/magic/connectors/{connector_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/connectors/{connector_id}`

Edits properties of a Magic WAN Connector. May be used to re-provision a license key.

Accepted token permissions (at least one required): `Magic WAN Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`mconn-connectors-edit.path.account_id`; string, required)
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `connector_id` (`mconn-connectors-edit.path.connector_id`; string, required)

## Request body

_Required._

- `activated` (`mconn-connectors-edit.activated`; boolean, optional)
- `interrupt_window_days_of_week` (`mconn-connectors-edit.interrupt_window_days_of_week`; array of string, optional) — Allowed days of the week for upgrades. Default is all days.
  - one of `"Sunday"`, `"Monday"`, `"Tuesday"`, `"Wednesday"`, `"Thursday"`, `"Friday"`, `"Saturday"`
- `interrupt_window_duration_hours` (`mconn-connectors-edit.interrupt_window_duration_hours`; number, optional)
  - maximum: `24` · minimum: `1`
- `interrupt_window_embargo_dates` (`mconn-connectors-edit.interrupt_window_embargo_dates`; array of string, optional) — List of dates (YYYY-MM-DD) when upgrades are blocked.
  - pattern: `^\d{4}-\d{2}-\d{2}$`
- `interrupt_window_hour_of_day` (`mconn-connectors-edit.interrupt_window_hour_of_day`; number, optional)
- `notes` (`mconn-connectors-edit.notes`; string, optional)
- `timezone` (`mconn-connectors-edit.timezone`; string, optional)
- `provision_license` (`mconn-connectors-edit.provision_license`; boolean, optional) — When true, regenerate license key for the connector.

## Example request

```json
{
  "activated": true,
  "interrupt_window_days_of_week": [
    "Sunday"
  ],
  "interrupt_window_duration_hours": 1,
  "interrupt_window_embargo_dates": [
    "string"
  ],
  "interrupt_window_hour_of_day": 0,
  "notes": "string",
  "timezone": "string",
  "provision_license": true
}
```

## Code samples

### cf CLI

```cf
cf connectors edit <connector-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/connectors/$CONNECTOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.magicTransit.connectors.edit('connector_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.magic_transit.connectors.edit(
    connector_id="connector_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.MagicTransit.Connectors.Edit(
    context.TODO(),
    "connector_id",
    magic_transit.ConnectorEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_magic_transit_connector" "example_magic_transit_connector" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  device = {
    id = "id"
    provision_license = true
    serial_number = "serial_number"
  }
  activated = true
  interrupt_window_days_of_week = ["Sunday"]
  interrupt_window_duration_hours = 1
  interrupt_window_embargo_dates = ["string"]
  interrupt_window_hour_of_day = 0
  notes = "notes"
  timezone = "timezone"
}

# Import an existing cloudflare_magic_transit_connector:
# terraform import cloudflare_magic_transit_connector.example '<account_id>/<connector_id>'
```

## Responses

### 200

OK

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {
    "activated": true,
    "device": {
      "id": "string",
      "serial_number": "string",
      "type": "MANAGED"
    },
    "id": "string",
    "interrupt_window_days_of_week": [
      "Sunday"
    ],
    "interrupt_window_duration_hours": 1,
    "interrupt_window_embargo_dates": [
      "string"
    ],
    "interrupt_window_hour_of_day": 0,
    "last_heartbeat": "string",
    "last_seen_version": "string",
    "last_updated": "string",
    "license_key": "string",
    "notes": "string",
    "timezone": "string"
  }
}
```

- `messages` (`mconn-connectors-edit.response.200.messages`; array of object, required)
  - `code` (`mconn-connectors-edit.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.200.messages.message`; string, required)
- `success` (`mconn-connectors-edit.response.200.success`; boolean, required)
- `errors` (`mconn-connectors-edit.response.200.errors`; array of object, required)
  - maxLength: `0`
  - `code` (`mconn-connectors-edit.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.200.errors.message`; string, required)
- `result` (`mconn-connectors-edit.response.200.result`; object, required)
  - `activated` (`mconn-connectors-edit.response.200.result.activated`; boolean, required)
  - `id` (`mconn-connectors-edit.response.200.result.id`; string, required)
  - `interrupt_window_days_of_week` (`mconn-connectors-edit.response.200.result.interrupt_window_days_of_week`; array of string, required) — Allowed days of the week for upgrades. Default is all days.
    - one of `"Sunday"`, `"Monday"`, `"Tuesday"`, `"Wednesday"`, `"Thursday"`, `"Friday"`, `"Saturday"`
  - `interrupt_window_duration_hours` (`mconn-connectors-edit.response.200.result.interrupt_window_duration_hours`; number, required)
    - maximum: `24` · minimum: `1`
  - `interrupt_window_embargo_dates` (`mconn-connectors-edit.response.200.result.interrupt_window_embargo_dates`; array of string, required) — List of dates (YYYY-MM-DD) when upgrades are blocked.
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `interrupt_window_hour_of_day` (`mconn-connectors-edit.response.200.result.interrupt_window_hour_of_day`; number, required)
  - `last_updated` (`mconn-connectors-edit.response.200.result.last_updated`; string, required)
  - `notes` (`mconn-connectors-edit.response.200.result.notes`; string, required)
  - `timezone` (`mconn-connectors-edit.response.200.result.timezone`; string, required)
  - `device` (`mconn-connectors-edit.response.200.result.device`; object, optional)
    - `id` (`mconn-connectors-edit.response.200.result.device.id`; string, required)
    - `serial_number` (`mconn-connectors-edit.response.200.result.device.serial_number`; string, optional)
    - `type` (`mconn-connectors-edit.response.200.result.device.type`; string, optional)
      - one of `"MANAGED"`, `"LICENSED"`
  - `last_heartbeat` (`mconn-connectors-edit.response.200.result.last_heartbeat`; string, optional)
  - `last_seen_version` (`mconn-connectors-edit.response.200.result.last_seen_version`; string, optional)
  - `license_key` (`mconn-connectors-edit.response.200.result.license_key`; string, optional)

### 400

Bad Request

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connectors-edit.response.400.messages`; array of object, required)
  - `code` (`mconn-connectors-edit.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.400.messages.message`; string, required)
- `success` (`mconn-connectors-edit.response.400.success`; boolean, required)
- `errors` (`mconn-connectors-edit.response.400.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connectors-edit.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.400.errors.message`; string, required)
- `result` (`mconn-connectors-edit.response.400.result`; object, required, nullable)

### 401

Unauthorized

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connectors-edit.response.401.messages`; array of object, required)
  - `code` (`mconn-connectors-edit.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.401.messages.message`; string, required)
- `success` (`mconn-connectors-edit.response.401.success`; boolean, required)
- `errors` (`mconn-connectors-edit.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connectors-edit.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.401.errors.message`; string, required)
- `result` (`mconn-connectors-edit.response.401.result`; object, required, nullable)

### 403

Forbidden

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connectors-edit.response.403.messages`; array of object, required)
  - `code` (`mconn-connectors-edit.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.403.messages.message`; string, required)
- `success` (`mconn-connectors-edit.response.403.success`; boolean, required)
- `errors` (`mconn-connectors-edit.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connectors-edit.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.403.errors.message`; string, required)
- `result` (`mconn-connectors-edit.response.403.result`; object, required, nullable)

### 404

Not Found

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connectors-edit.response.404.messages`; array of object, required)
  - `code` (`mconn-connectors-edit.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.404.messages.message`; string, required)
- `success` (`mconn-connectors-edit.response.404.success`; boolean, required)
- `errors` (`mconn-connectors-edit.response.404.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connectors-edit.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.404.errors.message`; string, required)
- `result` (`mconn-connectors-edit.response.404.result`; object, required, nullable)

### 500

Internal Server Error

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connectors-edit.response.500.messages`; array of object, required)
  - `code` (`mconn-connectors-edit.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.500.messages.message`; string, required)
- `success` (`mconn-connectors-edit.response.500.success`; boolean, required)
- `errors` (`mconn-connectors-edit.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connectors-edit.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connectors-edit.response.500.errors.message`; string, required)
- `result` (`mconn-connectors-edit.response.500.result`; object, required, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/connectors/methods/edit/index.md
