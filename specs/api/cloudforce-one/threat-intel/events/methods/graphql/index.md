---
title: "Run a GraphQL aggregation over events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run a GraphQL aggregation over events

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events/graphql`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/graphql`

Runs a GraphQL aggregation query over events. Supports grouping by multiple fields, date range filters, and aggregation across datasets.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventGraphQL.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events graphql
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/graphql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const graphql = await client.cloudforceOne.threatEvents.graphql.create({
  account_id: 'account_id',
});

console.log(graphql.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
graphql = client.cloudforce_one.threat_events.graphql.create(
    account_id="account_id",
)
print(graphql.data)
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
  graphql, err := client.CloudforceOne.ThreatEvents.Graphql.New(context.TODO(), cloudforce_one.ThreatEventGraphqlNewParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", graphql.Data)
}

```

## Responses

### 200

GraphQL response payload (data and errors).

#### Example

```json
{
  "data": {},
  "errors": [
    {}
  ]
}
```

- `data` (`post_EventGraphQL.response.200.data`; object, optional, nullable)
- `errors` (`post_EventGraphQL.response.200.errors`; array of object, optional, nullable)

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

- `errors` (`post_EventGraphQL.response.400.errors`; array of object, required)
  - `message` (`post_EventGraphQL.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventGraphQL.response.400.result`; object, required)
- `success` (`post_EventGraphQL.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/graphql/index.md
