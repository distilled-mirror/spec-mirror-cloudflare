---
title: "List Snapshots"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Snapshots

Path: API Reference › Connector Telemetry Snapshots

`GET /accounts/{account_id}/magic/connectors/{connector_id}/telemetry/snapshots`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/connectors/{connector_id}/telemetry/snapshots`

Lists Magic WAN Connector Telemetry Snapshots

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`mconn-connector-telemetry-snapshots-list.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `connector_id` (`mconn-connector-telemetry-snapshots-list.path.connector_id`; string, required)

## Query parameters

- `from` (`mconn-connector-telemetry-snapshots-list.query.from`; number, required)
- `to` (`mconn-connector-telemetry-snapshots-list.query.to`; number, required)
- `limit` (`mconn-connector-telemetry-snapshots-list.query.limit`; number, optional)
- `cursor` (`mconn-connector-telemetry-snapshots-list.query.cursor`; string, optional)

## Code samples

### cf CLI

```cf
cf connector-telemetry-snapshots list \
    --connector-id <connector-id> \
    --from <from> \
    --to <to>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/connectors/$CONNECTOR_ID/telemetry/snapshots \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "from=$FROM" \
    --url-query "to=$TO"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const snapshots = await client.magicTransit.connectors.snapshots.list('connector_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  from: 0,
  to: 0,
});

console.log(snapshots.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
snapshots = client.magic_transit.connectors.snapshots.list(
    connector_id="connector_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    from_=0,
    to=0,
)
print(snapshots.count)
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
  snapshots, err := client.MagicTransit.Connectors.Snapshots.List(
    context.TODO(),
    "connector_id",
    magic_transit.ConnectorSnapshotListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      From: cloudflare.F(0.000000),
      To: cloudflare.F(0.000000),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", snapshots.Count)
}

```

## Responses

### 200

OK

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
  "success": true,
  "result": {
    "count": 0,
    "cursor": "string",
    "items": [
      {
        "a": 0,
        "t": 0
      }
    ]
  }
}
```

- `success` (`mconn-connector-telemetry-snapshots-list.response.200.success`; boolean, required)
- `result` (`mconn-connector-telemetry-snapshots-list.response.200.result`; object, required)
  - `count` (`mconn-connector-telemetry-snapshots-list.response.200.result.count`; number, required)
  - `items` (`mconn-connector-telemetry-snapshots-list.response.200.result.items`; array of object, required)
    - `a` (`mconn-connector-telemetry-snapshots-list.response.200.result.items.a`; number, required) — Time the Snapshot was collected (seconds since the Unix epoch)
    - `t` (`mconn-connector-telemetry-snapshots-list.response.200.result.items.t`; number, required) — Time the Snapshot was recorded (seconds since the Unix epoch)
  - `cursor` (`mconn-connector-telemetry-snapshots-list.response.200.result.cursor`; string, optional)
- `errors` (`mconn-connector-telemetry-snapshots-list.response.200.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.200.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.200.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-list.response.200.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.200.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.200.messages.message`; string, required)

### 400

Bad Request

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-list.response.400.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-list.response.400.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.400.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.400.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-list.response.400.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.400.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.400.messages.message`; string, required)

### 401

Unauthorized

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-list.response.401.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-list.response.401.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.401.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.401.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-list.response.401.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.401.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.401.messages.message`; string, required)

### 403

Forbidden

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-list.response.403.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-list.response.403.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.403.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.403.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-list.response.403.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.403.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.403.messages.message`; string, required)

### 429

Too Many Requests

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-list.response.429.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-list.response.429.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.429.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.429.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-list.response.429.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.429.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.429.messages.message`; string, required)

### 500

Internal Server Error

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-list.response.500.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-list.response.500.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.500.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.500.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-list.response.500.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-list.response.500.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-list.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/connector-telemetry-snapshots/methods/list/index.md
