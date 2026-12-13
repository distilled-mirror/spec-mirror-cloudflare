---
title: "Create an event category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an event category

Path: API Reference › Cloudforce One › Threat Intel › Events › Categories

`POST /accounts/{account_id}/cloudforce-one/events/categories/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/categories/create`

Creates an event category for classifying events. `name` and `killChain` are required.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_CategoryCreate.path.account_id`; string, required) — Account ID.

## Request body

- `killChain` (`post_CategoryCreate.killChain`; number, required)
- `name` (`post_CategoryCreate.name`; string, required)
  - example: `"name"`
- `mitreAttack` (`post_CategoryCreate.mitreAttack`; array of string, optional)
- `mitreCapec` (`post_CategoryCreate.mitreCapec`; array of string, optional)
- `shortname` (`post_CategoryCreate.shortname`; string, optional)
  - example: `"shortname"`

## Example request

```json
{
  "killChain": 0,
  "mitreAttack": [
    "T1234"
  ],
  "mitreCapec": [
    "123"
  ],
  "name": "name",
  "shortname": "shortname"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events categories create \
    --kill-chain <kill-chain> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/categories/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"killChain":0,"name":"name"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const category = await client.cloudforceOne.threatEvents.categories.create({
  account_id: 'account_id',
  killChain: 0,
  name: 'name',
});

console.log(category.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
category = client.cloudforce_one.threat_events.categories.create(
    account_id="account_id",
    kill_chain=0,
    name="name",
)
print(category.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  category, err := client.CloudforceOne.ThreatEvents.Categories.New(context.TODO(), cloudforce_one.ThreatEventCategoryNewParams{
    AccountID: cloudflare.F("account_id"),
    KillChain: cloudflare.F(0.000000),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", category.UUID)
}

```

## Responses

### 200

Returns the created category.

#### Example

```json
{
  "killChain": 0,
  "mitreAttack": [
    "T1234"
  ],
  "mitreCapec": [
    "123"
  ],
  "name": "name",
  "shortname": "shortname",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `killChain` (`post_CategoryCreate.response.200.killChain`; number, required)
- `name` (`post_CategoryCreate.response.200.name`; string, required)
  - example: `"name"`
- `uuid` (`post_CategoryCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `mitreAttack` (`post_CategoryCreate.response.200.mitreAttack`; array of string, optional)
- `mitreCapec` (`post_CategoryCreate.response.200.mitreCapec`; array of string, optional)
- `shortname` (`post_CategoryCreate.response.200.shortname`; string, optional)
  - example: `"shortname"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`post_CategoryCreate.response.400.errors`; array of object, required)
  - `message` (`post_CategoryCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_CategoryCreate.response.400.result`; object, required)
- `success` (`post_CategoryCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/categories/methods/create/index.md
