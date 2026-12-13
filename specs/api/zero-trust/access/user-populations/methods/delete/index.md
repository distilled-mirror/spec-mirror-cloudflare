---
title: "Delete a user population"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a user population

Path: API Reference › Zero Trust › Access › User Populations

`DELETE /accounts/{account_id}/access/user_populations/{user_population_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/user_populations/{user_population_id}`

Deletes a user population that is not attached to an application.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-user-populations-delete-user-population.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `user_population_id` (`access-user-populations-delete-user-population.path.user_population_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust access user-populations delete <user-population-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/user_populations/$USER_POPULATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userPopulation = await client.zeroTrust.access.userPopulations.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(userPopulation.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user_population = client.zero_trust.access.user_populations.delete(
    user_population_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(user_population.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  userPopulation, err := client.ZeroTrust.Access.UserPopulations.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessUserPopulationDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userPopulation.ID)
}

```

## Responses

### 202

Delete user population response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-user-populations-delete-user-population.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-delete-user-population.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-delete-user-population.response.202.errors.message`; string, required)
  - `documentation_url` (`access-user-populations-delete-user-population.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-user-populations-delete-user-population.response.202.errors.source`; object, optional)
    - `pointer` (`access-user-populations-delete-user-population.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-user-populations-delete-user-population.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-delete-user-population.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-delete-user-population.response.202.messages.message`; string, required)
  - `documentation_url` (`access-user-populations-delete-user-population.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-user-populations-delete-user-population.response.202.messages.source`; object, optional)
    - `pointer` (`access-user-populations-delete-user-population.response.202.messages.source.pointer`; string, optional)
- `success` (`access-user-populations-delete-user-population.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-user-populations-delete-user-population.response.202.result`; object, optional)
  - `id` (`access-user-populations-delete-user-population.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

User population request failure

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
  "success": false
}
```

- `errors` (`access-user-populations-delete-user-population.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-user-populations-delete-user-population.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-user-populations-delete-user-population.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-user-populations-delete-user-population.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/user-populations/methods/delete/index.md
