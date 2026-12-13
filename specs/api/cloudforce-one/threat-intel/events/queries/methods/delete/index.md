---
title: "Delete a saved event query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a saved event query

Path: API Reference › Cloudforce One › Threat Intel › Events › Queries

`DELETE /accounts/{account_id}/cloudforce-one/events/queries/{query_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/queries/{query_id}`

Deletes a saved event query by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_EventQueryDelete.path.account_id`; string, required) — Account ID.
- `query_id` (`delete_EventQueryDelete.path.query_id`; integer, required) — Event query ID

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events queries delete <query-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/queries/$QUERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.cloudforceOne.threatEvents.queries.delete(0, { account_id: 'account_id' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.cloudforce_one.threat_events.queries.delete(
    query_id=0,
    account_id="account_id",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.CloudforceOne.ThreatEvents.Queries.Delete(
    context.TODO(),
    int64(0),
    cloudforce_one.ThreatEventQueryDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 200

Event query deleted successfully.

### 404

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

- `errors` (`delete_EventQueryDelete.response.404.errors`; array of object, required)
  - `message` (`delete_EventQueryDelete.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_EventQueryDelete.response.404.result`; object, required)
- `success` (`delete_EventQueryDelete.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/queries/methods/delete/index.md
