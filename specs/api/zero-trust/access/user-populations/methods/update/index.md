---
title: "Update a user population"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a user population

Path: API Reference › Zero Trust › Access › User Populations

`PUT /accounts/{account_id}/access/user_populations/{user_population_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/user_populations/{user_population_id}`

Updates a user population's name.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-user-populations-update-user-population.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `user_population_id` (`access-user-populations-update-user-population.path.user_population_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `name` (`access-user-populations-update-user-population.name`; string, required) — The name of the user population. Leading and trailing whitespace is trimmed before validation. After trimming, the name must contain at least one non-whitespace character and must not exceed 128 UTF-8 bytes.
  - maxLength: `128` · minLength: `1` · pattern: `[^\s]` · example: `"Employees"`

## Example request

```json
{
  "name": "Employees"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access user-populations update <user-population-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/user_populations/$USER_POPULATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Employees"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userPopulation = await client.zeroTrust.access.userPopulations.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', name: 'Employees' },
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
user_population = client.zero_trust.access.user_populations.update(
    user_population_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="Employees",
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
  userPopulation, err := client.ZeroTrust.Access.UserPopulations.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessUserPopulationUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("Employees"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userPopulation.ID)
}

```

## Responses

### 200

Update user population response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "name": "Employees",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-user-populations-update-user-population.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-update-user-population.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-update-user-population.response.200.errors.message`; string, required)
  - `documentation_url` (`access-user-populations-update-user-population.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-user-populations-update-user-population.response.200.errors.source`; object, optional)
    - `pointer` (`access-user-populations-update-user-population.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-user-populations-update-user-population.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-update-user-population.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-update-user-population.response.200.messages.message`; string, required)
  - `documentation_url` (`access-user-populations-update-user-population.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-user-populations-update-user-population.response.200.messages.source`; object, optional)
    - `pointer` (`access-user-populations-update-user-population.response.200.messages.source.pointer`; string, optional)
- `success` (`access-user-populations-update-user-population.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-user-populations-update-user-population.response.200.result`; object, optional)
  - `created_at` (`access-user-populations-update-user-population.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`access-user-populations-update-user-population.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`access-user-populations-update-user-population.response.200.result.name`; string, required) — The name of the user population. Leading and trailing whitespace is trimmed before validation. After trimming, the name must contain at least one non-whitespace character and must not exceed 128 UTF-8 bytes.
    - maxLength: `128` · minLength: `1` · pattern: `[^\s]` · example: `"Employees"`
  - `updated_at` (`access-user-populations-update-user-population.response.200.result.updated_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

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

- `errors` (`access-user-populations-update-user-population.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-user-populations-update-user-population.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-user-populations-update-user-population.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-user-populations-update-user-population.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/user-populations/methods/update/index.md
