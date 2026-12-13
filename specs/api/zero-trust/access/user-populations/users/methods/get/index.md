---
title: "Get a user population user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a user population user

Path: API Reference › Zero Trust › Access › User Populations › Users

`GET /accounts/{account_id}/access/user_populations/{user_population_id}/users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/user_populations/{user_population_id}/users/{user_id}`

Fetches a SCIM user from a user population.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Access: Organizations Revoke`, `Access: Organizations Read`, `Access: Organizations, Identity Providers, and Groups Revoke`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Access: Organizations, Identity Providers, and Groups Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-user-populations-get-user.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `user_population_id` (`access-user-populations-get-user.path.user_population_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `user_id` (`access-user-populations-get-user.path.user_id`; string, required) — The SCIM user identifier.

## Query parameters

- `attributes` (`access-user-populations-get-user.query.attributes`; string, optional) — Comma-separated SCIM attributes to return.
- `excludedAttributes` (`access-user-populations-get-user.query.excludedAttributes`; string, optional) — Comma-separated SCIM attributes to exclude from the response.

## Code samples

### cf CLI

```cf
cf zero-trust access user-populations users get <user-id> \
    --user-population-id <user-population-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/user_populations/$USER_POPULATION_ID/users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const user = await client.zeroTrust.access.userPopulations.users.get('user_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  user_population_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
});

console.log(user.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user = client.zero_trust.access.user_populations.users.get(
    user_id="user_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    user_population_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(user.id)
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
  user, err := client.ZeroTrust.Access.UserPopulations.Users.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "user_id",
    zero_trust.AccessUserPopulationUserGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", user.ID)
}

```

## Responses

### 200

Get SCIM user response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "active": true,
    "displayName": "string",
    "emails": [
      {
        "primary": true,
        "type": "string",
        "value": "string"
      }
    ],
    "externalId": "string",
    "id": "string",
    "meta": {
      "created": "2019-08-24T14:15:22Z",
      "lastModified": "2019-08-24T14:15:22Z",
      "location": "http://example.com",
      "resourceType": "string",
      "version": "string"
    },
    "name": {
      "familyName": "string",
      "formatted": "string",
      "givenName": "string",
      "honorificPrefix": "string",
      "honorificSuffix": "string",
      "middleName": "string"
    },
    "schemas": [
      "string"
    ],
    "userName": "string"
  }
}
```

- `errors` (`access-user-populations-get-user.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-get-user.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-get-user.response.200.errors.message`; string, required)
  - `documentation_url` (`access-user-populations-get-user.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-user-populations-get-user.response.200.errors.source`; object, optional)
    - `pointer` (`access-user-populations-get-user.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-user-populations-get-user.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-get-user.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-get-user.response.200.messages.message`; string, required)
  - `documentation_url` (`access-user-populations-get-user.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-user-populations-get-user.response.200.messages.source`; object, optional)
    - `pointer` (`access-user-populations-get-user.response.200.messages.source.pointer`; string, optional)
- `success` (`access-user-populations-get-user.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-user-populations-get-user.response.200.result`; object, optional) — A SCIM User resource. Additional SCIM extension attributes are supported.
  - `active` (`access-user-populations-get-user.response.200.result.active`; boolean, optional)
  - `displayName` (`access-user-populations-get-user.response.200.result.displayName`; string, optional)
  - `emails` (`access-user-populations-get-user.response.200.result.emails`; array of object, optional)
    - `primary` (`access-user-populations-get-user.response.200.result.emails.primary`; boolean, optional)
    - `type` (`access-user-populations-get-user.response.200.result.emails.type`; string, optional)
    - `value` (`access-user-populations-get-user.response.200.result.emails.value`; string, optional)
  - `externalId` (`access-user-populations-get-user.response.200.result.externalId`; string, optional)
  - `id` (`access-user-populations-get-user.response.200.result.id`; string, optional)
  - `meta` (`access-user-populations-get-user.response.200.result.meta`; object, optional)
    - `created` (`access-user-populations-get-user.response.200.result.meta.created`; string, optional)
      - format: `date-time`
    - `lastModified` (`access-user-populations-get-user.response.200.result.meta.lastModified`; string, optional)
      - format: `date-time`
    - `location` (`access-user-populations-get-user.response.200.result.meta.location`; string, optional)
      - format: `uri`
    - `resourceType` (`access-user-populations-get-user.response.200.result.meta.resourceType`; string, optional)
    - `version` (`access-user-populations-get-user.response.200.result.meta.version`; string, optional)
  - `name` (`access-user-populations-get-user.response.200.result.name`; object, optional)
    - `familyName` (`access-user-populations-get-user.response.200.result.name.familyName`; string, optional)
    - `formatted` (`access-user-populations-get-user.response.200.result.name.formatted`; string, optional)
    - `givenName` (`access-user-populations-get-user.response.200.result.name.givenName`; string, optional)
    - `honorificPrefix` (`access-user-populations-get-user.response.200.result.name.honorificPrefix`; string, optional)
    - `honorificSuffix` (`access-user-populations-get-user.response.200.result.name.honorificSuffix`; string, optional)
    - `middleName` (`access-user-populations-get-user.response.200.result.name.middleName`; string, optional)
  - `schemas` (`access-user-populations-get-user.response.200.result.schemas`; array of string, optional) — The SCIM schemas that apply to this resource.
  - `userName` (`access-user-populations-get-user.response.200.result.userName`; string, optional)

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

- `errors` (`access-user-populations-get-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-user-populations-get-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-user-populations-get-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-user-populations-get-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/user-populations/users/methods/get/index.md
